## Requirements
+ **OS:** Windows
+ **Compiler:** MSVC 2012/2013/2015/2017
+ **Build Automation:** qmake (used only to maintain the project, bit7z does not depend on Qt libraries!)
+ **Third-party libraries:** 7-zip's source code (any version, e.g. v19.00) (`git submodule` or https://7-zip.org/a/7z1900-src.7z or https://github.com/rikyoz/7-Zip)

*Note:* the 7-zip's source code must be placed in the path `%PROJECT_ROOT%/lib/7zSDK/`. If you use the git repository, the SDK can be  downloaded as a git submodule.

*Note 2:* you should preferably use the same 7-zip's source code version used to build the DLLs you are going to employ in your software.

The `lib` folder should look like this:

![](http://i.imgur.com/pgS7UHl.png)

### How to Build

In order to build this library, you can choose one of the following methods:
+ opening and building the project file `bit7z.vcxproj` with Visual Studio
+ opening and building the project file `bit7z.pro` with Qt Creator
+ run `qmake bit7z.pro` and then `nmake`