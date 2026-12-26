# CARRYOVER-SPEC v3.4
# Carryover · 跨 Agent 任务接续内核 · 需求与设计规格（执行文档）

```yaml
doc_id: CARRYOVER-SPEC
project_name: Carryover   # 取义 carryover work：未完成的工作结转给下一执行者继续
version: 3.4
date: 2026-12-26
reader: AI coding agent（本文档的唯一预期读者与执行者）
status: executable-spec
language: 中文说明 + 英文标识符；标识符、路径、命令、schema 字段名为规范内容，不得改写
normative_keywords: MUST=必须, MUST_NOT=禁止, SHOULD=应当, MAY=可以；违反 MUST/MUST_NOT 的实现视为验收失败
inputs: []   # 本规格自包含。前身文档 agent-bridge-review.md / agent-bridge-prd-v3.md 的有效内容已吸收进本文（测试条件、客户端入口速查见 §6.3 与附录A），原件已按用户指示于 2026-12-26 删除
self_contained: true   # 执行 agent 不需要任何外部前身文档；本文缺失的信息按 §5.3 escalation，不得假设原件存在
```

---

## 1. 执行契约（读本文档的 agent 先读本节）

### 1.1 你要做什么

实现 §5 工作包清单中的软件系统。执行循环：

```
loop:
  wp = 取 backlog 中 priority 最高、status != done、依赖全部 done 的工作包
  if wp 不存在:
    if 存在 status=blocked 的包: 按 §5.3 上报阻塞原因; else: 任务完成，输出验收汇总
  claim(wp)                      # 按 §3.4 签收协议；若本产品已可用，用本产品自身的接续协议管理 wp（自举）
  implement(wp)
  run(wp.dod_tests)              # §6 测试；全部通过才算完成
  if all_green:
    commit(wp); wp.status = done; 记录证据（命令+退出码）
  else:
    fix_or_escalate()            # 连续 2 次修复失败 → 按 §5.3 上报，禁止跳过 DoD 标记 done
```

### 1.2 硬规则

- R-01 MUST：每个工作包完成的唯一依据是其 DoD 引用的测试全绿，附命令与退出码。禁止以"看起来能跑"、部分通过、或跳过测试宣称完成。
- R-02 MUST_NOT：禁止估算或引用人类日历（人日/周/月）。顺序只由 priority 与 depends_on 决定。
- R-03 MUST_NOT：P0 全部 done 之前，禁止开工 P1/P2 功能（修 bug、补测试除外）。
- R-04 MUST：本文未定义且影响外部行为的决策，先查 §7 默认决策表；表中没有的，按 §5.3 escalation 上报并阻塞该包，不得自行发明后静默继续。
- R-05 MUST：所有对外接口（MCP 工具、CLI 子命令、adapter 接口、磁盘格式）以 §4 的 schema 为准；扩展字段允许，删除/改语义禁止。
- R-06 MUST_NOT：禁止收集思维链正文、密钥、Cookie、提示词原文进入任何持久化存储或导出（§4.7 脱敏规则）。
- R-07 MUST：任何"无法证明"的状态（进程未证明退出、请求未证明发出、账本未证明可信）MUST 显式标注为 unknown/unproven，禁止填充默认值假装已知。

### 1.3 术语（全文统一，禁止同义替换）

| 术语 | 定义 |
| --- | --- |
| task | 一件工作，跨多个 agent 存续的唯一实体，`task_id` 标识 |
| run | 一个 agent 对 task 的一段执行，`run_id` 标识；接替产生新 run |
| continuation（接续） | 同一 task 同一阶段中途更换执行 agent，从断点继续。区别于 dispatch（派新活）与 review-handoff（换阶段） |
| ticket（续作单） | 接续提议的不可变数据包，schema 见 §4.3 |
| ledger（进度账本） | task 的步骤日志：done/in_progress/todo/dead_ends，只追加 |
| snapshot（快照） | 某时刻工作区内容的不可变副本，内容寻址，见 §4.2 |
| lease（写租约） | 对 worktree 的独占写权限，带单调 epoch，见 §4.4 |
| context pack（上下文包） | 分级移交材料 Tier A/B/C，见 §4.5 |
| adapter | 内核对某一 agent 产品的接入实现，契约见 §4.6 |
| proof of exit（退出证明） | 受管进程树全部终止的可验证证据（wait 回收/句柄失效/进程表核对） |
| L0–L3 | 接续层级：L0 冷启动 brief；L1 状态接续；L2 上下文接续；L3 同厂商原生会话接续 |
| A/B/C/D 级 | adapter 能力级：A 无头+结构化事件；B 仅无头；C 仅终端交互；D 无本地可编程入口 |

### 1.4 系统不变量（任何实现不得违反，测试据此设计）

- I-01：同一 worktree 在任意时刻至多一个有效写租约。
- I-02：epoch 单调递增；携带旧 epoch 的写操作一律拒绝（STALE_LEASE）。
- I-03：ticket、snapshot、ledger 条目一经写入不可变；更正只能追加新条目。
- I-04：未证明前任进程树退出前，禁止向新 run 授予同一 worktree 的原地写租约。
- I-05：同一幂等键的写命令至多产生一次状态变更与一次进程拉起。
- I-06：snapshot 内容变化后，绑定旧 snapshot 的审查结论与审批自动失效。
- I-07：run 结束（含 exit 0）不等于 task 验收通过；done 只能经 §3.5 完成门槛达成。
- I-08：观测/重建缺口必须可见（字段为 null + 缺口原因），禁止以 0 或猜测值填充。

---

## 2. 系统需求（normative）

### 2.1 产品定义

独立跨平台常驻服务，项目名 **Carryover**（daemon `carryoverd`，CLI `carryover`；命名决策与撞名核查见 §7-D1）。使任意 coding agent 能在另一 agent 停止处继续同一 task：代码状态、进度、失败尝试、验收标准全部外置于 agent 会话之外。不依附任何 IDE/ADE；Orca 等编排器是可选共存环境，不是依赖。

### 2.2 功能需求表

| ID | 优先级 | 需求（MUST 语义） | 验收 |
| --- | --- | --- | --- |
| FR-01 | P0 | 身份体系：project/worktree/instance/session/run 五级 ID 分离；外部自报 agent 名仅作展示名 | T-A01 |
| FR-02 | P0 | 写租约：lease_id + epoch + expected_version 校验；过期/冲突返回规范错误码 | C05, T-A01 |
| FR-03 | P0 | 快照：按 §4.2 算法冻结工作区含未跟踪文件；内容寻址；失效传播（I-06） | T-S01, T-A05 |
| FR-04 | P0 | 续作单：提议接续时按 §4.3 schema 生成不可变 ticket；必需字段缺失时 MUST 降级标注而非声称无缝 | C01, C02 |
| FR-05 | P0 | 账本：MCP `ledger_append` 实时上报；前任停止时补记 in_progress 与 next_intent；猝死时按 §3.6 重建并标 inferred | C01, C02, T-D05 |
| FR-06 | P0 | 签收制接续：状态机 §3.3；自动派发经幂等队列；"已拉起未确认"禁止盲目重跑 | C05, T-A03 |
| FR-07 | P0 | 安全接管：§3.4 流程；不可证明退出 → 新 worktree 接管或转人工；强制接管仅人工审批 | C03, T-A02 |
| FR-08 | P0 | 接续核验：新 run 首个动作 MUST 重放账本 done 步骤的快速验证子集；不一致 → 停止并上报（§3.5） | C01, C04 |
| FR-09 | P0 | 上下文包：Tier A/B/C 生成、脱敏、预览；来源与可信度标注 | C06, T-A13 |
| FR-10 | P0 | 通用接入：Adapter Contract（§4.6）+ 能力登记 + C 级通用终端驱动器（声明式 manifest，零内核代码接入新 agent） | T-D01–D06 |
| FR-11 | P0 | 入口：MCP（stdio 转接 + Streamable HTTP）、CLI、内嵌 Web Console（任务/接续时间线/审批） | T-U01 |
| FR-12 | P0 | 只读审查：负向测试证明不可写；审查发现写入账本 unresolved | T-A05 |
| FR-13 | P0 | 度量：重复工作率 =（接续后重做的 done 步骤数 / 账本 done 步骤数）；接管耗时；核验耗时；一次通过率 | C01 |
| FR-14 | P1 | 自动触发：限额/429、进程退出、心跳在而账本超过阈值无增量 → 生成接续提议；自动派发按项目白名单 | T-R01 |
| FR-15 | P1 | L3：同厂商原生 resume/fork + ticket 双保险；resume 失败自动降 L2 | T-R02 |
| FR-16 | P1 | 远程：显式配对 + TLS + 设备级撤销；默认关闭；审批仍限人工认证入口 | T-R03 |
| FR-17 | P1 | 观测：证据分层 configured/requested/outbound/upstream/applied；回显与映射 MUST_NOT 标为已确认；缺口如实标注 | T-R04 |
| FR-18 | P2 | 移动伴侣、桌面壳、多机接力：启动前先补规格与验收，本文不预写实现 | — |

### 2.3 非功能需求

- NFR-01 平台：Windows 11 / macOS / Linux 三平台构建与测试全绿；Windows 用限用户 SID 命名管道，Unix 用限权本机套接字；路径校验含符号链接与 Windows 重解析点。
- NFR-02 存储：SQLite WAL 为唯一权威存储；任何文件视图（含 `.agent-bus/` 兼容目录）MUST 可由数据库重建。
- NFR-03 安全：默认仅回环监听；Host/Origin/身份校验；令牌禁止入 URL 与日志；审批凭据禁止传给执行 adapter；ticket/context pack 一律按不可信输入处理，验收命令仅接受白名单或人工确认来源。
- NFR-04 权限：adapter 启动 agent 时 MUST 显式收紧权限，禁止沿用任何 agent 的 yolo/auto-approve 缺省值。
- NFR-05 行为边界：不自动 commit/merge/push；不上传遥测；不改全局代理；不截获未显式配置的模型流量。
- NFR-06 性能（待测目标，发布实测值）：热态 read_state（不含 git diff）P95 < 30ms；stdio 转接首响应 P95 < 50ms；空闲 10min daemon RSS < 30MiB；万文件仓库冻结快照+生成 ticket P95 < 3s。
- NFR-07 保留：请求元数据 30 天、脱敏运行日志 7 天、task/ticket/ledger 随项目保留；过期显示"已清理"。

