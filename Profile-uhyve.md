# Profiling of Uhyve

## `perf`

```sh
> sudo perf record -g -F 12000 target/release/uhyve path/to/my/bin
> sudo perf script -i perf.data > serial.perf
```

open `serial.perf` in https://profiler.firefox.com/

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
