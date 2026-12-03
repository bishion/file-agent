---
comet_change: file-batch-agent-core
role: technical-design
canonical_spec: openspec
---

# File Batch Agent Core — 技术设计

## Intent / Why

人工逐个处理大量本地文件耗时易错。现有方案要么把文件内容常驻 LLM 上下文导致成本失控，要么缺少安全边界与可校验的执行过程。本变更基于 AgentScope Java 2.0 交付一个本地 Web 服务形态的文件批处理 agent，跑通「意图澄清 → 计划 → 执行 → 校验」主线。动机与范围见 `openspec/changes/file-batch-agent-core/proposal.md`，行为契约见该 change 的 `specs/`，完整需求文档见 `docs/PRD.md`。

## Goals / Non-Goals / Anti-Goals

**Goals**
- 阶段边界可观测、可断言；每阶段产出结构化、可持久化的产物。
- 主流程上下文不常驻文件正文；正文仅在隔离子 agent 中按需读取。
- 所有文件访问受配置式白名单约束，越界与逃逸被阻断；关键节点由人确认。
- 产物由独立阶段用客观证据复核；失败项隔离、跳过、汇总。
- Skill 渐进披露与本地脚本执行可用；会话可跨请求恢复。

**Non-Goals**
- 容器强隔离、agent 动态生成脚本并注册为工具、远程/OSS 实现、语音输入、多用户权限、并行任务执行。

**Anti-Goals（即使技术上跑通也视为失败）**
- 主流程上下文中出现文件正文或大段工具原始输出。
- 绕过白名单的读写，或 SKILL.md 文本自行授予越权权限。
- 仅凭工具 SUCCESS 状态就宣称处理成功而无客观复核证据。

## Constraints

- Java 17 / Maven 单工程；Spring Boot 3.x + AgentScope Java 2.0 + H2 + Apache POI + PDFBox。
- OpenAI 兼容 Chat Completions 端点，baseUrl/model/apiKey 可配置。
- 配置式 `dataRoots` 白名单与 agent `workspace` 分离。
- 首期本地 filesystem 执行 Skill 脚本，非容器。
- AgentScope Java 2.0 事实能力：结构化输出、ToolCallInterceptor、Permission System（ALLOW/ASK/DENY、`RequireUserConfirmEvent`、`ConfirmResult`）、ToolGroup 与 Skill 渐进披露、`agent_spawn` 子 agent（同步 `timeout_seconds>0`）、`sessionId` 会话恢复、事件流（SSE）。

## Approaches

在深度设计阶段摆出并确认了三项实现路径：

**A 阶段隔离**
- 方案一（采用）：单 agent + 三套阶段 prompt 与结构化输出类型，由服务端状态机切换。各阶段的输入输出以结构化产物冻结，阶段边界靠产物与闸门保证，不靠 agent 实例隔离。取舍：配置量小，阶段边界由产物契约与确认闸门清晰界定。
- 方案二（放弃）：三个独立 agent 实例，各有独立 prompt、工具集与输出类型。取舍：实例隔离最彻底，但配置量增加，且与单 agent 分阶段产物在行为上等价，收益有限。
- 方案三（放弃）：单一 ReActAgent 靠 prompt 自行判断阶段。取舍：阶段可能混淆，产物无法可靠冻结。

**B 确认机制**
- 方案一（采用）：分层实现。意图/计划确认是阶段闸门（流程控制），用 REST 端点 + H2 会话状态自定义阻塞/放行；危险写审批是工具级确认（权限判断），用框架 ASK 机制。取舍：两套机制增加前端处理，但语义正确，且复用框架 HITL。
- 方案二（放弃）：把确认意图/计划也做成 `ask_user` 工具触发 ASK。取舍：一套机制但把流程控制硬塞进权限判断，语义不自然。
- 方案三（放弃）：三层全自定义。取舍：统一但放弃框架 HITL 与规则持久化能力。

**C 内容隔离子 agent**
- 方案一（采用）：在 `workspace/subagents/` 声明 extractor 子 agent，主 agent 通过 `agent_spawn` 同步调用专用提取工具，结果自动回流。取舍：同步阻塞但结果确定，上下文隔离由框架保证。
- 方案二（放弃）：服务端自建 ExtractorAgent 实例手动调用。取舍：可控但重复框架能力、事件流整合复杂。

