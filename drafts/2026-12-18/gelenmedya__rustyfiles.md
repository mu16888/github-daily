# rustyfiles 适用边界：什么时候能用，什么时候别碰

rustyfiles 在 GitHub 上给自己的简介是「A fast file manager for Windows and macOS that never freezes」，一行命令就能装好。仓库标签里有 Rust。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

仓库说明没专门写「为什么要做这个」，能看的只有作者自己那几句话。

说明开头是这么写的。

> A folder of 100,000 files opens in 101 ms while rustyfiles runs in the background (Settings › Advanced), and in 237 ms from a
> cold start of the app; File Explorer takes 1.15 s. rustyfiles was the fastest of every file manager we measured, Arke included,
> on every folder, both from a cold start and while running in the background.

仓库简介就一句。

> A fast file manager for Windows and macOS that never freezes: tabs, dual panes, archives as folders, Quick Look-style previews. A File Explorer and Finder alternative written in Rust.

挂的标签是 archive-manager、desktop-app、dual-pane、explorer-alternative、file-browser、file-explorer、file-manager、fluent-design，能看出它大概跟什么沾边。

## 这是个什么项目

> A fast file manager for Windows and macOS that never freezes: tabs, dual panes, archives as folders, Quick Look-style previews. A File Explorer and Finder alternative written in Rust.

主要用 **Rust** 写，GitHub 上攒了 **14355** 颗星（就是收藏数），用的是 MIT 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)。

## 能做什么

作者在说明里列了这些。

- **Browsing.** Tabs you can drag out into a window, saved sessions, dual pane, Details, grid, list,
  column and Photos views, grouping, a preview pane, colour tags, the Shelf, network shares, FTP and SFTP.
- **Files.** Undo and redo, bulk rename, folder sizes on demand, disk usage with a treemap, the full
  Explorer context menu, drag and drop with every other app.
- **Archives.** ZIP, 7z, RAR, tar and ISO open like folders; ZIP, 7z and tar can be edited inside.
- **Convert.** Right-click › Convert turns pictures, sound, video, documents, tables and archives into
  other formats.
- **Search.** A name index of your drives, and quick search (<kbd>Alt</kbd>+<kbd>Space</kbd>) for
  apps, files, bookmarks and Windows' settings.
- **Windows.** Optionally the default file manager, including <kbd>Win</kbd>+<kbd>E</kbd> and other
  apps' Open and Save dialogs.

## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 MIT 协议，用起来有规矩
- 14355 颗星，不算冷门
- 有对比或基准测试
- 有版本变动或迁移说明
- 讲了设计取舍或为什么做
- 作者自己标了 WIP / experimental，还在改

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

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

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

> **Only download rustyfiles from this repository's Releases, [rustyfiles.com](https://rustyfiles.com), winget, Scoop, Homebrew or [SourceForge](https://sourceforge.net/projects/rustyfiles/).** rustyfiles.org and other look-alike sites are not ours: rustyfiles.org serves a copy with a hidden cryptocurrency miner ([#1204](https://github.com/gelenmedya/rustyfiles/issues/1204)).

**Windows.** [Download rustyfiles-win-Setup.exe](https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-win-Setup.exe)
(about 50 MB) and open it. If Windows says "Windows protected your PC", click **More info**, then
**Run anyway**: the installer isn't code-signed yet, and every release is scanned on
[VirusTotal](https://www.virustotal.com) (the reports are linked at the end of its release notes).
rustyfiles opens by itself and is in your Start menu. No administrator password; updates install
quietly in the background.

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) |
| 收藏数 | 14355 |
| 主要用什么写 | Rust |
| 开源协议 | MIT |
| 标签 | archive-manager、desktop-app、dual-pane、explorer-alternative、file-browser、file-explorer、file-manager、fluent-design |
| 创建时间 | 2026-11-07 |
| 最近更新 | 2026-12-18 |
| 数据记于 | 2026-12-18T07:24:52+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- MIT 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**rustyfiles 解决什么问题？**

rustyfiles 在仓库简介里写的是「A fast file manager for Windows and macOS that never freezes」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**rustyfiles 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**rustyfiles 免费吗？**

仓库标的是 MIT 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**rustyfiles 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

rustyfiles 还在改，装之前记得翻一眼仓库说明。