---

## 3. 核心流程（normative 算法）

### 3.1 快照冻结（FR-03）

```
freeze_snapshot(worktree) -> snapshot_id:
  1. 暂停该 worktree 的受管写入（租约置 frozen 标志；外部写入无法拦截，见 step 5）
  2. tree = git write-tree 语义捕获 index+工作区（含已暂存与未暂存）
  3. untracked = 枚举未跟踪文件；逐项记录 {path, size, sha256}；
     size > 上限(默认10MiB)或二进制 → 标记 excluded，内容不入库但清单保留
  4. 未排除的 untracked 内容写入内容寻址存储（§4.1）
  5. 再次 diff 校验；若冻结期间检测到受管外变更 → 快照标 tainted，转 waiting_for_user
  6. snapshot_id = sha256(tree_hash + untracked_manifest_hash)；写库；解除 frozen
```

### 3.2 接续提议（FR-04/06）

```
propose_continuation(task, trigger, target?):
  前置: task.state == active 且调用者持有有效租约或为人工管理入口
  1. 请求前任正常停止（graceful_stop，超时默认 60s），期间前任可 ledger_append 与生成 Tier B
  2. freeze_snapshot
  3. 组装 ticket（§4.3）；必需字段缺失 → continuation_level 降级并写 missing[]
  4. 事务: task.state = waiting_for_continuation; 旧租约冻结; ticket 落库; 记事件
  5. target 存在 → 发通知/派发提议; 不存在 → 挂起待领取
  失败任一步 → 回滚到 active 或转 waiting_for_user，保留原因
```

### 3.3 任务状态机（FR-06；表外迁移一律拒绝 INVALID_TRANSITION）

| 当前态 | 事件 | 守卫 | 次态 | 事务动作 |
| --- | --- | --- | --- | --- |
| ready | claim | 有可用 worktree | active | 发租约 epoch+1 |
| active | propose_continuation | §3.2 前置 | suspending → waiting_for_continuation | §3.2 |
| active | run_exit(partial\|failed) | — | waiting_for_continuation / failed | 自动提议或记失败 |
| waiting_for_continuation | accept_handoff | 校验 instance+snapshot+task_version | claimed | 同一事务: 关旧租约、记负责人、按 §3.4 发新租约 |
| waiting_for_continuation | decline / timeout | — | waiting_for_user | 保留 ticket 可再指派 |
| waiting_for_continuation | reassign | 人工 | waiting_for_continuation | 旧提议与旧签收失效 |
| claimed | verify_pass | §3.5 | active | 新 run 开始续作 |
| claimed | verify_mismatch | — | waiting_for_user | 上报差异，禁止默默重做 |
| active | complete | §3.5 完成门槛 | done | 记终态与最后阶段 |
| active | cancel | 停止+证明退出 | cancelled | 残留修改逐项记录 |
| 任意非终态 | force_takeover | 仅人工审批 | 按 §3.4 | 留原因+前后快照 |

run 结局枚举：`succeeded | partial | failed | cancelled | unknown`。exit 0 仅映射 succeeded 的运行结果，不映射 task done（I-07）。

### 3.4 接管与退出证明（FR-07）

```
takeover(ticket, accepting_instance):
  1. 校验 ticket.version == task.version 且 snapshot 未失效
  2. proof = adapter.stop_and_prove(前任进程树)
     proof == proven:
       原地接管: 同 worktree 发新租约(epoch+1)，文件不动
     proof == unproven:
       MUST_NOT 原地接管（I-04）
       分支 a: git worktree add 新树 + 应用 snapshot + 还原 untracked → 新树发租约；原树冻结待人工
       分支 b: 转 waiting_for_user
  3. 全程记事件: {from_run, to_run, proof, 分支, 前后 snapshot}
```

### 3.5 核验与完成门槛（FR-08）

```
verify(new_run):   # 新 run 的第一个动作，先于任何写操作
  1. 重算当前工作区 snapshot_id，与 ticket.snapshot_id 比对
  2. 重放 ledger.done 中 verify_cmd 非空的步骤（快速子集；单步超时默认 120s）
  3. 全部一致 → verify_pass；任一不一致 → verify_mismatch(差异清单) → waiting_for_user
  4. inferred 条目优先重放；重放失败的 inferred 条目降级为 todo 并记事件（不阻塞，除非影响基线）

complete_gate(task):
  最新 snapshot 的全部 acceptance 通过
  AND 必需审查结论绑定最新 snapshot 且有效（I-06）
  AND 无待处理审批 AND 无活动写者
  任一不满足 → 返回缺项清单，禁止 done
```

### 3.6 账本重建（FR-05，前任无停止摘要时）

```
rebuild_ledger(run):
  来源优先级: adapter.structured_events > adapter.journal > 终端输出(manifest 特征提取)
  提取: 已执行命令+退出码、已修改文件、明确的失败与原因
  每条标 source ∈ {predecessor, rebuilt_events, rebuilt_terminal} 与 inferred=true
  无法提取的字段置 null + 缺口原因；禁止推断 next_intent（缺失即 missing）
  重建结果决定 continuation_level: 有 Tier B → L2；仅 Tier A → L1
```