## How It Works

### 状态机与会话

`Session` 按 `sessionId` persisted 到 H2，字段含当前 phase、intent_json、plan_json、result_json。服务端状态机 `CLARIFY → PLAN → EXECUTE_VERIFY` 控制阶段切换；同一 agent 按阶段切换 prompt 与结构化输出类型，阶段产物只在对应阶段确认后写入。前端通过 REST 提交输入/确认，通过 SSE 订阅阶段与工具事件。会话恢复从 H2 读取 phase 与产物重建。

### 三阶段产物

- **CLARIFY 阶段**：把自然语言解析为意图对象（操作类型、输入范围、输出位置、筛选条件、处理参数、待确认标记）。缺字段时输出待确认列表，服务端返回追问给用户；用户取消则终止。
- **PLAN 阶段**：输入冻结的意图对象，输出有序任务列表（序号、操作类型、目标范围、工具、预期产物、依赖）。展示给用户确认/修改。
- **EXECUTE_VERIFY 阶段**：按冻结计划串行执行工具；需要读取正文时 `agent_spawn` extractor 子 agent；任务完成后进入独立复核；汇总失败项。

### 上下文与工具契约

文件工具默认返回结构化摘要（路径、大小、行数、列头/统计、校验和），不返回正文。`extract_excel_range` / `extract_pdf_text` 带范围与 token 上限，专供 extractor 子 agent；子 agent 结果以结构化形式回流主流程，正文不进入主 agent 上下文。框架大结果落盘与 Read 分页作为兜底。

### 沙箱与确认

`DataRootPolicy` 从配置加载 dataRoots，提供规范化、符号链接解析、`..` 检测、白名单判定。`ToolCallInterceptor` 对所有文件工具在真实执行前校验输入路径。意图/计划确认走 REST 闸门；危险写由 Permission System 返回 ASK，前端监听 `RequireUserConfirmEvent` 展示待确认工具，用户决定经 `ConfirmResult` 放进 metadata 回传、agent 恢复执行。用户拒绝导致 `AllToolsDeniedEvent` 时按需发 `RequestStopEvent` 停止。

### Skill 运行时

workspace `skills/` 目录发现 Skill；初始仅注入名称与描述；按需加载 SKILL.md 与资源；加载时激活绑定 ToolGroup。`scripts/` 预置脚本经 `execute_shell_command` 本地执行，受路径白名单与危险写审批约束；执行权限来自服务端策略，SKILL.md 文本不放权。不提供动态脚本注册。

### 校验与失败

复核器独立于执行工具，重新打开产物核对存在性、行数、列头、记录数、校验和，独立记录结果。失败任务跳过并记录，不阻塞无依赖后续任务；报告标记成功/部分成功并列出失败原因与校验证据。

## Left to the Builder

- 具体类名、包名、表字段名（本设计只约定字段语义）。
- POI/PDFBox 的流式读写细节与大文件内存策略。
- 前端静态页的具体 HTML/JS 组织与 SSE 展示样式。
- OpenAI 兼容端点的模型选型与降级重试的具体参数（配置项暴露，运行时决定）。
- MCP 扩展点的接口形状（首期只预留，不实现）。

## Risks / Trade-offs

- **[风险] 白名单为 JVM 层校验，非 OS 强隔离** → 所有文件访问必须经工具层，禁止绕过；后续可切 Docker filesystem spec。
- **[风险] Skill 本地脚本可能越权** → 脚本来源限定 workspace 预置；权限来自服务端策略；危险操作触发审批。
- **[风险] OpenAI 兼容端点对结构化输出/工具调用支持参差** → 配置化模型；结构化输出失败时降级 prompt 约束 + 重试。
- **[风险] ASK 恢复依赖状态存储，进程重启需持久化后端** → 用 H2 状态存储；确认请求与 replyId 落库。
- **[取舍] 单 agent 分阶段产物** → 阶段边界靠结构化产物与确认闸门保证，不靠实例隔离；配置量小，切换由服务端状态机控制。
- **[取舍] 主 agent 串行执行牺牲并行性能** → 换取确定性与简单事务边界；后续 change 可引入并行。
