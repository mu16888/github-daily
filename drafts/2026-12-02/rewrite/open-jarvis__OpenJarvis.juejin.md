# 把 OpenJarvis 换掉的成本，比装它的成本高多少

> OpenJarvis 能用的几条，都从说明里挑出来了。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。说明里给了几条能直接用的。

## 它是什么

> Personal AI, On Personal Devices

主要用 **Python** 写，GitHub 上攒了 **19934** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis)。

## 能带走的三条

- 19934 Star

## 先跑这条

```
git clone https://github.com/open-jarvis/OpenJarvis.git
cd OpenJarvis
uv sync --extra dev
uv run pre-commit install
uv run pytest tests/ -v
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #开源# #效率工具#
标签：开发工具,开源,效率工具

工具还在改，真要长期用，记得回头看一眼仓库。
