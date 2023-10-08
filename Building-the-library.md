## 🧰 Requirements

+ **Operating System:** Windows, Linux, macOS[^1].
+ **Compiler:** MSVC 2015 or later[^2], MinGW v6.4 or later, GCC v4.9 or later, Clang 3.5 or later.
+ **Build Automation:** CMake v3.11 or later
+ **Third-party libraries:** 7-zip's source code (any version, e.g. v23.01) [^3]

[^1]: On Windows, you should link your program _also_ with _oleaut32_ (e.g., `-lbit7z -loleaut32`).<br/> On Linux and macOS, you should link your program _also_ with _dl_ (e.g., `-lbit7z -ldl`).<br/> If you are using the library via CMake, these dependencies will be linked automatically to your project.

[^2]: MSVC 2010 was supported until v2.x, MSVC 2012/2013 until v3.x.

[^3]: The source code of 7-zip is automatically downloaded when configuring/using the bit7z project via CMake; you can specify the version of 7-zip to be used for compiling bit7z by passing the option `BIT7Z_7ZIP_VERSION` to CMake (e.g., `-DBIT7Z_7ZIP_VERSION="22.01"`). Note also that before the stable v4.0.0, the 7-zip source code was configured as a submodule of bit7z's repository, so it could be automatically downloaded via `git submodule` or `git clone --recursive`.

_Note:_ the 7-zip's source code must be placed in the path `%PROJECT_ROOT%/third_party/7-zip/`.

_Note 2:_ you should _preferably_ use the same 7-zip source code version used to build the shared libraries you are going to employ in your software.

The `third_party` folder should look like this:

![Third-party Folder Structure](https://user-images.githubusercontent.com/1334291/212560794-895a7188-5cbe-4f66-9070-091401d0fc6e.png)

### ⚙️ How to Build

The library can be built using CMake:

```bash
cd <bit7z folder>
mkdir build && cd build
cmake ../ -DCMAKE_BUILD_TYPE=Release
cmake --build . -j --config Release
```

#### Available build options

+ `BIT7Z_7ZIP_VERSION`:
+ `BIT7Z_AUTO_FORMAT`: Enables the automatic format detection of input archives.
+ `BIT7Z_BUILD_TESTS`:
+ `BIT7Z_BUILD_DOCS`:
+ `BIT7Z_CUSTOM_7ZIP_PATH`:
+ `BIT7Z_DISABLE_ZIP_ASCII_PWD_CHECK`: 
+ `BIT7Z_GENERATE_PIC`:
+ `BIT7Z_REGEX_MATCHING`: Enables the support for the extraction of files matching regular expressions.
+ `BIT7Z_TESTS_FILESYSTEM`:
+ `BIT7Z_TESTS_NO_SANITIZERS`: 
+ `BIT7Z_TESTS_USE_SYSTEM_7ZIP`:
+ `BIT7Z_USE_NATIVE_STRING`: 
+ `BIT7Z_USE_STD_BYTE`:
+ `BIT7Z_VS_LIBNAME_OUTDIR_STYLE`:

##### Windows-only options

+ `BIT7Z_AUTO_PREFIX_LONG_PATHS`:
+ `BIT7Z_PATH_SANITIZATION`:  
+ `BIT7Z_USE_SYSTEM_CODEPAGE`:

##### Unix-only options

+ `BIT7Z_USE_LEGACY_IUNKNOWN`:

##### MSVC-only options

+ `BIT7Z_ANALYZE_CODE`:
+ `BIT7Z_STATIC_RUNTIME`:

##### Clang-only options

+ `BIT7Z_LINK_LIBCPP`:


