# Imaginário Craft

Imaginário Craft is a native creative application written entirely in Rust. Its goal is to bring PhotoCraft's raster image editing and VectorCraft's vector illustration into one program.

The initial product direction is a single desktop application for Windows and Linux, with Foto and Vetor workspaces. It will initially preserve the existing `.pcraft` and `.vectorcraft` document formats. The codebase will converge in phases, combining shared crates while retaining specialized photo and vector engines where their behavior differs.

The interface will follow the [Dracula theme](https://draculatheme.com/), adapted to the application's Egui theme system.

## Status

This repository is the starting point for the integration. The current binary is only a Rust workspace bootstrap; editor functionality will arrive through the staged migration described in [PLAN.md](PLAN.md).

## Requirements

- Rust 1.100.0 with `rustfmt` and `clippy` (the pinned toolchain file installs/selects these components).

## Development

```sh
cargo check
cargo fmt --check
cargo clippy -- -D warnings
cargo run
```

## License

Licensed under either [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE), at your option.
