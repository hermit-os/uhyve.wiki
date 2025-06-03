Uhyve makes use of [Landlock](https://landlock.io) to protect the host filesystem. Additionally, there have been experimental attempts to [implement seccomp](https://github.com/hermit-os/uhyve/issues/895).

As both security layers involve restricting the system calls that Uhyve itself is able to run, being able to gain insight in *which* system calls Uhyve attempts to run may be useful for debugging.

## Using `strace`

Here is an example on running `strace` with the Uhyve binary:

```
strace --decode-pids=comm -f cargo run -- data/x86_64/hello_c
```

`--decode-pids=comm` shows which process has issued a specific system call. This is of relevance when running `cargo test` or `cargo run` (as shown above) instead of invoking a Uhyve binary directly. `-f` stands for `--follow-forks`.

(The instructions above were derived from [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/d6ed74b5b838e77f25902146adbb6be1b8ad2c5e/docs/seccomp.md?plain=1#L4).)