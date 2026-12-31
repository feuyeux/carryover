# CARRYOVER-SPEC

**跨 Agent 任务接续内核 · 需求与设计规格（执行文档）**

```yaml
doc_id: CARRYOVER-SPEC
project_name: Carryover   # 取义 carryover work：未完成的工作结转给下一执行者继续
version: 3.5
date: 2026-12-31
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

独立跨平台常驻服务，项目名 **Carryover**（daemon `carryoverd`，CLI `carryover`；命名决策与撞名核查见 §7-D1）。使任意 coding agent 能在另一 agent 停止处继续同一 task：代码状态、进度、失败尝试、验收标准全部外置于 agent 会话之外。不依附任何 IDE/ADE；Orca、CodexHost 等多 Agent 工作台/编排器是可选共存环境，不是依赖（深度分析与对比见附录C）。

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
- **CodexHost**（多 Agent 协作工作台参考，非依赖）：`https://github.com/BytePioneer-AI/codex-host`（官网 `https://chost.dev`）；纯规则 16KB 跨 Harness 上下文交接（`<handoff_context>` + `thread read` 回查）、插件化 Harness 显式能力边界（不伪造权限/能力、区分未知与确认缺失）、多机 Peer Hub 与本机 HTTP/MCP 外部控制面。深度分析与对比见附录C。
- **Orca**（ADE 与多 Agent 编排参考，非依赖）：`https://github.com/stablyai/orca`（官网 `https://orca.dev`，旧域 `onorca.dev`）；`orchestration CLI`（`--retry-of` 语义为"新尝试"而非接续）、结构化会话 Lease+Fence 与"租约过期不等于进程死亡 / `unknown` 永不盲目重发"不变量（"不能证明旧 child 停止即拒绝新写入"语义被本规格 I-04 与 FR-06 进一步收严采纳）、同会话跨 Provider Handoff（含权限防降级与 36K 预算摘录）、每轮前 Git Rewind Checkpoint 及多账号限额热切。深度分析与对比见附录C。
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

---

## 附录C：参考项目深度分析与 Carryover 对比（非规范）

> 调研基线：2026-12-31（直接核对两仓公开源码与架构文档）。本附录为非规范参考；任何与 §1–§7 冲突之处一律以正文规范为准。

### C.1 CodexHost（`BytePioneer-AI/codex-host`）深度分析

- **定位与产品形态**（基线 `v0.69.0`，LGPL-3.0）：以「Codex 级简洁体验的多 Agent 协作工作台」为目标，围绕单一本地共享 Host Runtime，同时提供独立 Tauri 桌面端、官方 Codex Desktop 非侵入式增强模式、Web UI（基于 DSH Web UI 演进）、原生移动端（iOS SwiftUI / Android Kotlin）与 CLI/HTTP/MCP 外部控制面。核心场景是**跨 Harness 并行委派（`#` 子会话自动回传）**、**多 Agent 群聊（自定义 Role + `@mention` 中继）**、**跨 Harness 上下文交接**与**多机对等网格（Peer Hub）**。
- **技术栈与存储**：TypeScript / Node.js（22.19+ / 24）承担 Host Runtime、Web Server、Harness Plugins 与 Web UI；Rust 负责原生启动器、平台进程集成、Tauri 桌面壳与更新器。持久化采用本地 JSON / JSONL 映射与事件文件（如 `handoffs/handoffs.json`、`remote-peers-v1.json`、`external-clients.json`、`client-events/<name>/<date>.jsonl`），**不自建第二份完整对话正文事实源**，历史回放直读各原生 Harness 存储或协议接口。
- **Agent 接入与能力边界**：通过 Cordis 插件生命周期与 `HarnessAdapter / HarnessSession` 强类型契约预装 20+ coding agents（Codex、Claude Code、Pi、OpenCode、Grok、OMP、DSH、Qwen Code、Devin、Antigravity、Kiro、CodeBuddy、WorkBuddy、Cursor、Hermes、Qoder、Kimi Code、ZCode、Copilot、Doubao、Command Code），统一走官方 SDK / 原生 RPC / ACP。其 `capability-boundaries.md` 坚持**不伪造能力、不模拟权限、区分「未知」与「确认缺失」**（如 Pi 无原生权限模式即不造开关，Cursor/Kiro V3 无法确认全放行则 `unattended-full-access` 显式返回 `unsupported`）。但**无声明式 PTY 通用兜底层**，接入新 agent 需编写 TypeScript 插件包。
- **跨 Harness 上下文交接（`cross-harness-handoff.md`）**：
  - 通过 Host RPC `codexhost/thread/handoff` 从源 Thread 的**已完成（`completed` / `unknown`）Turn 边界**派生独立的新目标 Thread；每个 Thread 仍严格归属单一 Harness，源 Thread 只读保留。
  - **纯规则预算打包（不调用 LLM 总结，硬上限 `16,000` UTF-8 字节）**：`<handoff_context>` 包含防注入声明（标注为历史而非新指令）、来源元信息与 CLI 原文回查命令（`codexhost thread read <id> --view messages`）、最新 Plan（≤2 KB）、Turn 1 初始需求锚点、从交接边界倒序装填的尾部完整轮次（单条 ≤5 KB，非对称截断：用户留头、助手留尾，附最近 1–2 轮 `[edited]`/`[command]` 摘要）、以及中间省略轮次单行索引（≤25 行 / ≤2 KB）。
  - **双通道注入与关系迁移**：官方 Codex 通过 `thread/inject_items` 写入；外部 Harness 写入 `pendingInjectedText` 首轮置前、回放时按 SHA-256 剥离。常规最新轮次交接还支持迁移活跃 `watch` 订阅（`watchRebindV1`，区分 `inFlightWatches`）、重绑本地群聊席位（含符号链接真实路径校验与目录冲突预检）以及父子委派树归属继承。
