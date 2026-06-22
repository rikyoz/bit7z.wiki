The following table shows the features supported by each shared library from the 7-zip project.

<div align=center>

| Shared Library<br>(`.dll` or `.so`) | Compression        | Extraction         | Archive Encryption  | Header Encryption   | Archive Decryption  |
|-----------|:------------------:|:------------------:|:-------------------:|:-------------------:|:-------------------:|
| 7z    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:¹ | :heavy_check_mark:² | :heavy_check_mark:³ |
| 7za²  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  |
| 7zra² | :heavy_check_mark: | :heavy_check_mark: | :x:                 | :x:                 | :x:                 |
| 7zxa² | :x:                | :heavy_check_mark: | :x:                 | :x:                 | :heavy_check_mark:  |
| 7zxr² | :x:                | :heavy_check_mark: | :x:                 | :x:                 | :x:                 |

</div>

<sup>1</sup> Only 7z and zip formats.<br/>
<sup>2</sup> Only 7z format.<br/>
<sup>3</sup> Only 7z, zip, and rar formats.

## Building the 7-Zip Shared Libraries

This guide covers building 7-Zip's shared libraries (`7z.dll`, `7za.dll`, and friends on Windows, `7z.so` on Linux/macOS) from the official 7-Zip source. These are the libraries that bit7z dynamically opens at runtime.

> **Version:** Targets the **7-Zip 26.01** source layout. The `Bundles/` directory and `cmpl_*.mak` files shown here exist in 7-Zip **21.x and newer**; older source trees are organized differently.

---

### Contents

