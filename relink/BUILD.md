# no-area-move 0.1.0 · Relink

[逻辑入口 / Gameplay source](01_plugins/no_area_move/src/lib.rs) · [运行入口 / Runtime adapter](01_plugins/_shared/runtime_batch/runtime.c) · [双端构建 / Windows and Android build](RUNTIME.md)

使用 Rust nightly、rust-src、cargo-forge 和锁文件中的依赖。在 `01_plugins/no_area_move` 内运行 `cargo forge build --release` 生成 ARM 中间输入。按下方说明准备默认配置和桥接目录。

With Rust nightly, rust-src, cargo-forge and the locked crates, run `cargo forge build --release` in `01_plugins/no_area_move` to produce the ARM intermediate. Prepare the defaults and adapter layout below.

本目录对应当前交付的运行模块。使用随附构建脚本前先准备 [外部依赖及专用暂存目录](RUNTIME.md)。本次仅同步源码，未发布安装包，也未重新验证游戏内行为。

This directory tracks the shipped runtime module. Prepare the [required inputs and isolated build directory](RUNTIME.md) before building. This source update publishes no package and adds no new in-game verification.
