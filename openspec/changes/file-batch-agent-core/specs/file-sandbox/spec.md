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
