# openmotion 的「不用 manual 的实现」：前提、代价与回滚

> openmotion 怎么用，先看能查到的事实。

很多工具不是不好用，是一开始就被用错了地方。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic video studio with 300+ Motion.md guides and support for 22 agents, including Claude Code, Codex, DSH, and WorkBuddy.

主要用 **TypeScript** 写，GitHub 上攒了 **18920** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[nexu-io/openmotion](https://github.com/nexu-io/openmotion)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [nexu-io/openmotion](https://github.com/nexu-io/openmotion) |
| 收藏数 | 18920 |
| 主要语言 | TypeScript |
| 协议 | Apache-2.0 |
| 建库 / 最近更新 | 2026-05-11 / 2026-12-06 |

## 安装与第一步

```
npx skills add nexu-io/openmotion --skill openmotion
```

```
npx skills add nexu-io/openmotion --list
npx skills add nexu-io/openmotion --skill openmotion-director openmotion-production openmotion-template-to-video openmotion-recreate openmotion-video-to-template
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 先记这几点

- 不用 manual 的实现
- md / json / txt 格式支持
- 离线可用

## 边界在哪

- Apache-2.0 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-05-11，最近更新 2026-12-06，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开源项目# #开发工具# #上手#
标签：agent-skills,ai,ai-agents,AI,开源项目

合不合用，拿一条真实命令试一下比看十行介绍快。
