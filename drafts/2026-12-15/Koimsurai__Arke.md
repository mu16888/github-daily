# Arke 适用边界：什么时候能用，什么时候别碰

Arke 在 GitHub 上给自己的简介是「A fast, beautiful file explorer for Windows that never makes」，15052 Star 的开源项目。仓库标签里有 Rust。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

作者在仓库说明里写了做这个东西的缘由。

- **It stays responsive.** Listing, sorting, thumbnails, search and file operations all run off the UI
  thread. An offline network share or a folder with 100,000 files doesn't stop you from scrolling,
  typing or switching tabs.
- **It finds anything, instantly.** Arke keeps a file name index of your local drives, current the
  moment you open it.
- **It's built for many folders at once.** Tabs in a vertical sidebar, workspaces, and two panes that
  browse in sync or compare their contents.
- **It's safe with your system.** Nothing in Windows changes unless you ask for it ([what can change,
  and how it is undone](docs/system-changes.md)). Shell extensions from other programs run in a
  separate process, so a buggy one can't take Arke down.

If Arke is useful to you, a ⭐ on GitHub helps other people find it.

## 这是个什么项目

> A fast, beautiful file explorer for Windows that never makes you wait. Built with Rust and GPUI.

主要用 **Rust** 写，GitHub 上攒了 **15052** 颗星（就是收藏数），用的是 AGPL-3.0 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[Koimsurai/Arke](https://github.com/Koimsurai/Arke)。

## 能做什么

作者在说明里列了这些。

<table>
  <tr>
    <td width="50%" valign="top"><br><b>Layout editor</b><br>Drag the toolbar's buttons and the sidebar's sections right on the window, and hide what you don't use.</td>
    <td width="50%" valign="top"><br><b>Photos view</b><br>Pictures at their own shapes, none cropped, with the months and years beside them.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><br><b>Split view</b><br>Two panes in a tab that browse in sync or compare their contents.</td>
    <td width="50%" valign="top"><br><b>Quick Look</b><br>Space previews images, camera raw files, PDF, Office, Markdown, code, archives, videos and audio.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><br><b>A fast context menu</b><br>Arke's own, with the full Windows menu one click away.</td>
    <td width="50%" valign="top"><br><b>Your colors</b><br>Light, dark and dark gray themes, accent colors, and a background tint or image.</td>
  </tr>

## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 AGPL-3.0 协议，用起来有规矩
- 15052 颗星，不算冷门
- 有对比或基准测试
- 有版本变动或迁移说明
- 讲了设计取舍或为什么做
- 作者自己标了 WIP / experimental，还在改

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

```
curl -fsSL https://github.com/Koimsurai/Arke/releases/latest/download/install.sh | sh
```

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

Both downloads are the same Arke, with the same features and updates:

- **Installer**: adds Arke to the Start menu and to Settings › Apps, for your account without
  administrator approval, or for all users.
- **Portable**: a single exe that runs from any folder. Settings › About and updates › **Remove Arke
  from this PC** removes it.

With [Scoop](https://scoop.sh), which then keeps it up to date:

```bash
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

Arke checks GitHub for a new version about once an hour and installs only files signed with its own
key. The exes aren't code-signed for Windows, so SmartScreen may ask for confirmation the first time.

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [Koimsurai/Arke](https://github.com/Koimsurai/Arke) |
| 收藏数 | 15052 |
| 主要用什么写 | Rust |
| 开源协议 | AGPL-3.0 |
| 标签 | file-explorer、file-manager、gpui、rust、windows、windows-11 |
| 创建时间 | 2026-11-08 |
| 最近更新 | 2026-12-15 |
| 数据记于 | 2026-12-15T20:55:45+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- AGPL-3.0 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**Arke 解决什么问题？**

Arke 在仓库简介里写的是「A fast, beautiful file explorer for Windows that never makes」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**Arke 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**Arke 免费吗？**

仓库标的是 AGPL-3.0 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**Arke 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

Arke 还在改，装之前记得翻一眼仓库说明。
