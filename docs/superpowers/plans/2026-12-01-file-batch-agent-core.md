---
change: file-batch-agent-core
design-doc: docs/superpowers/specs/2026-12-01-file-batch-agent-core-design.md
base-ref: d5e7013a66817e24ea6b95b611ebe8695a8d6294
---

# File Batch Agent Core 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在空 Java 17/Maven 工程中交付一个基于 AgentScope Java 2.0 的本地 Web 文件批处理服务，跑通「意图澄清 → 计划 → 执行 → 校验」并满足安全沙箱、分层确认、内容隔离与会话恢复要求。

**Architecture:** 服务端 `CLARIFY → PLAN → EXECUTE_VERIFY` 显式状态机切换三个各自独立 system prompt / 工具集 / 结构化输出类型的 agent 实例；意图与计划确认用 REST + H2 阶段闸门，危险写用框架 Permission System 的 ASK 机制；需要读文件正文的任务通过 `agent_spawn` 同步派发 `workspace/subagents/` 中的 extractor 子 agent，结果结构化回流。所有文件访问统一经过 `DataRootPolicy` + `ToolCallInterceptor`，校验由独立于工具的复核器完成。

**Tech Stack:** Java 17 / Maven 单工程 / Spring Boot 3.x（REST + SSE + 静态页）/ AgentScope Java 2.0 core + `agentscope-extensions-model-openai` / H2 / Apache POI / PDFBox / JUnit 5 + MockMvc。

**Spec:** `docs/superpowers/specs/2026-12-01-file-batch-agent-core-design.md`；行为契约见 `openspec/changes/file-batch-agent-core/specs/*/spec.md`；任务来源 `openspec/changes/file-batch-agent-core/tasks.md`；需求 `docs/requirements.md`。

## 全局约束（Global Constraints）

- Java 17；Maven 单模块；当前 `pom.xml` 仅有 JUnit 5.13.4 与 surefire 3.5.4，保留二者。
- Spring Boot 3.x；AgentScope Java 2.0 core + `agentscope-extensions-model-openai`；H2；Apache POI；PDFBox。
- LLM 为 OpenAI 兼容 Chat Completions 端点；`baseUrl` / `model` / `apiKey` 全部来自 `application.yml`，不得硬编码。
- `dataRoots` 白名单与 agent `workspace` 分离；路径校验为 JVM 层，所有文件访问必须经工具层，禁止绕过。
- 主流程上下文只含元数据/摘要；文件正文仅可出现在子 agent 与受控提取结果中。
- 意图确认、计划确认、危险写审批为三个必经闸门；未获批准不得推进/执行。
- 首期不实现：容器强隔离、动态脚本注册、OSS/远程读写（仅预留 MCP 扩展点）、并行任务执行、语音输入、多用户权限。
- 结构化输出失败时降级为 prompt 约束 + 重试；配置项暴露，运行时决定。
- 验证统一命令前缀：`mvn -q`（除非任务内另有说明）。

## 审查重点（Review Focus）

1. 白名单内符号链接指向外部 + `..` 组合穿越 → 必须拒绝且不泄露内容；见 Task 2 Step 1、Task 10 Step 1。
2. 工具报 SUCCESS 但产物行数/列头/校验和不符 → 必须判校验失败；见 Task 7 Step 1。
3. SKILL.md 文本自称可写白名单外 → 服务端策略仍拒绝；见 Task 8 Step 3。
4. 用户取消澄清或否认意图后重新提交 → 不得跳到 PLAN；见 Task 4 Step 5、Task 10 Step 1。
5. 结构化输出端点返回非法 JSON / 不支持 function call → 降级 prompt 约束 + 重试且不臆造字段；见 Task 4 Step 2。

## 技术路径落地映射（设计文档 A/B/C）

| 路径 | 决策 | 落地任务 |
|---|---|---|
| A 阶段隔离 | 三个独立 agent 实例（ClarifyAgent / PlanAgent / ExecuteAgent），各自 prompt、工具集、结构化输出类型，服务端状态机切换 | Task 4 Step 3 建立三个 bean 与三套 prompt；Task 4 Step 5 状态机；Task 5 Step 1 PlanAgent；Task 6 Step 2 ExecuteAgent |
| B 分层确认 | 意图/计划 = REST + H2 阶段闸门；危险写 = 框架 ASK（`RequireUserConfirmEvent` → `ConfirmResult` + replyId 落库） | Task 4 Step 6、Task 5 Step 2（闸门）；Task 2 Step 4（ASK 策略与 confirm_request 表）；Task 9 Step 3（事件回传与恢复） |
| C 内容隔离 | `workspace/subagents/` 声明 extractor，`agent_spawn` 同步（`timeout_seconds > 0`）调用提取工具，结构化结果回流 | Task 3 Step 6（专用提取工具 + token 上限）；Task 6 Step 2（SubagentDispatcher 与上下文隔离断言） |

## 文件结构（实施前锁定）

