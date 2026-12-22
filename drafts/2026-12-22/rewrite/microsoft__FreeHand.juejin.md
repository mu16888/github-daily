# 什么时候不该上 FreeHand：「三端一套代码」的前提先过一遍

> FreeHand 能用的几条，都从说明里挑出来了。

改一遍和每次都改，是两回事。说明里给了几条能直接用的。

## 它是什么

> The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.

主要用 **Python** 写，GitHub 上攒了 **14120** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[microsoft/FreeHand](https://github.com/microsoft/FreeHand)。

## 前后差在哪

- 不用 separate 的实现
- toml / md / json 格式支持
- 三端一套代码

## 先跑这条

```
pip install freehand-ai
# or: uv tool install freehand-ai
```

```
git clone https://github.com/microsoft/FreeHand.git && cd FreeHand/desktop
npm install
npm run app        # builds desktop/dist/mac-arm64/Freehand.app; `npm start` runs it without building
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #编码规范# #开源#
标签：agent-harness,agentopt,ai-agents,命令行工具,开发工具

说明会改，动手前去仓库页面扫一眼。
