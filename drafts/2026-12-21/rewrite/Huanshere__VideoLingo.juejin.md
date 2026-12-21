# 把 VideoLingo 换掉的成本，比装它的成本高多少

> VideoLingo 能用的几条，都从说明里挑出来了。

同样的活儿换个做法，省下来的往往不是时间，是反复确认的功夫。说明里给了几条能直接用的。

## 它是什么

> Netflix-level subtitle cutting, translation, alignment, and even dubbing - one-click fully automated AI video subtitle team | Netflix级字幕切割、翻译、对齐、甚至加上配音，一键全自动视频搬运AI字幕组

主要用 **Python** 写，GitHub 上攒了 **19734** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo)。

## 先记这几点

- md / html / yaml 格式支持
- 19734 Star

## 先跑这条

```
git clone https://github.com/Huanshere/VideoLingo.git && cd VideoLingo
uv run start.py
```

```
docker build -t videolingo .
docker run -d -p 8501:8501 --gpus all videolingo
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开源项目# #开发工具# #上手#
标签：ai-translation,dubbing,localization,开源项目,开发工具

合不合用，拿一条真实命令试一下比看十行介绍快。
