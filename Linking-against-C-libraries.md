There are roughly two options:

1. Use guidance (`use_crates`) to map well-known C symbols to corresponding `-sys` crates.
    - This can work for code using common/core libraries like zlib. Each `-sys` crate to be supported requires modifications to `c2rust`.
    - As we get more experience, we might be able to make the mapping more extensible.
    - One nice advantage of this approach is that it does not require any build script modifications, just simple Cargo.toml dependencies.
2. Use `build.rs` to direct Cargo to link the native library. Cargo only links native libraries for lib targets. For bin targets, the assumption is that the bin links against the lib. Currently, however, c2rust does not put code from `main.c` (or its equivalent) into `lib.rs`. So this does not currently work.

See also:
* https://github.com/rust-lang/cargo/issues/5881
* https://github.com/rust-lang/cargo/issues/7506
* https://users.rust-lang.org/t/does-cargo-run-a-build-script-for-bin-targets-too/3946/3