# Linker Speeds

When searching for additional build speed optimizations, you'll likely come across several articles that discuss the speed of the GNU linker (`ld`) in comparison with LLVMs linker (`lld`) or `mold`.

The very simple nature of our current web service means that very little time is spent in the linking stage, so swapping out the default `ld` linker provides no measurable improvement. As your own service grows then linking could start to take up a larger percentage of the build time making such substitutions worth implementing.

The default linker invoked by `cargo` on `x86_64-unknown-linux-gnu` was changed in the Rust 1.90.0 release from `ld` to `lld`. The same change hasn't yet been made for the `x86_64-unknown-linux-musl` target so a bit of configuration is required to integrate a non-default linker into the build process.

## Measuring link time

In order to determine how much time is spent in the linking phase specfically, rather than in compilation or optimisation, we can ask `cargo` to emit statistics as follows:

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

As you can see from the above, only about 0.07s was spent linking our small binary. Whilst there's very little room for improvement, the following section shows how to override the default linker in case your projects will benefit from it.

## Using `mold`

In order to override the default linker with `mold` we need to first ensure that the `mold` binary is available to Cargo. Update the `Containerfile` by adding a couple more variables and installing `mold` into the `chef` stage of the build:

```dockerfile
{{#include mold-linker/Containerfile:7:25}}
```

Now, configure `cargo` to invoke `mold` instead of the default linker. Create a new file, `.cargo/config.toml` with the following contents:

```toml
{{#include mold-linker/.cargo/config.toml}}
```
