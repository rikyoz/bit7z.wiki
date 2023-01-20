## 🧰 Requirements

+ **Operating System:** Windows, Linux, macOS[^1].
+ **Compiler:** MSVC 2015 or later[^2], MinGW v6.4 or later, GCC v4.9 or later, Clang 3.5 or later.
+ **Build Automation:** CMake v3.11 or later
+ **Third-party libraries:** 7-zip's source code (any version, e.g. v19.00) [^3]

[^1]: On Windows, you should link your program _also_ with _oleaut32_ (e.g., `-lbit7z -loleaut32`).<br/> On Linux and macOS, you should link your program _also_ with _dl_ (e.g., `-lbit7z -ldl`).<br/> If you are using the library via CMake, these dependencies will be linked automatically to your project.

[^2]: MSVC 2010 was supported until v2.x, MSVC 2012/2013 until v3.x.

[^3]: The 7-zip source code is configured as a submodule of bit7z's repository, so it can be automatically downloaded via `git submodule`; alternatively, you can download it on the official website (https://7-zip.org/download.html) or on the following mirror repository: https://github.com/rikyoz/7-Zip.

_Note:_ the 7-zip's source code must be placed in the path `%PROJECT_ROOT%/third_party/7-zip/`.

_Note 2:_ you should _preferably_ use the same 7-zip's source code version used to build the shared libraries you are going to employ in your software.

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

+ `-DBIT7Z_AUTO_FORMAT`: Enables the automatic format detection of input archives.
+ `-DBIT7Z_REGEX_MATCHING`: Enables the support to extraction of files matching regular expressions.
