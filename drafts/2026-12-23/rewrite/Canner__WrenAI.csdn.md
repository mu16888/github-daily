# WrenAI 什么时候不该用：先看「不用 database 的实现」的前提

> WrenAI 怎么用，先看能查到的事实。

收藏比点赞多的那类内容，通常不是讲道理，是给了一份能带走的做法。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL through an open context layer that turns natural-language questions into trusted dashboards, charts, and SQL across 20+ data sources, such as BigQuery, Snowflake, PostgreSQL, ClickHouse, Amazon Redshift, Databricks and more.

主要用 **Python** 写，GitHub 上攒了 **18610** 颗星（就是收藏数），用的是 NOASSERTION 协议。仓库地址：[Canner/WrenAI](https://github.com/Canner/WrenAI)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [Canner/WrenAI](https://github.com/Canner/WrenAI) |
| 收藏数 | 18610 |
| 主要语言 | Python |
| 协议 | NOASSERTION |
| 建库 / 最近更新 | 2024-03-13 / 2026-12-23 |

## 安装与第一步

```
pip install wrenai
```

```
npx skills add Canner/WrenAI
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 能带走的三条

- 不用 database 的实现
- MCP server 接口

## 边界在哪

- NOASSERTION 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2024-03-13，最近更新 2026-12-23，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #开源# #效率工具#
标签：ai-agents,bigquery,business-intelligence,开发工具,开源

工具还在改，真要长期用，记得回头看一眼仓库。
