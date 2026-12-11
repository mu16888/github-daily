# 开源项目 rust-anything，主要解决哪类麻烦

> rust-anything 值不值得花时间，先看它管什么。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。值不值得花时间，先看它到底管什么。

## 它是什么

> Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.

主要用 **Rust** 写，GitHub 上攒了 **16103** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)。

| 能查到的 | 值 |
| --- | --- |
| 仓库 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) |
| 收藏数 | 16103 |
| 主要语言 | Rust |
| 协议 | MIT |
| 建库 / 最近更新 | 2026-11-16 / 2026-12-11 |

## 能带走的三条

- 不用 telemetry 的实现
- json / md / txt 格式支持
- MCP server 接口

## 先做哪一步

```
cargo install rust-anything   # or: npm install -g rust-anything
rust-anything setup           # adds it to Claude Code, Codex, Cursor, Gemini CLI and OpenCode
rust-anything doctor          # checks the runtimes your original needs, with the fix for each
```

```
brew install erkamyaman/tap/rust-anything                              # macOS, Linux
scoop bucket add erkamyaman https://github.com/erkamyaman/scoop-bucket  # Windows
scoop install erkamyaman/rust-anything
sudo apt install ./rust-anything_*_amd64.deb                           # Debian, Ubuntu
nix run github:erkamyaman/rust-anything                                # Nix
```

命令是仓库说明里现成的，动手前扫一眼项目页面，作者可能改过版本。

## 边界在哪

- MIT 协议，拿去商用或者改了再发，先看条款让不让。
- 建库 2026-11-16，最近更新 2026-12-11，项目还在改。
- 命令隔段时间可能不一样，用之前翻一眼仓库说明。

话题：#开发工具# #开源# #效率工具#
标签：agent-skills,claude-code,cli,命令行工具,开发工具

工具还在改，真要长期用，记得回头看一眼仓库。
