# Debugging Hermit Applications with Uhyve


Uhyve can provide a GDB server for the Hermit-application executed.

Limitations:
- Only single-core applications are supported at the moment
- GDB support only exists on Linux


When the parameter `-s <PORT>` (or the env. variable `HERMIT_GDB_PORT=<PORT>`) is passed to Uhyve, Uhyve enables the GDB server and delays the execution until a client connects to that server.

## GDB-CLI Example 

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



## Visual Studio Code / VSCodium / Eclipse Theia

In principle, every gdb-capable IDE should be able to debug Hermit applications.
The repository [hermit-rs](https://github.com/hermit-os/hermit-rs) provides [an example configuration](https://github.com/hermit-os/hermit-rs/tree/master/.vscode) for [Visual Studio Code](https://code.visualstudio.com/), [VSCodium](https://vscodium.com/) or derivatives of [Eclipse Theia](https://theia-ide.org/).

![Screenshot of Visual Studio Code on macOS debugging the rusty_demo app](https://media.githubusercontent.com/media/hermit-os/uhyve/a91677d9f25c1f5da7eb811fab2bbb6e8a4d2dbf/img/vs_code.png)