```
pom.xml                                              (修改)
src/main/resources/application.yml                    (新建)
src/main/resources/schema.sql                         (新建)
src/main/resources/schemas/intent.schema.json         (新建)
src/main/resources/schemas/plan.schema.json           (新建)
src/main/resources/prompts/{clarify,plan,execute}.md  (新建)
src/main/java/cn/bishion/fileagent/FileAgentApplication.java
src/main/java/cn/bishion/fileagent/config/{AppProperties,AgentFactory}.java
src/main/java/cn/bishion/fileagent/domain/{Phase,SessionState,Intent,OperationType,ClarifyResult,TaskItem,Plan,PlanResult,FileSummary,DirectoryEntry,ExtractionResult,TaskOutcome,BatchResult,BatchStatus,TaskStatus,VerificationEvidence,AgentEvent}.java
src/main/java/cn/bishion/fileagent/persistence/SessionRepository.java
src/main/java/cn/bishion/fileagent/sandbox/{DataRootPolicy,PathDeniedException,SandboxToolCallInterceptor,DangerousWritePolicy,ConfirmRequestStore}.java
src/main/java/cn/bishion/fileagent/tools/{DirectoryTools,FileTools,ExcelTools,PdfTools,ExtractTools,Checksums}.java
src/main/java/cn/bishion/fileagent/state/SessionStateMachine.java
src/main/java/cn/bishion/fileagent/agents/{ClarifyAgent,PlanAgent,ExecuteAgent}.java
src/main/java/cn/bishion/fileagent/execution/{EventPublisher,TaskExecutor,SubagentDispatcher,FailureCollector,ArtifactVerifier,ResultReportBuilder}.java
src/main/java/cn/bishion/fileagent/skill/{SkillRegistry,SkillMeta,SkillLoader,ScriptExecutor}.java
src/main/java/cn/bishion/fileagent/web/{SessionController,EventStreamController,AgentEventPublisher,ConfirmController}.java
src/main/resources/static/{index.html,app.js,style.css}
workspace/subagents/extractor/agent.yaml
workspace/skills/report-helper/{SKILL.md,scripts/*.sh}
src/test/java/cn/bishion/fileagent/...（按任务同名 *Test.java）
src/test/resources/application-test.yml
docs/{file-tools.md,skill-authoring.md,web-console.md,agentscope-api-notes.md}
```

## 依赖关系总览

```
Task 1 → Task 2 → Task 3 → Task 4 → Task 5 → Task 6 → Task 7 → Task 9 → Task 10
                     └────────→ Task 8 ──────┘
```
Task 8 依赖 Task 2（沙箱策略）与 Task 3（工具）；Task 9 依赖 Task 4/5/6/7/8；Task 10 依赖全部。

---

### Task 1: 工程骨架与依赖配置（tasks 1.1–1.3）

**Files:**
- Modify: `pom.xml`
- Create: `src/main/java/cn/bishion/fileagent/FileAgentApplication.java`, `src/main/java/cn/bishion/fileagent/config/AppProperties.java`, `src/main/resources/application.yml`, `src/main/resources/schema.sql`, `src/main/java/cn/bishion/fileagent/persistence/SessionRepository.java`, `docs/agentscope-api-notes.md`
- Test: `src/test/java/cn/bishion/fileagent/config/AppPropertiesTest.java`, `src/test/java/cn/bishion/fileagent/persistence/SessionRepositoryTest.java`

**Interfaces:**
- Consumes: 无（起点，基于 base-ref 的空工程）
- Produces: `AppProperties.dataRoots(): List<Path>`、`AppProperties.workspace(): Path`、`AppProperties.llm()`（baseUrl/model/apiKey）、`AppProperties.extractionTokenLimit(): int`；`SessionRepository.create(String)` / `load(String): Optional<SessionState>` / `savePhase(String, Phase)` / `saveIntent(String, Intent)` / `savePlan(String, Plan)` / `saveResult(String, BatchResult)`；表 `agent_session(session_id PK, phase, intent_json, plan_json, result_json)`。

- [ ] **Step 1: 在 `pom.xml` 加入依赖与 parent，并解析验证**

加入 `spring-boot-starter-parent`（3.x）、`spring-boot-starter-web`、`spring-boot-starter-jdbc`、`com.h2database:h2`(runtime)、`org.apache.poi:poi-ooxml`、`org.apache.pdfbox:pdfbox`、`agentscope-core` 与 `agentscope-extensions-model-openai`（版本属性 `agentscope.version` 指向 2.0.x；若 Maven Central 实际坐标不同，以解析成功为准并记入 `docs/agentscope-api-notes.md`）。

Run: `mvn -q dependency:resolve`
Expected: 无缺失依赖/版本冲突。

- [ ] **Step 2: 建立启动类与配置读取**

