# openui 的 TypeScript 实现，决定了哪些场景用不上

> openui 怎么用，先看能查到的事实。

同一件事，写进文件里和不写进文件里，差的是下次还要不要重来一遍。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> The Open Standard for Generative UI

主要用 **TypeScript** 写，GitHub 上攒了 **19928** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[thesysdev/openui](https://github.com/thesysdev/openui)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [thesysdev/openui](https://github.com/thesysdev/openui) |
| 收藏数 | 19928 |
| 主要语言 | TypeScript |
| 协议 | MIT |
| 建库 / 最近更新 | 2024-12-02 / 2026-12-07 |

## 安装与第一步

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

## 前后差在哪

- 19928 Star

## 边界在哪

- MIT 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2024-12-02，最近更新 2026-12-07，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #编码规范# #开源#
标签：ag-ui,agent,agents,AI,JavaScript

说明会改，动手前去仓库页面扫一眼。
