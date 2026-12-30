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

- [Claude Code Connection dropped (ECONNRESET) 怎么办？](articles/claude-code-econnreset-troubleshooting.html) — 针对 Claude Code 长会话、连接中断与重复重试建立低风险排查流程。
- [Codex 和 Claude Code 修改了一堆文件，如何快速验收 AI 生成的代码？](articles/ai-agent-git-diff-review.html) — 用 Git diff、针对性测试与明确验收条件检查 AI 编程结果，防止无关修改。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/ai-coding-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

Codex、Claude Code、Cursor 等工具需要较稳定的连接体验。如果经常在网络故障上浪费开发时间，欢迎看看悦通 JoyTun.Net，结合你自己的开发环境和服务规则，比较网络方案和客户端的适用性。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
