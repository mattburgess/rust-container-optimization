# Allocation Optimization

We've spent quite a bit of time optimizing the local build pipeline. With that out of the way, it's time to concentrate on a few fundamentals of the application itself. Firstly, we'll return to these comments from back in [Static Linking](../hello-world/static-linking.md):

> The `musl` library's default memory allocator is notoriously slower than `glibc`'s under heavy multi-threaded workloads
>
> Later on in the book we'll discuss how to avoid the `musl` memory allocator's performance issues in your own applications.

Well, that time is now!

Thankfully, there are a number of highly optimized memory allocator projects available for us to choose from, so we don't need to write our own. Which one to use is very much dependent on the nature of the application:

- [mimalloc](https://github.com/microsoft/mimalloc/tree/main3/contrib/rust) - sensible default for Tokio-based web apps like ours, and for apps with small to medium object churn.
- [jemalloc](https://github.com/tikv/jemallocator/) - useful if your app handles large buffers and is likely to stay up for weeks with high memory utilization.
- [tcmalloc](https://github.com/maratik123/tcmalloc-better) - better for highly threaded (64+ cores) apps. Its aggressive memory retention can lead to surprising OOM conditions in containers with tight memory limits specified.

## Integrate mimalloc

At the time of writing, official crates for the Microsoft mimalloc Rust bindings aren't published on [crates.io](https://crates.io). Instead, Cargo can be pointed directly at the project's GitHub repository. Add the following line to `hello-world-rs`' dependencies in Cargo.toml:

```toml
[dependencies]
mimalloc = { git = "https://github.com/microsoft/mimalloc", tag = "v3.7.2", features = [
    "no_thp",
    "override",
] }
```

- `no_thp` - Disable use of Transparent Huge Pages. This is recommended for containers that use <= 2GiB memory. On a 128MiB limited container, for example, a few dozen partially filled 2 MiB huge pages can silently eat 30–50 MiB of phantom RSS causing OOMKills even when your Tokio app's actual live heap is only 40 MiB. On the opposite end of the spectrum, a 16GiB database or cache pod will see improved performance due to the 2MiB THPs reducing TLB cache misses.
- `override` - Overrides `malloc`, `free`, and associated calls in the binary; useful if your app pulls in other C dependencies; that code will use `mimalloc` instead of musl's default memory allocator.

Now configure mimalloc to be the global allocator by adding the following to the top of `src/main.rs`:

```rust,noplayground
{{#include main.allocation-optimisation.rs:2:5}}
```

Finally, update the `Containerfile` so that the compiler that's required to build `mimalloc` is available. Add the following to the `chef` stage, right after `cargo-chef` is installed:

```dockerfile
{{#include Containerfile.allocation-optimization:17:19}}
```
