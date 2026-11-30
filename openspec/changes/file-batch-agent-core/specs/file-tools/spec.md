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
