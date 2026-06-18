The main namespace of the bit7z library.

## Types

|             | Name     |
|------------:|----------|
| enum class | [ArchiveStartOffset](#enum-class-archivestartoffset) { None, FileStart } |
| enum class | [BitCompressionLevel](#enum-class-bitcompressionlevel) { None, Fastest, Fast, Normal, Max, Ultra } |
| enum class | [BitCompressionMethod](#enum-class-bitcompressionmethod) { Copy, Deflate, Deflate64, BZip2, Lzma, Lzma2, Ppmd } |
| enum class | [BitError](#enum-class-biterror) { Fail, FilterNotSpecified, FormatFeatureNotSupported, IndicesNotSpecified, InvalidArchivePath, InvalidOutputBufferSize, InvalidCompressionMethod, InvalidDictionarySize, InvalidIndex, InvalidWordSize, ItemIsAFolder, ItemMarkedAsDeleted, NoMatchingItems, NoMatchingFile, NoMatchingSignature, NonEmptyOutputBuffer, NullOutputBuffer, RequestedWrongVariantType, UnsupportedOperation, UnsupportedVariantType, WrongUpdateMode, InvalidZipPassword, InvalidDirectoryPath, ItemPathOutsideOutputDirectory, ItemHasAbsolutePath, InvalidItemPath } |
| enum class | [BitFailureSource](#enum-class-bitfailuresource) { CRCError, DataAfterEnd, DataError, InvalidArchive, InvalidArgument, FormatDetectionError, HeadersError, NoSuchItem, OperationNotSupported, OperationNotPermitted, UnavailableData, UnexpectedEnd, WrongPassword } |
| enum class | [BitProperty](#enum-class-bitproperty) { NoProperty, MainSubfile, HandlerItemIndex, Path, Name, Extension, IsDir, Size, PackSize, Attrib, CTime, ATime, MTime, Solid, Commented, Encrypted, SplitBefore, SplitAfter, DictionarySize, CRC, Type, IsAnti, Method, HostOS, FileSystem, User, Group, Block, Comment, Position, Prefix, NumSubDirs, NumSubFiles, UnpackVer, Volume, IsVolume, Offset, Links, NumBlocks, NumVolumes, TimeType, Bit64, BigEndian, Cpu, PhySize, HeadersSize, Checksum, Characts, Va, Id, ShortName, CreatorApp, SectorSize, PosixAttrib, SymLink, Error, TotalSize, FreeSpace, ClusterSize, VolumeName, LocalName, Provider, NtSecure, IsAltStream, IsAux, IsDeleted, IsTree, Sha1, Sha256, ErrorType, NumErrors, ErrorFlags, WarningFlags, Warning, NumStreams, NumAltStreams, AltStreamsSize, VirtualSize, UnpackSize, TotalPhySize, VolumeIndex, SubType, ShortComment, CodePage, IsNotArcType, PhySizeCantBeDetected, ZerosTailIsAllowed, TailSize, EmbeddedStubSize, NtReparse, HardLink, INode, StreamId, ReadOnly, OutName, CopyLink } |
| enum class | [BitPropVariantType](#enum-class-bitpropvarianttype) { Empty, Bool, String, UInt8, UInt16, UInt32, UInt64, Int8, Int16, Int32, Int64, FileTime } |
| enum class | [DeletePolicy](#enum-class-deletepolicy) { ItemOnly, RecurseDirs } |
| enum class | [EncryptionScope](#enum-class-encryptionscope) { DataOnly, DataAndHeaders } |
| enum class | [FilterPolicy](#enum-class-filterpolicy) { Include, Exclude } |
| enum class | [FilterResult](#enum-class-filterresult) { ProcessItem, SkipItem, AbortOperation, Process, Skip, Abort } |
| enum class | [FolderPathPolicy](#enum-class-folderpathpolicy) { Strip, KeepName, KeepPath } |
| enum class | [FormatFeatures](#enum-class-formatfeatures) { MultipleFiles, SolidArchive, CompressionLevel, Encryption, HeaderEncryption, MultipleMethods } |
| enum class | [OverwriteMode](#enum-class-overwritemode) { None, Overwrite, Skip } |
| enum class | [SymlinkPolicy](#enum-class-symlinkpolicy) { Follow, DoNotFollow } |
| enum class | [UpdateMode](#enum-class-updatemode) { None, Append, Update, Overwrite } |
| typedef | [BitItemsVector](#typedef-bititemsvector) |
| typedef | [BufferCallback](#typedef-buffercallback) |
| typedef | [byte_t](#typedef-byte_t) |
| typedef | [FailedFile](#typedef-failedfile) |
| typedef | [FailedFiles](#typedef-failedfiles) |
| typedef | [FileCallback](#typedef-filecallback) |
| typedef | [FilterCallback](#typedef-filtercallback) |
| typedef | [FormatFeaturesType](#typedef-formatfeaturestype) |
| typedef | [IndicesArray](#typedef-indicesarray) |
| typedef | [IndicesVector](#typedef-indicesvector) |
| typedef | [is_explicitly_convertible](#typedef-is_explicitly_convertible) |
| typedef | [LegacyRenameCallback](#typedef-legacyrenamecallback) |
| typedef | [native_char](#typedef-native_char) |
| typedef | [native_string](#typedef-native_string) |
| typedef | [PasswordCallback](#typedef-passwordcallback) |
| typedef | [ProgressCallback](#typedef-progresscallback) |
| typedef | [RatioCallback](#typedef-ratiocallback) |
| typedef | [RawDataCallback](#typedef-rawdatacallback) |
| typedef | [RenameCallback](#typedef-renamecallback) |
| typedef | [sevenzip_string](#typedef-sevenzip_string) |
| typedef | [tchar](#typedef-tchar) |
| typedef | [time_type](#typedef-time_type) |
| typedef | [TotalCallback](#typedef-totalcallback) |
| typedef | [tregex](#typedef-tregex) |
| typedef | [tstring](#typedef-tstring) |
| typedef | [underlying_type_t](#typedef-underlying_type_t) |

## Types Documentation

### enum class ArchiveStartOffset

Offset from where the archive starts within the input file.

| Constant | Value | Description |
|----------|-------|-------------|
| None | 0 | Don't specify an archive start offset. For some formats, like Zip archives, this means that the whole input file will be searched for the archive's start. |
| FileStart | 1 | Check only the file start for the archive's start. |

```cpp
#include <bit7z/bitinputarchive.hpp>
```

<br/>

### enum class BitCompressionLevel

The [BitCompressionLevel](./bit7z#enum-class-BitCompressionLevel) enum represents the compression level used by 7z when creating archives.

> [!NOTE]
> It uses the same values used by [7-zip](https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm#ZipX).

| Constant | Value | Description |
|----------|-------|-------------|
| None | 0 | Copy mode (no compression). |
| Fastest | 1 | Fastest compressing. |
| Fast | 3 | Fast compressing. |
| Normal | 5 | Normal compressing. |
| Max | 7 | Maximum compressing. |
| Ultra | 9 | Ultra compressing. |

```cpp
#include <bit7z/bitcompressionlevel.hpp>
```

<br/>

### enum class BitCompressionMethod

The [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod) enum represents the compression methods used by 7z when creating archives.

| Constant | Value | Description |
|----------|-------|-------------|
| Copy | 0 |  |
| Deflate | 1 |  |
| Deflate64 | 2 |  |
| BZip2 | 3 |  |
| Lzma | 4 |  |
| Lzma2 | 5 |  |
| Ppmd | 6 |  |

```cpp
#include <bit7z/bitcompressionmethod.hpp>
```

<br/>

### enum class BitError

The [BitError](./bit7z#enum-class-BitError) enum struct values represent bit7z specific errors.

| Constant | Value | Description |
|----------|-------|-------------|
| Fail | 1 |  |
| FilterNotSpecified | 1 |  |
| FormatFeatureNotSupported | 2 |  |
| IndicesNotSpecified | 3 |  |
| InvalidArchivePath | 4 |  |
| InvalidOutputBufferSize | 5 |  |
| InvalidCompressionMethod | 6 |  |
| InvalidDictionarySize | 7 |  |
| InvalidIndex | 8 |  |
| InvalidWordSize | 9 |  |
| ItemIsAFolder | 10 |  |
| ItemMarkedAsDeleted | 11 |  |
| NoMatchingItems | 12 |  |
| NoMatchingFile | 13 |  |
| NoMatchingSignature | 14 |  |
| NonEmptyOutputBuffer | 15 |  |
| NullOutputBuffer | 16 |  |
| RequestedWrongVariantType | 17 |  |
| UnsupportedOperation | 18 |  |
| UnsupportedVariantType | 19 |  |
| WrongUpdateMode | 20 |  |
| InvalidZipPassword | 21 |  |
| InvalidDirectoryPath | 22 |  |
| ItemPathOutsideOutputDirectory | 23 |  |
| ItemHasAbsolutePath | 24 |  |
| InvalidItemPath | 25 |  |

```cpp
#include <bit7z/biterror.hpp>
```

<br/>

### enum class BitFailureSource

The [BitFailureSource](./bit7z#enum-class-BitFailureSource) enum struct values represent bit7z error conditions.

They can be used for performing queries on bit7z's `error_code`s, for the purpose of grouping, classification, or error translation.

| Constant | Value | Description |
|----------|-------|-------------|
| CRCError | 0 |  |
| DataAfterEnd | 1 |  |
| DataError | 2 |  |
| InvalidArchive | 3 |  |
| InvalidArgument | 4 |  |
| FormatDetectionError | 5 |  |
| HeadersError | 6 |  |
| NoSuchItem | 7 |  |
| OperationNotSupported | 8 |  |
| OperationNotPermitted | 9 |  |
| UnavailableData | 10 |  |
| UnexpectedEnd | 11 |  |
| WrongPassword | 12 |  |

```cpp
#include <bit7z/biterror.hpp>
```

<br/>

### enum class BitProperty

The [BitProperty](./bit7z#enum-class-BitProperty) enum represents the archive/item properties that 7-zip can read or write.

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

```cpp
#include <bit7z/bitpropvariant.hpp>
```

<br/>

### enum class BitPropVariantType

The [BitPropVariantType](./bit7z#enum-class-BitPropVariantType) enum represents the possible types that a [BitPropVariant](./BitPropVariant) can store.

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
| FileTime | 11 | FILETIME BitPropVariant type. |

```cpp
#include <bit7z/bitpropvariant.hpp>
```

<br/>

### enum class DeletePolicy

Enumeration representing how the deletion of an item from an archive should be handled.

| Constant | Value | Description |
|----------|-------|-------------|
| ItemOnly | 0 | Delete only the item itself; if it is a folder, its contents are kept. |
| RecurseDirs | 1 | Delete the item; if it is a folder, its contents are recursively deleted too. |

```cpp
#include <bit7z/bitarchiveeditor.hpp>
```

<br/>

### enum class EncryptionScope

The [EncryptionScope](./bit7z#enum-class-EncryptionScope) enum represents the scope of encryption applied when setting a password on an archive.

| Constant | Value | Description |
|----------|-------|-------------|
| DataOnly | 0 | Only the archive's file data is encrypted. |
| DataAndHeaders | 1 | Both the archive's file data and headers are encrypted (valid only for the 7z format). |

```cpp
#include <bit7z/bitabstractarchivecreator.hpp>
```

<br/>

### enum class FilterPolicy

Enumeration representing the policy according to which the archive handler should treat the items that match the pattern given by the user.

| Constant | Value | Description |
|----------|-------|-------------|
| Include | 0 | Extract/compress the items that match the pattern. |
| Exclude | 1 | Do not extract/compress the items that match the pattern. |

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### enum class FilterResult

Enumeration representing the result of applying a filter callback on an archive item.

| Constant | Value | Description |
|----------|-------|-------------|
| ProcessItem | 0 | Continue processing the item. |
| SkipItem | 1 | Skip the item (do not process it). |
| AbortOperation | 2 | Abort the whole operation. |
| Process | ProcessItem |  |
| Skip | SkipItem |  |
| Abort | AbortOperation |  |

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### enum class FolderPathPolicy

Policy controlling how a folder's path is reflected in the extracted items' paths.

| Constant | Value | Description |
|----------|-------|-------------|
| Strip | 0 | Remove the folder path from the extracted path. |
| KeepName | 1 | Preserve the folder name in the extracted path. |
| KeepPath | 2 | Preserve the full folder path in the extracted path. |

```cpp
#include <bit7z/bitinputarchive.hpp>
```

<br/>

### enum class FormatFeatures

The [FormatFeatures](./bit7z#enum-class-FormatFeatures) enum specifies the features supported by an archive file format.

| Constant | Value | Description |
|----------|-------|-------------|
| MultipleFiles | 1u << 0u | The format can compress/extract multiple files. |
| SolidArchive | 1u << 1u | The format supports solid archives. |
| CompressionLevel | 1u << 2u | The format is able to use different compression levels. |
| Encryption | 1u << 3u | The format supports archive encryption. |
| HeaderEncryption | 1u << 4u | The format can encrypt the file names. |
| MultipleMethods | 1u << 5u | The format can use different compression methods. |

```cpp
#include <bit7z/bitformat.hpp>
```

<br/>

### enum class OverwriteMode

Enumeration representing how a handler should deal when an output file already exists.

| Constant | Value | Description |
|----------|-------|-------------|
| None | 0 | The handler will throw an exception if the output file or buffer already exists. |
| Overwrite | 1 | The handler will overwrite the old file or buffer with the new one. |
| Skip | 2 | The handler will skip writing to the output file or buffer. |

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### enum class SymlinkPolicy

Enumeration representing how an input item should deal with symbolic links.

| Constant | Value | Description |
|----------|-------|-------------|
| Follow | 0 | Follow symbolic links, storing the content of the pointed-to file. |
| DoNotFollow | 1 | Do not follow symbolic links, storing the link itself. |

```cpp
#include <bit7z/bitinputitem.hpp>
```

<br/>

### enum class UpdateMode

Enumeration representing how an archive creator should deal when the output archive already exists.

| Constant | Value | Description |
|----------|-------|-------------|
| None | 0 | The creator will throw an exception (unless the OverwriteMode is not None). |
| Append | 1 | The creator will append the new items to the existing archive. |
| Update | 2 | New items whose path already exists in the archive will overwrite the old ones, other will be appended. |
| Overwrite | Update | **[Deprecated]** Deprecated since v4.0; please use the UpdateMode::Update enumerator. |

```cpp
#include <bit7z/bitabstractarchivecreator.hpp>
```

<br/>

### typedef BitItemsVector

Alias for `std::vector< BitInputItem >`.<br/>

A vector of items to be compressed into an archive.

```cpp
#include <bit7z/bititemsvector.hpp>
```

<br/>

### typedef BufferCallback

Alias for `std::function< buffer_t &(std::uint32_t, const tstring &) >`.<br/>

A function returning a reference to the buffer where to extract the item at the given index/path.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef byte_t

Alias for `unsigned char`.<br/>

A type representing a byte.

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef FailedFile

Alias for `std::pair< tstring, std::error_code >`.<br/>

An alias for a pair holding: 1) the path or identifier of a file ([tstring](./bit7z#typedef-tstring)) 2) the error that occurred when processing that file ([std::error_code](https://en.cppreference.com/w/cpp/error/error_code)).

```cpp
#include <bit7z/bitexception.hpp>
```

<br/>

### typedef FailedFiles

Alias for `std::vector< FailedFile >`.<br/>

An alias for a sequence of [FailedFile](./bit7z#typedef-FailedFile) entries.

```cpp
#include <bit7z/bitexception.hpp>
```

<br/>

### typedef FileCallback

Alias for `std::function< void(const tstring &) >`.<br/>

A function whose argument is the path, in the archive, of the file currently being processed by the ongoing operation.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef FilterCallback

Alias for `std::function< FilterResult(const BitArchiveItem &) >`.<br/>

A function returning what to do with the given archive item.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef FormatFeaturesType

Alias for `underlying_type_t< FormatFeatures >`.<br/>

The underlying integer type of the [FormatFeatures](./bit7z#enum-class-FormatFeatures) enumeration.

```cpp
#include <bit7z/bitformat.hpp>
```

<br/>

### typedef IndicesArray

Alias for `std::array< std::uint32_t, N >`.<br/>

A fixed-size array of N archive item indices.

```cpp
#include <bit7z/bitindicesview.hpp>
```

<br/>

### typedef IndicesVector

Alias for `std::vector< std::uint32_t >`.<br/>

A dynamically-sized vector of archive item indices.

```cpp
#include <bit7z/bitindicesview.hpp>
```

<br/>

### typedef is_explicitly_convertible

Alias for `std::integral_constant< bool, std::is_constructible< To, From >::value && !std::is_convertible< From, To >::value >`.<br/>

Type trait that is true if and only if From is explicitly (but not implicitly) convertible to To.

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef LegacyRenameCallback

Alias for `std::function< tstring(std::uint32_t, const tstring &) >`.<br/>

The (index, path) form of [RenameCallback](./bit7z#typedef-RenameCallback).

> [!WARNING]
> Deprecated Since v4.1; it will be removed in v4.2. Use [RenameCallback](./bit7z#typedef-RenameCallback), which receives the [BitArchiveItem](./BitArchiveItem) being extracted (its index and path are available via the item).

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef native_char

Alias for `native_string::value_type`.<br/>

The character type of the system's native string type.

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef native_string

Alias for `std::string`.<br/>

Native string type of the system.

> [!NOTE]
> On Windows, it is an alias of [`std::wstring`](https://en.cppreference.com/w/cpp/string/basic_string).

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef PasswordCallback

Alias for `std::function< tstring() >`.<br/>

A function returning the password to be used to handle an archive.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef ProgressCallback

Alias for `std::function< bool(std::uint64_t) >`.<br/>

A function whose argument is the currently processed size of the ongoing operation and returns true or false whether the operation must continue or not.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef RatioCallback

Alias for `std::function< void(std::uint64_t, std::uint64_t) >`.<br/>

A function whose arguments are the current processed input size, and the current output size of the ongoing operation.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef RawDataCallback

Alias for `std::function< bool(const byte_t *, std::size_t) >`.<br/>

A function providing the raw extracted data and its size to the user.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef RenameCallback

Alias for `std::function< tstring(const BitArchiveItem &) >`.<br/>

A function returning a new name for the item currently being extracted.

> [!NOTE]
> The callback receives the archive item being extracted and must return the path that the extracted item must have on the filesystem. Returning the item's own path leaves it unchanged; returning an empty string skips the item.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef sevenzip_string

Alias for `std::wstring`.<br/>

The string type used internally by 7-Zip.

> [!NOTE]
> 7-Zip always uses wide strings on all platforms.

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef tchar

Alias for `char`.<br/>

> [!NOTE]
> On Windows, if the `BIT7Z_USE_NATIVE_STRING` option is enabled, [`tchar`](./bit7z#typedef-tchar) is an alias of `wchar_t`.

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef time_type

Alias for `std::chrono::time_point< std::chrono::system_clock >`.<br/>

A type representing a time point measured using the system clock.

```cpp
#include <bit7z/bitpropvariant.hpp>
```

<br/>

### typedef TotalCallback

Alias for `std::function< void(std::uint64_t) >`.<br/>

A function whose argument is the total size of the ongoing operation.

```cpp
#include <bit7z/bitabstractarchivehandler.hpp>
```

<br/>

### typedef tregex

Alias for `std::basic_regex< tchar >`.<br/>

> [!NOTE]
> On Windows, if the `BIT7Z_USE_NATIVE_STRING` option is enabled, [`tregex`](./bit7z#typedef-tregex) is an alias for [std::wregex](https://en.cppreference.com/w/cpp/regex/basic_regex). Otherwise, it is an alias for [std::regex](https://en.cppreference.com/w/cpp/regex/basic_regex) (default).

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef tstring

Alias for `std::basic_string< tchar >`.<br/>

> [!NOTE]
> On Windows, if the `BIT7Z_USE_NATIVE_STRING` option is enabled, [`tstring`](./bit7z#typedef-tstring) is an alias for [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string). Otherwise, it is an alias for [std::string](https://en.cppreference.com/w/cpp/string/basic_string) (default).

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

### typedef underlying_type_t

Alias for `typename std::underlying_type< Enum >::type`.<br/>

Alias for the underlying integer type of the given enumeration type.

```cpp
#include <bit7z/bittypes.hpp>
```

<br/>

## Constants

| Type        | Name     | Description |
|------------:|----------|-------------|
| auto | bit7z::kDefaultLibrary | The default file path for the 7-zip shared library to be used by bit7z in case the user doesn't pass a path to the constructor of the Bit7zLibrary class. |
