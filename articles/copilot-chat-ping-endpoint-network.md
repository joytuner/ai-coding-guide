---
layout: default
title: "GitHub 网页能打开，Copilot Chat 却连接失败？测试两个 _ping 地址"
description: "按 GitHub 官方网络排错文档区分 Copilot 代码补全和 Chat 连接。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# GitHub 网页能打开，Copilot Chat 却连接失败？测试两个 _ping 地址

能在浏览器里看 GitHub 仓库，并不保证编辑器里的 Copilot Chat 正常。它们分别使用不同服务端点，代理、证书与编辑器进程也可能不同。

## 在发生问题的同一环境测

在本机或出问题的远程开发环境运行：

```sh
curl --max-time 15 -i https://copilot-proxy.githubusercontent.com/_ping
curl --max-time 15 -i https://api.githubcopilot.com/_ping
```

来自 [GitHub Copilot 官方排错文档](https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-network-errors) 的两个端点可分别辅助检验服务连接。HTTP 200 表示该测试请求成功，不证明模型功能或账号权限正常。如果一个成功一个失败，看失败的是解析、超时、证书还是 HTTP 返回码。如果两个成功而编辑器仍报错，检查 Copilot 日志、扩展版本、账号授权与官方服务状态。

企业环境交由 IT 检查允许的代理和证书链；不通过关闭 TLS 校验或规避管理策略解决。不要公开包含授权头的 verbose 日志。

## 用实际工作验证

用一小段没有秘密的示例代码在编辑器里提出一个短问题，记录发送与收到第一段回复的时间。若是本地正常远程失败，优先查远端环境。本站自家 [悦通 JoyTun.Net](https://joytun.net/) 可供个人合法网络需求比较，但并不提供 Copilot 账号权益或保证其可用。相关 [Codex WebSocket 超时](https://docs.joytun.net/developer-tool-notes/articles/codex-reconnecting-websocket-timeout.html)。
