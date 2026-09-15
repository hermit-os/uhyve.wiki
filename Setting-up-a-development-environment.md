The following instructions will describe how to set up a development environment for testing Uhyve against an upstream version of the Hermit kernel _beyond_ the example and test kernels that can be found in Uhyve's repository.

This guide assumes some familiarity with Git and basic skills with Unix shells (such as commands like `cd` or `ln`).

# Cloning Hermit repositories

Using [Git](https://git-scm.org), we will clone two repositories: [Uhyve](https://github.com/hermit-os/uhyve) and [hermit-rs](https://github.com/hermit-os/hermit-rs).

```sh
git clone https://github.com/hermit-os/uhyve.git
git clone https://github.com/hermit-os/hermit-rs --recursive-submodules -j8
```

## `hermit-rs` and the kernel

The `hermit-rs` contains many examples of Rust application that can be compiled into a unikernel using Hermit. Although not all of them are guaranteed to work with Uhyve, many of them do - they may be useful on top of the kernels that Uhyve ships with in binary form (under `data/x86_64`) or in its own tests (under `tests/test-kernels`). The repository is also very easy to expand and serves as a good first stepping stone, particularly if you have never compiled an application using Hermit before.

These examples expect a copy of the kernel to be present in `hermit-rs`'s repository root. `hermit-rs` ships with a [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) of the Hermit kernel. It is fetched alongside with `hermit-rs` thanks to the `--recursive-submodules` parameter used above, but, in case you forgot to use it earlier, it can also be fetched using `git submodule update --init --recursive` inside of the `hermit-rs` directory.

In [Debugging Hermit applications with Uhyve](/hermit-os/uhyve/wiki/Debugging-Hermit-applications-with-Uhyve#compiling-test-kernels-against-a-local-kernel-copy), we outline how developers can build the repository's `test-kernels` against a locally cloned copy of the kernel.

# Compiling kernels locally

The Uhyve repository ships with a couple of test kernels used for [integration testing](https://en.wikipedia.org/wiki/Integration_testing) in [tests/test-kernels](https://github.com/hermit-os/uhyve/tree/main/tests/test-kernels).

The test kernels can be built using `cargo test --no-run` (or `cargo test`, but doing so will run the tests as well!).

Alternatively, you can try compiling them using the following command in `tests/test-kernels`:

```sh
cargo build -Zbuild-std=std,panic_abort --target x86_64-unknown-hermit
```

[**The Cargo Book**](https://doc.rust-lang.org/cargo/) provides additional explanations on [Cargo Targets](https://doc.rust-lang.org/cargo/reference/cargo-targets.html) and [build-std](https://doc.rust-lang.org/cargo/reference/unstable.html#build-std).

---

The kernels can now be run using Uhyve (built using `cargo build`):

```sh
./target/debug/uhyve tests/test-kernels/target/x86_64-unknown-hermit/debug/create_file
./target/debug/uhyve tests/test-kernels/target/x86_64-unknown-hermit/debug/serial
```

# Testing Hermit apps using `cargo run`

Instead of using `cargo build`, it is also possible to use `cargo run` directly.

```sh
cargo run -- data/x86_64/rusty_demo
cargo run -- data/x86_64/hello_world
cargo run -- data/x86_64/hello_c
```

# Updating the `test-kernels` and sample unikernels on `uhyve-interface` changes, and corresponding testing + release procedure

1. Adjust `uhyve-interface` and push to a remote tree, modify local `kernel` tree's `Cargo.toml` to use updated `uhyve-interface` version, adjust the kernel and implement all the necessary changes (to `uhyve-interface` and Uhyve itself). Some further modifications might be required to:
   - Hypercall-handling functions called by `r#continue`/creating a new function
   - Serial port
   - `src/stats.rs` (so that we can maintain statistics of how many hypercalls were called for a given run)
   - Pay attention to memory range-related changes and ASLR.

   It is standard practice to maintain backwards compatibility with older versions, primarily by "translating" 'old structs' into 'new structs'.
   Such an example can be found here: https://github.com/hermit-os/uhyve/blob/c5d573701e479e4ae1c8974bec80742ee928cff0/src/hypercall.rs#L425-L448

   If the integration tests pass, assuming that a kernel version that does not contain your `uhyve-interface`-related modifications is used, you're most likely good to go.
   Normally, Uhyve's CI pipelines should be a sufficient indicator that everything's working as it's supposed to.

2. If necessary, e.g. due to a backwards incompatible change, modify `tests/test-kernels/Cargo.toml` to use a local tree of `hermit-rs`.

3.
   ```
   cd tests/test-kernels
   HERMIT_MANIFEST_DIR=/path/to/modified/kernel cargo build -Zbuild-std=std,panic_abort --target=$(uname -m)-unknown-hermit
   ```
   Draft pull requests can use the draft `uhyve-interface` changes by [overriding dependencies](https://doc.rust-lang.org/cargo/reference/overriding-dependencies.html) (e.g. `[patch.crates-io]`).

4. Repeat the previous steps as necessary until all of Uhyve's test cases pass.

5. Build new test cases that accommodate potentially new hypercalls, confirm that they work.

6. Merge `uhyve-interface` changes to Uhyve tree, publish a new version of the crate on `crates.io`.

7. If you have submitted any draft pull requests to the `kernel` tree, remove the `override`s from `Cargo.toml` and update `Cargo.lock`.
   Your `kernel` PR should be nearly ready.

8. Confirm, again, that Uhyve's tests pass locally; such tests are not run when submitting PRs to the `kernel`.
   For good measure, confirm that this is the case on other targets as well.
   Share results on the pull request to the `kernel`.

9. Your `kernel` pull request should be ready to merge (as long as all tests pass).
   If feasible, wait for a new release after it is merged.

10. Adjust `test-kernels` to use a version of Hermit that bundles a kernel with the newly merged `uhyve-interface` modifications.

11. Build new Hermit unikernel images from the examples of the [hermit-rs repository] (`hello_world`, `rusty_demo` in the `examples` folder)
and [hermit-c repository] (`src/hello_world.c`), as described in step 3 above.
   Then, copy the resulting binaries into `data/${HERMIT_KERNEL_VERSION}/$(uname -m)`, whereas
   `HERMIT_KERNEL_VERSION="$(cargo metadata -m "$HERMIT_MANIFEST_DIR/Cargo.toml" --format-version 1 | jq -r '.workspace_members | map(select(contains("hermit-kernel@")) | split("@")[1])[0]')"`
