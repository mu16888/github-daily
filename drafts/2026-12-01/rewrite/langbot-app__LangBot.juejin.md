# LangBot 更新到 2026-12-01，旧的接入结论要重算

> LangBot 能用的几条，都从说明里挑出来了。

改一遍和每次都改，是两回事。说明里给了几条能直接用的。

## 它是什么

> Production-grade platform for building agentic IM bots - 生产级多平台智能机器人开发平台/ Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, deerflow

主要用 **Python** 写，GitHub 上攒了 **19316** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[langbot-app/LangBot](https://github.com/langbot-app/LangBot)。

## 前后差在哪

- 不用 YAML 的实现
- md / yaml / txt 格式支持
- MCP server 接口

## 先跑这条

```
curl -fsSL https://langbot.app/install.sh | bash
```

```
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #编码规范# #开源#
标签：agent,coze,deepseek,开发工具,编码规范

先做最小那一步，比一次写全更省事。