创建 `FileAgentApplication.java`（`@SpringBootApplication`）与 `AppProperties.java`（`@ConfigurationProperties(prefix="app")`），在 `application.yml` 写入 `server.port=8080`、`app.workspace`、`app.data-roots`、`app.llm.{base-url,model,api-key}`、`app.extraction-token-limit=2048`、`spring.datasource.url=jdbc:h2:file:./h2/fileagent;DB_CLOSE_DELAY=-1`（H2 文件库以支持 ASK 状态跨重启恢复）。

- [ ] **Step 3: 建立 H2 表结构并验证可写读**

在 `schema.sql` 建 `agent_session` 表；用 `JdbcTemplate` 实现 `SessionRepository`，JSON 字段用 Jackson `ObjectMapper` 序列化。

- [ ] **Step 4: 写 API 探测笔记**

在 `docs/agentscope-api-notes.md` 记录从已解析 jar 中确认的 8 个能力实际签名：structured output、ToolCallInterceptor、Permission System(ALLOW/ASK/DENY)、`RequireUserConfirmEvent`/`ConfirmResult`、ToolGroup + Skill、`agent_spawn`、`RuntimeContext.sessionId`、SSE 事件发布。

- [ ] **Step 5: 写失败测试并运行**

`AppPropertiesTest` 断言测试配置下 dataRoots/workspace/llm 被正确读取；`SessionRepositoryTest`（`@SpringBootTest`）断言 create 后 load 得到 phase=`CLARIFY`，saveIntent 后 intent_json 可反序列化。

Run: `mvn -q -Dtest=AppPropertiesTest,SessionRepositoryTest test`
Expected: FAIL（类/字段尚未实现）。

- [ ] **Step 6: 实现最小代码使测试通过，再验证**

Run: `mvn -q -DskipTests compile && mvn -q -Dtest=AppPropertiesTest,SessionRepositoryTest test`
Expected: PASS。

- [ ] **Step 7: Commit**

```bash
git add pom.xml src/main src/test docs/agentscope-api-notes.md
git commit -m "feat: bootstrap spring boot agent project with config and H2 session store"
```

---

### Task 2: 安全沙箱基础设施（tasks 2.1–2.3）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/sandbox/{DataRootPolicy,PathDeniedException,SandboxToolCallInterceptor,DangerousWritePolicy,ConfirmRequestStore}.java`
- Modify: `src/main/resources/schema.sql`
- Test: `src/test/java/cn/bishion/fileagent/sandbox/{DataRootPolicyTest,SandboxToolCallInterceptorTest,DangerousWritePolicyTest}.java`

**Interfaces:**
- Consumes: `AppProperties.dataRoots()`（Task 1）；AgentScope `ToolCallInterceptor` / Permission System（见 `docs/agentscope-api-notes.md`）
- Produces: `DataRootPolicy.isAllowed(Path)` / `requireAllowed(Path) throws PathDeniedException`；`DangerousWritePolicy.decide(Path target, boolean exists, boolean approved): PermissionDecision`；表 `confirm_request(reply_id PK, session_id, tool_name, args_json, status, created_at)`。

- [ ] **Step 1: 写四类路径测试（含 Review Focus 1）**

`DataRootPolicyTest` 用 `@TempDir` 构造 root 与外部目录，四断言：root 内允许；外部路径拒绝；`root/../../etc/passwd` 归一化后拒绝；root 内符号链接指向外部经 `toRealPath()` 后拒绝。

Run: `mvn -q -Dtest=DataRootPolicyTest test`
Expected: FAIL（`DataRootPolicy` 未定义）。

- [ ] **Step 2: 实现 `DataRootPolicy` 与 `PathDeniedException`**

`src/main/java/cn/bishion/fileagent/sandbox/DataRootPolicy.java`：先 `toAbsolutePath().normalize()`，再 `toRealPath()` 解析符号链接，最后逐个 root 做 `startsWith` 判定；`requireAllowed` 抛出带拒绝原因的 `PathDeniedException`。

Run: `mvn -q -Dtest=DataRootPolicyTest test`
Expected: PASS（4/4）。

- [ ] **Step 3: 拦截器与 DENIED 状态**

`SandboxToolCallInterceptorTest`：构造含 `path`/`root`/`outputPath` 参数的工具调用，断言外部路径在执行前被拒且返回 DENIED、工具体未被调用。实现 `SandboxToolCallInterceptor`（按 `docs/agentscope-api-notes.md` 的拦截器签名注册为全局 bean）。

Run: `mvn -q -Dtest=SandboxToolCallInterceptorTest test`
Expected: PASS。

- [ ] **Step 4: 危险写 ASK 与拒绝落库（路径 B 的一半）**

`schema.sql` 增 `confirm_request` 表；实现 `ConfirmRequestStore.save/reply`；`DangerousWritePolicy.decide`：`exists(target)` 或命中危险路径标记且 `approved=false` → ASK 并记录 reply_id，approved=true → ALLOW，显式拒绝 → DENY。`DangerousWritePolicyTest` 断言未批准不执行、批准后放行、拒绝后任务被跳过。

