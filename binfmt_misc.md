`binfmt_misc` is a [Linux kernel feature] that lets users invoke files directly.

Assuming that a Uhyve executable can be found on the path `/home/user/ACS/uhyve/target/release/uhyve`, it is possible instruct your kernel to run Hermit images using your build of Uhyve directly by running the following:

```sh
sudo -c sh 'echo ":hermit:M:7:\\xff::/home/user/ACS/uhyve/target/release/uhyve:" > /proc/sys/fs/binfmt_misc/register'
```

> [!NOTE]
> *The command above was derived from Hermit's predecessor, the C-based [HermitCore documentation]. Some inaccuracies may be present.* 

[HermitCore documentation]: https://github.com/hermit-os/libhermit?tab=readme-ov-file#starting-applications-with-the-proxy-tool
[Linux kernel feature]: https://www.kernel.org/doc/html/latest/admin-guide/binfmt-misc.html

Afterwards, you should be able to invoke binaries such as `./data/x86_64/rusty_demo` directly.

![Screenshot of rusty_demo kernel running by simply entering ./data/x86_64/rusty_demo in the kernel](https://github.com/user-attachments/assets/ac211d1c-ba78-46b5-b61b-fa91995ab548)

It is possible to use both environment variables and Uhyve's CLI parameters.

![Attempting to run ./data/x86_64/hello_world with the environment variable HERMIT_GDB_PORT, which works, and then trying again together with the CLI parameter --cpu-count 4, which returns an error. gdbstub is only supported with one CPU. This shows that Uhyve parses both environment variables and CLI parameters](https://github.com/user-attachments/assets/54ba3235-f5c9-45b8-97d6-bb4539f6049c)