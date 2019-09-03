
## Types

|             | Name     |
|------------:|----------|
| enum | [BitCompressionLevel](#enum-bitcompressionlevel) { NONE, FASTEST, FAST, NORMAL, MAX, ULTRA } |
| enum | [BitCompressionMethod](#enum-bitcompressionmethod) { Copy, Deflate, Deflate64, BZip2, Lzma, Lzma2, Ppmd } |
| enum | [FormatFeatures](#enum-formatfeatures) { MULTIPLE_FILES, SOLID_ARCHIVE, COMPRESSION_LEVEL, ENCRYPTION, HEADER_ENCRYPTION, INMEM_COMPRESSION, MULTIPLE_METHODS } |
| enum | [BitProperty](#enum-bitproperty) { NoProperty, MainSubfile, HandlerItemIndex, Path, Name, Extension, IsDir, Size, PackSize, Attrib, CTime, ATime, MTime, Solid, Commented, Encrypted, SplitBefore, SplitAfter, DictionarySize, CRC, Type, IsAnti, Method, HostOS, FileSystem, User, Group, Block, Comment, Position, Prefix, NumSubDirs, NumSubFiles, UnpackVer, Volume, IsVolume, Offset, Links, NumBlocks, NumVolumes, TimeType, Bit64, BigEndian, Cpu, PhySize, HeadersSize, Checksum, Characts, Va, Id, ShortName, CreatorApp, SectorSize, PosixAttrib, SymLink, Error, TotalSize, FreeSpace, ClusterSize, VolumeName, LocalName, Provider, NtSecure, IsAltStream, IsAux, IsDeleted, IsTree, Sha1, Sha256, ErrorType, NumErrors, ErrorFlags, WarningFlags, Warning, NumStreams, NumAltStreams, AltStreamsSize, VirtualSize, UnpackSize, TotalPhySize, VolumeIndex, SubType, ShortComment, CodePage, IsNotArcType, PhySizeCantBeDetected, ZerosTailIsAllowed, TailSize, EmbeddedStubSize, NtReparse, HardLink, INode, StreamId, ReadOnly, OutName, CopyLink } |
| enum | [BitPropVariantType](#enum-bitpropvarianttype) { Empty, Bool, String, UInt8, UInt16, UInt32, UInt64, Int8, Int16, Int32, Int64, Filetime } |
| typedef | [TotalCallback](#typedef-totalcallback) |
| typedef | [ProgressCallback](#typedef-progresscallback) |
| typedef | [RatioCallback](#typedef-ratiocallback) |
| typedef | [FileCallback](#typedef-filecallback) |
| typedef | [PasswordCallback](#typedef-passwordcallback) |
| typedef | [FeaturesSet](#typedef-featuresset) |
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

#### enum BitCompressionMethod
| Constant | Value | Description |
|----------|-------|-------------|
| Copy | 0 |  |
| Deflate | 1 |  |
| Deflate64 | 2 |  |
| BZip2 | 3 |  |
| Lzma | 4 |  |
| Lzma2 | 5 |  |
| Ppmd | 6 |  |
<br/>

```cpp
#include "bitcompressionmethod.hpp"
```
<br/>

#### enum FormatFeatures
The FormatFeatures enum specifies the features supported by an archive file format.

| Constant | Value | Description |
|----------|-------|-------------|
| MULTIPLE_FILES | 1 << 0 | The format can compress/extract multiple files (2^0 = 0000001) |
| SOLID_ARCHIVE | 1 << 1 | The format supports solid archives (2^1 = 0000010) |
| COMPRESSION_LEVEL | 1 << 2 | The format is able to use different compression levels (2^2 = 0000100) |
| ENCRYPTION | 1 << 3 | The format supports archive encryption (2^3 = 0001000) |
| HEADER_ENCRYPTION | 1 << 4 | The format can encrypt the file names (2^4 = 0010000) |
| INMEM_COMPRESSION | 1 << 5 | The format is able to create archives in-memory (2^5 = 0100000) |
| MULTIPLE_METHODS | 1 << 6 | The format can use different compression methods (2^6 = 1000000) |
<br/>

```cpp
#include "bitformat.hpp"
```
<br/>

#### enum BitProperty
| Constant | Value | Description |
|----------|-------|-------------|
| NoProperty | 0 |  |
| MainSubfile | 1 |  |
| HandlerItemIndex | 2 |  |
| Path | 3 |  |
| Name | 4 |  |
| Extension | 5 |  |
| IsDir | 6 |  |
| Size | 7 |  |
| PackSize | 8 |  |
| Attrib | 9 |  |
| CTime | 10 |  |
| ATime | 11 |  |
| MTime | 12 |  |
| Solid | 13 |  |
| Commented | 14 |  |
| Encrypted | 15 |  |
| SplitBefore | 16 |  |
| SplitAfter | 17 |  |
| DictionarySize | 18 |  |
| CRC | 19 |  |
| Type | 20 |  |
| IsAnti | 21 |  |
| Method | 22 |  |
| HostOS | 23 |  |
| FileSystem | 24 |  |
| User | 25 |  |
| Group | 26 |  |
| Block | 27 |  |
| Comment | 28 |  |
| Position | 29 |  |
| Prefix | 30 |  |
| NumSubDirs | 31 |  |
| NumSubFiles | 32 |  |
| UnpackVer | 33 |  |
| Volume | 34 |  |
| IsVolume | 35 |  |
| Offset | 36 |  |
| Links | 37 |  |
| NumBlocks | 38 |  |
| NumVolumes | 39 |  |
| TimeType | 40 |  |
| Bit64 | 41 |  |
| BigEndian | 42 |  |
| Cpu | 43 |  |
| PhySize | 44 |  |
| HeadersSize | 45 |  |
| Checksum | 46 |  |
| Characts | 47 |  |
| Va | 48 |  |
| Id | 49 |  |
| ShortName | 50 |  |
| CreatorApp | 51 |  |
| SectorSize | 52 |  |
| PosixAttrib | 53 |  |
| SymLink | 54 |  |
| Error | 55 |  |
| TotalSize | 56 |  |
| FreeSpace | 57 |  |
| ClusterSize | 58 |  |
| VolumeName | 59 |  |
| LocalName | 60 |  |
| Provider | 61 |  |
| NtSecure | 62 |  |
| IsAltStream | 63 |  |
| IsAux | 64 |  |
| IsDeleted | 65 |  |
| IsTree | 66 |  |
| Sha1 | 67 |  |
| Sha256 | 68 |  |
| ErrorType | 69 |  |
| NumErrors | 70 |  |
| ErrorFlags | 71 |  |
| WarningFlags | 72 |  |
| Warning | 73 |  |
| NumStreams | 74 |  |
| NumAltStreams | 75 |  |
| AltStreamsSize | 76 |  |
| VirtualSize | 77 |  |
| UnpackSize | 78 |  |
| TotalPhySize | 79 |  |
| VolumeIndex | 80 |  |
| SubType | 81 |  |
| ShortComment | 82 |  |
| CodePage | 83 |  |
| IsNotArcType | 84 |  |
| PhySizeCantBeDetected | 85 |  |
| ZerosTailIsAllowed | 86 |  |
| TailSize | 87 |  |
| EmbeddedStubSize | 88 |  |
| NtReparse | 89 |  |
| HardLink | 90 |  |
| INode | 91 |  |
| StreamId | 92 |  |
| ReadOnly | 93 |  |
| OutName | 94 |  |
| CopyLink | 95 |  |
<br/>

```cpp
#include "bitpropvariant.hpp"
```
<br/>

#### enum BitPropVariantType
| Constant | Value | Description |
|----------|-------|-------------|
| Empty | 0 | Empty BitPropVariant type. |
| Bool | 1 | Boolean BitPropVariant type. |
| String | 2 | String BitPropVariant type. |
| UInt8 | 3 | 8-bit unsigned int BitPropVariant type |
| UInt16 | 4 | 16-bit unsigned int BitPropVariant type |
| UInt32 | 5 | 32-bit unsigned int BitPropVariant type |
| UInt64 | 6 | 64-bit unsigned int BitPropVariant type |
| Int8 | 7 | 8-bit signed int BitPropVariant type |
| Int16 | 8 | 16-bit signed int BitPropVariant type |
| Int32 | 9 | 32-bit signed int BitPropVariant type |
| Int64 | 10 | 64-bit signed int BitPropVariant type |
| Filetime | 11 | FILETIME BitPropVariant type. |
<br/>

```cpp
#include "bitpropvariant.hpp"
```
<br/>

#### typedef TotalCallback
Typedef for ```function< void(uint64_t total_size) >```.<br/>
A std::function whose argument is the total size of the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef ProgressCallback
Typedef for ```function< void(uint64_t progress_size) >```.<br/>
A std::function whose argument is the current processed size of the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef RatioCallback
Typedef for ```function< void(uint64_t input_size, uint64_t output_size) >```.<br/>
A std::function whose arguments are the current processed input size and the current output size of the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef FileCallback
Typedef for ```function< void(wstring filename) >```.<br/>
A std::function whose argument is the name of the file currently being processed by the ongoing operation.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef PasswordCallback
Typedef for ```function< wstring() >```.<br/>
A std::function which returns the password to be used in order to handle an archive.

```cpp
#include "bitarchivehandler.hpp"
```
<br/>

#### typedef FeaturesSet
Typedef for ```std::bitset< 7 >```.<br/>
```cpp
#include "bitformat.hpp"
```
<br/>

#### typedef byte_t
Typedef for ```unsigned char```.<br/>
A type representing a byte (equivalent to an unsigned char).

```cpp
#include "bittypes.hpp"
```
<br/>