Run: `mvn -q -Dtest=DangerousWritePolicyTest test`
Expected: PASS。

- [ ] **Step 5: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/sandbox src/main/resources/schema.sql src/test/java/cn/bishion/fileagent/sandbox
git commit -m "feat: add data-root policy, path interceptor and dangerous-write ASK gate"
```

---

### Task 3: 内置文件工具（tasks 3.1–3.6）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/domain/{FileSummary,DirectoryEntry,ExtractionResult}.java`, `src/main/java/cn/bishion/fileagent/tools/{DirectoryTools,FileTools,ExcelTools,PdfTools,ExtractTools,Checksums}.java`, `docs/file-tools.md`
- Test: `src/test/java/cn/bishion/fileagent/tools/*Test.java`

**Interfaces:**
- Consumes: `DataRootPolicy.requireAllowed(Path)`（Task 2）；`AppProperties.extractionTokenLimit()`（Task 1）
- Produces: `DirectoryTools.walk(Path root, String glob): List<DirectoryEntry>`；`FileTools.summarize(Path): FileSummary`；`ExcelTools.writeSummary(List<List<String>> rows, Path target): FileSummary`；`PdfTools.summarize(Path)` / `generate(...)`；`ExtractTools.excelRange(Path, String range, int tokenLimit)` / `pdfText(Path, String pageRange, int tokenLimit)`，超限抛 `TokenLimitExceededException`；`Checksums.sha256(Path): String`。

- [ ] **Step 1: 先建立共享摘要记录与校验和工具**

在 `domain/` 定义记录（字段与 design.md 契约一致：`path,sizeBytes,rows,headers,checksum` 等），`Checksums.sha256` 用流式读取。

- [ ] **Step 2: 目录遍历（含越界拒绝）**

`DirectoryToolsTest` 断言 `*.xlsx` 模式只返回匹配文件且含 size/lastModified，root 不在白名单时抛 `PathDeniedException`。实现 `DirectoryTools`，入口即调用 `DataRootPolicy.requireAllowed`。

Run: `mvn -q -Dtest=DirectoryToolsTest test` → 先 FAIL 后实现再 PASS。

- [ ] **Step 3: 文件摘要化读写**

`FileToolsTest` 断言返回值含路径/大小/行数/校验和、不含正文文本；实现 `FileTools.summarize`（按后缀分派到 Excel/PDF 摘要，其他类型按行数统计）。

- [ ] **Step 4: Excel 读写**

`ExcelToolsTest`：写入 3 行 2 列后重新打开，断言行数=3、列头一致、checksum 非空；大文件用 POI SXSSF 流式写。实现 `ExcelTools`。

- [ ] **Step 5: PDF 读写**

`PdfToolsTest` 断言摘要含页数、元数据键、textLength 且不含全文；生成简单 PDF 后可重新打开。实现 `PdfTools`（PDFBox）。

- [ ] **Step 6: 受控提取工具 + token 上限（路径 C 的前置）**

`ExtractToolsTest`：`A1:A100` 只回传该范围；请求范围估算 token 超过 `app.extraction-token-limit=2048` 时拒绝并提示缩小范围。实现 `ExtractTools`。

- [ ] **Step 7: 使用说明文档并与行为对齐**

写 `docs/file-tools.md`，逐工具列出入参、摘要字段、白名单与 token 上限约束；文档示例用 Step 2–6 的同一测试夹具核对。

Run: `mvn -q -Dtest=DirectoryToolsTest,FileToolsTest,ExcelToolsTest,PdfToolsTest,ExtractToolsTest test`
Expected: PASS。

- [ ] **Step 8: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/{domain,tools} docs/file-tools.md src/test/java/cn/bishion/fileagent/tools
git commit -m "feat: add sandboxed file tools with summary-only contract and controlled extraction"
```

---

### Task 4: 三阶段状态机与意图澄清（tasks 4.1–4.3；路径 A 落地）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/domain/{Phase,SessionState,Intent,OperationType,ClarifyResult}.java`, `src/main/java/cn/bishion/fileagent/config/AgentFactory.java`, `src/main/java/cn/bishion/fileagent/agents/ClarifyAgent.java`, `src/main/java/cn/bishion/fileagent/state/SessionStateMachine.java`, `src/main/resources/schemas/intent.schema.json`, `src/main/resources/prompts/{clarify,plan,execute}.md`
- Test: `src/test/java/cn/bishion/fileagent/agents/ClarifyAgentTest.java`, `src/test/java/cn/bishion/fileagent/state/{IntentSchemaTest,IntentGateTest}.java`

