# 什么时候不该上 SkillOpt：「离线可用」的前提先过一遍

> SkillOpt 能用的几条，都从说明里挑出来了。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。说明里给了几条能直接用的。

## 它是什么

> SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents through trajectory-driven edits, validation-gated updates, and deployable best_skill.md artifacts.

主要用 **Python** 写，GitHub 上攒了 **19922** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[microsoft/SkillOpt](https://github.com/microsoft/SkillOpt)。

## 能带走的三条

- 离线可用
- 19922 Star

## 先跑这条

```
pip install -e ".[webui]"
python -m skillopt_webui.app
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #开源# #效率工具#
标签：agent-skills,agentopt,ai-agents,开发工具,开源

工具还在改，真要长期用，记得回头看一眼仓库。
