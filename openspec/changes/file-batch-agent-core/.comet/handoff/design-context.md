# Comet Design Handoff

- Change: file-batch-agent-core
- Phase: design
- Mode: compact
- Context hash: 6eb766f73808f73049559b6ad4f6dc02649165855892e153455c52427e6c6fa6

Generated-by: comet-handoff.sh

OpenSpec remains the canonical capability spec. This handoff is a deterministic, source-traceable context pack, not an agent-authored summary.

## openspec/changes/file-batch-agent-core/proposal.md

- Source: openspec/changes/file-batch-agent-core/proposal.md
- Lines: 1-44
- SHA256: 6eff2ada66c195d0d05f40e9841b89f275d0859934acaa231ddb481e42be4785

```md
# Proposal

## Why

用户需要一个能理解自然语言指令、自动完成本地文件批处理的 agent：人工逐个处理大量文件既耗时又易错，而现有方案要么把文件内容常驻上下文导致成本失控，要么缺少明确的安全边界与可校验的执行过程。基于 AgentScope Java 2.0 构建首期核心闭环，可先跑通"意图澄清 → 计划 → 执行 → 校验"主线，并内置常用文件工具与安全沙箱。

## What Changes

- 新增本地 Web 服务（Spring Boot 单体 + 静态页），提供自然语言输入、事件流展示、意图/计划确认与结果报告。
- 新增显式三阶段状态机：意图澄清、计划生成、执行与校验，每阶段产出结构化对象，阶段边界可观测、可断言。
- 新增多轮意图澄清：解析用户描述，字段不足时反复追问，直到形成明确的意图对象并经用户确认。
- 新增计划生成与确认闸门：按明确意图列出任务列表，用户确认后才执行。
- 新增任务执行器：默认主 agent 串行执行；需要读取文件正文做提取时派子 agent，使用专用提取工具，仅将结构化结果回传主流程。
- 新增独立校验阶段：重新打开产物核对行数、列头、校验和等客观证据；失败项跳过并记录，任务组完成后汇总。
- 新增路径白名单沙箱：配置式 `dataRoots`，与 agent workspace 分离，经工具拦截器阻断越界与逃逸路径；三层确认闸门（意图、计划、危险写审批）。
- 新增内置工具：目录遍历、文件读写、Excel 读写、PDF 读写；工具默认只返回结构化摘要，文件正文不作为主流程上下文常驻。
- 新增 Skill 运行时：从 workspace 加载 Skill，按需读取 SKILL.md，支持 `scripts/` 预置脚本（本地执行，受权限策略约束），加载时激活绑定 ToolGroup。
- 新增会话与产物持久化：基于 `sessionId` 的会话恢复，意图/计划/结果存本地 H2。
- 远程/OSS 文件读写仅预留 MCP 扩展点，不含实现；agent 动态生成脚本并注册为工具不在本 change 范围。

## Capabilities

### New Capabilities

- `intent-clarification`: 解析用户自然语言意图，字段不明确时多轮追问，产出经确认的结构化意图对象。
- `batch-planning`: 根据已确认意图生成任务列表，提供计划确认闸门与阶段产物存储。
- `batch-execution`: 按计划执行任务，按需派隔离子 agent 提取文件内容片段，失败项跳过并记录汇总。
- `artifact-verification`: 独立复核产物，基于客观证据判定处理是否成功。
- `file-sandbox`: 配置式路径白名单、路径逃逸防护与三层确认闸门。
- `file-tools`: 本地目录遍历、文件读写、Excel/PDF 工具及文件摘要化契约。
- `skill-runtime`: Skill 发现、渐进式加载、预置脚本执行与 ToolGroup 激活。
- `web-console`: Web 服务入口、事件流展示、确认交互与结果报告。

### Modified Capabilities

无。项目当前无已有 spec。

## Impact

- 代码：在空 Maven 工程中新增 Spring Boot 应用、状态机、工具层、权限拦截器、Skill 运行时、Web 静态页。
- 依赖：新增 AgentScope Java 2.0（core + OpenAI 兼容模型扩展）、Spring Boot、H2、Excel/PDF 处理库。
- 配置：新增 `application.yml` 中的 `dataRoots` 白名单、LLM baseUrl/model/API Key、workspace 路径。
- API：新增会话、意图、计划、执行、校验相关的 REST 端点与事件流。
- 系统：读写范围限定在配置的数据根目录内；不访问远程/OSS，不执行 agent 动态生成的脚本。
```