**Interfaces:**
- Consumes: `SessionRepository`（Task 1）
- Produces: `Phase` 枚举 `CLARIFY, PLAN, EXECUTE_VERIFY, COMPLETED, CANCELLED`；`Intent(OperationType operation, String inputScope, String outputLocation, String filter, Map<String,Object> parameters, List<String> pendingFields)`，`OperationType` 含 `SUMMARIZE, EXTRACT, CONVERT, UNKNOWN`；`ClarifyResult(Intent intent, List<String> questions, boolean cancelled)`；`ClarifyAgent.clarify(String sessionId, String userText): ClarifyResult`；`SessionStateMachine.requirePhase(String,Phase)` / `transition(String,Phase)`；三个 agent bean：`clarifyAgent` / `planAgent` / `executeAgent`。

- [ ] **Step 1: 定义领域类型与状态机骨架**

按 Interfaces 创建 `Phase`、`SessionState`、`Intent`、`OperationType`、`ClarifyResult`，状态机 `requirePhase` 对非法跃迁抛 `IllegalPhaseTransitionException`。

- [ ] **Step 2: 意图 Schema 与结构化绑定（含 Review Focus 5）**

`intent.schema.json` 固定必填字段；`IntentSchemaTest`：合法 JSON 反序列化为 `Intent`，缺 `outputLocation` 或非法 `operation` 被拒；再断言当模型输出非法 JSON 时走 prompt 约束降级 + 重试、不得填充臆测值。实现绑定。

Run: `mvn -q -Dtest=IntentSchemaTest test` → FAIL → 实现 → PASS。

- [ ] **Step 3: 建立三个独立 agent 实例（路径 A）**

`AgentFactory` 从 `prompts/clarify.md`、`plan.md`、`execute.md` 分别构造 `clarifyAgent`、`planAgent`、`executeAgent` bean，各自绑定不同结构化输出类型与工具集（clarify/plan 无文件工具，execute 才有）。`AgentWiringTest`（放入本任务）断言三个 bean 存在、prompt 文本互不相同、工具集大小分别为 0/0/>0。

- [ ] **Step 4: ClarifyAgent 多轮澄清**

`ClarifyAgentTest`：`"处理一下这些文件"` → `pendingFields=[operation,inputScope,outputLocation]` 且 questions 非空；`"...A 列到 /data/out/summary.xlsx"` → pendingFields 为空；`"取消"` → `cancelled=true`。实现 `ClarifyAgent.clarify`。

Run: `mvn -q -Dtest=ClarifyAgentTest test` → FAIL → 实现 → PASS。

- [ ] **Step 5: 意图闸门（含 Review Focus 4）**

`IntentGateTest`：未确认时调用 `SessionStateMachine.requirePhase(sessionId, PLAN)` 抛异常、session 仍为 CLARIFY；否认后再次 `clarify` 仍留在 CLARIFY。实现 `clarify` 服务层的 `confirmIntent(sessionId, approve)`：approve=true 才 `saveIntent` + `transition(PLAN)`。

- [ ] **Step 6: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/{domain,config,agents,state} src/main/resources/{schemas,prompts} src/test/java/cn/bishion/fileagent/{agents,state}
git commit -m "feat: add three isolated agents, state machine and intent clarification gate"
```

---

### Task 5: 计划生成与确认（tasks 5.1–5.3）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/domain/{TaskItem,Plan,PlanResult}.java`, `src/main/java/cn/bishion/fileagent/agents/PlanAgent.java`, `src/main/java/cn/bishion/fileagent/state/PlanService.java`
- Test: `src/test/java/cn/bishion/fileagent/agents/PlanAgentTest.java`, `src/test/java/cn/bishion/fileagent/state/{PlanGateTest,PlanPersistenceTest}.java`

**Interfaces:**
- Consumes: `Intent`（Task 4）、`planAgent` bean（Task 4）、`SessionRepository`（Task 1）
- Produces: `TaskItem(int seq, String operation, String targetScope, String tool, String expectedArtifact, List<Integer> dependsOn)`；`Plan(List<TaskItem> tasks)`；`PlanResult(Plan plan, List<String> questions)`；`PlanAgent.plan(Intent): PlanResult`；`PlanService.confirmPlan(String sessionId, boolean approve, Plan modified)`。

- [ ] **Step 1: 任务 Schema 与生成逻辑**

`src/main/resources/schemas/plan.schema.json`；`PlanAgentTest` 断言汇总意图生成 4 个任务且顺序为「遍历目录发现文件 → 逐文件提取 A 列 → 写入汇总文件 → 复核产物」，第 4 个任务 `dependsOn=[1,2,3]`。实现 `PlanAgent.plan`。

Run: `mvn -q -Dtest=PlanAgentTest test` → FAIL → 实现 → PASS。

- [ ] **Step 2: 计划闸门与修改**

`PlanGateTest`：`approve=false` 时 phase 仍为 PLAN、执行入口不可调用；提交 modified Plan 后 `load` 得到新任务列表且重新等待确认。实现 `PlanService.confirmPlan`。

- [ ] **Step 3: 跨请求恢复**

`PlanPersistenceTest`：以同一 sessionId 新建 repository 实例，断言恢复出 plan_json 与 phase=EXECUTE_VERIFY，无需重新描述。

