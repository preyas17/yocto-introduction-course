# Assignment Notes: Cross-Compiled C Program and Shared Library

## Build Setup

For this assignment I cross-compiled a small C program (`hello`) linked against a shared library (`libmessage.so`) targeting 64-bit ARM (`aarch64`).

- Toolchain: Bootlin AArch64 glibc stable (`aarch64--glibc--stable-2026.08-1`), `aarch64-linux-gcc` 15.3.0
- Cross-compile prefix: `CROSS_COMPILE=aarch64-linux-` (can be overridden in the `Makefile` if using another prefix such as `aarch64-linux-gnu-`)

With the toolchain's `bin/` directory on `PATH`, the project builds cleanly with:

```bash
export CROSS_COMPILE=aarch64-linux-
make clean && make
```

---

## Why `libmessage.so` Exists (Shared Library Overview)

Instead of compiling `main.c` and `message.c` directly into one standalone `hello` binary, the `Makefile` splits them into two files:
- `hello` (from `main.c`): calls `print_message()`, without containing its implementation.
- `libmessage.so` (from `message.c`): a shared object (`.so`) containing `print_message()`.

How it works across build time and runtime:
- **At link time:** When building `hello` with `-L. -lmessage`, the linker checks `libmessage.so` to verify `print_message` exists, then records `NEEDED: [libmessage.so]`, leaves `print_message` as `UND` (undefined), and embeds `RPATH: [$ORIGIN]` so `hello` knows to look in its own directory at runtime.
- **At runtime:** On the ARM64 target, the dynamic linker (`/lib/ld-linux-aarch64.so.1`) loads `libmessage.so` from the same folder as `hello`, resolves `print_message`, and then starts `main()`. Without `libmessage.so` alongside `hello`, the program fails to start.

Even though `print_message()` only prints one line here, this structure matters in real embedded Linux projects:
- **Independent updates:** Bug fixes or changes in `message.c` only require rebuilding and replacing `libmessage.so`, without recompiling `hello` (as long as `message.h` remains compatible).
- **Smaller footprint:** Multiple programs can share a single `.so` on disk and, because it is compiled with `-fPIC`, share its read-only `.text` pages in RAM.
- **Cross-compilation practice:** Separating the app and library exercises the full dynamic-linking setup (`-fPIC`, `-shared`, `-soname`, `$ORIGIN` `RPATH`, and `ldd` verification on target).

### Comparison: Compiling Everything Into `hello`

If I compiled `main.c` and `message.c` directly into one binary instead of using `libmessage.so`, there are two ways to do it:

1. **Single dynamically linked binary (`aarch64-linux-gcc main.c message.c -o hello`):**
   - Only `hello` needs to be copied to the target (no `libmessage.so`, no `-fPIC`, no `-soname`, and no `$ORIGIN` `RPATH`), and `print_message` lives directly inside `hello` instead of being `UND`.
   - `hello` still dynamically depends on the system `libc.so.6` (`NEEDED: [libc.so.6]`), and still cannot run on an `x86_64` host (`Exec format error`).
   - Any update to `message.c` requires recompiling/relinking `hello` (and every other binary that compiled it in).

2. **Fully static binary (`aarch64-linux-gcc -static main.c message.c -o hello`):**
   - Both `message.c` and `libc` are bundled directly inside `hello`, so there are no runtime `.so` dependencies (`statically linked`, no `/lib/ld-linux-aarch64.so.1` interpreter needed).
   - It can run even on a minimal rootfs without `/lib/libc.so.6`, at the cost of a much larger binary (compared to the `8896`-byte dynamically linked `hello`) and no automatic OS `libc` updates without recompiling.

| Build Approach | Files Deployed | Needs `libc.so.6` on Target? | Update `message.c` Without Rebuilding `hello`? |
| :--- | :--- | :--- | :--- |
| Current setup (`hello` + `libmessage.so`) | `hello` + `libmessage.so` | Yes | Yes (replace `libmessage.so`) |
| Single dynamic binary (`main.c` + `message.c`) | `hello` | Yes | No |
| Fully static binary (`-static`) | `hello` | No | No |

---

## How the `Makefile` Works

Each rule in the `Makefile` follows `target: prerequisites` with a tab-indented command. Make compares file timestamps and only rebuilds targets that are missing or older than their prerequisites.

- **Variables & cross-compiler setup:**
  - `CROSS_COMPILE ?=` uses `?=` so it only defaults to empty if `CROSS_COMPILE` is not already set in the environment. With `export CROSS_COMPILE=aarch64-linux-`, `CC := $(CROSS_COMPILE)gcc` evaluates to `aarch64-linux-gcc`; without it, it falls back to native `gcc`.
  - `CFLAGS ?= -Wall -Wextra -O2` enables compiler warnings and `-O2` optimization unless overridden.
  - `TARGET := hello` and `LIB := libmessage.so` avoid repeating output names across rules.