## openspec/changes/file-batch-agent-core/design.md

- Source: openspec/changes/file-batch-agent-core/design.md
- Lines: 1-92
- SHA256: d9fc8166824f3e572048e2408fe7d3f68f5ae054e411c4b8e90df7b20fc4dcea

[TRUNCATED]

```md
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
```

Full source: openspec/changes/file-batch-agent-core/design.md

## openspec/changes/file-batch-agent-core/tasks.md

- Source: openspec/changes/file-batch-agent-core/tasks.md
- Lines: 1-70
- SHA256: 75bfc777e321e5c260073e9bdb96015370068f34756aec681d01d301dc07a5e1

```md
# Tasks

## 1. 工程骨架与依赖配置

- [ ] 1.1 在 pom.xml 引入 Spring Boot 3.x、AgentScope Java 2.0 core、agentscope-extensions-model-openai、H2、Apache POI、PDFBox，并验证 `mvn -q dependency:resolve` 成功
- [ ] 1.2 建立 Spring Boot 启动类与 application.yml 基础配置（端口、LLM baseUrl/model/apiKey、workspace 路径、dataRoots 白名单），验证应用可启动且配置可被读取
- [ ] 1.3 建立 H2 数据源与阶段产物表结构（session_id、phase、intent_json、plan_json、result_json），验证启动后表自动创建且可写入一条测试记录

## 2. 安全沙箱基础设施

- [ ] 2.1 实现 `DataRootPolicy`：从配置加载 dataRoots，提供路径规范化、符号链接解析、`..` 穿越检测与白名单判定，编写单元测试覆盖允许、越界、穿越、符号链接逃逸四类场景并通过
- [ ] 2.2 实现基于 `ToolCallInterceptor` 的路径校验拦截器，对所有文件工具调用在真实执行前校验输入路径，编写测试验证越界调用被拒绝且返回 DENIED 状态
- [ ] 2.3 实现危险写识别（覆盖已有文件、标记为危险的路径）与 `PermissionDecision` ASK 集成，编写测试验证危险写触发审批、未批准不执行

## 3. 内置文件工具

- [ ] 3.1 实现目录遍历工具，按根目录与模式返回路径及元数据，并复用 DataRootPolicy 校验；编写测试验证模式匹配与越界拒绝
- [ ] 3.2 实现文件读写工具，读操作默认返回结构化摘要（路径、大小、行数、校验和），不返回正文；编写测试验证摘要结构与白名单约束
- [ ] 3.3 实现 Excel 读写工具（POI），支持工作表/范围读取与汇总写入，返回行数与校验和；编写测试验证生成文件可被重新打开且行数正确
- [ ] 3.4 实现 PDF 读写工具（PDFBox），返回页数/元数据/文本长度摘要并支持简单 PDF 生成；编写测试验证摘要与生成产物
- [ ] 3.5 实现专用提取工具 extract_excel_range 与 extract_pdf_text，带范围参数与 token 上限，超限拒绝；编写测试验证范围提取与超限拒绝
- [ ] 3.6 编写 file-tools 能力的使用说明文档 docs/file-tools.md，描述各工具入参、摘要格式与约束，并验证文档示例与实际工具行为一致

## 4. 三阶段状态机与意图澄清

- [ ] 4.1 定义意图对象 Schema（操作类型、输入范围、输出位置、筛选条件、处理参数、待确认标记）与结构化输出绑定，编写测试验证合法输入反序列化成功、非法输入被拒绝
- [ ] 4.2 实现 CLARIFY 阶段：解析用户输入、识别待确认字段、逐项追问、支持取消；编写测试验证含糊描述触发追问、完整描述直接形成意图
- [ ] 4.3 实现意图确认闸门：展示摘要、等待确认、否认后回到澄清；编写测试验证未确认不进入 PLAN 阶段

## 5. 计划生成与确认

- [ ] 5.1 定义任务对象 Schema 与计划生成逻辑（按意图生成有序任务列表与依赖标记），编写测试验证汇总意图生成包含遍历/提取/写入/复核的任务列表
- [ ] 5.2 实现 PLAN 阶段确认闸门：展示任务列表、支持修改与重新确认；编写测试验证未确认不进入执行、修改后计划更新
- [ ] 5.3 实现计划与意图的 H2 持久化及按 sessionId 恢复，编写集成测试验证跨请求恢复计划与确认状态

## 6. 执行、隔离与失败处理

- [ ] 6.1 实现执行器：按计划顺序串行调用工具、发布任务开始/完成/失败事件；编写测试验证顺序执行与失败任务跳过且后续任务继续
- [ ] 6.2 实现内容提取子 agent 派发：需要读正文的任务派子 agent 调用专用提取工具，仅回传结构化结果；编写测试验证主流程上下文中不含文件正文、子 agent 失败被隔离为任务失败
- [ ] 6.3 实现失败汇总：收集失败任务的目标文件、原因与跳过状态；编写测试验证部分成功批次生成包含失败项的汇总

## 7. 校验阶段

- [ ] 7.1 实现产物复核器：重新打开产物核对存在性、行数、列头与校验和，独立于工具状态记录结果；编写测试验证工具成功但产物不符时判定校验失败
- [ ] 7.2 实现校验结果并入结果报告与批次状态判定，编写测试验证部分校验失败时批次标记为部分成功

## 8. Skill 运行时

- [ ] 8.1 实现 workspace skills 目录发现与元数据索引（仅名称与描述），验证初始 system prompt 不含 SKILL.md 正文
- [ ] 8.2 实现按需加载 SKILL.md 与引用资源，并在加载时激活绑定 ToolGroup；编写测试验证未加载时绑定工具不可见、加载后可见
- [ ] 8.3 实现 Skill 预置脚本执行：经 `execute_shell_command` 在本地执行，受路径白名单与危险操作审批约束；编写测试验证合法脚本执行成功、文档放权不影响服务端拒绝
- [ ] 8.4 编写 docs/skill-authoring.md 说明 SKILL.md 格式、脚本约定与权限边界，并验证文档示例可运行

## 9. Web 服务与前端

- [ ] 9.1 实现 REST 接口：提交自然语言任务、查询会话状态、提交确认/拒绝、获取结果报告；编写接口测试验证各端点状态码与响应结构
- [ ] 9.2 实现 SSE 事件流端点，转发 AgentScope 事件（阶段变化、工具调用、工具结果、确认请求）；编写测试验证事件按序推送
- [ ] 9.3 实现静态页（输入框、事件流展示、确认控件、结果报告页），编写前端说明 docs/web-console.md 并手动验证端到端流程：含糊输入触发追问、确认计划后执行、报告展示校验结果

## 10. 集成验收

- [ ] 10.1 端到端测试场景一：用户描述"汇总 /data/reports 下所有 xlsx 的 A 列到 /data/out/summary.xlsx"，经验证环境确认后完成处理且复核通过
- [ ] 10.2 端到端测试场景二：用户只说"处理一下这些文件"，系统反复追问后形成明确意图；中途取消不进入计划阶段
- [ ] 10.3 端到端测试场景三：请求访问 /etc/passwd 或经符号链接逃逸，系统拒绝并记录原因；危险写未获审批不执行
- [ ] 10.4 端到端测试场景四：批次中一个文件损坏，系统跳过并继续，最终报告标记部分成功并列出失败原因与校验证据

## Workflow follow-up

- 按 Comet 流程完成 verify 后再归档本 change。
- 归档后确认 main spec 已同步 8 个新 capability。
```