---

## 4. 接口与数据设计（normative schema）

### 4.1 磁盘布局

```
<data_dir>/                        # §7-D1 定义各 OS 路径
  carryover.db                     # SQLite WAL，权威
  cas/<sha256[0:2]>/<sha256>       # 内容寻址存储（untracked 内容、context pack 文件）
  snapshots/<snapshot_id>.json     # 快照清单（tree ref + untracked manifest）
<data_dir> 权限限当前 OS 用户；禁止进入任何 git 仓库。
git 侧: refs/carryover/<task_id>/<snapshot_id>   # 隐藏 ref，不推送
兼容视图: <repo>/.agent-bus/tasks/<task_id>/{state.json, handoff.md, handoffs/}  # 只读导出，可由 DB 重建
```

### 4.2 核心实体（表结构最小集；字段名固定）

```
project(project_id, repo_common_dir, name, created_at)
worktree(worktree_id, project_id, git_dir, root_path)
instance(instance_id, product, version, os, auth_kind, adapter_id, detected_at)
task(task_id, project_id, title, state, phase, version, owner_instance_id, created_at)
run(run_id, task_id, instance_id, session_id, parent_run_id, started_at, ended_at, outcome)
lease(lease_id, worktree_id, run_id, epoch, expires_at, heartbeat_at, frozen)
snapshot(snapshot_id, task_id, tree_ref, untracked_manifest, tainted, created_at)
ticket(ticket_id, task_id, version, from_run_id, trigger, snapshot_id,
       continuation_level, payload_json, missing_json, created_at)
ledger_entry(entry_id, task_id, seq, kind, payload_json, source, inferred, created_at)
  # kind ∈ done|in_progress|todo|dead_end|unresolved|correction
event(event_id, task_id, run_id, type, payload_json, created_at)   # 审计，只追加
idempotency(key, subject, operation, payload_hash, result_json, created_at)
approval(approval_id, action, target, snapshot_id, task_version, expires_at, decided_by, decision)
capability(adapter_id, product, version, os, auth_kind, capability, status, evidence, verified_at)
  # status ∈ verified|unverified|unsupported|policy_limited
```

### 4.3 ticket.payload_json（续作单，必需字段标 *）

```json
{
  "schema_version": "1.0",
  "goal*": "string",
  "acceptance*": [{"cmd": "string", "expect": "exit 0 | contains:<s>", "trusted": true}],
  "baseline*": "commit-sha",
  "ledger_ref*": "task_id + seq 范围",
  "dead_ends": [{"tried": "string", "why_failed": "string", "do_not_retry": true}],
  "constraints": ["string"],
  "next_intent": "string | null",
  "context_pack": {"tier_a": "ref", "tier_b": "ref|null", "tier_c": "ref|null",
                    "source": "predecessor|rebuilt_events|rebuilt_terminal|state_only",
                    "sanitized": true},
  "changed_files*": [{"path": "string", "status": "modified|added|deleted|untracked|excluded",
                       "binary": false, "oversize": false}]
}
```

规则：`acceptance[].trusted=false` 的命令 MUST_NOT 自动执行，转人工确认。missing[] 非空时 continuation_level 按 §3.6 降级。

### 4.4 错误码（对外接口统一）

| code | 语义 |
| --- | --- |
| STALE_LEASE | epoch 过期或租约失效 |
| VERSION_CONFLICT | expected_version 不匹配 |
| INVALID_TRANSITION | 状态机表外迁移 |
| IDEMPOTENCY_MISMATCH | 同键不同载荷 |
| NOT_SIGNABLE | ticket 失效/已被取代/快照失效 |
| PROOF_UNAVAILABLE | 无法证明前任退出（触发 §3.4 分支） |
| VERIFY_MISMATCH | 核验不一致（附差异清单） |
| LEASE_CONFLICT | 已有写者（附持有者与到期时间） |
| SANITIZATION_BLOCKED | 脱敏命中拦截 |
| CAPABILITY_MISSING | adapter 缺该能力（附能力矩阵条目） |

### 4.5 MCP 工具合同（输入/输出为 JSON；全部写命令携带 idempotency_key）

| tool | input（关键字段） | output | 主要错误 |
| --- | --- | --- | --- |
| create_task | project_id, title, goal, acceptance[] | task_id, version | — |
| read_state | task_id | state, phase, owner, lease, snapshot, ledger 摘要 | — |
| claim_lease / renew_lease / release_lease | worktree_id, run_id, epoch | lease_id, epoch, expires_at | LEASE_CONFLICT, STALE_LEASE |
| ledger_append | task_id, kind, payload, evidence{cmd,exit_code} | entry_id, seq | STALE_LEASE |
| propose_continuation | task_id, trigger, target_instance? | ticket_id, version, continuation_level, missing[] | INVALID_TRANSITION |
| accept_handoff / decline_handoff | ticket_id, instance_id, task_version, snapshot_id | run_id, lease | NOT_SIGNABLE, PROOF_UNAVAILABLE |
| verify_snapshot | task_id, run_id | pass \| mismatch{diff[]} | VERIFY_MISMATCH |
| dispatch_agent | task_id, ticket_id, adapter_id, mode=async | job_id（同步等待仅有限追加） | CAPABILITY_MISSING |
| get_job_status / cancel_job | job_id | outcome, proof | — |
| complete_task | task_id, snapshot_id | done \| missing_requirements[] | — |
| record_memory / search_memory | project_id, scope, content, tags | ref（待审核状态） | SANITIZATION_BLOCKED |

