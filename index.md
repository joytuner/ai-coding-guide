---
layout: default
title: "AI 编程工具实战指南"
description: "Codex、Claude Code、Cursor、Copilot 与 AI 编程工作流的实用笔记。"
last_modified_at: 2027-01-02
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

- [GitHub 网页能打开，Copilot Chat 却连接失败？测试两个 _ping 地址](articles/copilot-chat-ping-endpoint-network.html) — 按 GitHub 官方网络排错文档区分 Copilot 代码补全和 Chat 连接。（技术）
- [AI 编程助手改动太多？用 git diff --stat 和分段审查](articles/ai-agent-large-diff-staged-review.html) — 先识别变更范围，再逐块审查并将可独立验证的修改分开。（技术）
- [在远程 SSH 项目用 AI 编程：本地编辑器还是远端环境？](articles/ai-coding-remote-ssh-environment-choice.html) — 按代码位置、依赖和网络连接边界选择合适的 AI 编程工作方式。（分享推荐）
- [为了 Codex 和 Claude Code 选机场，先用一个小开发任务验证](articles/ai-coding-network-test-before-subscribe.html) — 用同一正常任务、可复现指标评估 AI 开发网络服务，不承诺平台访问。（经验与推荐）

- [Codex 和 Claude Code 同时改同个项目？用 Git worktree 隔离实验](articles/ai-coding-git-worktree-isolation.html) — 分别创建工作树和分支，避免不同 AI 任务互相覆盖文件。（技术）
- [AI 写的回归测试通过了，就能合并吗？验证测试真的会失败](articles/ai-code-review-regression-tests.html) — 用受控反例判定测试是否真正覆盖目标 bug，而不只看绿色运行结果。（技术）
- [AI 编程工具权限怎么选？只读、审批后执行、自动修改的区别](articles/ai-agent-permission-choice.html) — 按任务风险、代码敏感度与可回退条件设置权限。（分享推荐）

- [Codex 老是改错目录？用 AGENTS.md 把项目约定写清楚](articles/codex-agents-md-project-rules.html) — 把工作目录、修改范围、测试命令和禁止操作写成简明仓库指令。（技术）
- [AI 修 Bug 越修越偏？先给 Codex 一份最小复现](articles/ai-coding-agent-reproduce-bug.html) — 用输入、预期、实际结果和最小测试约束自动修复范围。（技术）
- [Codex 本地终端还是云端任务？按项目条件选择 AI 编程工具](articles/ai-coding-local-vs-cloud-agent.html) — 从文件可达性、依赖、测试环境、权限和网络稳定性拆分选型。（分享推荐）

- [Claude Code Connection dropped (ECONNRESET) 怎么办？](articles/claude-code-econnreset-troubleshooting.html) — 针对 Claude Code 长会话、连接中断与重复重试建立低风险排查流程。
- [Codex 和 Claude Code 修改了一堆文件，如何快速验收 AI 生成的代码？](articles/ai-agent-git-diff-review.html) — 用 Git diff、针对性测试与明确验收条件检查 AI 编程结果，防止无关修改。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/ai-coding-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

Codex、Claude Code、Cursor 等工具需要较稳定的连接体验。如果经常在网络故障上浪费开发时间，欢迎看看悦通 JoyTun.Net，结合你自己的开发环境和服务规则，比较网络方案和客户端的适用性。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
