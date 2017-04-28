
## Types

|             | Name     |
|------------:|----------|
| enum | [BitCompressionLevel](#enum-bitcompressionlevel) { NONE, FASTEST, FAST, NORMAL, MAX, ULTRA } |
| enum | [FormatFeatures](#enum-formatfeatures) { MULTIPLE_FILES, SOLID_ARCHIVE, COMPRESSION_LEVEL, ENCRYPTION, HEADER_ENCRYPTION, INMEM_COMPRESSION } |
| typedef | [TotalCallback](#typedef-totalcallback) |
| typedef | [ProgressCallback](#typedef-progresscallback) |
| typedef | [RatioCallback](#typedef-ratiocallback) |
| typedef | [FileCallback](#typedef-filecallback) |
| typedef | [PasswordCallback](#typedef-passwordcallback) |
| typedef | [byte_t](#typedef-byte_t) |

## Types Documentation

#### enum BitCompressionLevel
The BitCompressionLevel enum represents the compression level used by 7z when creating archives.

| Constant | Value | Description |
|----------|-------|-------------|
| NONE | 0 | Copy mode (no compression) |
| FASTEST | 1 | Fastest compressing. |
| FAST | 3 | Fast compressing. |
| NORMAL | 5 | Normal compressing. |
| MAX | 7 | Maximum compressing. |
| ULTRA | 9 | Ultra compressing. |
<br/>

```cpp
#include "bitcompressionlevel.hpp"
```
<br/>

#### enum FormatFeatures
The FormatFeatures enum specifies the features supported by an archive file format.

| Constant | Value | Description |
|----------|-------|-------------|
| MULTIPLE_FILES | 1 << 0 | The format can compress/extract multiple files (2^0 = 000001) |
| SOLID_ARCHIVE | 1 << 1 | The format supports solid archives (2^1 = 000010) |
| COMPRESSION_LEVEL | 1 << 2 | The format is able to use different compression levels (2^2 = 000100) |
| ENCRYPTION | 1 << 3 | The format supports archive encryption (2^3 = 001000) |
| HEADER_ENCRYPTION | 1 << 4 | The format can encrypt the file names (2^4 = 010000) |
| INMEM_COMPRESSION | 1 << 5 | The format is able to create archives in-memory (2^5 = 100000) |
<br/>

```cpp
#include "bitformat.hpp"
```
<br/>

#### typedef TotalCallback
A std::function whose argument is the total size of the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef ProgressCallback
A std::function whose argument is the current processed size of the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef RatioCallback
A std::function whose arguments are the current processed input size and the current output size of the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef FileCallback
A std::function whose argument is the name of the file currently being processed by the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef PasswordCallback
A std::functions which returns the password to be used in order to handle an archive.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef byte_t
A type representing a byte (equivalent to an unsigned char).

```cpp
#include "bittypes.hpp"
```
<br/>

