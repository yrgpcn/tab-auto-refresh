> **Antigravity 模型分配规范（v1）**：本项目仅在授权的软件开发工作包由 Antigravity 单主执行时，读取并遵循 Project Orchestrator 中央[《Antigravity 模型分配与额度管理规范》](https://github.com/yrgpcn/project-orchestrator/blob/d2c6c5c96da573183dc0948cd441f74ef2e66791/docs/ANTIGRAVITY-MODEL-ROUTING.md)（已审核合并源提交 `d2c6c5c96da573183dc0948cd441f74ef2e66791`）。沿用既有 `manual-pr` 更新机制，不复制全文；项目更严格门禁优先。执行器设置不保证所有子 Agent 的默认模型，按中央规范分配并核实实际模型。无法核实时如实记录。运行中的任务继续按原授权及租约执行，安全交接后才采用；不启动额外任务、不擅自切换正在运行的模型、不触发部署或扩大权限。

> **v2.5 单主 Agent 全流程自主交付（默认）**（源提交 736892859afad88fe66d9498af9d857762c61acb）
>
> ChatGPT 先核对可信项目状态，一次编排可形成完整成果的全部已授权剩余任务，明确范围、依赖、验收与审批；完整要求存 GitHub Issue/PR，用户仅复制简短入口。未授权 backlog 不自动纳入。
>
> 单主 Codex 或 Antigravity 统筹工作包，按实际工具、账号和额度支持的最大有用并发 max_supported 自主分工、隔离工作区、协调依赖；额度不足降低并发，不重复劳动。连续完成开发、适用测试、诊断整改、必要构建/打包、集成、文档及与实现者职责隔离的内部独立复审；普通问题自行整改并定向复测，简单任务如实记录不适用，不伪造正式 Review。
>
> 默认不安排阶段性 ChatGPT 审核或逐阶段指令；全部已授权未阻塞任务及内部整改闭环后，一次性回写最新 HEAD、真实证据及残余问题，由 ChatGPT 最终独立终审。重大需求/架构冲突、安全/隐私风险、超授权、权限/费用/生产等保留审批、真实外部或额度阻塞、整改预算耗尽才提前升级；其他安全任务继续。
>
> 保留每失败签名默认三轮实质整改预算、低概率非关键问题暂缓、按需 CI/CircleCI、正式独立 Review、exact-HEAD、原生分支保护及用户审批；更严格项目限制优先。下文旧版阶段性审核或可选自主交付表述仅供历史追溯，以本条为准。不启用自动派发、跨机自动执行、自动合并、定时器、通知，不授权部署或扩权。

> **v2.5 治理更新**（`e753fa739a4b2c8940735c4788518c76625d73b1`）：已升级至 Project Orchestrator v2.5——支持单主 `agent:codex` 或 `agent:antigravity`（`task-lease/v1` 互斥）与 `max_supported` 并发子 Agent、ChatGPT exact-HEAD 独立终审、GitHub 仓库任务权威与简短入口、Tier 1–3 分级预授权（Tier 2 自动合并默认关闭）及按需 CI/CircleCI 备选；停用 WorkBuddy 新派发，阶段边界保持 `STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`。

# tab-auto-refresh Project Orchestrator v1.4

用于在本仓库恢复状态、按任务类型路由工作，并保持 Chat / WorkBuddy / Codex / Runner / GitHub 一致。

## 恢复

1. 读 `.project-orchestrator.yml`；
2. 读 `AGENTS.md` 顶部权威说明及受测试技术契约；
3. 读 `docs/STATE.md` 与 `docs/ROUTING.md`；
4. 读取当前相关 Issue / PR、标签与 CI；
5. 需要系统背景再读 `docs/ARCHITECTURE.md`；
6. 需要长期取舍再读 `docs/DECISIONS/`。

不要把聊天历史、迁移前 `BACKLOG.md` 或旧项目状态段落当成当前权威状态。

## v1.4 路由

- `agent:chat`：需求、架构、安全、发布授权、Issue 拆解、Review、merge readiness 与状态迁移；
- `agent:workbuddy`：真实 Chrome/GUI、真机验证、发布/外部环境操作和跨工具执行；
- `agent:codex`：代码、测试、调试、重构、build/workflow 代码与 Draft PR；
- Runner / CI：独立自动验证，不使用 `agent:runner`。

**WorkBuddy 不是必经步骤。** 纯代码任务可以直接 Chat → Codex → Runner Verify → Chat Review。

验证失败先分类：

- 代码 / 测试 / build / workflow 逻辑 → Codex；
- runner / 浏览器 / 网络 / credential / 真实环境 → WorkBuddy；
- 需求、验收或发布授权不清 → Chat。

## 实现前检查

- 找到关联 Issue 与验收标准；
- 确认是否涉及跨文件账本（i18n、settings、storage、message、permission、cookie、UI、badge、pipeline 等）；
- 确认许可证与外发隐私边界；
- 确认是否需要真机验证或发布授权。

## 验证

默认运行：

```bash
node scripts/validate.mjs
node --test "tests/**/*.test.mjs"
```

必要时增加 `node scripts/screenshot-popup.mjs --measure` 与 Issue #3 的真实 Chrome 步骤。Codex 本地结果与 Runner/CI 证据应分别记录。

## PR / Merge / Release

PR 必须写摘要、关联工作、验证、风险/回滚、文档/决策与后续事项。Merge 后关闭已完成 Issue，并只在高层状态真的变化时更新 `docs/STATE.md`。

Release 是独立授权动作；Merge 不自动授权改版本、打 tag 或推 tag。

## 公共仓库安全

不要把 fork/公共 PR 的任意代码送入个人 self-hosted runner。`pull_request_target` workflow 只能处理可信元数据逻辑，不 checkout、执行或 eval PR 内容。

## AGENTS 技术契约

`AGENTS.md` 的正文仍被测试直接解析，是技术规范而不是当前任务记忆。Orchestrator v1.4 不得为了统一文档形态而压缩、替换或搬迁这些契约；如未来抽离，必须作为单独测试重构并保持等价覆盖。

## 升级策略

后续 Project Orchestrator 版本变更必须通过独立 migration PR；不允许静默自动改写采用仓库。
