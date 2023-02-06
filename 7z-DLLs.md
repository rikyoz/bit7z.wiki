The following table shows the features supported by each shared library from the 7-zip project.

| Shared Library<br>(`.dll` or `.so`) | Compression        | Extraction         | Archive Encryption  | Header Encryption   | Archive Decryption  |
|-----------|:------------------:|:------------------:|:-------------------:|:-------------------:|:-------------------:|
| 7z    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:¹ | :heavy_check_mark:² | :heavy_check_mark:³ |
| 7za²  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  |
| 7zra² | :heavy_check_mark: | :heavy_check_mark: | :x:                 | :x:                 | :x:                 |
| 7zxa² | :x:                | :heavy_check_mark: | :x:                 | :x:                 | :heavy_check_mark:  |
| 7zxr² | :x:                | :heavy_check_mark: | :x:                 | :x:                 | :x:                 |

<sup>1</sup> Only 7z and zip formats.<br/>
<sup>2</sup> Only 7z format.<br/>
<sup>3</sup> Only 7z, zip, and rar formats.

## How to build the DLLs

TODO