# 「不用 account 与 ads」不是免费午餐：rustyfiles 的依赖项先看

> rustyfiles 能用的几条，都从说明里挑出来了。

同样的活儿换个做法，省下来的往往不是时间，是反复确认的功夫。说明里给了几条能直接用的。

## 它是什么

> A fast file manager for Windows and macOS that never freezes: tabs, dual panes, archives as folders, Quick Look-style previews. A File Explorer and Finder alternative written in Rust.

主要用 **Rust** 写，GitHub 上攒了 **14355** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)。

## 先记这几点

- 不用 account 与 ads
- md / json / toml 格式支持

## 先跑这条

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

话题：#开源项目# #开发工具# #上手#
标签：archive-manager,desktop-app,dual-pane,开源项目,开发工具

项目还在更新，命令和版本以仓库说明为准。
