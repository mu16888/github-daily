# rscode 更新到 2026-12-26，旧的接入结论要重算

> rscode 能用的几条，都从说明里挑出来了。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。说明里给了几条能直接用的。

## 它是什么

> Visual Studio Code, rebuilt in Rust

主要用 **Rust** 写，GitHub 上攒了 **16214** 颗星（就是收藏数），用的是 Apache-2.0 协议。仓库地址：[rokartur/rscode](https://github.com/rokartur/rscode)。

## 能带走的三条

- 离线可用
- 16214 Star

## 先跑这条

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

话题：#开发工具# #开源# #效率工具#
标签：开发工具,开源,效率工具

工具还在改，真要长期用，记得回头看一眼仓库。