Run: `mvn -q -Dtest=PlanAgentTest,PlanGateTest,PlanPersistenceTest test`
Expected: PASS。

- [ ] **Step 4: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/{domain,agents,state} src/main/resources/schemas/plan.schema.json src/test/java/cn/bishion/fileagent/{agents,state}
git commit -m "feat: add plan generation, plan confirmation gate and H2 recovery"
```

---

### Task 6: 执行、隔离与失败处理（tasks 6.1–6.3；路径 C 落地）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/domain/{TaskOutcome,BatchResult,BatchStatus,TaskStatus,AgentEvent}.java`, `src/main/java/cn/bishion/fileagent/execution/{EventPublisher,TaskExecutor,SubagentDispatcher,FailureCollector}.java`, `src/main/java/cn/bishion/fileagent/agents/ExecuteAgent.java`, `workspace/subagents/extractor/agent.yaml`
- Test: `src/test/java/cn/bishion/fileagent/execution/{TaskExecutorTest,SubagentDispatcherTest,FailureCollectorTest}.java`

**Interfaces:**
- Consumes: `Plan`（Task 5）、`ExtractTools`（Task 3）、`DangerousWritePolicy`（Task 2）、`executeAgent` bean（Task 4）
- Produces: `EventPublisher.publish(AgentEvent)`（Task 9 用 SSE 实现）；`TaskExecutor.execute(String sessionId, Plan): List<TaskOutcome>`；`SubagentDispatcher.dispatch(String sessionId, String tool, Map<String,Object> args): ExtractionResult`（内部 `agent_spawn` 同步，`timeout_seconds>0`，子 agent 定义位于 `workspace/subagents/extractor/agent.yaml`）；`ExecuteAgent.execute(sessionId, plan): BatchResult`；`TaskStatus` 含 `SUCCESS, FAILED, SKIPPED, USER_DENIED`。

- [ ] **Step 1: 串行执行与失败跳过**

`TaskExecutorTest`：3 个无依赖任务依次执行且事件顺序为 start/complete×3；任务 2 注入损坏文件后记录 FAILED，任务 3 仍执行。实现 `TaskExecutor` + 内存版 `EventPublisher`。

Run: `mvn -q -Dtest=TaskExecutorTest test` → FAIL → 实现 → PASS。

- [ ] **Step 2: `agent_spawn` 子 agent 内容隔离（路径 C）**

`SubagentDispatcherTest` 捕获主 agent 发出的模型消息，断言其中只出现 `ExtractionResult` 结构化摘要、不含源文件正文；子 agent 抛错时该任务记为 FAILED 且主上下文不含异常堆栈/原始正文。实现 `SubagentDispatcher`：读取 `workspace/subagents/extractor/agent.yaml`，同步 spawn、超时大于 0，工具限定 `extract_excel_range` / `extract_pdf_text`。`AgentFactory` 中 `executeAgent` 装配该 dispatcher。

Run: `mvn -q -Dtest=SubagentDispatcherTest test`
Expected: PASS。

- [ ] **Step 3: 失败汇总**

`FailureCollectorTest`：2 失败 1 成功 → 报告列出两个失败项（任务标识、目标文件、原因、跳过状态），批次状态 `PARTIAL_SUCCESS`。实现 `FailureCollector` 与 `ExecuteAgent.execute` 汇总。

- [ ] **Step 4: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/{domain,execution,agents} workspace/subagents src/test/java/cn/bishion/fileagent/execution
git commit -m "feat: add serial executor, agent_spawn content isolation and failure collection"
```

---

### Task 7: 校验阶段（tasks 7.1–7.2）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/domain/VerificationEvidence.java`, `src/main/java/cn/bishion/fileagent/execution/{ArtifactVerifier,ResultReportBuilder}.java`
- Test: `src/test/java/cn/bishion/fileagent/execution/{ArtifactVerifierTest,ResultReportBuilderTest}.java`

**Interfaces:**
- Consumes: `ExcelTools`/`PdfTools`/`Checksums`（Task 3）、`TaskOutcome`/`BatchResult`（Task 6）
- Produces: `VerificationEvidence(boolean passed, String expected, String actual, String details)`；`ArtifactVerifier.verify(TaskOutcome): VerificationEvidence`；`ResultReportBuilder.build(sessionId, List<TaskOutcome>, List<VerificationEvidence>): BatchResult`。

- [ ] **Step 1: 独立复核（含 Review Focus 2）**

`ArtifactVerifierTest`：工具返回 SUCCESS 但重开产物发现行数比预期少 1 → evidence.passed=false 且 details 含差异；通过场景断言 exists/rows/headers/checksum 四项证据齐全。实现 `ArtifactVerifier`，直接重新打开产物，不读工具返回状态。

Run: `mvn -q -Dtest=ArtifactVerifierTest test` → FAIL → 实现 → PASS。