## openspec/changes/file-batch-agent-core/specs/artifact-verification/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/artifact-verification/spec.md
- Lines: 1-30
- SHA256: 28b4befc5757cbc403cda05c1fb5e91383bab06c6fb03e4c5ed5008c9d20faf9

```md
# Spec Delta

## Purpose

在处理完成后独立复核产物，用可观察的客观证据确认批处理是否真正成功，而不是仅依赖工具调用的返回状态。

## ADDED Requirements

### Requirement: 独立产物复核

系统 SHALL 在任务执行完成后重新打开产物，按任务类型核对客观证据，包括文件存在性、行数、列头、记录数与校验和；复核结果 MUST 与工具返回状态独立记录。

#### Scenario: 复核通过

- **WHEN** 汇总任务写入 summary.xlsx，且复核发现文件存在、行数与源文件累计一致、列头符合预期
- **THEN** 系统标记该任务校验通过并记录证据

#### Scenario: 复核失败

- **WHEN** 写入工具报告成功，但复核发现产物行数与预期不符
- **THEN** 系统标记该任务校验失败并记录差异证据

### Requirement: 校验结果纳入报告

系统 SHALL 将校验结果（通过/失败及证据）纳入结果报告，并据此确定批次整体状态。

#### Scenario: 部分校验失败

- **WHEN** 批次中一个任务校验失败，其余通过
- **THEN** 系统标记批次为部分成功，并在报告中列出校验失败的证据
```

