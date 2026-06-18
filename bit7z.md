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
| Copy | 0 | No compression (the data is stored as-is). |
| Deflate | 1 | The Deflate compression method. |
| Deflate64 | 2 | The Deflate64 compression method. |
| BZip2 | 3 | The BZip2 compression method. |
| Lzma | 4 | The LZMA compression method. |
| Lzma2 | 5 | The LZMA2 compression method. |
| Ppmd | 6 | The PPMd compression method. |

```cpp
#include <bit7z/bitcompressionmethod.hpp>
```

<br/>

### enum class BitError

The [BitError](./bit7z#enum-class-BitError) enum struct values represent bit7z specific errors.

| Constant | Value | Description |
|----------|-------|-------------|
| Fail | 1 | Unspecified error. |
| FilterNotSpecified | 1 | No item filter was specified. |
| FormatFeatureNotSupported | 2 | The requested feature is not supported by the archive format. |
| IndicesNotSpecified | 3 | No item indices were specified. |
| InvalidArchivePath | 4 | Invalid archive path. |
| InvalidOutputBufferSize | 5 | Invalid output buffer size. |
| InvalidCompressionMethod | 6 | Invalid compression method for the chosen archive format. |
| InvalidDictionarySize | 7 | Invalid dictionary size for the chosen compression method. |
| InvalidIndex | 8 | Invalid item index. |
| InvalidWordSize | 9 | Invalid word size for the chosen compression method. |
| ItemIsAFolder | 10 | The item is a folder, but a file was expected. |
| ItemMarkedAsDeleted | 11 | The item is marked as deleted. |
| NoMatchingItems | 12 | No matching item was found in the archive. |
| NoMatchingFile | 13 | No matching file was found in the archive. |
| NoMatchingSignature | 14 | No known archive signature was found. |
| NonEmptyOutputBuffer | 15 | The given output buffer is not empty. |
| NullOutputBuffer | 16 | The given output buffer is null. |
| RequestedWrongVariantType | 17 | The wrong variant type was requested. |
| UnsupportedOperation | 18 | Unsupported operation. |
| UnsupportedVariantType | 19 | Unsupported variant type. |
| WrongUpdateMode | 20 | Wrong update mode. |
| InvalidZipPassword | 21 | The Zip format only supports printable ASCII characters in passwords. |
| InvalidDirectoryPath | 22 | Invalid directory path. |
| ItemPathOutsideOutputDirectory | 23 | The extracted item path would be outside the output directory. |
| ItemHasAbsolutePath | 24 | The item has an absolute path. |
| InvalidItemPath | 25 | The item has an invalid path. |

```cpp
#include <bit7z/biterror.hpp>
```

<br/>

### enum class BitFailureSource

The [BitFailureSource](./bit7z#enum-class-BitFailureSource) enum struct values represent bit7z error conditions.

They can be used for performing queries on bit7z's `error_code`s, for the purpose of grouping, classification, or error translation.

| Constant | Value | Description |
|----------|-------|-------------|
| CRCError | 0 | A CRC check failed. |
| DataAfterEnd | 1 | Some data was found after the end of the payload data. |
| DataError | 2 | A data error was encountered. |
| InvalidArchive | 3 | The input is not a valid archive. |
| InvalidArgument | 4 | An invalid argument was provided. |
| FormatDetectionError | 5 | The archive format could not be detected. |
| HeadersError | 6 | An error was encountered while reading the archive headers. |
| NoSuchItem | 7 | The requested item does not exist. |
| OperationNotSupported | 8 | The requested operation is not supported. |
| OperationNotPermitted | 9 | The requested operation is not permitted. |
| UnavailableData | 10 | The requested data is unavailable. |
| UnexpectedEnd | 11 | An unexpected end of data was reached. |
| WrongPassword | 12 | A wrong password was provided. |

```cpp
#include <bit7z/biterror.hpp>
```

<br/>

### enum class BitProperty

The [BitProperty](./bit7z#enum-class-BitProperty) enum represents the archive/item properties that 7-zip can read or write.

| Constant | Value | Description |
|----------|-------|-------------|
| NoProperty | 0 | No property (placeholder for an invalid or unset property). |
| MainSubfile | 1 | The index of the main subfile of the archive. |
| HandlerItemIndex | 2 | The internal item index used by the archive handler. |
| Path | 3 | The path of the item. |
| Name | 4 | The name of the item. |
| Extension | 5 | The file extension of the item. |
| IsDir | 6 | Whether the item is a directory. |
| Size | 7 | The uncompressed size of the item. |
| PackSize | 8 | The compressed size of the item. |
| Attrib | 9 | The attributes of the item. |
| CTime | 10 | The creation time of the item. |
| ATime | 11 | The last access time of the item. |
| MTime | 12 | The last write time of the item. |
| Solid | 13 | Whether the item uses solid compression. |
| Commented | 14 | Whether the item has a comment. |
| Encrypted | 15 | Whether the item is encrypted. |
| SplitBefore | 16 | Whether the item is continued from a previous volume. |
| SplitAfter | 17 | Whether the item is continued in the next volume. |
| DictionarySize | 18 | The dictionary size used to compress the item. |
| CRC | 19 | The CRC checksum of the item. |
| Type | 20 | The type of the item. |
| IsAnti | 21 | Whether the item is an anti-item (a deletion marker). |
| Method | 22 | The compression method used for the item. |
| HostOS | 23 | The host OS on which the item was created. |
| FileSystem | 24 | The file system on which the item was stored. |
| User | 25 | The user owning the item. |
| Group | 26 | The group owning the item. |
| Block | 27 | The index of the block containing the item. |
| Comment | 28 | The comment associated with the item. |
| Position | 29 | The position of the item. |
| Prefix | 30 | The path prefix of the item. |
| NumSubDirs | 31 | The number of subdirectories contained in the item. |
| NumSubFiles | 32 | The number of subfiles contained in the item. |
| UnpackVer | 33 | The format version required to extract the item. |
| Volume | 34 | The volume the item belongs to. |
| IsVolume | 35 | Whether the archive is a multi-volume archive. |
| Offset | 36 | The offset of the item. |
| Links | 37 | The number of hard links to the item. |
| NumBlocks | 38 | The number of blocks in the archive. |
| NumVolumes | 39 | The number of volumes composing the archive. |
| TimeType | 40 | The type (precision) of the item timestamps. |
| Bit64 | 41 | Whether the archive uses 64-bit values. |
| BigEndian | 42 | Whether the values are stored in big-endian byte order. |
| Cpu | 43 | The target CPU architecture. |
| PhySize | 44 | The physical size of the archive. |
| HeadersSize | 45 | The size of the archive headers. |
| Checksum | 46 | The checksum of the item. |
| Characts | 47 | The characteristics of the item. |
| Va | 48 | The virtual address of the item. |
| Id | 49 | The identifier of the item. |
| ShortName | 50 | The short (DOS 8.3) name of the item. |
| CreatorApp | 51 | The application that created the archive. |
| SectorSize | 52 | The sector size of the volume. |
| PosixAttrib | 53 | The POSIX attributes of the item. |
| SymLink | 54 | The symbolic link target of the item. |
| Error | 55 | An error associated with the item. |
| TotalSize | 56 | The total size of the volume. |
| FreeSpace | 57 | The free space available on the volume. |
| ClusterSize | 58 | The cluster size of the volume. |
| VolumeName | 59 | The label of the volume. |
| LocalName | 60 | The local name of the item. |
| Provider | 61 | The provider of the item. |
| NtSecure | 62 | The NT security descriptor of the item. |
| IsAltStream | 63 | Whether the item is an alternate data stream. |
| IsAux | 64 | Whether the item is an auxiliary item. |
| IsDeleted | 65 | Whether the item is marked as deleted. |
| IsTree | 66 | Whether the archive items are organized as a tree. |
| Sha1 | 67 | The SHA-1 hash of the item. |
| Sha256 | 68 | The SHA-256 hash of the item. |
| ErrorType | 69 | The type of error detected while opening the archive. |
| NumErrors | 70 | The number of errors detected in the archive. |
| ErrorFlags | 71 | The flags describing the errors detected while opening the archive. |
| WarningFlags | 72 | The flags describing the warnings detected while opening the archive. |
| Warning | 73 | A warning associated with the archive. |
| NumStreams | 74 | The number of streams in the archive. |
| NumAltStreams | 75 | The number of alternate data streams of the item. |
| AltStreamsSize | 76 | The total size of the alternate data streams of the item. |
| VirtualSize | 77 | The virtual size of the item. |
| UnpackSize | 78 | The uncompressed size of the archive. |
| TotalPhySize | 79 | The total physical size of the multi-volume archive. |
| VolumeIndex | 80 | The index of the volume containing the item. |
| SubType | 81 | The subtype of the archive. |
| ShortComment | 82 | A short comment describing the archive. |
| CodePage | 83 | The code page used to encode the item. |
| IsNotArcType | 84 | Whether the file is not of the detected archive type. |
| PhySizeCantBeDetected | 85 | Whether the physical size of the archive cannot be detected. |
| ZerosTailIsAllowed | 86 | Whether a tail of zero bytes is allowed after the archive data. |
| TailSize | 87 | The size of the data following the archive (tail). |
| EmbeddedStubSize | 88 | The size of the executable stub embedded before the archive data. |
| NtReparse | 89 | The NT reparse point data of the item. |
| HardLink | 90 | The hard link target of the item. |
| INode | 91 | The inode number of the item. |
| StreamId | 92 | The identifier of the data stream of the item. |
| ReadOnly | 93 | Whether the item is read-only. |
| OutName | 94 | The suggested output name for the item. |
| CopyLink | 95 | The copy link of the item. |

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

> [!WARNING]
> **Deprecated:** Since v4.1; it will be removed in v4.2. Use RenameCallback, which receives the BitArchiveItem being extracted (its index and path are available via the item).

Alias for `std::function< tstring(std::uint32_t, const tstring &) >`.<br/>

The (index, path) form of [RenameCallback](./bit7z#typedef-RenameCallback).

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
