The following instructions will describe how to set up a development environment for testing Uhyve against an upstream version of the Hermit kernel _beyond_ the example and test kernels that can be found in Uhyve's repository.

This guide assumes some familiarity with Git and basic skills with Unix shells (such as commands like `cd` or `ln`).

## Cloning Hermit repositories

Using [Git](https://git-scm.org), we will clone three repositories: [Uhyve](https://github.com/hermit-os/uhyve), [hermit-rs](https://github.com/hermit-os/hermit-rs) and [the Hermit kernel](https://github.com/hermit-os/kernel).

```sh
git clone https://github.com/hermit-os/uhyve.git
git clone https://github.com/hermit-os/hermit-rs.git
git clone https://github.com/hermit-os/kernel.git
```

### `hermit-rs` and the kernel

The `hermit-rs` contains many examples of Rust application that can be compiled into a unikernel using Hermit. Although not all of them are guaranteed to work with Uhyve, many of them do - they may be useful on top of the kernels that Uhyve ships with in binary form (under `data/x86_64`) or in its own tests (under `tests/test-kernels`). The repository is also very easy to expand and serves as a good first stepping stone, particularly if you have never compiled an application using Hermit before.

These examples expect a copy of the kernel to be present in `hermit-rs`'s repository root. `hermit-rs` ships with a [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) of the Hermit kernel, which can be initialized using `git submodule update --init --recursive` inside of the `hermit-rs` directory.

If you need to use a custom version of the kernel (because, for example, you are working on a feature that requires you to modify _both_ the kernel and Uhyve), you could also use the local copy of the kernel that you just cloned.

```sh
rm -r kernel
ln -s ../kernel/ kernel
```

It is a bit of a hack, but it gets the job done.

## Compiling kernels locally

More often than not, Hermit applications that were authored in the [Rust programming language](https://rust-lang.org) are not much more complicated than ordinary applications authored in Rust. As an example, we will demonstrate `hermit-rs`'s `hello_world` example kernel.

```rs
#[cfg(target_os = "hermit")]
use hermit as _;

fn main() {
	println!("Hello, world!");
}
```

The sole difference compared to an ordinary "Hello, World!" program authored in Rust is the Hermit macro that can be seen in the first two lines.

The Uhyve repository ships with a couple of test kernels used for [integration testing](https://en.wikipedia.org/wiki/Integration_testing) in [tests/test-kernels](https://github.com/hermit-os/uhyve/tree/main/tests/test-kernels). Although it is not required to compile them "by hand" for the tests to work (as `cargo test` takes care of everything for us), you can try compiling them using the following command:

```sh
cargo build -Zbuild-std=std,panic_abort --target x86_64-unknown-hermit
```

You should be able to run those kernels with Uhyve:

```sh
uhyve tests/test-kernels/target/x86_64-unknown-hermit/debug/create_file
uhyve tests/test-kernels/target/x86_64-unknown-hermit/debug/serial
```

[**The Cargo Book**](https://doc.rust-lang.org/cargo/) provides additional explanations on [Cargo Targets](https://doc.rust-lang.org/cargo/reference/cargo-targets.html) and [build-std](https://doc.rust-lang.org/cargo/reference/unstable.html#build-std).