- **委派 Worktree、多机 Mesh 与外部控制面**：
  - `delegate start --worktree <branch> [--base <ref>]` 在受管池（支持跨卷/跨盘自动分流）基于提交 SHA 创建独立 Git worktree，不复制未提交改动、不自动合并；委派失败时因“无法证明子 Thread 未启动”而保留 worktree。
  - Peer Hub 支持 LAN / Tailscale / 自研 SSH 隧道 / 加密 Relay 双向互配与跨机委派，严格限制 **1-hop 防环路**，并按目标节点视角翻译 `thread://` 引用。
  - 本机 `127.0.0.1:4398` 暴露 HTTP `/v1/*`、Streamable HTTP `/mcp`（17+ 工具，与 CLI 一一对应）与 SSE `/v1/events`，以 `read` / `dispatch` 区分令牌权限；模型流量 Local-first 直连官方供应商，不经代理。
- **在任务接续维度上的优势与局限**：
  - **优势**：跨 Harness 协作体验极佳，16 KB 纯规则零模型成本交接包设计克制且工程成熟，原生能力边界诚实度高，多机 Mesh 与群聊委派已成体系。
  - **局限（相对 Carryover 目标）**：本质是**会话级交接（Thread Handoff）**而非**任务级接续（Task Continuation）**——缺少外置 append-only 进度账本（`done`/`in_progress`/`todo`/`dead_ends`）、工作区内容寻址快照冻结（含未跟踪文件与 `tainted` 检测）、worktree 级写租约（`epoch`）与 `stop_and_prove` 隔离接管、接续前自动重放 `verify_cmd` 核验与重复工作率度量；无人值守委派面向信任环境的原生 bypass/yolo 模式，亦无强制脱敏拦截管线与人工/Agent 审批面硬隔离。

### C.2 Orca（`stablyai/orca`）深度分析

- **定位与产品形态**（基线 `v1.4.214`，MIT）：定位为「Bots inside of your ADE（Agentic Development Environment）」，全栈开源多 Agent 开发环境。以 Electron 桌面端为核心，集成了并行 Git Worktree 管理、Chat UI 与原始 Terminal 视图、Monaco 编辑器与行级 AI Diff 批注、内嵌浏览器（Design Mode）、移动模拟器、Computer Use、GitHub/Linear/Jira 任务抽屉、常驻 Bots（接入 Slack/Discord/GitHub/Linear/Google/Webhook 与定时自动化，`SOUL.md`/`MEMORY.md`）、无头服务端 `orcad`、React Native 移动端与云端 Orca Relay。
- **进程拓扑与技术栈**：TypeScript / Node.js 24（Electron main / `orcad` headless runtime / React 19 / CLI / React Native）+ Rust 原生辅助（`orca-terminal-host` PTY 托管、`orca-sidecar` 等）。`OrcaRuntimeService` 拆分约 50 个 runtime parts，暴露统一内部 RPC（方法级声明 `callers` 控制 phone/teammate 权限）；独立常驻 Terminal Daemon 使终端跨重启保活；聊天 journal、编排状态与 Bot 任务使用 SQLite（含独立读写 DB worker 线程）；子进程统一经 `@orca/process-host` 管理。
- **双轨 Agent 接入**：覆盖 **40+ CLI agents**，同时维护两条执行轨道：
  1. **Structured Chat（20+ 主流 agent）**：通过官方 SDK / ACP / 专用 Adapter 直连 agent，消息、工具、审批、队列与恢复状态统一写入 Orca 自有 SQLite **journal**；
  2. **Terminal / Transcript 轨（任意 CLI agent）**：在 `orca-terminal-host` PTY 中运行，靠 Agent Hooks 与原生落盘 transcript 解码器提供状态投影与跨机 `Agent Session History`，并支持 Chat ↔ Terminal 复制/恢复（`Resume in New Chat` / `Open a copy in terminal`）。
