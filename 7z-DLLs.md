The following table shows the features supported by each DLL from the 7-zip source code.

|           | Compression        | Extraction         | Archive Encryption  | Header Encryption   | Archive Decryption  |
|-----------|:------------------:|:------------------:|:-------------------:|:-------------------:|:-------------------:|
| 7z.dll    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:¹ | :heavy_check_mark:² | :heavy_check_mark:³ |
| 7za.dll²  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  |
| 7zra.dll² | :heavy_check_mark: | :heavy_check_mark: | :x:                 | :x:                 | :x:                 |
| 7zxa.dll² | :x:                | :heavy_check_mark: | :x:                 | :x:                 | :heavy_check_mark:  |
| 7zxr.dll² | :x:                | :heavy_check_mark: | :x:                 | :x:                 | :x:                 |

<sup>1</sup> Only 7z and zip formats.<br/>
<sup>2</sup> Only 7z format.<br/>
<sup>3</sup> Only 7z, zip and rar formats.

## How to build the DLLs

TODO