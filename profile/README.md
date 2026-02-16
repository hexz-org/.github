# Hexz

Seekable, deduplicated compression format built in Rust.

Hexz packs large datasets into compressed, indexed archives that support instant random access — no full decompression needed. Originally built to boot virtual machines over the network in milliseconds, now adapted for streaming ML training data directly from S3 to GPU.

## Projects

| Repository | Description |
|---|---|
| [hexz](https://github.com/hexz-org/hexz) | Core engine, CLI, Python bindings, and FUSE filesystem |
| [hexz-examples](https://github.com/hexz-org/hexz-examples) | Real-world examples for ML training, checkpoint storage, and data pipelines |
| hexz-platform | Web platform and dashboard (in development, not yet public) |

## Install

```bash
pip install hexz           # Python library
cargo install hexz-cli     # CLI tool
```

Pre-built binaries for Linux, macOS, and Windows are available on the [releases page](https://github.com/hexz-org/hexz/releases).

## Key Features

- **Seekable compression** — Random access to any byte offset without decompressing the whole file
- **Block-level deduplication** — BLAKE3 hashing + FastCDC content-defined chunking
- **Thin snapshots** — Parent-child delta storage (v2 only stores what changed from v1)
- **Streaming from S3** — Only fetches the blocks you need, with prefetch and caching
- **PyTorch integration** — Drop-in `Dataset` class with multi-worker DataLoader support
- **Cross-platform** — Linux, macOS, Windows (x86_64 and aarch64)

## Links

- [Documentation](https://hexz-org.github.io/hexz/)
- [PyPI](https://pypi.org/project/hexz/)
- [crates.io](https://crates.io/crates/hexz-cli)
