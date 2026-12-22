# FreeHand 的「三端一套代码」：前提、代价与回滚

> FreeHand 怎么用，先看能查到的事实。

同一件事，写进文件里和不写进文件里，差的是下次还要不要重来一遍。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.

主要用 **Python** 写，GitHub 上攒了 **14120** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[microsoft/FreeHand](https://github.com/microsoft/FreeHand)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) |
| 收藏数 | 14120 |
| 主要语言 | Python |
| 协议 | MIT |
| 建库 / 最近更新 | 2026-11-17 / 2026-12-22 |

## 安装与第一步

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

## 前后差在哪

- 不用 separate 的实现
- toml / md / json 格式支持
- 三端一套代码

## 边界在哪

- MIT 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-11-17，最近更新 2026-12-22，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #编码规范# #开源#
标签：agent-harness,agentopt,ai-agents,命令行工具,开发工具

先做最小那一步，比一次写全更省事。