## openspec/changes/file-batch-agent-core/specs/batch-execution/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/batch-execution/spec.md
- Lines: 1-44
- SHA256: 1755ab811c7194b31b2984471713d4759cd1a8da9f24b82a3ca1b604ab7c5088

```md
# Spec Delta

## Purpose

按已确认的计划可靠地执行批量文件任务：默认由主 agent 串行调用工具完成；仅当任务必须读取文件正文做信息提取时，派隔离子 agent 处理并把结构化结果回传，避免正文污染主流程上下文。

## ADDED Requirements

### Requirement: 按计划串行执行

系统 SHALL 按冻结计划中的任务顺序逐个执行，并发布每个任务的开始、完成或失败事件；前序任务失败不得静默阻塞后续无依赖任务。

#### Scenario: 顺序执行

- **WHEN** 计划包含任务 1、任务 2、任务 3 且无依赖
- **THEN** 系统依次执行三个任务，并在事件流中按顺序呈现各自状态

#### Scenario: 失败跳过

- **WHEN** 任务 2 因文件损坏失败，任务 3 与任务 2 无依赖
- **THEN** 系统记录任务 2 的失败原因，跳过该任务并继续执行任务 3

### Requirement: 内容隔离的子 agent 提取

当任务需要读取文件正文提取信息时，系统 SHALL 派子 agent 使用专用提取工具读取受控片段，并只将结构化提取结果回传主流程；主流程上下文 MUST NOT 常驻文件正文。

#### Scenario: Excel 范围提取

- **WHEN** 任务需要提取每个 xlsx 的 A 列数据
- **THEN** 系统派子 agent 调用 extract_excel_range 读取指定范围，回传结构化单元格数据摘要而非整文件正文

#### Scenario: 子 agent 失败隔离

- **WHEN** 子 agent 提取某文件片段时发生错误
- **THEN** 错误被记录为该任务的失败，不将原始正文或异常堆栈注入主流程上下文

### Requirement: 失败汇总

系统 SHALL 在任务组完成后汇总所有失败项，包含任务标识、目标文件、失败原因与跳过状态。

#### Scenario: 汇总报告失败项

- **WHEN** 批次中有两个任务失败，其余成功
- **THEN** 系统在结果报告列出两个失败项及原因，并标记批次为部分成功
```

## openspec/changes/file-batch-agent-core/specs/batch-planning/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/batch-planning/spec.md
- Lines: 1-44
- SHA256: a29cfb5d9f8359f9ce231569a5db0459081eaf35c2bb583db7bd53e98fc4c396

```md
# Spec Delta

## Purpose

把已确认的意图转化为有序、可执行的任务列表，并在执行前提供用户确认闸门，使批处理过程可预览、可干预、可追溯。

## ADDED Requirements

### Requirement: 任务列表生成

系统 SHALL 根据已冻结的意图对象生成任务列表，每个任务包含任务序号、操作类型、目标文件范围、所需工具、预期产物与前置依赖。

#### Scenario: 汇总任务拆分

- **WHEN** 意图为汇总 /data/reports 下 xlsx 的 A 列到 /data/out/summary.xlsx
- **THEN** 系统生成包含"遍历目录发现文件""逐文件提取 A 列""写入汇总文件""复核产物"的任务列表

#### Scenario: 存在依赖的任务排序

- **WHEN** 某任务依赖另一个任务的产物
- **THEN** 系统在任务列表中标记依赖关系并按依赖顺序排列任务

### Requirement: 计划确认闸门

系统 SHALL 展示任务列表并等待用户确认；未确认前 MUST NOT 开始执行任何任务。

#### Scenario: 确认后执行

- **WHEN** 用户确认任务列表
- **THEN** 系统冻结计划并进入执行阶段

#### Scenario: 修改计划

- **WHEN** 用户要求调整任务列表（增删任务、改变顺序）
- **THEN** 系统更新任务列表并重新请求确认

### Requirement: 阶段产物持久化

系统 SHALL 将与会话关联的任务列表持久化，使同一 `sessionId` 可在后续请求中恢复计划状态。

#### Scenario: 跨请求恢复计划

- **WHEN** 用户在计划确认后断开连接，并以相同 sessionId 重新连接
- **THEN** 系统恢复该会话的任务列表与确认状态，不要求用户重复描述
```

