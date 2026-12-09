# sculta 适用边界：什么时候能用，什么时候别碰

sculta 在 GitHub 上给自己的简介是「A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde」，14882 Star 的开源项目。仓库标签里有 MCP、Rust。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

仓库说明没专门写「为什么要做这个」，能看的只有作者自己那几句话。

说明开头是这么写的。

> **A ~1.7 MB native / ~0.8 MB WASM pure-Rust headless 3D polyhedral modeling engine built for AI agents — CLI, WASM, and MCP server.**
> Sculta replaces headless Blender's 3D mesh modeling, boolean, and studio-preview workflow for AI agents with a single pure-Rust binary—trading the 953 MB desktop stack and brittle `bpy` scripting for a compact declarative pipe language (`Sculta-Pipe`), semantic edge/face selectors, strict-by-default manifold CSG booleans, transactional snapshots, and a built-in zero-GPU studio renderer.

仓库简介就一句。

> A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server

挂的标签是 3d、3mf、ai-agents、cad、gltf、mcp、rust、step，能看出它大概跟什么沾边。

## 这是个什么项目

> A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server

主要用 **Rust** 写，GitHub 上攒了 **14882** 颗星（就是收藏数），用的是 GPL-3.0 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)。

## 能做什么

作者在说明里列了这些。

- **Declarative `Sculta-Pipe` Language:** Chain primitives and ops cleanly (`box | bevel | shell | cut`) with semantic selectors (`vertical`, `top_rim`, `bottom_rim`, `outer_rim`, `top`, `sides`)—zero fragile integer vertex indices.
- **Fast, Watertight Pure-Rust Kernel:** Double-precision polyhedral mesh kernel (watertight manifold polygons/triangles), BVH-localized booleans with automatic batch chunking & fallback for multi-hole patterns, Link-Condition coplanar mesh simplification, ring-preserving bevels, shell/solidify, crease-aware Catmull-Clark subsurf, `pipe`, `loft` (`segs` 8..128), helical `thread`, `sweep`, `text3d`, and `pattern_linear`/`pattern_radial`.

## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 GPL-3.0 协议，用起来有规矩
- 14882 颗星，不算冷门
- 写明了限制或不适用场景
- 有对比或基准测试
- 讲了设计取舍或为什么做

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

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

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 收藏数 | 14882 |
| 主要用什么写 | Rust |
| 开源协议 | GPL-3.0 |
| 标签 | 3d、3mf、ai-agents、cad、gltf、mcp、rust、step |
| 创建时间 | 2026-12-02 |
| 最近更新 | 2026-12-09 |
| 数据记于 | 2026-12-09T13:47:30+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- GPL-3.0 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**sculta 解决什么问题？**

sculta 在仓库简介里写的是「A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**sculta 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**sculta 免费吗？**

仓库标的是 GPL-3.0 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**sculta 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

sculta 还在改，装之前记得翻一眼仓库说明。
