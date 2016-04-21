
## Types

|             | Name     |
|------------:|----------|
| enum | [BitCompressionLevel](#enum-bitcompressionlevel) { NONE, FASTEST, FAST, NORMAL, MAX, ULTRA } |
| enum | [FormatFeatures](#enum-formatfeatures) { MULTIPLE_FILES, SOLID_ARCHIVE, COMPRESSION_LEVEL, ENCRYPTION, HEADER_ENCRYPTION, INMEM_COMPRESSION } |
| typedef | [byte_t](#typedef-byte_t) {  } |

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

~~~~{.cpp}
#include "bitcompressionlevel.hpp"
~~~~

<br/>
#### enum FormatFeatures

The FormatFeatures enum specifies the features supported by an archive file format.

| Constant | Value | Description |
|----------|-------|-------------|
| MULTIPLE_FILES | 1 << 0 | The format can compress/extract multiple files (value: 2^0 = 1 = 000001) |
| SOLID_ARCHIVE | 1 << 1 | The format supports solid archives (value: 2^1 = 2 = 000010) |
| COMPRESSION_LEVEL | 1 << 2 | The format is able to use different compression levels (value: 2^2 = 4 = 000100) |
| ENCRYPTION | 1 << 3 | The format supports archive encryption (value: 2^3 = 8 = 001000) |
| HEADER_ENCRYPTION | 1 << 4 | The format can encrypt the file names (value: 2^4 = 16 = 010000) |
| INMEM_COMPRESSION | 1 << 5 | The format is able to create archives in-memory (value: 2^5 = 32 = 100000) |

~~~~{.cpp}
#include "bitformat.hpp"
~~~~

<br/>
#### typedef byte_t

A type representing a byte (equivalent to an unsigned char)

~~~~{.cpp}
#include "bittypes.hpp"
~~~~

<br/>
