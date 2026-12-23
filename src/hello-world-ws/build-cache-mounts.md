# Build Cache Mounts

As we saw in the last section, ensuring that the caches of our image layers don't get invalidated can have significant effects on the build time of the container. However, any change to an image layer, regardless of how big or small it is, will cause all of that layer to be rebuilt. This becomes increasingly frustrating as we add more and more dependencies to our app; changing the version or features of a single dependency will cause all dependencies to be rebuilt.

Docker allows for artifacts to be cached across multiple build invocations; by instructing `cargo chef cook` and `cargo build` to use that cache, they will only recompile crates that have been changed, and their downstream dependents. Most of the required changes are to the `builder` stage of our `Containerfile`:

```Dockerfile
{{#include ./build-cache-mounts/Containerfile:23:38}}
```

* `ENV CARGO_HOME=/var/cache/cargo` - instructs Cargo to use `/var/cache/cargo` for everything it downloads
* `--mount=type=cache,target=/var/cache/cargo --mount=type=cache,target=/app/target` - tells Docker to create persistent cache locations for `/var/cache/cargo` and `/app/target` and mount them for both the `cargo chef cook` and `cargo build` commands
* `cp /app/target/... /app` - the cache mounts only exist for the duration of the `RUN` steps that specify them. As such, the final `scratch` image can't see the `/app/target` directory, so we copy the artifacts we need to a non-cached location.

Finally, the `scratch` image needs a trivial change to copy the artifacts from the new location:

```Dockerfile
{{#include ./build-cache-mounts/Containerfile:40:45}}
```

We'll now confirm the caching works as expected by forcefully downgrading Axum:

```shell
$ cargo add axum@=0.8.8
    Updating crates.io index
...
Downgrading axum v0.8.9 -> v0.8.8 (available: v0.8.9)
```

Build the container:

```shell
$ time docker build -t localhost/hello-world-ws:latest .
...
[3/4] STEP 5/7: RUN --mount=type=cache,target=/var/cache/cargo     --mount=type=cache,target=/app/target     cargo chef cook --release --target=x86_64-unknown-linux-musl --recipe-path recipe.json
warning: Cargo.toml: `edition` is set on binary `hello-world-ws` which is deprecated
warning: `hello-world-ws` (manifest) generated 1 warning
 Downloading crates ...
  Downloaded axum v0.8.8
   Compiling axum v0.8.8
   Compiling hello-world-ws v0.0.1 (/app)
...
[3/4] STEP 7/7: RUN --mount=type=cache,target=/var/cache/cargo     --mount=type=cache,target=/app/target     cargo build --release --target=x86_64-unknown-linux-musl &&     cp /app/target/x86_64-unknown-linux-musl/release/hello-world-ws     /app/target/x86_64-unknown-linux-musl/release/hello-world-ws.dwp     /app
   Compiling hello-world-ws v0.1.0 (/app)
    Finished `release` profile [optimized + debuginfo] target(s) in 8.40s
...
real 0m16.939s
user 0m14.862s
sys 0m1.684s
```

Note that, as expected, only the `axum` crate and our `hello-world-ws` crate (as the only downstream dependent of `axum`) were recompiled.

The same `/app/target` cache mount also addresses the second optimization opportunity from the previous chapter. While Cargo disables intra-crate incremental compilation by default for release builds, persisting the target directory across builds means Cargo still skips recompiling unchanged internal crates whenever your project grows into a multi-crate workspace.