- **并发所有权、退出证明与投递不变量（工程深度极高）**：
  - **会话级 Lease + 单调 Fence**：Lease 状态为 `reserved | live | conflicted | released`，每次所有权变化递增 `fence`，旧 fence 写入与事件一律拒绝；重启后置 `unreconciled`，完成进程核查前禁止写入。明确不变量：**租约过期不等于进程死亡（An expired lease is not proof of death）**。
  - **投递先落盘与 `unknown` 禁重发**：消息交接（handover）先写 journal 再调用 agent；送达状态细分 `pending | accepted | rejected | unknown`，进程异常中断时落为 `unknown` 且**绝不自动重发**，仅证明未送达的 `rejected` 可回退队列。
  - **Worker 生命周期三态拆分**：编排层显式区分 `Settled`（Dispatch 已结算）、`Ended`（会话休眠）与 `Destroyed`（已证明进程消失）；沉默、超时或 `unverifiable` 不构成退出证明，`worker-stop` / `worker-release` 无法确认时以 `stop_unknown` / `release_unknown` 非零退出。
  - **但存在与 Carryover I-04 不同的恢复取舍**：重启恢复路径在非 `conflicted` 场景（尤其是 Windows 上不发终止信号）允许在无死亡证明下释放租约并以更高 fence 重启下一会话，且不强制切新 worktree 还原工作区快照。
- **跨 Agent 交接、代码回退与限额续跑**：
  - **同会话跨 Agent 交接（`Hand Off to Agent` / `structured-agent-session-provider-handoff.ts`）**：在**同一聊天内**切换底层 Provider 并递增 `runtimeFence`（保留 `providerHandleChain`）；内置**权限防降级校验**（当前处于 `Ask` 审批模式时，拒绝切换到不支持审批的目标 agent）；上下文构造采用 `MAX_CONTEXT_CHARS = 36,000` 预算（其中工具调用/结果对独立占 8,000 字符预算、单条消息 ≤8,000 字符、SQLite 读取硬封顶 128 KiB / 256 行），自动跳过 `reasoning` 块，保留首条需求 + 最新交互 + 关键工具证据，超长载荷经私有临时 spill 文件流式导出，并包裹防注入 preamble/closer。
  - **每轮前文件快照（`RewindCheckpointService`）**：每轮前在 5s 预算内记录 Git checkpoint ref，支持「Rewind to here + Also rewind workspace files」一键撤销 agent 与人工修改，但服务于交互回退而非跨 agent 续作验真或审查失效传播。
  - **限额恢复与编排 CLI**：针对 Claude/Codex 提供多账号隔离 home **热切换（Hot-swap accounts）** 与限额重置定时自动续跑（24 小时内有效），偏重**同厂商连续性**；`orca orchestration` 提供 `Run / Task / Dispatch / Message / Decision Gate` 监督式多工编排（支持跨机 `--on <server>`、4 层嵌套与群发地址），其中 `--retry-of <dispatchId>` 为复用工作区的重新尝试，完成度依赖 worker 自报 `worker_done`。
- **安全与隐私取舍**：文档显式说明**默认聊天与 Bot 权限为 `Full access`**（需用户手动切 `Ask`）；远程/移动与 Slack/GitHub/Linear 连接器经由 Orca Cloud / Relay 转发；Bot 导入采用 best-effort 跳过密钥/数据库文件；默认开启可退出的匿名遥测。
- **在任务接续维度上的优势与局限**：
  - **优势**：会话级 Lease/Fence、投递 `unknown` 不重发、退出证明三态、`Hand Off to Agent` 权限防降级与 36K 预算化上下文引擎均经过大规模实战打磨；Chat/Terminal 双轨覆盖面广。
  - **局限（相对 Carryover 目标）**：重型全栈 ADE 形态与 Electron/Node 栈体量庞大；对外面向 agent 的控制面以专用 `orca` CLI 为主而非标准 MCP Server；缺少独立于对话之外的不可变 `ticket`、append-only 步骤账本与失败黑名单（`dead_ends`）、冻结含未跟踪文件的内容寻址快照及失效传播（I-06）、接续前自动重放 `verify_cmd` 核验与完成门槛（I-07）；默认 `Full access` 与云 Relay/遥测亦与 Carryover 的最小权限和零遥测边界相反。