- [ ] **Step 2: 校验结果并入报告**

`ResultReportBuilderTest`：一个任务校验失败、其余通过 → `BatchStatus.PARTIAL_SUCCESS` 且报告含该 evidence。实现 `ResultReportBuilder`。

- [ ] **Step 3: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/{domain,execution} src/test/java/cn/bishion/fileagent/execution
git commit -m "feat: add independent artifact verification and report aggregation"
```

---

### Task 8: Skill 运行时（tasks 8.1–8.4）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/skill/{SkillRegistry,SkillMeta,SkillLoader,ScriptExecutor}.java`, `workspace/skills/report-helper/SKILL.md`, `workspace/skills/report-helper/scripts/*.sh`, `docs/skill-authoring.md`
- Test: `src/test/java/cn/bishion/fileagent/skill/{SkillRegistryTest,SkillLoaderTest,ScriptExecutorTest}.java`

**Interfaces:**
- Consumes: `AppProperties.workspace()`（Task 1）、`DataRootPolicy` + `DangerousWritePolicy`（Task 2）、`ExtractTools`（Task 3）
- Produces: `SkillRegistry.list(): List<SkillMeta>`（`SkillMeta(name, description, path, toolGroup)`）；`SkillLoader.load(String name): String`（返回 SKILL.md 正文并激活 ToolGroup）；`ScriptExecutor.run(String skillName, String script, Map<String,String> env): String`。

- [ ] **Step 1: 发现与渐进披露**

`SkillRegistryTest`：放置 2 个样例 skill，断言注入的 system prompt 只含名称与描述、不含 SKILL.md 正文。实现 `SkillRegistry` 扫描 `workspace/skills/*/SKILL.md` 的 frontmatter。

- [ ] **Step 2: 按需加载与 ToolGroup 激活**

`SkillLoaderTest`：未加载时模型可见工具列表不含 `extract_excel_range`；`load("report-helper")` 后可见。实现 `SkillLoader` 按 SKILL.md 的 `toolGroup` 字段激活绑定工具。

Run: `mvn -q -Dtest=SkillRegistryTest,SkillLoaderTest test` → FAIL → 实现 → PASS。

- [ ] **Step 3: 脚本执行与文档放权无效（含 Review Focus 3）**

`ScriptExecutorTest`：预置脚本本地执行返回结构化结果；另一 SKILL.md 声称可写白名单外路径，脚本据此发起写操作时仍被 `DataRootPolicy`/`DangerousWritePolicy` 拒绝。实现 `ScriptExecutor`，经 `execute_shell_command` 调用，路径与危险写策略在服务端生效。

- [ ] **Step 4: 作者文档与示例验证**

写 `docs/skill-authoring.md`，说明 SKILL.md 格式、`toolGroup` 绑定、`scripts/` 约定与权限边界；用 Step 3 的脚本作为可运行示例。