审批类操作（force_takeover、放行 verify_mismatch、重置返工计数）MUST_NOT 出现在 agent 凭据可调用的 MCP 面；仅 CLI/Web 的人工认证入口。

### 4.6 Adapter Contract（接口签名；不支持的能力显式声明 unsupported）

```
interface Adapter {
  detect() -> CapabilityMatrix          // product, version, os, auth_kind, 各能力 status+evidence
  launch_headless(spec, permissions) -> RunHandle
      // permissions MUST 显式受限（NFR-04）；输出结构化或可按 manifest 解析
  structured_events(run) -> Stream<Event> | unsupported
      // Event: turn|tool_call|usage|error|rate_limited|exit，保留原生 ID
  stop_and_prove(run) -> proven | unproven
      // graceful_stop → 超时终止进程树 → wait 回收/句柄核对；证明不了必须返回 unproven
  read_only_mode(run) -> verified | unsupported
      // verified 需通过负向测试 T-D04
  resume_native(session_ref) -> RunHandle | unsupported   // 仅同厂商 L3
  journal_access(run) -> records | unsupported
}
```

C 级通用终端驱动器 manifest（声明式，YAML/JSON，零内核代码）：

```yaml
adapter_id: string
product: string
launch: {argv: [...], cwd: worktree, ready_pattern: regex}
inject: {method: pty_write, submit: "\r"}
patterns: {idle: regex, done: regex, rate_limited: regex, error: regex,
           command_echo: regex, exit_code: regex}
stop: {graceful: key_sequence, kill: process_tree}
permissions: {args_to_restrict: [...], forbid_defaults: [yolo, auto-approve]}
```

分级判定：A = launch_headless + structured_events + stop_and_prove；B = launch_headless + stop_and_prove；C = 仅 manifest/PTY；D = 无任何本地入口 → 仅导出脱敏上下文包 + 人工签收（L0/L1 人工接力）。
覆盖规则：支持范围是开放集合。已知产品（Claude Code、Codex、OpenCode、Gemini CLI、Cursor CLI、Antigravity、Qoder、dsh、ZCode、MiniMax Code、Amp、Goose、Cline、Copilot CLI 等）仅是首批一致性验证目标；任何新产品先以 C 级 manifest 接入并通过 T-D 套件，再评估升级 A/B。禁止把支持清单写死为封闭枚举。

### 4.7 脱敏管线（FR-09，入库/展示/导出前强制）

```
sanitize(payload):
  1. 白名单字段过滤（schema 外字段默认丢弃）
  2. 正则+熵扫描: API key/token/私钥/Cookie/URL 内嵌凭据/提示词原文块
  3. 命中 → 拦截(SANITIZATION_BLOCKED)或替换为 <redacted:kind>，记拦截事件
  4. 导出前生成预览清单；默认不含源码与补丁正文
  思维链正文: 任何来源一律拒收（R-06）
```

---

## 5. 工作包清单（backlog，执行顺序 = priority + depends_on）

### 5.1 P0（全部 done 且 §6 P0 出口标准满足后，才进入 P1）

| wp | 内容 | depends_on | dod_tests |
| --- | --- | --- | --- |
| WP-01 | daemon 骨架：三平台构建、本机 IPC、SQLite WAL、event 审计、幂等框架、错误码 | — | T-A03, NFR-01 构建矩阵 |
| WP-02 | 身份+租约：五级 ID、epoch、frozen、心跳 | 01 | T-A01, T-A02, C05 |
| WP-03 | 快照器：§3.1 算法、CAS、失效传播 | 01 | T-S01, T-A05；NFR-06 快照项实测记录 |
| WP-04 | 状态机+签收+ticket/ledger 存储与 MCP 工具（§4.5 前 8 个） | 02,03 | C01, C05 |
| WP-05 | Adapter Contract + Registry + capability 探测登记 | 01 | T-D01–D04（对桩 adapter） |
| WP-06 | C 级通用终端驱动器 + manifest 解析 + 输出重建账本（§3.6） | 05 | T-D05, C02；一个未写原生代码的 agent 仅凭 manifest 完成 L1 接续 |
| WP-07 | 首批 2 个 A/B 级原生 adapter（选型规则见 §7-D2） | 05 | T-D01–D06 全绿；C01 真实双 agent 链路 |
| WP-08 | 安全接管：§3.4 全分支 + 审批入口 | 02,05 | C03, C04, T-A02 |
| WP-09 | 上下文包：分级生成、重建、§4.7 脱敏、预览 | 04,06 | C06, T-A13 |
| WP-10 | 核验+度量：§3.5 verify、重复工作率统计 | 04,07 | C01（重复工作率=0）, C04 |
| WP-11 | CLI + MCP 完整面 + 内嵌 Web Console（Dioxus 实现，见 §7-D9；任务/接续时间线/审批，SSE 断线续读） | 04,08,09 | T-U01, T-A13 |
| WP-12 | 只读审查 + unresolved 并入账本 + .agent-bus 可重建视图 + v2 目录迁移 | 03,04 | T-A05, T-A15 |

