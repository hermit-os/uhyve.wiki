Uhyve can provide a GDB server for the Hermit application that is being executed.

This is useful when debugging the functionality of complex applications and their interactions with Uhyve, i.e. simply analyzing hypercalls (while effectively treating the kernels themselves as "black boxes" is insufficient or too impractical).

**Limitations:**
- Only single-core applications are supported at the moment
- GDB support only exists on Linux

When passing the parameter `-s <PORT>` (or the environment variable `HERMIT_GDB_PORT=<PORT>`) to Uhyve, Uhyve enables the GDB server and delays the execution until a client connects to that server.

# GDB-CLI Example 

Execute in one terminal:

```bash
uhyve -s 6677 /path_to_the_unikernel/hello_world
```

Start GDB in another terminal:

```
> rust-gdb /path_to_the_unikernel/hello_world -ex "target remote :6677" -ex "break main"
GNU gdb (Fedora Linux) 15.2-4.fc41
Copyright (C) 2024 Free Software Foundation, Inc.
[...]
Reading symbols from tests/test-kernels/target/x86_64-unknown-hermit/debug/serial...
Remote debugging using :6677
0x0000000001d69cb8 in _start ()
Breakpoint 1 at 0x1c529c0
(gdb) c
Continuing.

Breakpoint 1, 0x0000000001c529c0 in main ()
(gdb) bt
#0  0x0000000001c529c0 in main ()
#1  0x0000000001eaeeab in std::sys::pal::hermit::runtime_entry (argc=1, argv=0x2218d00, env=0x0) at src/sys/pal/hermit/mod.rs:104
#2  0x0000000001c707ff in hermit::initd (_arg=0) at src/lib.rs:161
#3  0x0000000001e84c0e in hermit::arch::x86_64::kernel::scheduler::task_entry (func=0x1c70560 <hermit::initd>, arg=0) at src/arch/x86_64/kernel/scheduler.rs:336
#4  0x0000000000000000 in ?? ()

```

# Manual (GDB)

After running `uhyve -s 6677 data/x86_64/hello_c`, it is possible to open an instance of `gdb` and run `target remote :6677` locally to connect to GDB.

However, without having loaded the symbols of the file, this approach is not really useful so far:

![Screenshot of gdb with ?? indicating a lack of symbols](https://github.com/user-attachments/assets/d5274660-cf6a-4fac-9414-28edfccc37ac)

We can load the symbols directly from the ELF file itself using the ELF file itself:

```sh
readelf -WS hello_c | grep .text | awk '{ print "0x"$5 }'
```

... which, in this case, should be `0x0000000000800180`.

![Screenshot of the command and the output listed above](https://github.com/user-attachments/assets/c887e83a-0f60-4113-a00a-924b02934a32)

Before connecting to the remote GDB target, we can use `add-symbol-file hello_c 0x0000000000800180`:

![image](https://github.com/user-attachments/assets/a30f3199-dcdb-413d-b847-bd81b99b3421)

Now, we should be able to use `gdb` as-is:

![image](https://github.com/user-attachments/assets/b89ef176-90cc-430b-8b95-ab1e30b4c08d)

This approach is hacky; but you might be able to automate this as part of your workflow. It might turn a bit more complicated as soon as ASLR in relocatable binaries get involved (which can be disabled using `--no-aslr`).

(This section was inspired by [this StackOverflow answer][so-answer].)

[so-answer]: https://stackoverflow.com/questions/20380204/how-to-load-multiple-symbol-files-in-gdb

## With ASLR

Say that `rusty_demo`'s `.text` section starts in `0x2109c0`. When using ASLR, we can't use `rusty_demo`'s symbols as-is, because the actual symbols are offset by a randomly generated address.

For instance, if our guest address ("offset") is `0x00000000cc400000`, but a symbol is present in `0x38a868`, the guest address of that said symbol will be `0x00000000cc78a868`. However, `add-symbol-file rusty_demo 0x2109c0` will not result in our symbols being shown as-is; GDB needs to be made aware of the offset as well.

To fix this, we can run `add-symbol-file rusty_demo 0x00000000cc400000+0x2109c0`.

![image](https://github.com/user-attachments/assets/a6077772-8db8-4e6f-84a7-b80a18c69e7c)

# Visual Studio Code / VSCodium / Eclipse Theia

In principle, every gdb-capable IDE should be able to debug Hermit applications.

The repository [hermit-rs](https://github.com/hermit-os/hermit-rs) provides [an example configuration](https://github.com/hermit-os/hermit-rs/tree/master/.vscode) for [Visual Studio Code](https://code.visualstudio.com/), [VSCodium](https://vscodium.com/) or derivatives of [Eclipse Theia](https://theia-ide.org/).

![Screenshot of Visual Studio Code on macOS debugging the rusty_demo app](https://media.githubusercontent.com/media/hermit-os/uhyve/a91677d9f25c1f5da7eb811fab2bbb6e8a4d2dbf/img/vs_code.png)

## Example: `launch.json`-oriented setup

This section describes a rough outline on how to prepare a debugging environment in Visual Studio Code or derivatives of the [Code - OSS](https://github.com/microsoft/vscode) version. For convenience and simplicity, this section will simply refer to all derivatives as "VS Code".

Our goal is to prepare two workspaces:
- a workspace for **Uhyve**
- a workspace for [**tests**](https://github.com/hermit-os/uhyve/tree/main/tests)), the underlying `test-kernels`, as well as the Hermit kernel that these kernels are compiled against.

Our goal is to have the ability of setting breakpoints in both projects, so as to be able to analyze how Hermit and Uhyve interact with each other (instead of treating the Hermit kernel as a "black box"). Such a setup is particularly useful for analyzing Uhyve's host filesystem access layer, which Hermit supports [using a built-in driver](https://github.com/hermit-os/kernel/blob/main/src/fs/uhyve.rs).

> [!WARNING]
> This guide assumes that your Rust toolchain is managed by [rustup](https://rustup.rs/) and applies to `x86_64`.

> [!WARNING]
> This guide might come across as "hacky" to some, but it is intended to serve as a starting point. You might have to make several adjustments to get this setup to work.

### Uhyve: Environment Preparation

#### `tasks.json`

Assuming that you have opened Uhyve's working directory in VS Code and that there is a `.vscode` directory present, add the following file to the `.vscode` directory:

`.vscode/tasks.json`:
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "cargo build",
            "type": "shell",
            "command": "cargo build"
        },
        {
            "label": "cargo build tests",
            "type": "shell",
            "command": "HERMIT_LOG_LEVEL_FILTER=Trace cargo test --no-run"
        }
    ]
}
```

> [!NOTE]
> `cargo test --no-run` builds the test kernels and the test binaries.
>
> Under certain circumstances, this can be a faster way of building the test kernels than running `cd tests/test-kernels` and `cargo build -Zbuild-std=std,panic_abort --target=x86_64-unknown-hermit`.

#### `launch.json`

In `.vscode/launch.json`, enter a configuration that looks like this:

`.vscode/launch.json`:
```json
        {
            "name": "Debug create_file",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceFolder}/target/debug/uhyve",
            "cwd": "${workspaceFolder}",
            "args": ["tests/test-kernels/target/x86_64-unknown-hermit/debug/create_file"],
            "preLaunchTask": "cargo build",
            "env": {
                "HERMIT_GDB_PORT": "6677"
            }
        },
    // Rest of configurations.json intentionally omitted.
```

Adjust the location of the `test-kernel` as necessary.

In the section above, we introduced a task that builds Uhyve. This task will be used every time we attempt to debug Uhyve.

> [!NOTE]
> After the `create_file` kernel is built, this configuration will then execute the equivalent of:
> `cargo run -- -s 6677 ./tests/test-kernels/target/x86_64-unknown-hermit/debug/create_file`
>
> `-s 6677` opens a GDB port and waits for a remote GDB connection.

### `test-kernels` and Hermit: Environment Preparation

["Setting up a development environment"](/hermit-os/uhyve/wiki/Setting-up-a-development-environment#cloning-hermit-repositories) explains the importance of the [`hermit-rs`](https://github.com/hermit-os/hermit-rs) repository, and that it can be downloaded together with a copy of the Hermit [`kernel`](https://github.com/hermit-os/kernel).

We assume that you have followed the steps described in that entry, and, for the purpose of this guide, we will assume that the following two directories are present on your system:
- `/home/user/ACS/uhyve`
- `/home/user/ACS/hermit-rs` (which, in turn, should contain `/home/user/ACS/hermit-rs/kernel`)

#### Workspace for `test-kernels`

- Open a new instance of VS Code, then open the folder: `/home/user/ACS/uhyve/tests`
- Create a `.vscode` folder with the following contents:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "gdb",
            "request": "attach",
            "name": "Attach to serial",
            "executable": "${workspaceRoot}/test-kernels/target/x86_64-unknown-hermit/debug/serial",
            "target": "localhost:6677",
            "remote": true,
            "cwd": "${workspaceRoot}",
            "debugger_args": ["-iex", "set remotetimeout 10"],
            // "gdbpath": "/usr/bin/gdb"
            // Here: The rustup-provided wrapper is used.
            "gdbpath": "/home/user/.cargo/bin/rust-gdb"
          },
          {
            "name": "create_file lldb",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceRoot}/test-kernels/target/x86_64-unknown-hermit/debug/create_file",
            "processCreateCommands": ["gdb-remote localhost:6677", "continue"],
          },
    ]
}
```

#### Compiling `test-kernels` against a local `kernel` copy

Open [`Cargo.toml` in `tests/test-kernels` and find the lines that look like this](https://github.com/hermit-os/uhyve/blob/5c8b1a0b51174f6ce9e93f4a9a3b925f355d8c65/tests/test-kernels/Cargo.toml#L11-L12):

```toml
[target.'cfg(target_os = "hermit")'.dependencies]
hermit = "0.11"
```

Replace them with the following:

```toml
[target.'cfg(target_os = "hermit")'.dependencies]
hermit = { path = "/home/user/ACS/hermit-rs/hermit" , default-features = false, features = ["pci", "pci-ids", "acpi", "fsgsbase", "smp", "tcp", "vsock"]}
```

Now, `test-kernels` will be built against the local copy of the kernel, instead of a published version of the kernel from [crates.io](https://crates.io).

To be able to set breakpoints in the kernel itself, click `File -> Add Folder to Workspace...`, then select the folder `/home/user/ACS/hermit-rs/kernel`. At this stage, `tests` and `kernel` should be both visible in the Explorer.

### Debugging

At this stage, you should have two open VS Code windows with two workspaces:
1. A workspace for Uhyve (`/home/user/ACS/uhyve`)
2. A second workspace for tests (`/home/user/ACS/uhyve/tests`) and the Hermit kernel (`/home/user/ACS/hermit-rs/kernel`).

You can now set breakpoints in Uhyve, Uhyve's tests and test-kernels, as well as the Hermit kernel.

- In the Uhyve window, "launch" Uhyve's GDB session. (By default, you should be able to hit `F5`.)

![Screenshot of VS Code's terminal. It says "Waiting for a GDB connection on localhost:6677".](https://github.com/user-attachments/assets/85a2cfda-9e55-4fb0-916c-158127939d0d)

- Do the same in the second window.

The second window, which launches a `gdb-remote` instance, is expected to show the following output:

![Second window's Debug Console](https://github.com/user-attachments/assets/949b30ee-d062-457d-bedd-eb71ad7d2d53)

After a GDB connection is initiated between the `gdb-remote` instance and Uhyve, the execution should proceed:

![First window's Terminal, which shows "Debugger connected from 127.0.0.1:51018" and output from the running Hermit kernel.](https://github.com/user-attachments/assets/0f13648f-2f86-4744-ac6f-243a76806a90)

> [!NOTE]
> The screenshots above refer to the kernel `write_to_same_path`, which does not exist "upstream" different from `create` shown in the example configurations above.

### Troubleshooting

The following problems are currently known:
- If you set a breakpoint in the kernel and "halt" for too long, the GDB connection will time out.
- In certain Linux distributions and container environments, `localhost` might not be resolvable. In that case, [simply go to `src/linux/mod.rs` and replace `localhost` with `127.0.0.1`](https://github.com/hermit-os/uhyve/blob/5c8b1a0b51174f6ce9e93f4a9a3b925f355d8c65/src/linux/mod.rs#L138-L141).