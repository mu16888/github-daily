# rust-anything 适用边界：什么时候能用，什么时候别碰

rust-anything 在 GitHub 上给自己的简介是「Rewrite your app in Rust, piece by piece, checked against th」，16103 Star 的开源项目。仓库标签里有 命令行工具、JavaScript、MCP、Python。要不要装，先看它解决什么问题跟你对不对得上。

## 它解决什么问题

作者在仓库说明里写了做这个东西的缘由。

Coding agents made rewriting cheap. The hard part is the question after: is the Rust version the same? Same output, same errors, same edge cases.

- **Done means same behavior, not "it compiles".** `gate` passes only when every recorded case matches, and `cargo fmt`, `clippy`, `cargo test`, an `unsafe` check and a stub check pass.
- **One function at a time.** Callers keep the same API, the rest of the app stays where it is, and `disable` switches back.
- **Whole apps too.** A Rust front door sits in front of a CLI or server and sends each request to Rust or to the original, so the app works at every step.
- **Runs on your machine.** No telemetry and no account. The plan (`analyze`) needs no model and costs no tokens.
- **Checked on real code.** Prettier: 17,224 of 17,224 recorded runs byte-identical. ESLint: 10,585 of 10,585. ffmpeg's libavutil: 226,447 of 226,447 recorded calls. See [Results](#results).

## 这是个什么项目

> Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.

主要用 **Rust** 写，GitHub 上攒了 **16103** 颗星（就是收藏数），用的是 MIT 协议。
协议管的是你能不能拿去商用、改了要不要公开，用之前扫一眼。仓库地址：[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)。

## 能做什么

作者在说明里列了这些。

**What counts as done.** Behavior, not your tests. `record` runs the original on generated and given inputs and saves what each call returns, throws and prints. A port is done when `gate` passes: every recorded case matches (including error types), and fmt, clippy, `cargo test`, the `unsafe` check, the stub check and the check for recorded answers pasted into the port all pass. Error messages are ignored by default. `record --messages` compares them in every later `diff` and `gate`. Go and Swift compare messages with or without `--messages`, except for Swift traps. Your own tests run too.

**Not a proof.** Rust Anything checks that a port matches the original program on the cases it ran. [Anneal](https://github.com/google/anneal) proves Rust code against a spec, such as `unsafe` code being free of undefined behavior. A port that keeps `unsafe` can have both: when Anneal is installed, `gate` runs it and prints an `anneal` line.

## 新手装起来麻烦吗

第一次上手最容易卡在两件事。要不要自己把源码做成能跑的软件，说明里有没有现成命令。这个仓库查到的是这些。

- 写了说明文档
- 说明写得够长，不是三两句就完事
- 写了 Quick Start（快速上手）和怎么装
- 有能直接复制的安装命令
- 标了 MIT 协议，用起来有规矩
- 16103 颗星，不算冷门
- 讲了设计取舍或为什么做

## 安装教程

下面这些命令是仓库说明里现成的，复制下来就能跑。动手前顺手去仓库页面扫一眼，作者可能改过版本。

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

装不上先别急着重试。看看说明是不是改过命令，再看电脑上装没装它要的环境、版本对不对。

## 装完怎么上手

仓库说明里 Quick Start（快速上手）那部分写了这些。

Paste this into your coding agent:

```text
Install Rust Anything with npm i -g rust-anything, then run rust-anything setup. Run rust-anything go -- <slow command of this app> and finish the port until rust-anything gate passes.
```

Or install it yourself:



Or with a package manager (the `.deb` is attached to each [release](https://github.com/erkamyaman/rust-anything/releases/latest); more in [install](docs/install.md#package-managers)):

## 项目档案

| 项目 | 内容 |
| --- | --- |
| 仓库 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) |
| 收藏数 | 16103 |
| 主要用什么写 | Rust |
| 开源协议 | MIT |
| 标签 | agent-skills、claude-code、cli、code-migration、codex、ffi、golang、java |
| 创建时间 | 2026-11-16 |
| 最近更新 | 2026-12-11 |
| 数据记于 | 2026-12-11T17:13:33+00:00 |

## 动手前留意

- 项目还在改，命令隔段时间可能就不一样了。
- MIT 协议。拿去商用或者改了再发，先看条款让不让。

## 常见问题

**rust-anything 解决什么问题？**

rust-anything 在仓库简介里写的是「Rewrite your app in Rust, piece by piece, checked against th」。说明里写了缘由的，开头那段就是作者原话；没写的，就看这句简介和标签，别自己脑补。

**rust-anything 怎么安装？**

把说明里 Install 那段的命令复制下来跑一遍就行。装不上先看说明是不是改过，再看电脑上装没装它要的环境。

**rust-anything 免费吗？**

仓库标的是 MIT 协议，代码可以免费用。拿去做生意或者改了再发，先看条款让不让。

**rust-anything 适合新手吗？**

看两件事就够了。说明里有没有现成安装命令，要不要自己把源码做成软件。星星多不多跟这个没关系。


---

rust-anything 还在改，装之前记得翻一眼仓库说明。
