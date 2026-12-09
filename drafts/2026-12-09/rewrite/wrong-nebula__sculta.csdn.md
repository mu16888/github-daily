# sculta 避坑：「md / txt / json 格式支持」有前提，别只看功能

> sculta 怎么用，先看能查到的事实。

很多工具不是不好用，是一开始就被用错了地方。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server

主要用 **Rust** 写，GitHub 上攒了 **14882** 颗星（就是收藏数），用的是 GPL-3.0 协议。仓库地址：[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 收藏数 | 14882 |
| 主要语言 | Rust |
| 协议 | GPL-3.0 |
| 建库 / 最近更新 | 2026-12-02 / 2026-12-09 |

## 安装与第一步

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

## 先记这几点

- md / txt / json 格式支持
- 离线可用
- MCP server 接口

## 边界在哪

- GPL-3.0 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-12-02，最近更新 2026-12-09，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开源项目# #开发工具# #上手#
标签：3d,3mf,ai-agents,MCP,Rust

项目还在更新，命令和版本以仓库说明为准。
