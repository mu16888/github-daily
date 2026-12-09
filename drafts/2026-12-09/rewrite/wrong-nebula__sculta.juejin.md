# 引入 sculta 之前，先算「MCP server 接口」的维护成本

> sculta 能用的几条，都从说明里挑出来了。

同样的活儿换个做法，省下来的往往不是时间，是反复确认的功夫。说明里给了几条能直接用的。

## 它是什么

> A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server

主要用 **Rust** 写，GitHub 上攒了 **14882** 颗星（就是收藏数），用的是 GPL-3.0 协议。仓库地址：[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)。

## 先记这几点

- md / txt / json 格式支持
- 离线可用
- MCP server 接口

## 先跑这条

```
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

```
npm install sculta-3d          # JS/TS ESM + WASM library + CLI + MCP server
npx -y sculta-3d eval --strict --out part.glb script.sculta
npx -y -p sculta-3d sculta-mcp  # stdio MCP server
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

话题：#开源项目# #开发工具# #上手#
标签：3d,3mf,ai-agents,MCP,Rust

合不合用，拿一条真实命令试一下比看十行介绍快。
