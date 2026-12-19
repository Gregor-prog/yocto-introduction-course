# Shared Library Cross-Compilation Notes

## Toolchain and Build Summary

- **Toolchain:** Bootlin `aarch64--glibc--stable-2024.05-1` (`aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0`)
- **Cross-compile prefix:** `CROSS_COMPILE=aarch64-linux-`
- **Build command:** `CROSS_COMPILE=aarch64-linux- make clean && CROSS_COMPILE=aarch64-linux- make`

The `Makefile` uses `CROSS_COMPILE ?=` and `CC = $(CROSS_COMPILE)gcc` so the toolchain prefix is never hardcoded. `message.c` is compiled with `-fPIC -c` and linked with `-shared` to create `libmessage.so`. `main.c` is compiled separately to `main.o` and linked against the shared library using `-L. -lmessage`.

## Runtime Dynamic Loader Choice

I chose the **`LD_LIBRARY_PATH`** approach rather than embedding an `$ORIGIN` RPATH/RUNPATH.

- At build time, `-L. -lmessage` only tells the linker where to find `libmessage.so` during linking and records `NEEDED: [libmessage.so]` in `hello`. It does not embed any host filesystem path.
- `aarch64-linux-readelf -d hello` confirms there is no `RPATH` or `RUNPATH` entry baked into the executable.
- At runtime, once `hello` and `libmessage.so` are placed in the same directory on an ARM64 Linux target, the loader locates `libmessage.so` by setting `LD_LIBRARY_PATH=.` when launching the binary:
  ```bash
  LD_LIBRARY_PATH=. ./hello