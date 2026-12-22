# FreeHand 适用边界：什么时候能用，什么时候别碰

FreeHand 在 GitHub 上给自己的简介是「The bitter lesson, applied to agent harnesses: preset workfl」，一行命令就能装好。仓库标签里有 命令行工具。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

仓库说明没专门写「为什么要做这个」，能看的只有作者自己那几句话。

说明开头是这么写的。

> > 🧭 **Freehand is part of the AgentOpt series**, which covers each part of an agent system: [SkillLens](https://microsoft.github.io/SkillLens/) · [SkillOpt](https://microsoft.github.io/SkillOpt/) · [Resource2Skill](https://microsoft.github.io/Resource2Skill/) · [EnvOpt](https://microsoft.github.io/EnvOpt/) · [EvalOpt](https://microsoft.github.io/EvalOpt/) · **Freehand**. See the [AgentOpt series page](https://microsoft.github.io/SkillOpt/agentopt/).
> **An agent harness that leaves the decisions to the model.**
> Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> context.

仓库简介就一句。

> The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.

挂的标签是 agent-harness、agentopt、ai-agents、cli、coding-agent、llm-agents、terminal-agent，能看出它大概跟什么沾边。

## 这是个什么项目

> The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.

主要用 **Python** 写，GitHub 上攒了 **14120** 颗星（就是收藏数），用的是 MIT 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[microsoft/FreeHand](https://github.com/microsoft/FreeHand)。

## 能做什么

说明里没单列功能清单，能确认的只有仓库简介和这几项。

- 作者原话，The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.
- 主要用 Python 写
- 标签有 agent-harness、agentopt、ai-agents、cli、coding-agent、llm-agents、terminal-agent


## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 MIT 协议，用起来有规矩
- 14120 颗星，不算冷门
- 写明了限制或不适用场景
- 有对比或基准测试
- 有版本变动或迁移说明
- 作者自己标了 WIP / experimental，还在改

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

```
pip install freehand-ai
# or: uv tool install freehand-ai
```
```
git clone https://github.com/microsoft/FreeHand.git && cd FreeHand/desktop
npm install
npm run app        # builds desktop/dist/mac-arm64/Freehand.app; `npm start` runs it without building
```

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

Supported platforms: **macOS, Linux and Windows (Preview)** (also Linux under WSL2).

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) |
| 收藏数 | 14120 |
| 主要用什么写 | Python |
| 开源协议 | MIT |
| 标签 | agent-harness、agentopt、ai-agents、cli、coding-agent、llm-agents、terminal-agent |
| 创建时间 | 2026-11-17 |
| 最近更新 | 2026-12-22 |
| 数据记于 | 2026-12-22T08:04:00+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- MIT 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**FreeHand 解决什么问题？**

FreeHand 在仓库简介里写的是「The bitter lesson, applied to agent harnesses: preset workfl」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**FreeHand 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**FreeHand 免费吗？**

仓库标的是 MIT 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**FreeHand 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

FreeHand 还在改，装之前记得翻一眼仓库说明。
