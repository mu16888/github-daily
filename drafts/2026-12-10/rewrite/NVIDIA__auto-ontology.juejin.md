# 什么时候不该上 auto-ontology：「不用 tool 的实现」的前提先过一遍

> auto-ontology 能用的几条，都从说明里挑出来了。

改一遍和每次都改，是两回事。说明里给了几条能直接用的。

## 它是什么

> Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.

主要用 **Python** 写，GitHub 上攒了 **19848** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)。

## 前后差在哪

- 不用 tool 的实现
- MCP server 接口

## 先跑这条

```
AUTO_ONTOLOGY_API_URL=http://localhost:3000 \
  uvx --from "git+https://github.com/NVIDIA/auto-ontology.git#subdirectory=mcp" auto-ontology-mcp
```

```
git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
   cp .env.example .env
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #编码规范# #开源#
标签：开发工具,编码规范,开源

说明会改，动手前去仓库页面扫一眼。
