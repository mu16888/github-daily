# rscode 的 Rust 实现，决定了哪些场景用不上

> rscode 怎么用，先看能查到的事实。

收藏比点赞多的那类内容，通常不是讲道理，是给了一份能带走的做法。怎么用、从哪一步开始，看仓库里能查到的东西。

## 它是什么

> Visual Studio Code, rebuilt in Rust

主要用 **Rust** 写，GitHub 上攒了 **16214** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[rokartur/rscode](https://github.com/rokartur/rscode)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [rokartur/rscode](https://github.com/rokartur/rscode) |
| 收藏数 | 16214 |
| 主要语言 | Rust |
| 协议 | Apache-2.0 |
| 建库 / 最近更新 | 2026-11-25 / 2026-12-26 |

## 安装与第一步

```
brew install --cask rscode
```

```
git clone --branch 1.151.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.26.0 install && npx -y pnpm@12.26.0 run compile)
cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build/build-exthost
(cd native && cargo gc build --release -p app)
native/target/release/rscode
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 能带走的三条

- 离线可用
- 16214 Star

## 边界在哪

- Apache-2.0 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-11-25，最近更新 2026-12-26，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #开源# #效率工具#
标签：开发工具,开源,效率工具

能不能用上，试过第一步就知道，不用先把说明从头读完。
