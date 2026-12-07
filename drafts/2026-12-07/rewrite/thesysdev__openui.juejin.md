# openui 更新到 2026-12-07，旧的接入结论要重算

> openui 能用的几条，都从说明里挑出来了。

改一遍和每次都改，是两回事。说明里给了几条能直接用的。

## 它是什么

> The Open Standard for Generative UI

主要用 **TypeScript** 写，GitHub 上攒了 **19928** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[thesysdev/openui](https://github.com/thesysdev/openui)。

## 前后差在哪

- 19928 Star

## 先跑这条

```
npx @openuidev/cli@latest create --name genui-chat-app
```

```
# React app with OpenUI rendering and prebuilt components
npm install @openuidev/react-lang @openuidev/react-ui

# Framework-agnostic backend or Edge prompt generation
npm install @openuidev/lang-core

# LangChain/LangGraph agent and server integration
npm install @openuidev/langchain @langchain/langgraph

# Vue, Svelte, or Angular runtime
npm install @openuidev/vue-lang
npm install @openuidev/svelte-lang
npm install @openuidev/angular-lang

# A2UI protocol with OpenUI Lang component payloads
npm install @openuidev/a2ui zod
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #编码规范# #开源#
标签：ag-ui,agent,agents,AI,JavaScript

先做最小那一步，比一次写全更省事。