**P0 出口标准（全部满足）：**
1. C01–C06、T-A01/02/03/05/13/15、T-S01、T-D01–D06、T-U01 全绿；
2. 一条真实链路：A/B 级前任 → C 级接续者，限额触发，无人工干预完成接续且重复工作率=0；
3. 一个不在首批清单中的 agent，仅凭 manifest 接入并完成 L1 接续；
4. 三平台各自发布实测性能数据与未通过项清单。

### 5.2 P1 / P2

| wp | 内容 | depends_on | dod_tests |
| --- | --- | --- | --- |
| WP-13 | 自动触发（FR-14）：限额/退出/无进展监测 + 白名单策略；返工与网络重试分计数 | P0 出口 | T-R01 |
| WP-14 | L3 原生 resume/fork（FR-15），失败自动降 L2 | 07 | T-R02 |
| WP-15 | 远程配对 + TLS + 撤销 + 响应式 Console（FR-16） | 11 | T-R03 |
| WP-16 | adapter 广度：逐个接入市面主流 agent，每个过 T-D 套件并登记能力矩阵 | 05,06 | 每产品 T-D 全绿 + 矩阵条目 |
| WP-17 | 观测精简版（FR-17）：运行粒度起步，逐请求渐进 | 05 | T-R04 |
| P2 | FR-18 各项：先补规格再开工 | P1 相关项 | 届时定义 |

### 5.3 escalation（阻塞上报协议）

触发条件：同一包连续 2 次修复后 DoD 仍红；发现规格自相矛盾；需要 §7 未覆盖的外部决策；需要真实账号/付费端点而环境未提供。
动作：暂停该包（status=blocked），写阻塞记录 {wp, 现象, 已试方案, 需要的决策/资源}，转 waiting_for_user；继续执行其他无依赖阻塞的包；禁止为绕过阻塞而削弱 DoD。

---

## 6. 测试规格（Given/When/Then；测试代码与实现同仓交付）

### 6.1 接续专项 C 系列

| id | Given | When | Then |
| --- | --- | --- | --- |
| C01 | 前任完成 3 个 done 步骤（各带 verify_cmd）后触发限额 | 接续者 accept → verify → 续作至完成 | 3 步证据完整移交；verify 重放通过；从第 4 步继续；重复工作率=0；全程事件可追溯 |
| C02 | 前任被 kill -9，无停止摘要 | propose → 重建 → 接续 | 账本条目标 inferred 与真实 source；next_intent 为 null 且入 missing；level 如实降级；无伪造 |
| C03 | 前任失联但进程实际存活（模拟僵尸写者） | takeover | stop_and_prove 返回 unproven；无原地接管；走新 worktree 或 waiting_for_user；原修改保留 |
| C04 | verify 前外部修改了账本 done 涉及的文件 | verify | VERIFY_MISMATCH + 差异清单；task 转 waiting_for_user；无默默重做 |
| C05 | 同一 accept 请求以同幂等键并发 20 次；期间 daemon 重启 | 恢复后统计 | 至多 1 个新写者；epoch 严格递增；旧 epoch 写入返回 STALE_LEASE；无重复进程拉起 |
| C06 | context pack 输入植入测试密钥、Cookie、提示词原文 | 入库/Console 展示/导出 | 三处均无原值；拦截事件存在；思维链正文被拒收 |

### 6.2 Adapter 一致性 T-D 系列（每个 adapter 同一套，含 C 级 manifest）

| id | 内容 |
| --- | --- |
| T-D01 | detect 结果与 capability 登记一致；改动版本后触发重验标记 |
| T-D02 | 受限权限启动；失败/超时/取消可检测；缺省 yolo 被覆盖 |
| T-D03 | stop_and_prove 两路（正常停止/强杀）各给出 proven 或明确 unproven |
| T-D04 | 只读负向测试：直接写、借工具写、借共享服务写均被拒 |
| T-D05 | 账本重建覆盖率：A 级=100% 结构化；B/C 级 ≥ 已执行命令的 80%，全部标 inferred |
| T-D06 | 端到端：该 adapter 作为前任与作为接续者各跑一次 C01 |

### 6.3 继承与新增 T-A / T-S / T-U / T-R

T-A 系列（条件已完整内联，不依赖任何外部文档）：

