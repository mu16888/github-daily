# WrenAI 更新到 2026-12-23，旧的接入结论要重算

> WrenAI 能用的几条，都从说明里挑出来了。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。说明里给了几条能直接用的。

## 它是什么

> GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL through an open context layer that turns natural-language questions into trusted dashboards, charts, and SQL across 20+ data sources, such as BigQuery, Snowflake, PostgreSQL, ClickHouse, Amazon Redshift, Databricks and more.

主要用 **Python** 写，GitHub 上攒了 **18610** 颗星（就是收藏数），用的是 NOASSERTION 协议。仓库地址：[Canner/WrenAI](https://github.com/Canner/WrenAI)。

## 能带走的三条

- 不用 database 的实现
- MCP server 接口

## 先跑这条

```
pip install wrenai
```

```
npx skills add Canner/WrenAI
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #开源# #效率工具#
标签：ai-agents,bigquery,business-intelligence,开发工具,开源

能不能用上，试过第一步就知道，不用先把说明从头读完。
