# openui 适用边界：什么时候能用，什么时候别碰

openui 在 GitHub 上给自己的简介是「The Open Standard for Generative UI」，19928 Star 的开源项目。仓库标签里有 AI、JavaScript、大模型。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

作者在仓库说明里写了做这个东西的缘由。

OpenUI Lang is designed for model-generated UI that needs to be both structured and streamable.

- **Streaming output** - Emit UI incrementally as tokens arrive.
- **Token efficiency** - Up to 67% fewer tokens than equivalent JSON (see [benchmarks](./benchmarks)).
- **Controlled rendering** - Restrict output to the components you define and register.
- **Typed component contracts** - Define component props and structure up front with Zod schemas.

## 这是个什么项目

> The Open Standard for Generative UI

主要用 **TypeScript** 写，GitHub 上攒了 **19928** 颗星（就是收藏数），用的是 MIT 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[thesysdev/openui](https://github.com/thesysdev/openui)。

## 能做什么

作者在说明里列了这些。

Your components define what the model can generate.

```mermaid
flowchart LR
    A["Component Library"] --> B["System Prompt"]
    B --> C["LLM"]
    C --> D["OpenUI Lang Stream"]
    D --> E["Renderer"]
    E --> F["Live UI"]
```

1. Define or reuse a component library.
2. Generate a system prompt from that library.
3. Send that prompt to your model.
4. Stream OpenUI Lang output back to the client.
5. Render the output progressively with Renderer.

Try it yourself in the [Playground](https://www.openui.com/playground): generate UI live with the default component library.

## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 MIT 协议，用起来有规矩
- 19928 颗星，不算冷门
- 有对比或基准测试
- 讲了设计取舍或为什么做

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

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

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

This is the fastest way to start with OpenUI. The scaffolded app gives you an end-to-end starting point with streaming, built-in UI, and OpenUI Lang support.

What this gives you:

- **OpenUI Lang support** - Start with structured UI generation built into the app flow.
- **Library-driven prompts** - Generate instructions from your allowed component set.
- **Streaming support** - Update the UI progressively as output arrives.
- **Working app foundation** - Start from a ready-to-run example instead of wiring everything manually.

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [thesysdev/openui](https://github.com/thesysdev/openui) |
| 收藏数 | 19928 |
| 主要用什么写 | TypeScript |
| 开源协议 | MIT |
| 标签 | ag-ui、agent、agents、ai、generative-ui、javascript、langchain、llm |
| 创建时间 | 2024-12-02 |
| 最近更新 | 2026-12-07 |
| 数据记于 | 2026-12-07T10:35:52+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- MIT 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**openui 解决什么问题？**

openui 在仓库简介里写的是「The Open Standard for Generative UI」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**openui 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**openui 免费吗？**

仓库标的是 MIT 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**openui 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

openui 还在改，装之前记得翻一眼仓库说明。
