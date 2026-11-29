> **v2.5 单主 Agent 全流程自主交付（默认）**（源提交 736892859afad88fe66d9498af9d857762c61acb）
>
> ChatGPT 先核对可信项目状态，一次编排可形成完整成果的全部已授权剩余任务，明确范围、依赖、验收与审批；完整要求存 GitHub Issue/PR，用户仅复制简短入口。未授权 backlog 不自动纳入。
>
> 单主 Codex 或 Antigravity 统筹工作包，按实际工具、账号和额度支持的最大有用并发 max_supported 自主分工、隔离工作区、协调依赖；额度不足降低并发，不重复劳动。连续完成开发、适用测试、诊断整改、必要构建/打包、集成、文档及与实现者职责隔离的内部独立复审；普通问题自行整改并定向复测，简单任务如实记录不适用，不伪造正式 Review。
>
> 默认不安排阶段性 ChatGPT 审核或逐阶段指令；全部已授权未阻塞任务及内部整改闭环后，一次性回写最新 HEAD、真实证据及残余问题，由 ChatGPT 最终独立终审。重大需求/架构冲突、安全/隐私风险、超授权、权限/费用/生产等保留审批、真实外部或额度阻塞、整改预算耗尽才提前升级；其他安全任务继续。
>
> 保留每失败签名默认三轮实质整改预算、低概率非关键问题暂缓、按需 CI/CircleCI、正式独立 Review、exact-HEAD、原生分支保护及用户审批；更严格项目限制优先。下文旧版阶段性审核或可选自主交付表述仅供历史追溯，以本条为准。不启用自动派发、跨机自动执行、自动合并、定时器、通知，不授权部署或扩权。

> **当前有效路由：Project Orchestrator v2.5**（`e753fa739a4b2c8940735c4788518c76625d73b1`）。新任务由 `agent:chat`（ChatGPT）负责规划、边界决策与 exact-HEAD 独立终审；执行由单主 `agent:codex` 或 `agent:antigravity`（`task-lease/v1` 互斥）按 `max_supported` 并发协调隔离子 Agent 完成，并自主整改 Tier 1 普通工程问题（不得自我批准）。已停用的 WorkBuddy 仅保留历史归档；Runner/CI 仅在任务实际使用或门禁需要时验证（Actions 外部阻塞时可评估已授权 CircleCI，不绕过 required checks）。完整要求存 GitHub 仓库、用户仅用简短入口、结果回写仓库；Tier 2 自动合并默认关闭，Tier 3 高风险/生产/权限/数据变更须用户明确授权；当前阶段边界为 `STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`。

# 状态与 Agent 路由

`tab-auto-refresh` 使用 **Project Orchestrator v1.4**。版本声明见根目录 `.project-orchestrator.yml`。

v1.4 按任务类型路由，不要求每项工作都经过所有角色。GitHub 是 Issue、PR、状态、决策和 CI 结果的权威来源。

## 状态

- `status:planning`：范围、方案、授权或验收标准仍需澄清；
- `status:ready`：范围与验收已足够执行；
- `status:implementation`：代码实现或真实环境执行正在进行；
- `status:review`：已有结果，正在 Verify / Review；
- `status:blocked`：受权限、外部输入、真机条件、runner 或未决决定阻塞；
- `status:done`：生命周期结束并完成验收。

每个 Issue / PR 最多一个 `status:*`。

## Agent 路由

### `agent:chat`

用于需求、架构、安全、发布/授权、Issue 拆解、验收标准、PR Review、merge readiness 和项目状态迁移。

### `agent:workbuddy`

用于真实 Chrome/GUI、跨工具操作、真机验收、发布/外部环境操作和多步骤执行。Issue #3 的 Chrome 真机手工验证属于这一类。

**WorkBuddy 不是代码任务的必经步骤。** 纯仓库代码工作可以从 Chat 直接路由 Codex。

### `agent:codex`

用于仓库代码、测试、调试、重构、build/workflow 代码和实现 PR。

每个需要人工/Agent 执行的活跃工作项最多一个 `agent:*`。

## Runner / CI

Runner / CI 是独立自动验证层，不是 reasoning agent，也不使用 `agent:runner`。

默认验证仍包括项目实际要求的 `node scripts/validate.mjs`、`node --test "tests/**/*.test.mjs"` 和适用的截图/发布检查。CI 失败先分类：

- 代码 / 测试 / build / workflow 逻辑 → `agent:codex`；
- runner / 网络 / credential / 浏览器真实环境 → `agent:workbuddy`；
- 期望行为、授权或发布决策不清 → `agent:chat`。

本仓库是 public。公共 / fork PR 的任意代码不得因为 v1.4 而被送入个人 self-hosted runner。

## 自动化边界

GitHub Actions 只维护可由事件可靠推导的事实：新 Issue 默认 planning、关闭即 done、PR draft 为 implementation、非 draft 为 review、关闭为 done。`planning → ready`、产品取舍、发布授权和是否 Merge 仍由人或 Agent 判断。

PR 标签路由使用 `pull_request_target` 时只允许处理可信元数据；禁止 checkout、运行或 eval PR 提供的代码。

迁移前 `BACKLOG.md` 不再是活跃状态来源；V1 / 发版已迁为 Issues #3 / #4。
