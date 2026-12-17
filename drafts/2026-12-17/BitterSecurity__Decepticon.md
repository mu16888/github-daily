# Decepticon 适用边界：什么时候能用，什么时候别碰

Decepticon 在 GitHub 上给自己的简介是「Autonomous Hacking Agent for Red Team」，18340 Star 的开源项目。仓库标签里有 AI、大模型。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

作者在仓库说明里写了做这个东西的缘由。

**Real kill chains, not checkbox scans.** Decepticon reads an OPPLAN and pursues objectives through whatever path opens up — pivoting, adapting, chaining techniques.

**Interactive shells, actually.** Real offensive tools are interactive (`msfconsole`, `sliver-client`, `evil-winrm`). Decepticon runs every command inside persistent tmux sessions with automatic prompt detection — so when a tool drops into an interactive prompt, the agent sends follow-up commands without workarounds.

**Hardened sandbox isolation.** All commands run inside a Kali Linux sandbox on a dedicated operational network (`sandbox-net`), separate from the management plane (`decepticon-net`). LangGraph drives the sandbox via the Docker socket.

## 这是个什么项目

> Autonomous Hacking Agent for Red Team

主要用 **Python** 写，GitHub 上攒了 **18340** 颗星（就是收藏数），用的是 Apache-2.0 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)。

## 能做什么

说明里没单列功能清单，能确认的只有仓库简介和这几项。

- 作者原话，Autonomous Hacking Agent for Red Team
- 主要用 Python 写
- 标签有 agent、ai、ai-penetration-testing、autonomous-exploit-testing、cybersecurity、generative-ai、hacking、langchain


## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 Apache-2.0 协议，用起来有规矩
- 18340 颗星，不算冷门
- 有对比或基准测试
- 有版本变动或迁移说明
- 讲了设计取舍或为什么做
- 还得另外配服务或密钥才能跑

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

```
pip install decepticon              # core SDK
pip install "decepticon[neo4j]"     # + the knowledge-graph attack-chain tools
```
```
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # Interactive setup wizard (provider, API key, model profile)
decepticon           # Start the core stack and drop into the terminal CLI
```

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

These commands install the current OSS release.

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) |
| 收藏数 | 18340 |
| 主要用什么写 | Python |
| 开源协议 | Apache-2.0 |
| 标签 | agent、ai、ai-penetration-testing、autonomous-exploit-testing、cybersecurity、generative-ai、hacking、langchain |
| 创建时间 | 2025-06-06 |
| 最近更新 | 2026-12-17 |
| 数据记于 | 2026-12-17T07:49:55+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- Apache-2.0 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**Decepticon 解决什么问题？**

Decepticon 在仓库简介里写的是「Autonomous Hacking Agent for Red Team」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**Decepticon 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**Decepticon 免费吗？**

仓库标的是 Apache-2.0 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**Decepticon 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

Decepticon 还在改，装之前记得翻一眼仓库说明。
