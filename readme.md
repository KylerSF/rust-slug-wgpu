# A font rendering demo using Rust, WebGPU, and the Slug Algorithm

Try the demo without cloning this repo here: https://gabdube.github.io/articles/rust_slug/rust_slug.html

## Overview

A demo showing a WebGPU implementation of the Slug algorithm, originally created by Eric Lengyel. Text preprocessing is done in Rust.

This is a demo, not a rust "crate". The code is not production ready. The preprocessing logic is in `slug.rs`, feel free to build from it.

The WebGPU renderer uses storage buffers for font data and applies half-pixel dynamic dilation for the demo’s orthographic camera.

## Demo Controls

- **Mouse drag** - Pan the view horizontally and vertically
- **Mouse wheel** - Zoom in and out
- **Left/Right arrow keys** - Cycle through loaded fonts and apply to all text
- **Drag and drop .ttf/.otf files** - Load new fonts into the demo
- **Drag and drop .txt files** - Update the displayed text content
- **Mouse interaction** - Pauses the automatic text scrolling animation

## File Structure

### Rust Source

- **`rust-slug/src/lib.rs`** - Main WASM library entry point with the `RustSlugDemo` public API for text rendering and font management.
- **`rust-slug/src/slug.rs`** - Slug algorithm implementation including glyph atlas building, curve extraction, and text string processing.
- **`rust-slug/src/base.rs`** - Base utilities and data structures (AABB, Point, color types, matrix operations).
- **`rust-slug/src/shared.rs`** - Shared message types and data structures for communication between Rust and TypeScript.
- **`local-server/src/main.rs`** - Local development server for serving the demo application during development.

### TypeScript Source

- **`rust-slug-demo/demo.ts`** - Main demo application with WebGPU renderer and user controls.
- **`rust-slug-demo/generated.ts`** - Generated TypeScript bindings for WASM message types and serialization functions.

## Running it locally

Run these commands from the repository root. To run the bundled demo, skip directly to starting the local server.

### Build the Rust WebAssembly module

Install the Rust target and the version of the wasm-bindgen CLI that matches the crate Cargo resolved. Repeat the CLI installation when the project's wasm-bindgen version changes.

```sh
rustup target add wasm32-unknown-unknown
bindgen_version=$(cargo tree -p rust-slug -i wasm-bindgen --depth 0 --target wasm32-unknown-unknown | awk '{sub(/^v/, "", $2); print $2}')
cargo install --locked wasm-bindgen-cli --version "=$bindgen_version"
```

Compile the module, generate the browser bindings and TypeScript declarations, then copy the two runtime files into the directory served by the demo. The TypeScript source imports its declarations from `rust-slug/build/`. [wasm-bindgen CLI guide](https://wasm-bindgen.github.io/wasm-bindgen/reference/cli.html)

```sh
cargo build --release -p rust-slug --target wasm32-unknown-unknown
wasm-bindgen --target web --out-dir rust-slug/build target/wasm32-unknown-unknown/release/rust_slug.wasm
cp rust-slug/build/rust_slug.js rust-slug/build/rust_slug_bg.wasm build/
```

### Build the TypeScript source

```sh
bun install
bun run build
```

Use `bun run watch` to rebuild when TypeScript files change. After generating the Rust bindings, use `bun run typecheck` to check types.

### Start the local server

```sh
cargo run --release -p local-server
```

Open [the local demo](http://localhost:8001/).

### Acknowledgements
Thanks to Eric Lengyel for creating the Slug algorithm and releasing it into the public domain.

### Sources
- https://github.com/EricLengyel/Slug
- https://terathon.com/blog/decade-slug.html
