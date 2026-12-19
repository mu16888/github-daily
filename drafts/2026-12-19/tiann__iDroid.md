# iDroid 适用边界：什么时候能用，什么时候别碰

iDroid 在 GitHub 上给自己的简介是「Open an app. You're in iOS」，16485 Star 的开源项目。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

仓库说明没专门写「为什么要做这个」，能看的只有作者自己那几句话。

仓库简介就一句。

> Open an app. You're in iOS.

挂的标签是 android、ios、ios-on-android，能看出它大概跟什么沾边。

## 这是个什么项目

> Open an app. You're in iOS.

主要用 **C++** 写，GitHub 上攒了 **16485** 颗星（就是收藏数），用的是 GPL-3.0 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[tiann/iDroid](https://github.com/tiann/iDroid)。

## 能做什么

作者在说明里列了这些。

Android phones and iPhones share the arm64 architecture, so iDroid replaces only the kernel:

- **`ikernel` plays XNU.** Every system call iOS makes is intercepted via `seccomp` and
  answered by `ikernel` (BSD calls, Mach IPC, IOKit, and more).
- **Real processes.** Each iOS process runs as a Linux process inside the app's sandbox,
  sharing kernel state through shared memory.
- **Metal on your GPU.** On supported GPUs, Metal is translated to Vulkan through
  [reims-vgpu](https://github.com/steelbrain/reims-vgpu) and `metal2vulkan`, with CPU
  rendering as fallback.
- **Hardware described, not emulated.** The display, touch, volume keys, speaker, and motion
  sensors (accelerometer, gyroscope, magnetometer, with device motion and which way up the
  phone is held, so the screen turns with it) are exposed directly to iOS as its own devices.

For technical details, see [docs/architecture.md](docs/architecture.md) and
[gpu/README.md](gpu/README.md).

## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 GPL-3.0 协议，用起来有规矩
- 16485 颗星，不算冷门
- 写明了限制或不适用场景
- 有对比或基准测试
- 作者自己标了 WIP / experimental，还在改

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

```
docker run --rm -it \
  --platform linux/arm64 \
  --security-opt seccomp=unconfined \
  -p 127.0.0.1:8080:8080 \
  -v idroid-data:/data \
  ghcr.io/tiann/idroid:latest
```

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

1. Download the latest `iDroid-*.apk` from
   [Releases](https://github.com/tiann/iDroid/releases/latest), install it, and open it.
   Untested builds of the latest code, made at every change, are the
   [beta](https://github.com/tiann/iDroid/releases/tag/beta) pre-release; turn on
   **Settings → About and updates → Beta builds** to be offered them in the app.
2. Follow the first-run setup guide:
   - **Check device:** checks processor, kernel, memory, storage, and GPU.
   - **Allow processes:** lifts Android's child-process ("phantom process") limit
     (Developer options on Android 13+, ADB on Android 12) and allows background running.
   - **Get firmware:** downloads the required firmware (~11 GB, resumable) from Apple's
     servers, or lets you pick a local IPSW file already on your phone.
   - **Prepare:** unpacks and prepares the firmware on the phone (about two minutes).
3. **Boot iOS.** The first boot takes a few minutes at the Apple logo, like setting up a
   newly restored iPhone. Later boots take under a minute and go straight to the Home Screen
   (there is no lock screen, and the side button does not lock).

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [tiann/iDroid](https://github.com/tiann/iDroid) |
| 收藏数 | 16485 |
| 主要用什么写 | C++ |
| 开源协议 | GPL-3.0 |
| 标签 | android、ios、ios-on-android |
| 创建时间 | 2026-12-09 |
| 最近更新 | 2026-12-19 |
| 数据记于 | 2026-12-19T07:05:23+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- GPL-3.0 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**iDroid 解决什么问题？**

iDroid 在仓库简介里写的是「Open an app. You're in iOS」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**iDroid 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**iDroid 免费吗？**

仓库标的是 GPL-3.0 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**iDroid 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

iDroid 还在改，装之前记得翻一眼仓库说明。
