# Linker Speeds

When searching for additional build speed optimizations, you'll likely come across several articles that discuss the relatively poor performance of the GNU linker (`ld`) in comparison with LLVM's linker (`lld`) or `mold`.

The very simple nature of our current web service means that very little time is spent in the linking stage, so swapping out the default `ld` linker provides no measurable improvement. As your own service grows, linking could start to take up a larger percentage of the build time, making such substitutions worth implementing.

The default linker invoked by the `cargo` -> `rustc` -> `cc` chain on `x86_64-unknown-linux-gnu` was changed in the Rust 1.90.0 release from `ld` to `lld`. The same change hasn't yet been made for the `x86_64-unknown-linux-musl` target so a bit of configuration is required to integrate a non-default linker into the build process.

## Measuring link time

In order to determine how much time is spent in the linking phase specifically, rather than in compilation or optimisation, we can ask `cargo` to emit statistics as follows:

```shell
$ RUSTFLAGS="-C link-arg=-Wl,--stats" cargo build --release --target=x86_64-unknown-linux-musl
...
   Compiling hello-world-ws v0.1.0 (/app)
warning: linker stderr: /usr/bin/ld: total time in link: 0.072134
  |
  = note: `#[warn(linker_messages)]` on by default

warning: `hello-world-ws` (bin "hello-world-ws") generated 1 warning
...
```

As you can see from the above, only about 0.07s was spent linking our small binary. Whilst there's very little room for improvement, the following section shows how to override the default linker for projects that would benefit from it.

## Using `mold`

In order to override the default linker with `mold` we need to first ensure that the `mold` binary is available to Cargo. Update the `Containerfile` by adding a couple more variables and installing `mold` into the `chef` stage of the build:

```dockerfile
{{#include mold-linker/Containerfile:7:25}}
```

> [!NOTE]
> We use the `x86_64-linux` tarball for `mold` above instead of the `x86_64-linux-musl` tarball. The linker executes on the **host** Debian container, which uses Glibc.

Now, configure `cargo` to invoke `mold` instead of the default linker. Create a new file, `.cargo/config.toml` with the following contents:

```toml
{{#include mold-linker/.cargo/config.toml}}
```

> [!NOTE]
>
> * `RUSTFLAGS` takes precedence over `.cargo/config.toml`. If you specify `RUSTFLAGS="-C link-arg=-Wl,--stats"` to get timing stats after configuring the linker via `.cargo/config.toml` as above then Cargo will silently fall back to GNU's `ld`. Passing `RUSTFLAGS="-C link-arg=-fuse-ld=mold -C link-arg=-Wl,--perf"` will invoke `mold` and print its timing breakdown.
> * `.cargo/config.toml` is copied **after** `cargo chef cook` has been run, so the `mold` linker is only invoked for linking of the final binary; build scripts that are compiled during `cargo chef cook` will still use `ld`.
> * You can verify that `mold` was used by using `readelf -p .comment /app/hello-world-ws` as the last step in the `builder` stage of the `Containerfile`. Its output will be similar to the following:
>
> ```shell
>   String dump of section '.comment':
>     [     0]  rustc version 1.101.0 (4fe83d837 2026-12-22)
>     [    2d]  GCC: (GNU) 9.4.0
>     [    3f]  mold 3.1.0 (8293c8b8f50c0fddb35cfb02ec1af445732841c0; compatible with GNU ld)
> ```
