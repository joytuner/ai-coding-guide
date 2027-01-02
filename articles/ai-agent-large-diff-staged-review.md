---
layout: default
title: "AI 编程助手改动太多？用 git diff --stat 和分段审查"
description: "先识别变更范围，再逐块审查并将可独立验证的修改分开。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# AI 编程助手改动太多？用 git diff --stat 和分段审查

让 AI 改一个小问题，结果出现几十个文件变更。直接看一份几千行的 diff 很难找出意外修改。先从仓库的变更边界开始：

```bash
git status --short
git diff --stat
git diff --name-status
git diff --cached --stat
```

前两种 diff 默认检查工作区未暂存修改，最后一条查看暂存区。如果 AI 添加了新文件，git status 能看见但普通 diff 可能不显示内容。检查构建产物、锁文件、配置文件是否本来就应被更改。不要一键清理未跟踪文件。

## 分阶段验收

假设任务仅修复日期解析。合理分组是解析源码、对应测试、必要文档。若顺便出现数据库迁移或网络权限调整，要要求说明为何和任务相关。用 `git diff -- src/parser.py` 等路径逐文件看，而非整包接受。

在已确认的本地工作环境，可用 `git add -p` 逐块暂存想保留的修改，然后 `git diff --cached` 检查提交范围。不要用强制 checkout 覆盖用户并行编辑的代码。

参考 [Git diff 文档](https://git-scm.com/docs/git-diff)。另见 [隔离 Git worktree](https://docs.joytun.net/ai-coding-guide/articles/ai-coding-git-worktree-isolation.html) 和 [回归测试反例](https://docs.joytun.net/ai-coding-guide/articles/ai-code-review-regression-tests.html)。