- **`.PHONY` and `all`:**
  - `.PHONY: all clean` tells Make that `all` and `clean` are action names rather than files on disk (so `make clean` still runs even if a file named `clean` exists).
  - Because `all: $(LIB) $(TARGET)` is the first rule, running `make` builds `libmessage.so` and then `hello`.
- **Automatic variables (`$@` and `$<`) and header dependencies:**
  - `$@` expands to the target (left of `:`), and `$<` expands to the first prerequisite (first item on the right of `:`).
  - `message.o` and `main.o` list `message.h` as a second prerequisite even though `$<` only passes the `.c` file to `gcc` (`#include "message.h"` already pulls in the header). Listing `message.h` ensures Make recompiles both object files whenever the header changes.
- **Compile and link steps:**
  - `message.o`: compiled with `-fPIC -c` so the object code is position-independent for the shared library.
  - `$(LIB)` (`libmessage.so`): linked with `-shared -Wl,-soname,$(LIB)`. `-Wl,...` passes flags through `gcc` directly to `ld`, setting the library's `SONAME` to `libmessage.so`.
  - `main.o`: compiled with `-c` into an object file.
  - `$(TARGET)` (`hello`): depends on `main.o $(LIB)` so `libmessage.so` is built first, while `$<` passes `main.o` to the linker. `-L.` adds the current directory to the library search path, `-lmessage` links `libmessage.so` (`-l<name>` resolves `lib<name>.so`), and `-Wl,-rpath,'$$ORIGIN'` embeds `$ORIGIN` as `RPATH` (`$$` escapes `$` for Make, and single quotes stop the shell from expanding `$ORIGIN`).
- **`clean`:**
  - `rm -f $(TARGET) $(LIB) main.o message.o` removes generated build artifacts without failing if some are already missing.

---

## Checkpoint Questions

### 1. Position-Independent Code (`-fPIC`)
**Which compiler option produces position-independent code, and why is it used for shared-library objects?**

`-fPIC` is passed when compiling `message.c` into `message.o`. Because a shared library can be mapped at different virtual addresses in different processes, its machine code cannot hardcode fixed absolute addresses. Compiling with `-fPIC` makes the compiler emit PC-relative addressing and route external references through the Global Offset Table (GOT), allowing the read-only `.text` pages of `libmessage.so` to be shared across processes without runtime text relocations.

### 2. Cross-Compilation vs. Host Execution
**Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?**

The build succeeds because `aarch64-linux-gcc` emits AArch64 instructions and links against the AArch64 sysroot (`libc.so.6` and `/lib/ld-linux-aarch64.so.1`). My development machine is `x86_64`, so the host CPU and kernel loader cannot execute AArch64 ELF binaries directly. Trying to run it locally fails as expected:

```text
$ ./hello
bash: line 1: ./hello: cannot execute binary file: Exec format error
```

### 3. Dynamic Linkage Inspection
- **Which `NEEDED` entry in `hello` records its dependency on the library?**
  `Shared library: [libmessage.so]` (shown in `readelf -W -d hello`).

- **Where is `print_message` undefined, and where is it defined?**
  - Undefined (`UND`) in `hello`: `.dynsym` entry `6` (`FUNC GLOBAL DEFAULT UND print_message`).
  - Defined in `libmessage.so`: `.dynsym` entry `8` (`00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message`, in section `11` `.text`).

- **Which library supplies the C output routine used by `message.c`?**
  `libc.so.6` (`(NEEDED) Shared library: [libc.so.6]` in `libmessage.so`). Even though `message.c` calls `printf("Hello from a shared library!\n")`, GCC optimizes a constant string with no format specifiers into `puts`, so `libmessage.so` imports `puts@GLIBC_2.17` (`UND` in `.dynsym`).

- **Runtime-loader choice (`$ORIGIN` vs. `LD_LIBRARY_PATH`):**
  I went with an `$ORIGIN` `RPATH` (`-Wl,-rpath,'$ORIGIN'`) rather than relying on `LD_LIBRARY_PATH`. `readelf -W -d hello` shows `Library rpath: [$ORIGIN]`, which tells the dynamic linker on the target to look in the same directory as the `hello` binary itself. That keeps deployment simple: as long as `hello` and `libmessage.so` sit in the same folder on the target, `./hello` runs without extra environment variables or hardcoded host paths.

---

## Things I Ran Into

