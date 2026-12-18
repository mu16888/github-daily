# 开源项目 rustyfiles，主要解决哪类麻烦

> rustyfiles 值不值得花时间，先看它管什么。

同样的活儿换个做法，省下来的往往不是时间，是反复确认的功夫。值不值得花时间，先看它到底管什么。

## 它是什么

> A fast file manager for Windows and macOS that never freezes: tabs, dual panes, archives as folders, Quick Look-style previews. A File Explorer and Finder alternative written in Rust.

主要用 **Rust** 写，GitHub 上攒了 **14355** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) |
| 收藏数 | 14355 |
| 主要语言 | Rust |
| 协议 | MIT |
| 建库 / 最近更新 | 2026-11-07 / 2026-12-18 |

## 先记这几点

- 不用 account 与 ads
- md / json / toml 格式支持

## 先做哪一步

```
brew install --cask gelenmedya/rustyfiles/rustyfiles
```

```
git clone https://github.com/gelenmedya/rustyfiles
cd rustyfiles
.\scripts\install.ps1            # builds, then installs for your user
.\scripts\install.ps1 -Default   # also makes it the default file manager
.\scripts\install.ps1 -Uninstall
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 边界在哪

- MIT 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-11-07，最近更新 2026-12-18，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开源项目# #开发工具# #上手#
标签：archive-manager,desktop-app,dual-pane,开源项目,开发工具

合不合用，拿一条真实命令试一下比看十行介绍快。