| id | Given | When | Then |
| --- | --- | --- | --- |
| T-A01 | 两个同名产品实例同时认领同一 worktree | 并发 claim；随后过期实例携旧 epoch 尝试写入 | 仅一个有效写者；旧 epoch 写入返回 STALE_LEASE，即使知道旧版本号也无法改状态；另一 worktree 可并行修改 |
| T-A02 | 原进程失联，租约到期且未证明退出 | 触发接管 | 无自动原地接管；隔离新 worktree 或转 waiting_for_user；原修改完整保留 |
| T-A03 | 相同幂等键并发提交 20 次，随后在派发前后各重启一次 daemon | 恢复后核对作业与进程 | 同一作业至多一个自动启动实例；"已拉起未确认"挂起待核对，不静默重跑；同键异载荷返回 IDEMPOTENCY_MISMATCH |
| T-A05 | 只读审查者尝试写入；随后待审文件发生变化 | 写入尝试 + 快照比对 | 受保护 worktree 不变（含借工具/共享服务绕开的负向路径）；任何新内容差异使原审查结论与审批失效（I-06） |
| T-A13 | 在请求、标准错误和交接输入中放入测试密钥与模拟推理正文 | 入库/展示/导出/转接日志检查 + 越权调用 | 四处均无原值；未经授权的审批与跨项目查询被拒绝；审批工具对 agent 凭据不可见 |
| T-A15 | v2 旧目录（根目录单份 state.json + 覆盖式 handoff.md 的布局）迁移；重复同步规则；视图文件损坏；三轮返工后再次退回 | 迁移 + 重建 + 第 4 次返工 | 迁移前备份可恢复；规则区块不重复；损坏视图可由 DB 重建；第 4 次返工被拦截转人工；缺失历史标"迁移前未知"，禁止补造 |

其余：
- T-S01：快照含已暂存/未暂存/未跟踪/二进制/超限五类样本；snapshot_id 可复算；tainted 检测生效；excluded 项清单保留。
- T-U01：MCP stdio 与 HTTP 双通道跑通 §4.5 全部工具；SSE 断线按事件序号续读；审批工具对 agent 凭据不可见。
- T-R01（P1）：注入限额 → 自动提议 → 白名单内自动派发完成接续；白名单外停在 waiting_for_user；重试/返工计数分离。
- T-R02（P1）：同厂商 resume 成功且 verify 通过；resume 失败自动降 L2 并完成接续。
- T-R03（P1）：未配对连接拒绝；配对后远程可用；撤销立即断；远程审批仍要求人工认证。
- T-R04（P1）：构造回显=high 与映射 xhigh→high 样本，均不得标"已确认"；观测断连显示缺口而非 0。

---

## 7. 默认决策表（R-04 引用；人工可覆盖，覆盖记录写入 event）

| id | 决策点 | 默认 |
| --- | --- | --- |
| D1 | 命名（已定，用户确认 2026-12-26） | 项目名 **Carryover**（取义 carryover work：未完成工作结转给下一执行者继续）；daemon `carryoverd`；CLI `carryover`；crate/包名 `carryover`；数据目录：macOS `~/Library/Application Support/carryoverd`，Linux `$XDG_DATA_HOME/carryoverd`，Windows `%LOCALAPPDATA%\carryoverd`。撞名核查（2026-12-26）：baton 系（@batonpass/cli、@immediately-run/baton、baton-touch、@speculoai/baton）、continuator（npm/crates.io）、carryon（crates.io）均已被占用，弃用；carryover 在 npm/crates.io/GitHub 未检索到同名开发者工具。发布前 MUST 复核注册表可用性，若已被抢注按 §5.3 escalation，禁止静默改名 |
| D2 | 首批 A/B adapter 选型 | 对候选集跑 detect，按能力计分（structured_events=3, journal=2, read_only=2, resume=1, stop_and_prove=2）取前 2；平分取结构化输出文档更完整者。禁止凭偏好硬编码 |
| D3 | 实现语言与工程结构 | 全仓自研代码纯 Rust，单 cargo workspace：carryover-core（schema/状态机，UI 与内核共享）、carryoverd（tokio+axum+rmcp+rusqlite）、carryover-adapters（含 gix 快照、portable-pty 驱动）、carryover-cli（clap）、carryover-ui（Dioxus，见 D9）、tests（C/T 系列同仓）。git 操作优先 gix（纯 Rust），复杂操作回退调用用户 git CLI。已接受的例外：rusqlite 内置 SQLite C 核；外部运行时（浏览器/WebView）与外部程序（agent 本体、git）不属于自研代码。若构建环境缺 Rust 工具链（含 wasm32 目标）且无法安装 → escalation，不得静默换语言 |
| D4 | 监听端口 | 默认 127.0.0.1:47831（/ui、/mcp）；占用则提示改配；禁止 4318 |
| D5 | 租约参数 | TTL 10min，心跳 60s，graceful_stop 60s，verify 单步 120s，返工上限 3 |
| D6 | 观测优先级 | P1。仅当人工显式提出合规硬需求时提回 P0，并重排 backlog |
| D7 | 测试账号/端点 | 优先本地桩与 mock 端点；需要真实付费端点的测试标 requires_real_account，缺资源时按 §5.3 上报而非跳过 |
| D8 | 最终形态与对外 API 面（已定） | 单内核多入口：carryoverd + MCP API（面向 agent 的唯一编程控制面，stdio + Streamable HTTP）+ CLI（脚本/agent/人）+ Web Console（面向人，内核内置 HTTP+SSE；P1 配对远程后手机浏览器直用）。桌面壳与移动伴侣为 P2 可选包装，非独立产品形态；MUST_NOT 另开第三套公共 REST 控制面。拓扑见附录B |
| D9 | UI 技术栈（已定） | Dioxus（Rust，锁定 0.7.x 具体版本）：P0 Web Console 用 dioxus-web 编译 WASM，静态资产内嵌进 carryoverd 单二进制（构建依赖 wasm32-unknown-unknown + dioxus-cli，纳入 CI）；P2 桌面壳用 dioxus-desktop 复用同一组件树，增量=原生窗口/托盘/系统通知（waiting_for_user 审批提醒）。UI 与内核共享 schema crate。MUST_NOT 用桌面端替换 Web Console（headless/远程/手机/零安装依赖浏览器面）；MUST_NOT 使用 liveview（官方已降优先级）与实验性 native 渲染器 |

