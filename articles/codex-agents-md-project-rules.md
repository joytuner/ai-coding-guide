---
layout: default
title: "Codex 老是改错目录？用 AGENTS.md 把项目约定写清楚"
description: "把工作目录、修改范围、测试命令和禁止操作写成简明仓库指令。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Codex 老是改错目录？用 AGENTS.md 把项目约定写清楚

让 AI 改接口，它顺便重写了格式、升级依赖、碰了不相干的模块？与其不断重发一长串要求，更值得先把稳定的项目约定放进仓库的 AGENTS.md。

## 一份可以改成自己项目的示例

```markdown
# 项目约定
- 前端在 web/，后端在 server/。
- 修复 bug 优先做最小改动，不顺手升级依赖。
- 前端测试：cd web && npm test
- 后端测试：按 server/README.md 运行。
- 不读取或提交 .env、生产配置和凭证。
- 修改数据库结构需要独立迁移和回滚说明。
```

这不是固定模板；目录和测试命令必须与项目实际一致。Codex 可查找当前工作目录适用的项目指令，子目录里有专门规则时要核对作用域。

## 任务本身也要有验收条件

例如“登录失败显示明确错误，但不要更换认证方式”。在结束前要求列出实际修改、测试执行结果与未验证项。AGENTS.md 不是权限沙箱；敏感路径仍需依靠工具权限和团队流程保护。

参考：[OpenAI Codex Prompting Guide](https://developers.openai.com/cookbook/examples/codex/prompting/readme)。另见 [AI 代码验收](ai-agent-git-diff-review.md)。