- [Libraries and bundles](#libraries-and-bundles)
- [Quick reference](#quick-reference)
- [Prerequisites](#prerequisites)
- [Windows](#windows)
  - [MSVC (nmake + cl.exe)](#msvc-nmake--clexe)
  - [MinGW (make + GCC)](#mingw-make--gcc)
- [Linux / macOS (make + GCC/Clang)](#linux--macos-make--gccclang)
- [Cross-compiling for Windows (from Linux)](#cross-compiling-for-windows-from-linux)

---

### Libraries and bundles

Five bundles under `CPP/7zip/Bundles/` produce a shared library:

| Bundle | Library | What's included |
|---|---|---|
| `Format7zF` | `7z.dll` / `7z.so` | **Full library**: every supported input and output format and codec. The only cross-platform bundle. |
| `Format7z` | `7za.dll` | 7z format only; compress & extract (Deflate/BZip2 are decode-only); includes AES encryption. |
| `Format7zExtract` | `7zxa.dll` | 7z format only; **extract-only**; includes AES decryption. |
| `Format7zR` | `7zra.dll` | 7z format only; compress & extract; reduced codec set (LZMA/LZMA2); **no encryption**. |
| `Format7zExtractR` | `7zxr.dll` | 7z format only; **extract-only**; reduced codec set (LZMA/LZMA2); **no encryption**. |

Naming convention: an `x` means extract-only, and an `r` suffix means reduced (LZMA/LZMA2 codecs, no crypto, i.e., the same codec set as the `7zr` standalone tool). The full library (`Format7zF`) is the usual choice for a general-purpose loader; the reduced variants exist when you want a smaller binary or to avoid bundling encryption or extra formats.

**Platform support:** every bundle has a Windows `makefile` (`nmake`). Only `Format7zF` also ships a `makefile.gcc`, so on Linux/macOS the full `7z.so` is the only library you can build out of the box; the reduced variants are Windows-only.

Throughout this guide, **`<bundle>`** is the directory of the library you picked (e.g. `Format7zF`) and **`<lib>`** is its output name (e.g. `7z` -> `7z.dll`).

---

### Quick reference

```bash
# Windows, MSVC, any bundle (x64); produces <lib>.dll in the x64\ subdir
vcvars64.bat && cd CPP\7zip\Bundles\<bundle> && nmake

# MinGW on Windows, full library; produces _o/7z.dll
cd CPP/7zip/Bundles/Format7zF && make -j -f makefile.gcc CC=gcc CXX=g++ # or mingw32-make

# Linux/macOS, full library only; produces _o/7z.so
cd CPP/7zip/Bundles/Format7zF && make -j -f makefile.gcc

# Cross-compile for Windows from Linux; produces _o/7z.dll
cd CPP/7zip/Bundles/Format7zF && \
CC=x86_64-w64-mingw32-gcc CXX=x86_64-w64-mingw32-g++ RC=x86_64-w64-mingw32-windres \
make -j -f makefile.gcc IS_MINGW=1
```

---

### Prerequisites

The single most common stumbling block is the **assembler**. 7-Zip ships performance-critical codecs (AES, CRC, LZMA match-finder) in both assembly and C. You can build *without* asm (the makefiles fall back to the C implementations) but the asm path is faster.

| Platform | Toolchain | Assembler |
|---|---|---|
| Windows (MSVC) | Visual Studio (or Windows SDK) | bundled (`ml64`/`ml`/`armasm64`, automatic) |
| Windows (MinGW) | MinGW-w64 GCC + `make`, e.g. via MSYS2 | same as Linux (asmc / UASM) |
| Linux | GCC or Clang + `make` | [Asmc](https://github.com/nidud/asmc) or [UASM](https://github.com/Terraspace/UASM) for x86/x64; GNU `as` for arm64 |
| Linux → Windows (cross) | MinGW-w64 cross toolchain + `make` (`x86_64-w64-mingw32-*`, e.g. the `mingw-w64` package) | same as Linux (asmc / UASM) |
| macOS | Clang (Xcode CLI tools) + `make` | Clang's integrated assembler (arm64) |

---

### Windows

**Most projects don't need to build the DLL on Windows.** Igor Pavlov publishes official signed binaries (x86, x64, arm64) at [7-zip.org](https://www.7-zip.org/download.html), and downloading them is the recommended way to obtain the libraries. Installing 7-Zip places the full `7z.dll` in the program folder (e.g. `C:\Program Files\7-Zip\7z.dll`); you can also just extract it from the downloaded package, and the **7-Zip Extra** archive (`7zXXXX-extra.7z`) bundles the standalone reduced DLLs (`7za.dll`, `7zxa.dll`). Build from source only when you need a version, architecture, or configuration that isn't published.

If you do need to build, two toolchains work: Microsoft's **MSVC** (via `nmake`) or **MinGW-w64 GCC** (via `makefile.gcc`).

#### MSVC (nmake + cl.exe)

Works for **any** of the five bundles.

1. Open a developer command prompt for your target architecture by running the matching `vcvars` batch file:

   | Target | vcvars script |
   |---|---|
   | x64 | `vcvars64.bat` |
   | x86 | `vcvarsamd64_x86.bat` |
   | arm64 | `vcvarsamd64_arm64.bat` |

   For example:
   ```bat
   %comspec% /k "%programfiles%\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"
   ```

2. Build the bundle you chose:

   ```bat
   cd CPP\7zip\Bundles\<bundle>
   nmake
   ```

   For example, `cd CPP\7zip\Bundles\Format7zF && nmake` builds the full `7z.dll`.

3. **Output:** `<lib>.dll` lands in the bundle's output subdirectory, named after the platform (`x64\`, `x86\`, …).

By default, 7-Zip links the CRT statically; to link it dynamically (against `msvcrt.dll`), add `MY_DYNAMIC_LINK=1` to the `nmake` command.

#### MinGW (make + GCC)

You can also build the DLL with a MinGW-w64 GCC toolchain instead of MSVC. MinGW uses 7-Zip's `makefile.gcc`, so, like the Linux/macOS build, only `Format7zF` is wired up, and you get the full **`7z.dll`**. The makefile statically links libstdc++/libgcc, so the resulting DLL has no MinGW runtime dependency.

With the toolchain on `PATH`, `makefile.gcc` auto-detects the MinGW target (it keys off the `SystemDrive` environment variable, which is always set on Windows) and emits a `.dll` instead of a `.so`:

```bash
cd CPP/7zip/Bundles/Format7zF
make -j -f makefile.gcc CC=gcc CXX=g++     # produces _o/7z.dll
```

The assembler-free C codecs are used unless you opt into `USE_ASM` (see [Prerequisites](#prerequisites)). A few toolchain notes:

- **`make` vs `mingw32-make`**: MSYS2 provides `make`; standalone MinGW-w64 distributions usually name it `mingw32-make`.
- **Pin `CC` / `CXX`**: the makefile compiles the C sources with `$(CC)`, which defaults to `cc`. MinGW toolchains don't reliably ship a `cc`, so pass `CC=gcc CXX=g++` as shown.
- **Newer GCC + `-Werror`**: GCC 14+ (e.g. MSYS2 UCRT64) can fail the build on false-positive warnings (`-Warray-bounds`, `-Wstringop-overflow`, ...) that `makefile.gcc` makes fatal via `-Werror`. Drop `-Werror` by adding `CFLAGS_WARN_WALL='-Wall -Wextra'` to the `make` command, or silence a single warning with `CXX_WARN_FLAGS=-Wno-array-bounds`.

---

### Linux / macOS (make + GCC/Clang)

Only `Format7zF` ships a `makefile.gcc`, so this builds the full **`7z.so`**.

From the bundle directory, the default recipe uses the system compiler:

```bash
cd CPP/7zip/Bundles/Format7zF
make -j -f makefile.gcc # outputs to _o/7z.so
```

For optimized builds with explicit compiler/assembler selection, use the `cmpl_*.mak` presets (invoked from the bundle dir, relative to `CPP/7zip/`):

```bash
# GCC, no assembler (C fallbacks)
make -j -f ../../cmpl_gcc.mak # outputs to b/g/7z.so

# Clang, no assembler
make -j -f ../../cmpl_clang.mak # outputs to b/c/7z.so

# x86-64 with asmc assembler
make -j -f ../../cmpl_gcc_x64.mak # outputs to b/g_x64/7z.so

# arm64 with assembler
make -j -f ../../cmpl_gcc_arm64.mak # outputs to b/g_arm64/7z.so

# arm64 on macOS
make -j -f ../../cmpl_mac_arm64.mak # outputs to b/m_arm64/7z.so
```

#### Useful make variables

```bash
make -f makefile.gcc IS_X64=1 USE_ASM=1 MY_ASM="$PWD/uasm"   # custom assembler
make -f makefile.gcc USE_JWASM=1                             # JWasm instead of Asmc
make -f makefile.gcc DISABLE_RAR=1                           # drop all RAR code
make -f makefile.gcc DISABLE_RAR_COMPRESS=1                  # drop only unRAR decompression
```

---

### Cross-compiling for Windows (from Linux)

This produces the same MinGW `7z.dll` as [the Windows MinGW build](#mingw-make--gcc), but from a Linux host; it's the Linux `makefile.gcc` build pointed at a MinGW-w64 cross toolchain.

Install the cross toolchain (e.g. the `mingw-w64` / `gcc-mingw-w64-x86-64` packages, which provide `x86_64-w64-mingw32-{gcc,g++,windres}`). Since `SystemDrive` is not set on Linux, the MinGW target is **not** auto-detected: you must force `IS_MINGW=1` and point the build at the cross tools:

```bash
cd CPP/7zip/Bundles/Format7zF
CC=x86_64-w64-mingw32-gcc CXX=x86_64-w64-mingw32-g++ RC=x86_64-w64-mingw32-windres \
make -j -f makefile.gcc IS_MINGW=1
# -> _o/7z.dll
```

Why each override is needed:

- `IS_MINGW=1`: switches the output to `.dll` and links via the `.def` file; without it the makefile builds a Linux `.so`.
- `CC` / `CXX`: selects the cross compiler (the makefile otherwise picks up the host `gcc`/`g++`).
- `RC`: the resource compiler defaults to `windres.exe`, which doesn't exist on Linux; set it to the cross `windres`.

For a 32-bit DLL, use the `i686-w64-mingw32-*` toolchain instead.