---

## 8. 参考（非规范；与本文冲突时以本文为准）

- 前身文档 `agent-bridge-review.md` 与 `agent-bridge-prd-v3.md` 已删除（2026-12-26，用户指示）。其有效内容已吸收：租约/签收/幂等/脱敏骨架 → §3/§4；验收条件 → §6.3 T-A 系列；客户端入口 → 附录A。其逐请求取证设计（原 FR-04）在本规格降为 FR-17/P1，P1 开工时如需完整证据字段设计，按 §5.3 escalation 请求补充规格，不得假设原件可找回。
- Orca 公开文档（协作层参考，非依赖）：onorca.dev；orchestration CLI（retry-of 语义为"新尝试"而非接续）；agent-integrations（"不能证明旧 child 停止即拒绝新 acquisition"语义被本规格 I-04 采纳）。
- 同类设计参考（仅借鉴语义，非依赖）：Wearer-Lab/agent-relay（单二进制形态）、akashpandey/agent-relay（限额接力工作流）、Concord MCP（交接签收）、Coordinaut（租约续期）。命名已避开 agent-bridge（rennerdo30，已归档）与 agent-relay 系；baton/continuator/carryon 撞名核查记录见 §7-D1。

---

## 附录A：已知 agent 无头入口速查（非规范；adapter 探测的起点，不是支持边界）

每项以探测时的官方文档为准重新验证；能力登记规则见 §4.6。此表仅是首批验证候选的起点，任何未列举产品按 C 级 manifest 接入。

| 产品 | 已知无头入口 | 关键注意 |
| --- | --- | --- |
| Codex | `codex exec --json`；另有 App Server 与 OTel 导出 | model/rerouted 事件按 thread+turn 保存；仅轮次配置时禁止分摊到各请求 |
| Claude Code | CLI 无头模式；OTel 监控导出 | OTel 的档位是客户端应用值，不得提升为服务端确认 |
| OpenCode | `opencode run`；默认共享后台服务 | 观测应放在发起推理的服务端进程；客户端退出不代表任务停止；取消只影响目标会话 |
| Antigravity | `agy -p`，可选 `--model`、`--effort`、stream-json | init 中模型属启动配置；IDE 与 CLI 分别登记 |
| Qoder | `qoder -p` + stream-json | 启动档位只是配置；自动选模需另取回报 |
| dsh (DeepSeek Harness) | `dsh --profile headless`；有 LLM 服务层可取调用记录 | 禁止默认保存原始 stderr（可能含推理正文） |
| ZCode | `zcode --prompt` / `-p`，结构化输出 | 文档缺省为 yolo，MUST 显式覆盖（NFR-04）；无可验证隔离时只做人工接力 |
| MiniMax Code | `mcode exec`、`mcode exec review`、`mcode acp` | 命令名含 review 不构成只读保证；主模型与 Advisor 分开归属 |
| ChatGPT | 自建 MCP 接入或桌面本地插件（条件不同） | 默认仅导出脱敏上下文包（D 级）；不默认开隧道，不承诺内部请求可见 |

---

## 附录B：最终形态与拓扑（架构图）

![Carryover 最终形态与 Coding Agent 拓扑](./carryover-architecture.svg)

图源文件：`./carryover-architecture.svg`（与本规格同目录交付；图与本规格冲突时以规格文本为准）。

- **最终形态 = 单内核多入口**（§7-D8）：carryoverd（P0）+ MCP API（agent 面）+ CLI + Web Console（人面；P1 配对远程/手机浏览器）。桌面壳/移动伴侣为 P2 可选包装。UI 实现见 §7-D9：Dioxus 单组件树，P0 走 web renderer（WASM 内嵌），P2 桌面壳走 desktop renderer（原生窗口/托盘/通知），不构成替换关系。
- **双平面拓扑**：控制面 = agent 主动经 MCP 上报账本、签收、核验（图中蓝色回路）；执行面 = 内核经 A/B/C/D 适配器派发、停止、采集事件（橙色）。两平面独立：agent 可以只接控制面（用户自开的会话，内核不托管其进程），也可以被全托管；D 级仅人工接力。
- **两条旁路**：模型流量由各 agent 自有订阅直连供应商，内核不截获（观测 P1 仅原生事件/显式代理）；外部 IDE/编排器直写磁盘属受管外写入，只能检测+冻结+转人工（FR-07 / I-04）。
- **文件面**：agent 在受租约（epoch）约束下写 worktree；内核快照器写隐藏 ref `refs/carryover/{task}/{snapshot}` 与 data_dir/cas，不推送、不进仓库数据目录。