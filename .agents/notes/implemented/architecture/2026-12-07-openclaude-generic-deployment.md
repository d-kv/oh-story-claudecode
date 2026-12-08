## Problem

OpenClaude 可在项目的 `.openclaude/skills/` 中发现技能，但套件原有部署指引没有识别该宿主。作者需要从俄语分支安装整套技能，并沿用已有的项目状态与工作流。

## Decision

README 提供项目级的 OpenClaude 安装方式。`story-setup` 在 OpenClaude 中使用已有 `generic` 部署路径。`generic` 负责项目指令与状态，OpenClaude 继续从 `.openclaude/skills/` 读取命令与同目录参考文件。技能目录名、元数据键、工作流文件名与解析器使用的小节标题保留。

## Alternatives considered

为 OpenClaude 建独立的宿主适配能够明确注册额外组件。但该宿主已能读取项目技能，现有 `generic` 路径足以初始化写作项目，独立适配需要新的运行时验收。

## Consequences

OpenClaude 0.38.0 能发现并验证 14 个技能。缺原生 hooks 或专业角色时走技能已有的直接执行路径。俄语文档增加了按字符计的上下文占用，现有预算检查会报告超限。

## Follow-up

本分支安装 13 个技能。删除浏览器控制、在线榜单采集与外部图像生成入口，研究与榜单均使用本地资料。项目面板仅监听回环地址。俄语正文不执行中文标点改写，确定性统计识别西里尔字符与俄语对白。
