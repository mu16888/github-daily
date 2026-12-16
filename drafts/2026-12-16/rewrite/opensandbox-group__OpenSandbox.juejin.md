# 引入 OpenSandbox 之前，先算「MCP server 接口」的维护成本

> OpenSandbox 能用的几条，都从说明里挑出来了。

改一遍和每次都改，是两回事。说明里给了几条能直接用的。

## 它是什么

> Secure, Fast, and Extensible Sandbox runtime for AI agents.

主要用 **Go** 写，GitHub 上攒了 **18473** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)。

## 前后差在哪

- MCP server 接口
- 18473 Star

## 先跑这条

```
uvx opensandbox-server@1.3.0 init-config ~/.sandbox.toml --example docker

# Start the local server. Because example.config.toml leaves server.api_key unset,
# type YES at the startup prompt (or pass OPENSANDBOX_INSECURE_SERVER=YES in
# non-interactive shells; if you set server.api_key in ~/.sandbox.toml, also
# export OPEN_SANDBOX_API_KEY=<your-api-key> for client calls).
uvx opensandbox-server@1.3.0

# Show help
# uvx opensandbox-server@1.3.0 -h
```

```
pip install opensandbox
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开发工具# #编码规范# #开源#
标签：aaif,ai,ai-agent,AI,开发工具

说明会改，动手前去仓库页面扫一眼。
