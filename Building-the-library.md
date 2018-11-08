## Requirements
+ **OS:** Windows
+ **Compiler:** MSVC 2012/2013/2015/2017
+ **Build Automation:** qmake (used only to maintain the project, bit7z does not depend on Qt libraries!)
+ **Third-party libraries:** 7-zip SDK (v18.05) (`git submodule` or http://7-zip.org/a/7z1805-src.7z or https://github.com/rikyoz/7-Zip)

*Note:* the 7-zip SDK must be placed in the path `%PROJECT_ROOT%/lib/7zSDK/`. If you use the git repository, the SDK can be  downloaded as a git submodule.

The `lib` folder should look like this:

![](http://i.imgur.com/pgS7UHl.png)

### How to Build

In order to build this library, you can choose one of the following methods:
+ opening and building the project file `bit7z.vcxproj` with Visual Studio
+ opening and building the project file `bit7z.pro` with Qt Creator
+ run `qmake bit7z.pro` and then `nmake`