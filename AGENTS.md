# Repository Guidelines

## Project Structure

This repository is the Rust workspace for Imaginário Craft. Application code belongs in `src/`; reusable capabilities should be organized as workspace crates under `crates/` as the integration grows. Keep the migration plan in `PLAN.md` and update it when a phase or product decision changes.

## Build and Validation

Run commands from the repository root:

```sh
cargo check                  # verify the workspace compiles
cargo fmt --check            # check Rust formatting
cargo clippy -- -D warnings  # lint and reject warnings
cargo run                    # run the current application bootstrap
```

## Rust Style

Use the pinned Rust 1.100.0 toolchain and Rust 2024 edition. Format with rustfmt (160-column maximum); use `snake_case` for modules and functions and `PascalCase` for types and traits. Workspace lints forbid unsafe code and production panic helpers. Keep product code in Rust. Do not add JavaScript, TypeScript, or webview-based application layers.

## Integration and Compatibility

Follow the phased migration in `PLAN.md`. Keep raster and vector responsibilities explicit when their document models or behavior differ. Preserve `.pcraft` and `.vectorcraft` compatibility, and add behavior-focused tests when migrating code or file handling. Avoid copying assets or code without recording and checking their provenance and license.

## Changes and Reviews

Keep changes focused and describe user-visible effects. Pull requests should state which checks ran and include screenshots for interface changes. Never commit credentials, `.env` files, or local build output.
