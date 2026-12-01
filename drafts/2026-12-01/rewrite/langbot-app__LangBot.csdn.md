# LangBot 避坑：「MCP server 接口」有前提，别只看功能

> LangBot 怎么用，先看能查到的事实。

同一件事，写进文件里和不写进文件里，差的是下次还要不要重来一遍。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> Production-grade platform for building agentic IM bots - 生产级多平台智能机器人开发平台/ Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, deerflow

主要用 **Python** 写，GitHub 上攒了 **19316** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[langbot-app/LangBot](https://github.com/langbot-app/LangBot)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) |
| 收藏数 | 19316 |
| 主要语言 | Python |
| 协议 | Apache-2.0 |
| 建库 / 最近更新 | 2022-12-07 / 2026-12-01 |

## 安装与第一步

```
curl -fsSL https://langbot.app/install.sh | bash
```

```
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 前后差在哪

- 不用 YAML 的实现
- md / yaml / txt 格式支持
- MCP server 接口

## 边界在哪

- Apache-2.0 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2022-12-07，最近更新 2026-12-01，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #编码规范# #开源#
标签：agent,coze,deepseek,开发工具,编码规范

说明会改，动手前去仓库页面扫一眼。