### C.3 三方核心维度对比（Carryover vs CodexHost vs Orca）

| 维度 | CodexHost (`BytePioneer-AI/codex-host`) | Orca (`stablyai/orca`) | Carryover（本规格） |
| --- | --- | --- | --- |
| **核心定位** | 多 Agent 协作 GUI 工作台（委派 / 群聊 / 多机 Mesh） | 全栈开源 ADE + 常驻 Bot 编排平台 | 独立无头优先的**跨 Agent 任务接续内核** |
| **产品形态与栈** | Tauri 桌面壳 + Codex Desktop 增强 + Web + 原生移动；TS(Node) + Rust；LGPL-3.0 | Electron 桌面 ADE + `orcad` + React Native 移动 + 云 Relay；TS(Node/Bun) + Rust；MIT | 单二进制常驻内核 `carryoverd` + CLI + 内嵌 Dioxus WASM Web Console；纯 Rust（目标空闲 RSS < 30MiB） |
| **一等公民实体** | `Thread / Turn / Group Room / Watch / Peer` | `Workspace(Worktree) / Structured Session(Journal) / Bot / Run-Task-Dispatch-Gate` | `Task / Run / Lease(epoch) / Snapshot(CAS) / Ledger / Ticket / Approval` |
| **跨 Agent 接续机制** | 派生新 Thread；16 KB 纯规则 `<handoff_context>`（不调 LLM）+ CLI 原文回查；仅在 `completed/unknown` 轮边界 | 同会话切换 Provider（递增 fence）+ 36K 预算摘录（含工具对、跳 reasoning、大载荷 spill）；另有同厂商账号热切与限额重置续跑 | L0–L3 分级接续；不可变 `ticket`（含 `goal/acceptance/baseline/ledger_ref/dead_ends/next_intent/missing[]`）；猝死可从事件/日志/终端重建账本并标 `inferred` |
| **工作区与代码快照** | 仅传递 `sourceCwd`；委派可选建新 worktree（不带未提交改动）；无快照冻结与污染检测 | 每轮前 5s 预算捕获 Git checkpoint ref 供人工 Rewind；无未跟踪 CAS 清单或审查失效传播 | 冻结 index+工作区+未跟踪文件至隐藏 ref + CAS；检测冻结期外部写入标 `tainted`；内容变更自动失效旧审查/审批（I-06） |
| **并发写保护与退出证明** | 源 Thread 只读；无 worktree 级写租约/epoch；委派失败因无法证死保留目录 | 会话级 Lease+Fence；严守“租约过期 ≠ 进程已死”与 `stop_unknown`；但部分重启恢复路径允许无证明释放租约 | Worktree 级独占写租约 + 单调 `epoch`（`STALE_LEASE`）；未证明前任退出 **MUST_NOT 原地接管**（I-04），强制新 worktree 还原快照或转人工 |
| **接续前核验与完成门槛** | 无自动重放核验；无重复工作率指标；由人/父会话看 Diff 判断 | 编排层 `worker_done` 依赖 worker 自报 `--outcome`；`--retry-of` 属新尝试而非核验续作 | 新 run 写前 MUST 重放 `ledger.done` 的 `verify_cmd` 子集（§3.5），不一致即停转人工；`exit 0 ≠ done`（I-07），需全部 acceptance + 有效审查 |
| **Agent 接入与开放性** | 20+ 原生插件（SDK/RPC/ACP），能力边界诚实；无声明式 PTY 兜底，新接入需写插件代码 | 40+ CLI agents（20+ Structured Chat 原生适配 + 任意 CLI 走 Rust PTY 终端轨 + transcript 解码） | 开放集合四级（A/B 原生无头 + C 级 YAML manifest 通用 PTY 驱动零内核代码接入 + D 级脱敏人工接力），统一 T-D01–D06 矩阵验证 |
| **面向 Agent 控制面** | 本机 HTTP `/v1/*` + Streamable HTTP `/mcp` + CLI + SSE（`read`/`dispatch` 分权） | 专用 `orca` CLI + 内部 RPC（消费外部 MCP，自身不作为标准 MCP Server） | **MCP（stdio + Streamable HTTP）为唯一 agent 编程面** + CLI；审批类工具对 agent 凭据严格不可见 |
| **默认权限与脱敏安全** | 本地优先不代理流量；无人值守委派使用原生 yolo/bypass（需原生回执确认）；无强制脱敏管线 | 默认聊天/Bot 权限为 **`Full access`**；handoff 跳过 `reasoning` 并防降级；导入 best-effort 过滤密钥；含默认匿名遥测（可关闭） | 默认仅回环、零遥测、不自动 commit/push；启动 agent 强制收紧权限禁用 yolo（NFR-04）；强制脱敏管线 + 拒收思维链正文（R-06/§4.7）；不可信 `acceptance` 禁自动执行 |
| **多机与远程** | Peer Hub 多机网格（LAN/Tailscale/SSH/Relay），支持 1-hop 跨机委派与原生移动壳 | `orcad` + SSH/WSL/云 VM + 云 Relay + 原生移动 App + 团队共享 | P0 纯本机回环；P1 自配对 TLS + 设备撤销（响应式 Web Console 直用）；P2 桌面壳/多机接力延后按需补规格 |

