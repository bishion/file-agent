# Design

## Context

当前仓库是空的 Java 17 / Maven 工程（仅有 JUnit 依赖），无既有代码或 spec。需求是构建基于 AgentScope Java 2.0 的文件批处理 agent。见 proposal.md 了解动机，见 specs/ 了解行为契约。

已确认的关键约束：本地 Web 服务形态；OpenAI 兼容 Chat Completions 端点；首期覆盖核心闭环与内置文件工具；路径白名单沙箱（非容器隔离）；首期含完整 Skill（预置脚本执行，非动态脚本注册）；远程/OSS 仅预留 MCP 接口。

事实依据：AgentScope Java 2.0 提供结构化输出、大工具结果落盘、Read 分页、Permission System（ALLOW/ASK/DENY）、ToolCallInterceptor、ToolGroup 与 Skill（SKILL.md 渐进披露、scripts 经 `execute_shell_command` 执行）、MCP 客户端、`sessionId` 会话恢复。

## Goals / Non-Goals

**Goals:**
- 三阶段状态机的阶段边界可观测、可断言，阶段产物可独立测试。
- 主流程上下文只持元数据与摘要；文件正文仅在子 agent 中按需读取。
- 所有文件访问受配置式白名单约束，越界与逃逸路径被阻断。
- 计划与产物可持久化，用户可在关键节点确认或干预。
- 内置常用文件工具与 Skill 运行时可在同一工程中运行。

**Non-Goals:**
- 容器强隔离（Docker/K8s filesystem spec），留作后续增强。
- agent 动态生成脚本并注册为工具，留作后续独立 change。
- 远程/OSS 文件读写的实现，仅保留 MCP 扩展点。
- 语音输入、复杂前端编辑器、多用户权限体系。

## Decisions

### 1. 显式三阶段状态机（Q1）

采用 `CLARIFY → PLAN → EXECUTE_VERIFY` 显式阶段，每阶段绑定独立 system prompt 与结构化输出类型。阶段切换由服务端控制，不交给单个 ReAct agent 自行判断。

**理由**：意图确认、计划确认、危险写审批都是明确阻塞点；结构化产物便于持久化与测试。
**备选**：单 ReAct agent 靠 prompt 约束阶段——灵活但确认点与产物难以保证；框架 plan mode——粒度与本项目需求不完全匹配。

### 2. 上下文分层与子 agent 隔离（Q2/Q5/Q6）

主流程只持有路径、元数据、摘要、任务状态。需要读取文件正文时，派子 agent 调用带范围与 token 上限的专用提取工具（`extract_excel_range`、`extract_pdf_text`），回传结构化结果。框架的大结果落盘与 Read 分页作为兜底，不作为主路径。

**理由**：满足"内容不作为主流程上下文常驻"，同时支持必要的片段提取。
**备选**：正文直接进主 agent 上下文——成本与污染不可控；工具内消化后不返回任何信息——无法支撑需要语义判断的提取任务。

### 3. 配置式白名单与三层确认（Q3/Q4）

`application.yml` 配置 `dataRoots`（允许访问的数据目录）与 `workspace`（agent 自有配置目录）。所有文件工具调用经 `ToolCallInterceptor` 校验规范化后的真实路径（含符号链接解析），阻断 `..` 穿越与白名单外绝对路径。确认闸门设在意图、计划、危险写三个节点。

**理由**：满足沙箱要求且保持单工程轻量；拦截器是框架提供的统一入口，避免每个工具各自实现校验。
**备选**：容器隔离——安全更强但引入 Docker 依赖，与首期"路径白名单校验"选择不符；每任务用户指定目录——交互负担重。

### 4. 校验与失败处理（Q7/Q8）

任务完成后由独立校验阶段重新打开产物，核对行数、列头、校验和等客观证据，独立于工具返回状态记录。失败项跳过并记录，任务组完成后汇总为部分成功报告。

**理由**：客观证据比模型自评更可靠；跳过继续可保证批处理整体推进。
**备选**：HITL 暂停逐项决策——更可控但会中断大批次；自动重试——对确定性错误（文件损坏）无益。

### 5. Skill 运行时（Q9）

Skill 从 workspace 的 skills 目录发现，加载时激活绑定 ToolGroup。`scripts/` 预置脚本在本地 filesystem 执行，通过 `ToolCallInterceptor` 与 Permission System 约束；脚本执行权限来自服务端策略，SKILL.md 文本不放权。首期不提供动态脚本注册。

**理由**：框架原生 Skill 与"内容非常驻"同为按需加载思路；本地执行与路径白名单的首期选择一致。
**备选**：容器执行脚本——需 Docker 依赖；禁用脚本——不满足"完整 Skill"选择。

### 6. 会话与产物存储（Q10）

使用 `RuntimeContext.sessionId` 实现跨请求会话恢复；意图对象、任务列表、执行结果存本地 H2 数据库，按 sessionId 关联。

**理由**：单工程、无外部依赖即可满足持久化。
**备选**：JSON 文件——轻量但不便查询；纯内存——进程重启丢失。

### 7. 执行主体与前端（Q11/Q12）

计划任务默认由主 agent 串行调用工具执行；仅需读取正文的任务派子 agent。前端为 Spring Boot 静态页，提供输入框、事件流、确认控件与结果报告，不做复杂编辑器。

**理由**：避免每个任务都起 subagent 的开销；最小可用 UI 满足确认交互需求。
**备选**：每任务一个子 agent——上下文最干净但开销大；并行执行——最快但复杂度和不确定性高。

### 8. 技术栈

- 后端：Spring Boot 3.x（单体，REST + SSE 事件流）
- Agent：AgentScope Java 2.0 core + `agentscope-extensions-model-openai`
- 存储：H2（内嵌）
- 文件处理：Apache POI（Excel）、PDFBox（PDF）
- 前端：Spring Boot 静态资源（原生 HTML/JS，事件流用 EventSource）

## Risks / Trade-offs

- **[风险] 白名单是 JVM 层校验，非 OS 强隔离** → 缓解：所有文件访问必须经工具层，禁止绕过；后续可切换 Docker filesystem spec。
- **[风险] Skill 脚本在本地执行，恶意脚本可能越权** → 缓解：脚本来源限定为 workspace 预置；执行经权限策略与路径白名单；危险操作触发审批。
- **[风险] OpenAI 兼容端点的工具调用/结构化输出能力参差** → 缓解：配置项可切换模型；结构化输出失败时降级为 prompt 约束 + 重试。
- **[风险] 跳过失败任务可能导致产物不完整** → 缓解：校验阶段核对产物客观证据；报告明确标记部分成功与失败项。
- **[取舍] 主 agent 串行执行牺牲并行性能** → 换取确定性、可观测性与简单的事务边界；后续 change 可引入并行。
- **[取舍] H2 持久化限制单进程** → 首期本地单实例足够；多实例场景需外部数据库，留后续。
