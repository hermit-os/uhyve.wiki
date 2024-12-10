# Profiling of Uhyve

## Using `perf`

```sh
> sudo perf record -g -F 12000 target/release/uhyve path/to/my/bin
> sudo perf script -i perf.data > serial.perf
```

Open `serial.perf` in [profiler.firefox.com](https://profiler.firefox.com).

Keep in mind that _both_ the kernel and Uhyve should be built in [release mode](https://doc.rust-lang.org/book/ch14-01-release-profiles.html).

## Valgrind & KCachegrind

1. Add debug info to the release profile in the `Cargo.toml`:

   ```toml
   [profile.release]
   debug = true
   ```

2. Execute Uhyve with valgrind (adapt the kernel and the arguments if necessary)

   ```sh
   > valgrind --tool=callgrind  --dump-instr=yes --collect-jumps=yes --simulate-cache=yes target/release/uhyve data/
   x86_64/hello_world
   ```

3. Investigate the run with [KCachegrind](https://kcachegrind.github.io/html/Home.html)

   ```sh
   > kcachegrind callgrind.out.123456
   ```
   (of course: adapt the filename of the callgrind-file)
