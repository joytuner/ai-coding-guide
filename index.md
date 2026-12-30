---
layout: default
title: "AI 编程工具实战指南"
description: "Codex、Claude Code、Cursor、Copilot 与 AI 编程工作流的实用笔记。"
---

# AI 编程工具实战指南

Codex、Claude Code、Cursor、Copilot 与 AI 编程工作流的实用笔记。

## AI 写代码不听指令？先明确验收方法

给代码助手提需求时，先指定要改的范围、不能修改的文件和验收命令，比单纯说“帮我优化”更容易得到可验证的结果。可以把仓库的通用说明写入 AGENTS.md（Codex 支持）：

```markdown
# 项目约定
- 先检查目标模块及已有测试。
- 不修改无关接口或生成文件。
- 完成后执行此项目实际的测试命令，并检查 git diff。
```

每个项目应该使用真实的构建命令，而不是统一套用 npm test。参考 [Codex 工作流指南](https://developers.openai.com/cookbook/examples/codex/workflow_review/readme)。

## 文章索引

后续将按真实技术问题持续补充独立教程；本文档的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/ai-coding-guide/issues)
