In order to use the library within your project you need:
+ **Target OS:** Windows (both x86 and x64)
+ **Compiler:** MSVC 2012 or greater (tested with versions 2012, 2015 and 2017)
+ **DLL:** A DLL from 7-zip (v18.05) project; to decide which DLL is the most suitable for your needs, please read [this wiki](https://github.com/rikyoz/bit7z/wiki/7z-DLLs).

The 7zip DLLs are not shipped with bit7z but they are available at [7-zip.org](http://www.7-zip.org/)

**Note**: further, you need to link your program not only with **bit7z** but also with *oleaut32* and *user32* (e.g. `-lbit7z -loleaut32 -luser32`)

**Note 2**: even if compiled with the latest version of 7-zip, **bit7z** _should_ work also with the dlls of previous versions, such as v16.04. However, it is _strongly suggested_ to use dlls with the same version.