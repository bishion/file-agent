# Brainstorm Summary

- Change: file-batch-agent-core
- Date: 2026-11-30

## 确认的技术方案

需求基线来自 /grilling Q1–Q12（目标、范围、非目标、验收场景已锁定，不在 design 阶段重开）。以下为深度设计阶段确认的三项技术实现路径：

- **A 阶段隔离**：三个独立 agent 实例（ClarifyAgent / PlanAgent / ExecuteAgent），各有独立 system prompt、工具集与结构化输出类型；服务端状态机负责 `CLARIFY → PLAN → EXECUTE_VERIFY` 切换。
- **B 确认机制**：分层实现。意图确认与计划确认是阶段闸门，用 REST 端点 + H2 会话状态自定义阻塞/放行；危险写审批是工具级确认，用框架 Permission System 的 ASK 机制（`RequireUserConfirmEvent` → 用户回传 `ConfirmResult` → agent 恢复执行）。
- **C 子 agent 派发**：用框架 `agent_spawn`，在 `workspace/subagents/` 声明 extractor 子 agent，同步 spawn（`timeout_seconds>0`）调用 `extract_excel_range` / `extract_pdf_text`，结果自动回流主 agent。

沿用 open 阶段 design.md 的既定决策：上下文分层、配置式白名单 + 路径逃逸防护、独立产物复核 + 失败跳过、Skill 本地脚本执行、sessionId + H2 持久化、主 agent 串行执行、最小 UI、Spring Boot 3.x + AgentScope Java 2.0 + POI/PDFBox。

## 关键取舍与风险

- 三个 agent 实例增加配置量，但换取阶段边界彻底隔离，符合 Q1 显式状态机。
- 两套确认机制增加前端处理复杂度，但符合各自语义（流程控制 vs 权限判断）；框架 ASK 的 `ConfirmResult` 恢复依赖状态存储持久化，进程重启恢复需 H2 后端。
- extractor 子 agent 同步 spawn 阻塞主 agent，但保证结果确定性回流；子 agent 失败须隔离为任务失败，不污染主上下文。
- 白名单为 JVM 层校验、非 OS 强隔离；Skill 本地脚本执行仍需权限策略兜底。
- OpenAI 兼容端点对结构化输出/工具调用的支持参差，需配置化模型与降级重试。

## 测试策略

- 单元测试：`DataRootPolicy` 四类路径场景、文件工具摘要化契约、Schema 反序列化、校验器客观证据比对、危险写识别。
- 集成测试：H2 会话/产物持久化与跨请求恢复、REST 确认闸门、SSE 事件按序推送、`require_user_confirm` 与 `ConfirmResult` 回传恢复。
- 端到端：tasks.md 第 10 组的 4 个场景（汇总成功、含糊追问取消、沙箱拒绝与危险写拦截、失败跳过部分成功）。

## Spec Patch

无。8 个 delta spec 验收场景齐全，`openspec validate --strict` 通过。
