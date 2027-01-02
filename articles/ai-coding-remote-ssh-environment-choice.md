---
layout: default
title: "在远程 SSH 项目用 AI 编程：本地编辑器还是远端环境？"
description: "按代码位置、依赖和网络连接边界选择合适的 AI 编程工作方式。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 在远程 SSH 项目用 AI 编程：本地编辑器还是远端环境？

VS Code 等编辑器连接自己的开发机时，窗口开在本地，扩展宿主、终端和文件却可能在服务器上。若 AI 插件联网失败，不一定是你眼前的电脑网络有问题。

## 先画出三条边界

| 内容 | 需要确认 |
| --- | --- |
| 文件和 Git | 工作树到底在哪里 |
| 命令和测试 | 终端是本机还是远端 |
| AI 扩展/API | 出站连接来自哪一端 |

本地编辑适合轻量且数据允许在本机的任务；远程工作区适合硬件依赖、内网服务或统一环境，但敏感项目必须符合组织数据政策。用 `pwd`、`hostname` 和 `git rev-parse --show-toplevel` 确认终端实际位置，不要向公共聊天贴内部主机名和路径。

若本地 Copilot 正常、远端失败，在远端依法依规检查对应服务端点；不要为了连通私自新增代理或开放服务器端口。参考 [VS Code Remote SSH](https://code.visualstudio.com/docs/remote/ssh)。

本站自家服务 [悦通 JoyTun.Net](https://joytun.net/) 面向个人日常网络使用，可以在自己的合规环境比较，但不是远端企业网络的替代物。另见 [本地与云端 AI 编程](https://docs.joytun.net/ai-coding-guide/articles/ai-coding-local-vs-cloud-agent.html)。
