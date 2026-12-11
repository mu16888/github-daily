# rust-anything 的 MIT 与依赖，决定它能不能进生产

> rust-anything 能用的几条，都从说明里挑出来了。

一个工具值不值得装，先看它能不能给你留下点能直接用的东西。说明里给了几条能直接用的。

## 它是什么

> Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.

主要用 **Rust** 写，GitHub 上攒了 **16103** 颗星（就是收藏数），用的是 MIT 协议。仓库地址：[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)。

## 能带走的三条

- 不用 telemetry 的实现
- json / md / txt 格式支持
- MCP server 接口

## 先跑这条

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

话题：#开发工具# #开源# #效率工具#
标签：agent-skills,claude-code,cli,命令行工具,开发工具

能不能用上，试过第一步就知道，不用先把说明从头读完。
