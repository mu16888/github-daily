# iDroid 能不能进生产：先看「不用 flashing. 的实现」的边界

> iDroid 怎么用，先看能查到的事实。

同一件事，写进文件里和不写进文件里，差的是下次还要不要重来一遍。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> Open an app. You're in iOS.

主要用 **C++** 写，GitHub 上攒了 **16485** 颗星（就是收藏数），用的是 GPL-3.0 协议。仓库地址：[tiann/iDroid](https://github.com/tiann/iDroid)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [tiann/iDroid](https://github.com/tiann/iDroid) |
| 收藏数 | 16485 |
| 主要语言 | C++ |
| 协议 | GPL-3.0 |
| 建库 / 最近更新 | 2026-12-09 / 2026-12-19 |

## 安装与第一步

```
docker run --rm -it \
  --platform linux/arm64 \
  --security-opt seccomp=unconfined \
  -p 127.0.0.1:8080:8080 \
  -v idroid-data:/data \
  ghcr.io/tiann/idroid:latest
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 前后差在哪

- 不用 flashing. 的实现
- 干净室实现

## 边界在哪

- GPL-3.0 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-12-09，最近更新 2026-12-19，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #编码规范# #开源#
标签：android,ios,ios-on-android,开发工具,编码规范

说明会改，动手前去仓库页面扫一眼。