- **Escaping `$ORIGIN` in the `Makefile`:** In GNU Make, writing `$ORIGIN` directly expands `$O` as a Make variable, and even `\$ORIGIN` gets eaten by the shell. Escaping it as `-Wl,-rpath,'$$ORIGIN'` makes Make pass literal `'$ORIGIN'` to the shell, so the linker receives `$ORIGIN`.
- **Setting `SONAME` explicitly:** Adding `-Wl,-soname,libmessage.so` when linking `libmessage.so` ensures `hello` records a clean `[libmessage.so]` dependency instead of a path.

---

## Reproducible Build and Host-Side Verification Commands

Ordered CLI commands (run inside `01-hello-shared/`) to reproduce the clean build and required host-side verification:

```bash
export PATH="/home/preyas/Downloads/iomico/toolchain/aarch64--glibc--stable-2026.08-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
"${CROSS_COMPILE}gcc" --version
make clean
make
file hello libmessage.so
"${CROSS_COMPILE}readelf" -W -d hello
"${CROSS_COMPILE}readelf" -W -d libmessage.so
"${CROSS_COMPILE}readelf" -W --dyn-syms hello
"${CROSS_COMPILE}readelf" -W --dyn-syms libmessage.so
```

*(If your toolchain `bin/` directory is already on `PATH` or uses `aarch64-linux-gnu-`, adjust the first two lines accordingly.)*

---

## Host-Side Verification Output

### `file`

```text
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

### `readelf -W -d hello` (relevant entries)

```text
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

### `readelf -W -d libmessage.so` (relevant entries)

```text
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000e (SONAME)             Library soname: [libmessage.so]
```

### `readelf -W --dyn-syms hello`

```text
Symbol table '.dynsym' contains 10 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 00000000000005d8     0 SECTION LOCAL  DEFAULT   10 .init
     2: 0000000000002000     0 SECTION LOCAL  DEFAULT   22 .data
     3: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.34 (2)
     4: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_deregisterTMCloneTable
     5: 0000000000000000     0 FUNC    WEAK   DEFAULT  UND __cxa_finalize@GLIBC_2.17 (3)
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
     7: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
     8: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND abort@GLIBC_2.17 (3)
     9: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_registerTMCloneTable
```

### `readelf -W --dyn-syms libmessage.so`

```text
Symbol table '.dynsym' contains 9 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000000000478     0 SECTION LOCAL  DEFAULT    9 .init
     2: 0000000000002000     0 SECTION LOCAL  DEFAULT   20 .data
     3: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_deregisterTMCloneTable
     4: 0000000000000000     0 FUNC    WEAK   DEFAULT  UND __cxa_finalize@GLIBC_2.17 (2)
     5: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
     7: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_registerTMCloneTable
     8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

---

## Optional: Running on ARM64 QEMU

*(Optional target execution — not required for host-side verification.)*

To test the compiled binaries on an actual AArch64 Linux environment, I started the AArch64 QEMU VM (`/home/preyas/Downloads/iomico/qemu/start.sh`), copied `hello` and `libmessage.so` over via `scp` using `ssh_config`, and ran `ldd ./hello` and `./hello` over SSH (`Linux aarch64-dev 6.8.0-151-generic`):

```bash
# On host (from /home/preyas/Downloads/iomico/qemu)
./start.sh
./ssh.sh "mkdir -p ~/hello-shared"
scp -F ssh_config \
  /home/preyas/Downloads/iomico/Lectures/yocto-introduction-course/01-hello-shared/hello \
  /home/preyas/Downloads/iomico/Lectures/yocto-introduction-course/01-hello-shared/libmessage.so \
  aarch64-dev:~/hello-shared/

# On QEMU guest via ./ssh.sh
./ssh.sh "cd ~/hello-shared && chmod +x hello && uname -a && ldd ./hello && ./hello"
```

Observed output from the QEMU guest:

```text
Linux aarch64-dev 6.8.0-151-generic #151-Ubuntu SMP PREEMPT_DYNAMIC Wed Nov 11 01:43:36 UTC 2026 aarch64 aarch64 aarch64 GNU/Linux
	linux-vdso.so.1 (0x0000eced9014e000)
	libmessage.so => /home/dev/hello-shared/./libmessage.so (0x0000eced90144000)
	libc.so.6 => /lib/aarch64-linux-gnu/libc.so.6 (0x0000eced8ff40000)
	/lib/ld-linux-aarch64.so.1 (0x0000eced90100000)
Hello from a shared library!
```

`ldd ./hello` confirms that the `$ORIGIN` RPATH resolved `libmessage.so` directly from `/home/dev/hello-shared` without setting `LD_LIBRARY_PATH`, and `./hello` printed `Hello from a shared library!`.
