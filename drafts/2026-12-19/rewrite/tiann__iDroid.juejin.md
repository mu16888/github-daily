# 「干净室实现」落地要过的几关，iDroid 说明里能对上几条

> iDroid 能用的几条，都从说明里挑出来了。

改一遍和每次都改，是两回事。说明里给了几条能直接用的。

## 它是什么

> Open an app. You're in iOS.

主要用 **C++** 写，GitHub 上攒了 **16485** 颗星（就是收藏数），用的是 GPL-3.0 协议。仓库地址：[tiann/iDroid](https://github.com/tiann/iDroid)。

## 前后差在哪

- 不用 flashing. 的实现
- 干净室实现

## 先跑这条

```
docker run --rm -it \
  --platform linux/arm64 \
  --security-opt seccomp=unconfined \
  -p 127.0.0.1:8080:8080 \
  -v idroid-data:/data \
  ghcr.io/tiann/idroid:latest
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #编码规范# #开源#
标签：android,ios,ios-on-android,开发工具,编码规范

先做最小那一步，比一次写全更省事。
