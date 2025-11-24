# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Alacritty is a fast, cross-platform, OpenGL terminal emulator written in Rust. The project is organized as a Cargo workspace with four main crates that separate concerns between the terminal emulation logic, UI rendering, and configuration handling.

## Build and Development Commands

### Building
```bash
# Standard release build
cargo build --release

# Build for specific platform (Linux/BSD only)
cargo build --release --no-default-features --features=wayland  # Wayland only
cargo build --release --no-default-features --features=x11      # X11 only

# macOS app bundle
make app                # Native architecture
make app-universal      # Universal binary (x86_64 + aarch64)
```

### Testing
```bash
# Run all tests
cargo test

# Run tests for alacritty_terminal without default features
cargo test -p alacritty_terminal --no-default-features

# Run tests with a specific Rust version (MSRV)
rustup default $(cat Cargo.toml | grep "rust-version" | sed 's/.*"\(.*\)".*/\1/')
cargo test
```

### Linting and Formatting
```bash
# Format all code (required before commits)
cargo fmt

# Run clippy on all targets
rustup component add clippy
cargo clippy --all-targets
```

### Ref Tests
Ref tests are visual regression tests for terminal rendering. To create a new ref test:
1. Build a release binary with your changes
2. Run `./target/release/alacritty --ref-test`
3. Interact with the terminal, then kill the window (not with `exit` or `^D`)
4. Copy generated files to `./alacritty_terminal/tests/ref/NEW_TEST_NAME/`
5. Enable the test by adding it to the `ref_tests!` macro in `./alacritty_terminal/tests/ref.rs`

## Architecture

### Workspace Structure

The project is a Cargo workspace with four crates that enforce separation of concerns:

**alacritty** (main binary crate)
- Entry point and application lifecycle
- OpenGL rendering (`renderer/` module)
- Display management and window handling (`display/` module)
- Input processing (`input/` module with keyboard and mouse handling)
- Event loop integration with winit (`event.rs`)
- Configuration monitoring and hot-reloading (`config/` module)
- IPC socket communication for `alacritty msg` subcommand (Unix only)
- Platform-specific code (`macos/`, Windows panic handling)

**alacritty_terminal** (terminal emulation library)
- Core terminal state machine (`term/` module)
- Grid data structure for terminal cells (`grid/` module)
- PTY management (`tty/` module with Unix/Windows backends)
- VTE parser integration for ANSI escape sequences (re-exports `vte` crate)
- Selection and vi mode (`selection.rs`, `vi_mode.rs`)
- Event loop for PTY I/O (`event_loop.rs`)
- Platform-agnostic terminal logic that can be used in other projects

**alacritty_config** (configuration abstractions)
- Generic configuration loading and parsing infrastructure
- TOML configuration support

**alacritty_config_derive** (procedural macros)
- Derive macros for configuration structures

### Key Data Flow

1. **Initialization** (`main.rs`):
   - Parse CLI options
   - Initialize logging
   - Load configuration from TOML files
   - Set up winit event loop
   - Create IPC socket (Unix)
   - Initialize the event `Processor`

2. **Event Processing** (`event.rs`):
   - `Processor` manages multiple windows and their terminal instances
   - Handles winit events (keyboard, mouse, window events)
   - Dispatches input events to `input/` handlers
   - Manages PTY I/O through `alacritty_terminal::EventLoop`
   - Coordinates display updates

3. **Terminal State** (`alacritty_terminal`):
   - `Term` maintains the grid, cursor, selection, scrollback
   - PTY writes trigger VTE parsing which updates `Term` state
   - `Grid` stores terminal cells in a circular buffer for scrollback
   - Selection and vi mode operate on grid coordinates

4. **Rendering** (`renderer/` and `display/`):
   - `Display` manages OpenGL context and rendering
   - `Renderer` draws terminal content using OpenGL shaders
   - Damage tracking optimizes redraws
   - Text rendering uses `crossfont` for font rasterization

### Important Conventions

**Platform-Specific Features:**
- X11 and Wayland support controlled by cargo features (default both enabled on Linux)
- Windows uses ConPTY backend (requires Windows 10 1809+)
- Unix platforms use traditional PTY
- macOS has special handling for locale, autofill, and app bundle

**Configuration:**
- Config files loaded from multiple paths (see README.md for locations)
- Hot-reloading supported via file system monitoring
- All config in `config.rs` must be documented in man pages (`extra/man/alacritty.5.scd`)

**Versioning:**
- Master branch tracks `-dev` versions (e.g., `0.17.0-dev`)
- Releases use dedicated branches (`v0.16`, `v0.17`, etc.)
- `alacritty_terminal` version always tracks the next release
- Bump `alacritty_terminal` version according to semver when its API changes

## Development Guidelines

### Code Style
- Rust formatting enforced by `rustfmt` with custom config in `rustfmt.toml`
- Clippy warnings enforced in CI
- All comments must be fully punctuated with trailing periods
- Follow Rust API guidelines: https://rust-lang.github.io/api-guidelines

### Minimum Supported Rust Version (MSRV)
- Current MSRV: 1.85.0 (specified in workspace `Cargo.toml`)
- Code must build with MSRV; bumping MSRV should be avoided if possible
- Check with: `cat Cargo.toml | grep "rust-version"`

### Testing Requirements
- All PRs must pass `cargo test`
- Add tests for new functionality (unit tests with `#[test]` or ref tests)
- Verify ref tests fail without the fix before adding them
- Test on MSRV before submitting

### Documentation Requirements
- Changes to `config.rs` must be documented in man pages
- User-facing changes go in `CHANGELOG.md` (use existing entries as style guide)
- `alacritty_terminal` API changes also documented in `alacritty_terminal/CHANGELOG.md`
- Code should be documented where appropriate using existing code as guidance

### Performance Considerations
- Performance-sensitive changes should be benchmarked with [vtebench](https://github.com/alacritty/vtebench)
- Use latest stable Rust for performance testing
- Latency can be measured with [typometer](https://github.com/pavelfatin/typometer) on X11/Windows/macOS

### Common Pitfall: OpenGL Bindings
- OpenGL bindings are generated at build time by `build.rs`
- Located in `mod gl` (included from `OUT_DIR`)
- Don't try to manually edit OpenGL binding code

### IPC and Message Passing
- Unix platforms support `alacritty msg` subcommand for IPC
- Messages sent via Unix domain socket
- Socket path created during startup if `ipc_socket` enabled in config
- Message types defined in `cli.rs` and `ipc.rs`

### Drop Order Considerations
- ConPTY backend on Windows requires careful drop ordering
- `Processor` must be dropped before `FreeConsole()` to avoid deadlock
- See comments in `main.rs` around line 215 for details
- Be cautious when refactoring ownership of PTY-related structures