## openspec/changes/file-batch-agent-core/specs/file-sandbox/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/file-sandbox/spec.md
- Lines: 1-49
- SHA256: 135be722bbaf0226c906bd8bbc8cb0a9ff9c9b78bbf089470fbd3c1e08fe0dfc

```md
# Spec Delta

## Purpose

约束 agent 的文件访问与敏感操作边界：仅允许在配置的数据根目录内读写，阻断越界与路径逃逸，并对关键节点设置人工确认闸门。

## ADDED Requirements

### Requirement: 配置式数据根目录白名单

系统 SHALL 从配置读取允许 agent 访问的数据根目录列表（`dataRoots`）；所有文件读写工具调用 MUST 在执行前被拦截器校验，目标路径不在任何允许根目录内时拒绝。

#### Scenario: 允许范围内的读写

- **WHEN** 配置 dataRoots 为 /data/workspace，工具请求读取 /data/workspace/a.xlsx
- **THEN** 系统允许该读取操作

#### Scenario: 越界路径被拒绝

- **WHEN** 工具请求读取 /etc/passwd，而 dataRoots 仅含 /data/workspace
- **THEN** 系统拒绝该操作并记录拒绝原因，不返回文件内容

### Requirement: 路径逃逸防护

系统 SHALL 对工具输入路径做规范化与逃逸检测，至少阻断 `..` 相对穿越、符号链接指向白名单外、以及未授权绝对路径；规范化后的实际路径 MUST 落在允许根目录内。

#### Scenario: 相对穿越被阻断

- **WHEN** 工具请求读取 /data/workspace/../../etc/passwd
- **THEN** 系统规范化后判定越界并拒绝

#### Scenario: 符号链接逃逸被阻断

- **WHEN** 白名单内存在符号链接指向白名单外的路径，工具请求经该链接读取
- **THEN** 系统解析真实路径后判定越界并拒绝

### Requirement: 三层确认闸门

系统 SHALL 在意图、计划、危险写操作三个节点设置人工确认；危险写操作未获用户批准前 MUST NOT 执行。

#### Scenario: 危险写审批

- **WHEN** 计划中的任务会覆盖已存在文件或写入被标记为危险的路径
- **THEN** 系统在执行该任务前请求用户审批，未批准则跳过该任务

#### Scenario: 用户拒绝危险写

- **WHEN** 用户拒绝危险写审批
- **THEN** 系统跳过该任务并在结果报告中记录为被用户拒绝
```

## openspec/changes/file-batch-agent-core/specs/file-tools/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/file-tools/spec.md
- Lines: 1-67
- SHA256: 3ae084e3c7d49cb5217f596c9424c27535c9c0cb65c76030768152472fc5d7e8

```md
# Spec Delta

## Purpose

提供本地文件批处理所需的内置工具集，并规定工具与模型之间的内容契约：默认只回传结构化摘要，文件正文仅在受控提取场景下按需进入模型。

## ADDED Requirements

### Requirement: 目录遍历工具

系统 SHALL 提供目录遍历工具，按用户指定的根目录与筛选模式返回文件路径列表及基础元数据；返回结果 MUST 受 sandbox 白名单约束。

#### Scenario: 按模式遍历

- **WHEN** 工具收到根目录 /data/reports 与模式 *.xlsx
- **THEN** 系统返回该目录下匹配模式的文件路径与大小、修改时间等元数据

#### Scenario: 遍历越界目录

- **WHEN** 工具收到不在 dataRoots 内的根目录
- **THEN** 系统拒绝遍历并返回明确的权限错误

### Requirement: 文件读写与摘要化契约

系统 SHALL 提供文件读写工具；读工具默认返回结构化摘要（路径、大小、行数、列头或关键统计、校验和），MUST NOT 将整文件正文注入主流程上下文。

#### Scenario: 读取 Excel 摘要

- **WHEN** 读取一个 xlsx 文件且无显式提取请求
- **THEN** 工具返回工作表列表、各表行数与列头、文件校验和，不返回单元格正文

#### Scenario: 读取 PDF 摘要

- **WHEN** 读取一个 PDF 文件且无显式提取请求
- **THEN** 工具返回页数、元数据与文本长度统计，不返回全文正文

### Requirement: Excel 读写工具

系统 SHALL 提供 Excel 读写能力，支持读取工作表/范围与写入汇总结果；写入结果 MUST 可通过 artifact-verification 复核。

#### Scenario: 写入汇总结果

- **WHEN** 工具收到汇总数据与目标路径
- **THEN** 系统生成 xlsx 文件并返回写入行数与校验和

### Requirement: PDF 读写工具

系统 SHALL 提供 PDF 读取与基础写入能力，支持提取指定页文本摘要与生成简单 PDF 产物。

#### Scenario: 提取 PDF 页摘要

- **WHEN** 工具收到 PDF 路径与页码范围
- **THEN** 系统返回该范围文本的摘要与统计，而非整篇正文

### Requirement: 受控内容提取工具

系统 SHALL 提供带范围参数与 token 上限的专用提取工具（如 extract_excel_range、extract_pdf_text），供子 agent 在任务需要时读取受控片段。

#### Scenario: 范围提取

- **WHEN** 子 agent 请求提取某 xlsx 的 A1:A100
- **THEN** 工具仅返回该范围内容并受 token 上限约束

#### Scenario: 超出 token 上限

- **WHEN** 请求范围超过配置的 token 上限
- **THEN** 工具拒绝请求并提示缩小范围
```

