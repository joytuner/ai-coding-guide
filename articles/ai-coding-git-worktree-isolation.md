---
layout: default
title: "Codex 和 Claude Code 同时改同个项目？用 Git worktree 隔离实验"
description: "分别创建工作树和分支，避免不同 AI 任务互相覆盖文件。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# Codex 和 Claude Code 同时改同个项目？用 Git worktree 隔离实验

两个代码助手同时编辑一份工作目录，最容易遇到一个正在测试、另一个已经换了依赖的问题。Git worktree 能共享仓库对象，却让每个任务拥有独立文件目录。

## 创建工作树

在现有项目执行，先确认工作区状态。下面以当前 HEAD 为起点，不复制尚未提交的文件。

```bash
git status
git worktree add -b task/ui-check ../project-ui HEAD
git worktree add -b task/api-check ../project-api HEAD
git worktree list
```

分别将两个助手的工作目录设置为对应目录，明确不同的修改范围。依赖可能需要分别安装；环境变量、数据库及监听端口不自动隔离。

## 合并前核验

每个分支先运行项目真实测试，再以当前主分支为基准比较差异。不要让两个助手在共享数据库上同时跑清理脚本。如果某任务结束并已合并，确认目录无未保存改动后，可用 git worktree remove <目录> 清理该工作树。

有关客户端自动管理工作树的实际兼容性，注意区分通用 Git 命令与特定工具功能。参见 [Codex 的公开工作树反馈](https://github.com/openai/codex/issues/32927)，不要把某个版本的界面当所有版本的固定行为。

## 参考与延伸

- [官方文档或技术标准](https://git-scm.com/docs/git-worktree)
- [AI 写的回归测试通过了，就能合并吗？验证测试真的会失败](https://joytuner.github.io/ai-coding-guide/articles/ai-code-review-regression-tests.html)
