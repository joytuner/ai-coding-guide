---
layout: default
title: "Codex 和 Claude Code 修改了一堆文件，如何快速验收 AI 生成的代码？"
description: "用 Git diff、针对性测试与明确验收条件检查 AI 编程结果，防止无关修改。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Codex 和 Claude Code 修改了一堆文件，如何快速验收 AI 生成的代码？

把工作的某一部分交给代码助手以后，看到它说“已完成”，最容易直接提交。其实真正需要做的是确认修改范围、逻辑和验证证据，而不是检查它写了多长的说明。

## 先看变更边界

在已有 Git 仓库里：

```bash
git status --short
git diff --stat
git diff --check
git diff
```

如果代码已经暂存，还需要看 git diff --cached。git diff --check 主要发现一些空白格式问题，并不等同于代码通过测试。

## 验收按问题来设计

例如你让助手修正一个接口参数的处理方式，至少检查这些情况：正常参数、缺少参数、错误类型、权限拒绝，以及原有调用方式是否仍能工作。再执行项目原本的单元测试或构建命令。不要让工具自行把失败的测试删除或放宽断言来“修复”问题。

可以这样给验收提示：

```text
先读修改差异，不再扩大修改范围。列出每个文件修改的理由，
按现有项目命令运行相关测试。没有运行的检查要明确列出，
并说明是否存在其他行为变化。不要自动提交或推送。
```

如果网络连接本身频繁中断，先保存改动再恢复任务，不要让工具从头重做；同时也要警惕中断发生之前已经写入的文件。

参考：[Codex 工作流复盘与验证](https://developers.openai.com/cookbook/examples/codex/workflow_review/readme)。
