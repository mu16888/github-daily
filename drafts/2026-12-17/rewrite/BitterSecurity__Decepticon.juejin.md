# Decepticon 更新到 2026-12-17，旧的接入结论要重算

> Decepticon 能用的几条，都从说明里挑出来了。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。说明里给了几条能直接用的。

## 它是什么

> Autonomous Hacking Agent for Red Team

主要用 **Python** 写，GitHub 上攒了 **18340** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)。

## 能带走的三条

- MCP server 接口
- 18340 Star

## 先跑这条

```
pip install decepticon              # core SDK
pip install "decepticon[neo4j]"     # + the knowledge-graph attack-chain tools
```

```
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # Interactive setup wizard (provider, API key, model profile)
decepticon           # Start the core stack and drop into the terminal CLI
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #开源# #效率工具#
标签：agent,ai,ai-penetration-testing,AI,开发工具

能不能用上，试过第一步就知道，不用先把说明从头读完。