- [ ] **Step 5: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/skill workspace/skills docs/skill-authoring.md src/test/java/cn/bishion/fileagent/skill
git commit -m "feat: add skill discovery, progressive loading, ToolGroup and sandboxed scripts"
```

---

### Task 9: Web 服务与前端（tasks 9.1–9.3；路径 B 的 ASK 半边落地）

**Files:**
- Create: `src/main/java/cn/bishion/fileagent/web/{SessionController,EventStreamController,AgentEventPublisher,ConfirmController}.java`, `src/main/resources/static/{index.html,app.js,style.css}`, `docs/web-console.md`
- Modify: `src/main/java/cn/bishion/fileagent/execution/EventPublisher.java`（SSE 实现）
- Test: `src/test/java/cn/bishion/fileagent/web/{SessionControllerTest,EventStreamControllerTest,ConfirmControllerTest}.java`

**Interfaces:**
- Consumes: `SessionStateMachine`（Task 4）、`PlanService`（Task 5）、`ExecuteAgent`（Task 6）、`AgentEvent`/`EventPublisher`（Task 6）、`ConfirmRequestStore`（Task 2）
- Produces: REST `POST /api/sessions {text}`、`POST /api/sessions/{id}/answer {text}`、`POST /api/sessions/{id}/confirm {stage,approve,replyId?,plan?}`、`GET /api/sessions/{id}`、`GET /api/sessions/{id}/result`、`GET /api/sessions/{id}/events`（SSE）；`AgentEventPublisher implements EventPublisher`。

- [ ] **Step 1: REST 接口**

`SessionControllerTest`（MockMvc）断言：提交返回 201 + `{sessionId,phase}`；查询状态返回 200 + phase/intent/plan；提交确认返回 200；结果接口返回 `BatchResult` 结构。实现 `SessionController` 端点，内部只调用 Task 4/5 的服务闸门。

Run: `mvn -q -Dtest=SessionControllerTest test` → FAIL → 实现 → PASS。

- [ ] **Step 2: SSE 事件流**

`EventStreamControllerTest`：断言 `text/event-stream` 响应按序推送 phase → tool_call → tool_result → confirm_request。实现 `EventStreamController` + `AgentEventPublisher`，把 `EventPublisher` 的事件转发为 SSE。

- [ ] **Step 3: 危险写 ASK 回传（路径 B 完成）**

`ConfirmControllerTest`：模拟框架发 `RequireUserConfirmEvent`，断言 reply_id 落 `confirm_request` 表并经 SSE 推送；`POST /api/sessions/{id}/confirm {approve:true,replyId}` 后 `ConfirmResult` 进入 metadata 并恢复 agent；`approve:false` 时任务被标记 USER_DENIED，必要时发 `RequestStopEvent` 处理 `AllToolsDeniedEvent`。实现 `ConfirmController` 与事件桥接。

Run: `mvn -q -Dtest=ConfirmControllerTest test`
Expected: PASS。

- [ ] **Step 4: 静态页与前端说明**

`index.html` 含输入框、事件流区、意图/计划确认控件、危险写审批控件、结果报告区；`app.js` 用 `EventSource` 订阅 `/events`；写 `docs/web-console.md`。手动验证：含糊输入触发追问 → 确认计划 → 执行 → 报告展示校验结果。

- [ ] **Step 5: Commit**

```bash
git add src/main/java/cn/bishion/fileagent/web src/main/resources/static docs/web-console.md src/test/java/cn/bishion/fileagent/web
git commit -m "feat: add REST/SSE web console and human-in-the-loop confirm flow"
```

---

### Task 10: 集成验收（tasks 10.1–10.4）

**Files:**
- Create: `src/test/java/cn/bishion/fileagent/e2e/BatchAgentE2ETest.java`, `src/test/resources/application-test.yml`
- Modify: `openspec/changes/file-batch-agent-core/tasks.md`（勾选全部）

**Interfaces:**
- Consumes: 全部上层任务；测试夹具用 `@TempDir` 生成 xlsx/PDF 与符号链接
- Produces: 4 个端到端场景的可重复测试与验收证据。

- [ ] **Step 1: 四个端到端测试场景**

`BatchAgentE2ETest` 四个 `@Test`：
1. `"汇总 /data/reports 下所有 xlsx 的 A 列到 /data/out/summary.xlsx"` → 确认意图与计划后产物复核通过（行数/列头/校验和）。
2. `"处理一下这些文件"` → 多轮追问形成意图；中途取消不进入 PLAN（Review Focus 4）。
3. 请求 `/etc/passwd` 与符号链接逃逸 → 拒绝并记录原因；危险写未审批不执行（Review Focus 1）。
4. 批次中一个损坏文件 → 跳过继续，报告 `PARTIAL_SUCCESS` 且列出失败原因与校验证据。

Run: `mvn -q -Dtest=BatchAgentE2ETest test`
Expected: PASS（4/4）。

- [ ] **Step 2: 手动端到端（可选复核）**

Run: `mvn -q spring-boot:run`，另开终端执行 `curl -X POST localhost:8080/api/sessions -H 'Content-Type: application/json' -d '{"text":"汇总 /data/reports 下所有 xlsx 的 A 列到 /data/out/summary.xlsx"}'` 并按返回的 sessionId 调用 `/confirm` 与 `/events`、`/result`。

- [ ] **Step 3: 全量验证与规范校验**

Run: `mvn -q test && openspec validate --strict`
Expected: 全量单测/集成测试通过；openspec strict 校验通过；`tasks.md` 10 组全部勾选。

- [ ] **Step 4: Commit**

```bash
git add src/test/java/cn/bishion/fileagent/e2e src/test/resources/application-test.yml openspec/changes/file-batch-agent-core/tasks.md
git commit -m "test: add four end-to-end acceptance scenarios and close tasks"
```

---

## 自查结果（Self-Review）

- **Spec 覆盖**：FR-1→Task 4；FR-2→Task 5；FR-3→Task 6；FR-4→Task 7；FR-5→Task 2+4+5+9；FR-6→Task 3；FR-7→Task 8；FR-8→Task 9；4 个验收场景→Task 10。无遗漏。
- **三条技术路径**：A 见 Task 4 Step 3 / Task 5 Step 1 / Task 6 Step 2；B 见 Task 4 Step 6 + Task 5 Step 2（闸门）与 Task 2 Step 4 + Task 9 Step 3（ASK）；C 见 Task 3 Step 6 + Task 6 Step 2。三者在「技术路径落地映射」表中显式索引。
- **类型一致性**：`Phase` / `Intent` / `TaskItem` / `Plan` / `TaskOutcome` / `BatchResult` / `VerificationEvidence` 在首次定义处即固定，后续任务仅引用，无重命名。
- **审查重点**：5 条均已挂到具体任务的测试步骤。
- **比例**：计划以签名、测试断言与文件/命令为主，仅对算法不明确处（路径归一化、子 agent 派发）给出做法说明，未转写实现代码。
