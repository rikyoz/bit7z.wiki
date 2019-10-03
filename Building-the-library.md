## Requirements
+ **OS:** Windows
+ **Compiler:** MSVC 2012 or greater (MSVC 2010 supported until v2.x).
+ **Build Automation:** ```msbuild``` _or_ ```qmake``` (used only to maintain the project, bit7z does not depend on Qt libraries!)
+ **Third-party libraries:** 7-zip's source code (any version, e.g. v19.00) (`git submodule` or https://7-zip.org/a/7z1900-src.7z or https://github.com/rikyoz/7-Zip)

*Note:* the 7-zip's source code must be placed in the path `%PROJECT_ROOT%/lib/7zSDK/`. If you use the git repository, the source code can be downloaded as a git submodule.

*Note 2:* you should _preferably_ use the same 7-zip's source code version used to build the DLLs you are going to employ in your software.

The `lib` folder should look like this:

![](http://i.imgur.com/pgS7UHl.png)

### How to Build

In order to build this library, you can:
+ use the command line and choose _one_ of the following tools:
  + **CMake**: run the following commands
    ```batch
    mkdir build
    cd build
    cmake ../ 
    ```

  + **MSBuild**: run `msbuild bit7z.vcxproj`
  + **QMake**: run `qmake bit7z.pro` and then `nmake` (Note: bit7z does **not** depend on Qt libraries!)
+ use an IDE, by opening and building:
  + the project file `CMakeLists.txt` in any IDE supporting CMake, or
  + the project file `bit7z.vcxproj` with Visual Studio, or
  + the project file `bit7z.pro` with Qt Creator


**Note:** Automatic format dection of archives can be enabled by using the `-DBIT7Z_AUTO_FORMAT` compilation flag.

**Note 2:** Matching extraction using regexes can be enabled by using the `-DBIT7Z_REGEX_MATCHING` compilation flag.