## openspec/changes/file-batch-agent-core/specs/intent-clarification/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/intent-clarification/spec.md
- Lines: 1-49
- SHA256: f772e1172aa4c1d516c1458a683d60831a1296df6cf4b1d5872ebe382c584802

```md
# Spec Delta

## Purpose

将用户的自然语言文件处理描述解析为结构化的、可执行的意图对象；当描述信息不足时，通过与用户反复确认补齐关键字段，避免基于假设执行批处理。

## ADDED Requirements

### Requirement: 意图字段结构化

系统 SHALL 将用户输入解析为包含至少以下字段的意图对象：操作类型、输入范围、输出位置、筛选条件、处理参数。字段缺失或含糊时 MUST 标记为待确认，不得填充臆测值。

#### Scenario: 完整描述直接形成意图

- **WHEN** 用户输入"把 /data/reports 下所有 xlsx 的 A 列汇总到 /data/out/summary.xlsx"
- **THEN** 系统生成操作类型=汇总、输入范围=/data/reports、输出位置=/data/out/summary.xlsx、筛选条件=*.xlsx 的意图对象

#### Scenario: 含糊描述标记待确认

- **WHEN** 用户输入"处理一下这些文件"
- **THEN** 系统标记操作类型、输入范围、输出位置为待确认，不生成可执行的意图对象

### Requirement: 多轮追问

系统 SHALL 在存在待确认字段时向用户逐项追问，并在每次回答后重新解析，直到所有必填字段明确或用户主动取消。

#### Scenario: 追问直到可执行

- **WHEN** 用户先说"处理这些文件"，随后回答操作=汇总、目录=/data/reports、输出=/data/out/summary.xlsx
- **THEN** 系统经多轮交互后生成完整的、无待确认字段的意图对象

#### Scenario: 用户取消

- **WHEN** 用户在澄清过程中明确表示取消
- **THEN** 系统终止意图澄清阶段，不进入计划生成，并保留已收集的信息供会话查看

### Requirement: 意图确认闸门

系统 SHALL 在意图完整后展示意图摘要并等待用户确认；未确认前 MUST NOT 进入计划生成阶段。

#### Scenario: 确认后进入下一步

- **WHEN** 用户确认意图摘要
- **THEN** 系统冻结意图对象并触发计划生成阶段

#### Scenario: 否认后重新澄清

- **WHEN** 用户否认意图摘要或修改字段
- **THEN** 系统回到澄清状态，依据用户输入更新意图对象并再次请求确认
```

## openspec/changes/file-batch-agent-core/specs/skill-runtime/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/skill-runtime/spec.md
- Lines: 1-58
- SHA256: 2c5724368e5299aafeb223f429530766d5e971e70462d4f1bdc1f392cbe701b3