### C.4 对 Carryover 的设计校准：借鉴项与明确不追随项

1. **应吸收的成熟工程语义（不改变 §1–§7 契约，直接指导对应 WP 实现）**：
   - **纯规则、零 LLM 依赖的预算化上下文裁剪**（借鉴 CodexHost 16 KB 非对称截断 + Orca 36K 工具证据独立预算与大载荷 spill）：作为 WP-09（Tier B 生成）默认策略，保留初始目标锚点、最新轮次与关键工具/命令结果、显式标记省略区间与回查句柄，避免额外模型调用并控制 `carryoverd` 内存（NFR-06）。
   - **显式防注入包裹与配置回执确认**（借鉴 CodexHost `<handoff_context>` 防注入声明 + 原生配置确认语义）：注入 ticket/context pack 时显式声明历史材料不可提升为新指令（配合 NFR-03）；Adapter 探测与权限/模型下发（WP-05/07/16）未获原生回执不得标为已生效（配合 R-07 / FR-17）。
   - **投递先落盘 + `unknown` 永不盲目重发 + 退出证明三态**（借鉴 Orca `native-chat` 与 `worker-teardown` 语义）：在 WP-04/WP-08 中严格区分「未发出（可回退队列）」「已发出未确认（`unknown`，挂起核对禁止盲目重跑）」与「进程已证死（`proven`）」，避免重复执行副作用。
   - **交接前权限防降级守卫**（借鉴 Orca `queuedPickApprovalRefusal`）：WP-07/WP-08/WP-12 在自动派发或只读审查派发前，若目标 adapter 无法证实满足当前权限收紧/只读要求（能力矩阵为 `unverified`/`unsupported`），应按 NFR-04 / FR-12 拒绝静默放宽并转 `waiting_for_user`。
2. **明确不追随的方向（守住 Carryover 的差异化护城河）**：
   - **不做全栈 IDE / ADE / 群聊 / 常驻 Bot 平台**：不内建编辑器、内嵌浏览器、IM 连接器、多 Agent 群聊室或云端 Relay；保持单二进制常驻内核与可嵌入式控制面，避免与 CodexHost / Orca 正面堆砌 UI 广度。
   - **不退化为纯聊天记录搬运**：任何交接均围绕「不可变 `ticket` + 外置 `ledger` + 冻结 `snapshot` + 写前 `verify` + 重复工作率」闭环展开（见 §3），而非仅把历史对话贴进新会话。
   - **不放松安全与隔离不变量**：不采用 `Full access` / `yolo` 默认权限，不在无退出证明下原地释放写租约（严守 I-04），不跳过强制脱敏管线（§4.7）与人工审批面硬隔离。
3. **共存与协同定位**：
   - Carryover 与 CodexHost / Orca 并非互斥替代。开发者可在 CodexHost（偏重跨 Harness 群聊/委派/多机桌面）或 Orca（偏重并行 Worktree ADE 与 Bot 平台）中正常开展日常开发，同时通过 **MCP 控制面**将长周期、高返工风险或跨厂商额度接力的任务纳入 Carryover 的 `task/ledger/ticket/verify` 闭环；若外部工作台直接修改了受 Carryover 租约保护的 worktree，Carryover 通过快照 `tainted` 检测与冻结机制安全转人工处理（见附录B 旁路拓扑）。
