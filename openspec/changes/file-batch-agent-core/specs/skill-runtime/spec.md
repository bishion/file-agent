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