```md
# Spec Delta

## Purpose

让 agent 能发现、按需加载并执行 workspace 中的 Skill，以渐进式披露控制上下文开销；脚本执行权限由服务端策略决定，不来自 Skill 文档本身。

## ADDED Requirements

### Requirement: Skill 发现与渐进式加载

系统 SHALL 从 workspace 的 skills 目录发现 Skill，初始仅向模型披露名称与描述；模型选择某 Skill 后按需读取其 SKILL.md 正文与引用资源。

#### Scenario: 初始仅披露元数据

- **WHEN** 会话开始且有 10 个可用 Skill
- **THEN** 系统仅向模型提供 10 个 Skill 的名称与描述，不加载任何 SKILL.md 正文

#### Scenario: 按需加载正文

- **WHEN** 模型判断某 Skill 与当前任务相关并请求加载
- **THEN** 系统读取该 Skill 的 SKILL.md 正文并注入上下文

### Requirement: Skill 脚本执行受服务端策略约束

系统 SHALL 支持执行 Skill 附带的预置脚本；执行权限 MUST 由服务端权限策略决定，SKILL.md 文本不得授予或扩大权限。首期脚本在本地 filesystem 执行，并受路径白名单与危险操作审批约束。

#### Scenario: 合法脚本执行

- **WHEN** 模型请求执行已在 workspace 中预置且策略允许的脚本
- **THEN** 系统在本地执行该脚本并返回结构化结果

#### Scenario: 文档放权无效

- **WHEN** SKILL.md 声称允许写入白名单外路径，模型据此发起写操作
- **THEN** 系统仍按服务端策略拒绝越界写入，不因文档描述而放行

### Requirement: ToolGroup 按需激活

系统 SHALL 在 Skill 加载时激活其绑定的 ToolGroup；未加载该 Skill 时，绑定工具 MUST NOT 出现在模型可见的工具列表中。

#### Scenario: 加载后工具可见

- **WHEN** 模型加载某数据分析 Skill
- **THEN** 该 Skill 绑定的 extract_excel_range 等工具出现在模型工具列表

#### Scenario: 未加载时工具隐藏

- **WHEN** 模型未加载任何 Skill
- **THEN** Skill 绑定工具不出现在模型工具列表

### Requirement: 不含动态脚本注册

系统 MUST NOT 在本能力中提供 agent 动态生成新脚本并注册为工具的功能；该能力属于后续变更。

#### Scenario: 模型请求注册自写脚本

- **WHEN** 模型尝试将一段新生成的脚本注册为工具
- **THEN** 系统拒绝注册并返回该能力不在当前版本范围的说明
```

## openspec/changes/file-batch-agent-core/specs/web-console/spec.md

- Source: openspec/changes/file-batch-agent-core/specs/web-console/spec.md
- Lines: 1-48
- SHA256: 6ef2a24165ed48990105b2347aba5e21540445aa789f63f2da9f23bd3215db1d

```md
# Spec Delta

## Purpose

提供本地 Web 服务入口，让用户以自然语言发起文件批处理任务、观察 agent 执行事件流、在必要节点进行确认，并查看最终处理结果报告。

## ADDED Requirements

### Requirement: 自然语言任务入口

系统 SHALL 提供 Web 页面与 REST 接口，允许用户提交自然语言任务描述并关联到会话。

#### Scenario: 提交任务

- **WHEN** 用户在页面输入"汇总 /data/reports 下的 xlsx 到 /data/out/summary.xlsx"并提交
- **THEN** 系统创建会话并返回会话标识用于后续交互

### Requirement: 执行事件流展示

系统 SHALL 通过事件流实时展示阶段变化、模型回复、工具调用与工具结果；前端 MUST 能够渲染意图确认、计划确认与危险写审批请求。

#### Scenario: 展示计划确认请求

- **WHEN** 计划生成完成并等待确认
- **THEN** 页面展示任务列表与确认/修改控件

#### Scenario: 流式展示工具执行

- **WHEN** 执行阶段调用文件工具
- **THEN** 页面实时展示工具名称、参数摘要与结果状态

### Requirement: 确认交互

系统 SHALL 提供确认/拒绝交互控件，将用户决定回传给对应阶段的审批点；拒绝后系统 MUST 按各能力规范处理（重新澄清、修改计划或跳过任务）。

#### Scenario: 确认计划

- **WHEN** 用户点击计划确认
- **THEN** 系统解除执行阶段的阻塞并开始执行

### Requirement: 结果报告

系统 SHALL 在批次完成后展示结果报告，包含成功/失败任务数、失败项原因、校验证据与产物位置。

#### Scenario: 查看部分成功报告

- **WHEN** 批次部分成功
- **THEN** 页面展示成功与失败统计，并列出失败任务及原因
```

