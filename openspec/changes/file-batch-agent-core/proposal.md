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
