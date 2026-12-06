# 把 openmotion 换掉的成本，比装它的成本高多少

> openmotion 能用的几条，都从说明里挑出来了。

同样的活儿换个做法，省下来的往往不是时间，是反复确认的功夫。说明里给了几条能直接用的。

## 它是什么

> The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic video studio with 300+ Motion.md guides and support for 22 agents, including Claude Code, Codex, DSH, and WorkBuddy.

主要用 **TypeScript** 写，GitHub 上攒了 **18920** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[nexu-io/openmotion](https://github.com/nexu-io/openmotion)。

## 先记这几点

- 不用 manual 的实现
- md / json / txt 格式支持
- 离线可用

## 先跑这条

```
npx skills add nexu-io/openmotion --skill openmotion
```

```
npx skills add nexu-io/openmotion --list
npx skills add nexu-io/openmotion --skill openmotion-director openmotion-production openmotion-template-to-video openmotion-recreate openmotion-video-to-template
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开源项目# #开发工具# #上手#
标签：agent-skills,ai,ai-agents,AI,开源项目

项目还在更新，命令和版本以仓库说明为准。
