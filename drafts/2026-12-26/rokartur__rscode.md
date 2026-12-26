# rscode 适用边界：什么时候能用，什么时候别碰

rscode 在 GitHub 上给自己的简介是「Visual Studio Code, rebuilt in Rust」，一行命令就能装好。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

仓库说明没专门写「为什么要做这个」，能看的只有作者自己那几句话。

说明开头是这么写的。

> [Compare RSCode with VS Code and Zed in the latest release notes](https://github.com/rokartur/rscode/releases/latest).

仓库简介就一句。

> Visual Studio Code, rebuilt in Rust

挂的标签是 没标，能看出它大概跟什么沾边。

## 这是个什么项目

> Visual Studio Code, rebuilt in Rust

主要用 **Rust** 写，GitHub 上攒了 **16214** 颗星（就是收藏数），用的是 Apache-2.0 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[rokartur/rscode](https://github.com/rokartur/rscode)。

## 能做什么

说明里没单列功能清单，能确认的只有仓库简介和这几项。

- 作者原话，Visual Studio Code, rebuilt in Rust
- 主要用 Rust 写
- 标签有 没标


## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 Apache-2.0 协议，用起来有规矩
- 16214 颗星，不算冷门
- 有对比或基准测试
- 有版本变动或迁移说明
- 还得另外配服务或密钥才能跑

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

```
brew install --cask rscode
```
```
git clone --branch 1.151.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.26.0 install && npx -y pnpm@12.26.0 run compile)
cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build/build-exthost
(cd native && cargo gc build --release -p app)
native/target/release/rscode
```

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

The [interactive installer](site/install.py) detects your operating system and CPU (x64 or ARM64). It requires curl and Python 3.10+.

**macOS and Linux**

```sh
curl -fsSL https://rscode.app/install | python3 -I -
```

On Linux, the installer supports APT on Debian 13+ and Ubuntu 24.04+, DNF on Fedora, and AppImage without Nix.

**Windows PowerShell**

```powershell
curl.exe -fsSL https://rscode.app/install | py -3 -I -
```

The installer shows download progress and checks direct downloads against the SHA-256 digest on GitHub Releases. Set `NO_COLOR=1` to disable terminal colors.

| System | Installation |
| --- | --- |
| macOS | Uses Homebrew when available. Otherwise, verifies the app signature and moves RSCode into Applications. |
| Windows | Checks WinGet for the exact package, then tries Scoop. If neither is available, saves User Setup in Downloads for you to run. |
| Linux | Uses APT on Debian 13+ and Ubuntu 24.04+, DNF on Fedora and Nix on NixOS. On other distributions, choose AppImage, DEB, RPM, Flatpak, Snap or Nix.

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [rokartur/rscode](https://github.com/rokartur/rscode) |
| 收藏数 | 16214 |
| 主要用什么写 | Rust |
| 开源协议 | Apache-2.0 |
| 标签 | 没标 |
| 创建时间 | 2026-11-25 |
| 最近更新 | 2026-12-26 |
| 数据记于 | 2026-12-26T07:53:08+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- Apache-2.0 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**rscode 解决什么问题？**

rscode 在仓库简介里写的是「Visual Studio Code, rebuilt in Rust」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**rscode 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**rscode 免费吗？**

仓库标的是 Apache-2.0 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**rscode 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

rscode 还在改，装之前记得翻一眼仓库说明。
