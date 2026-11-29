> **v2.5 单主 Agent 全流程自主交付（默认）**（源提交 736892859afad88fe66d9498af9d857762c61acb）
>
> ChatGPT 先核对可信项目状态，一次编排可形成完整成果的全部已授权剩余任务，明确范围、依赖、验收与审批；完整要求存 GitHub Issue/PR，用户仅复制简短入口。未授权 backlog 不自动纳入。
>
> 单主 Codex 或 Antigravity 统筹工作包，按实际工具、账号和额度支持的最大有用并发 max_supported 自主分工、隔离工作区、协调依赖；额度不足降低并发，不重复劳动。连续完成开发、适用测试、诊断整改、必要构建/打包、集成、文档及与实现者职责隔离的内部独立复审；普通问题自行整改并定向复测，简单任务如实记录不适用，不伪造正式 Review。
>
> 默认不安排阶段性 ChatGPT 审核或逐阶段指令；全部已授权未阻塞任务及内部整改闭环后，一次性回写最新 HEAD、真实证据及残余问题，由 ChatGPT 最终独立终审。重大需求/架构冲突、安全/隐私风险、超授权、权限/费用/生产等保留审批、真实外部或额度阻塞、整改预算耗尽才提前升级；其他安全任务继续。
>
> 保留每失败签名默认三轮实质整改预算、低概率非关键问题暂缓、按需 CI/CircleCI、正式独立 Review、exact-HEAD、原生分支保护及用户审批；更严格项目限制优先。下文旧版阶段性审核或可选自主交付表述仅供历史追溯，以本条为准。不启用自动派发、跨机自动执行、自动合并、定时器、通知，不授权部署或扩权。

> **v2.5 规范补充**（`e753fa739a4b2c8940735c4788518c76625d73b1`）：现行执行引擎支持单主 `agent:codex` 或 `agent:antigravity`（`task-lease/v1` 互斥）+ `max_supported` 并发子 Agent，ChatGPT 独立 exact-HEAD 终审；停用 WorkBuddy 新派发，完整要求以 GitHub Issue/PR 为准并回写结果；Tier 1 常规缺陷自主交付，Tier 2 自动合并默认关闭，Tier 3 需 Chat 用户明确授权；仅实际需要 CI 时检查 Actions/CircleCI；当前处于 `STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`（文档不自动派发）。

# Project Orchestrator v1.4 工作流

核心原则：**按任务类型选择最小必要角色，不强制固定 Chat → WorkBuddy → Codex 顺序。**

## 生命周期

1. **Capture**：新缺陷、功能、调查、真机验证、发布工作先进入 GitHub Issue；
2. **Plan / Chat**：写清问题、期望结果、边界、非目标、验收标准、风险与授权；
3. **Route**：代码实现 → Codex；真实 Chrome/GUI/发布/跨工具执行 → WorkBuddy；自动化验证 → Runner/CI；Review / merge readiness → Chat；
4. **Execute**：Codex 或 WorkBuddy 只在当前授权范围内执行；WorkBuddy 不是代码任务必经步骤；
5. **Verify / Runner**：仓库改动至少按适用范围执行 `node scripts/validate.mjs` 与 `node --test "tests/**/*.test.mjs"`；需要真实 Chrome 时按 Issue #3；
6. **Failure classification**：代码/测试逻辑 → Codex；runner/环境/真实浏览器问题 → WorkBuddy；验收或发布授权不清 → Chat；
7. **PR / Review**：实现进入 PR，正文包含关联 Issue、验证、风险/回滚和后续项；Chat Review diff、验收和 CI 证据；
8. **Merge**：批准规则满足后合并；长期状态变化同步 `docs/STATE.md`，长期决策进入 `docs/DECISIONS/`；
9. **Release**：发版是单独授权动作，不从 Merge 自动推导。

## Runner / CI 边界

Runner / CI 是独立验证层，不使用 `agent:runner`。Codex 本地测试成功不能替代项目要求的 CI；同样，CI 基础设施故障也不能自动解释为应用缺陷。

本仓库是 public：

- CI 与 Orchestrator 自动化继续优先使用 GitHub-hosted runner；
- 不把公共 / fork PR 的任意代码送入个人 self-hosted runner；
- `pull_request_target` 只处理可信元数据，不 checkout、运行或 eval PR 内容。

## 授权边界

- 历史文档、旧 BACKLOG、已有 Issue、TODO 或 CHANGELOG 条目都不是新的执行授权；
- “待发版”不等于允许改版本、打 tag 或推 tag；
- 真机验证发现问题时，先建缺陷 Issue，再决定是否修改产品；
- Orchestrator v1.4 升级不改变 Issue #3/#4 的既有授权边界。

## 事实优先级

1. `.project-orchestrator.yml` 与 GitHub Issue / PR 实际状态；
2. `status:*` / `agent:*` 标签；
3. Issue / PR 正文与 Handoff；
4. `docs/STATE.md` / `docs/ROUTING.md`；
5. `docs/ARCHITECTURE.md` / `docs/DECISIONS/`；
6. `AGENTS.md` 中受测试约束的技术契约；
7. CHANGELOG 与迁移前历史只用于背景。

当文档与 GitHub 实际状态冲突时，以 GitHub 当前对象为准，并修正文档。
