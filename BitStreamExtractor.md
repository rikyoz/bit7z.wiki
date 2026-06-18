Alias for `BitExtractor< std::istream & >`.<br/>

The [BitStreamExtractor](./bit7z#typedef-BitStreamExtractor) alias allows extracting the content of in-memory archives.

```cpp
#include <bit7z/bitstreamextractor.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitExtractor](#bitextractor-const-bit7zlibrary-lib-const-bitinformat-format--bitformatauto-)( const Bit7zLibrary& lib, const BitInFormat& format = BitFormat::Auto ) |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| void | [extract](#void-extract-stdistream-inarchive-buffer_t-outbuffer-stduint32_t-index--0--const)( std::istream& inArchive, buffer_t& outBuffer, std::uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdistream-inarchive-buffercallback-callback-bitindicesview-indices----const)( std::istream& inArchive, BufferCallback callback, BitIndicesView indices = {} ) const |
| void | [extract](#void-extract-stdistream-inarchive-byte_t-outbuffer-stdsize_t-size-stduint32_t-index--0--const)( std::istream& inArchive, byte_t* outBuffer, std::size_t size, std::uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdistream-inarchive-byte_t-outbuffer-stduint32_t-index--0--const)( std::istream& inArchive, byte_t( &outBuffer )[N], std::uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdistream-inarchive-const-tstring-outdir-renamecallback-callback--const)( std::istream& inArchive, const tstring& outDir, RenameCallback callback ) const |
| void | [extract](#void-extract-stdistream-inarchive-const-tstring-outdir----const)( std::istream& inArchive, const tstring& outDir = {} ) const |
| void | [extract](#void-extract-stdistream-inarchive-stdarray-byte_t-n--outbuffer-stduint32_t-index--0--const)( std::istream& inArchive, std::array< byte_t, N >& outBuffer, std::uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdistream-inarchive-stdmap-tstring-buffer_t--outmap--const)( std::istream& inArchive, std::map< tstring, buffer_t >& outMap ) const |
| void | [extract](#void-extract-stdistream-inarchive-stdostream-outstream-stduint32_t-index--0--const)( std::istream& inArchive, std::ostream& outStream, std::uint32_t index = 0 ) const |
| void | [extractFolder](#void-extractfolder-stdistream-inarchive-const-tstring-outdir-const-tstring-folderpath-folderpathpolicy-policy--folderpathpolicystrip--const)( std::istream& inArchive, const tstring& outDir, const tstring& folderPath, FolderPathPolicy policy = FolderPathPolicy::Strip ) const |
| void | [extractIf](#void-extractif-stdistream-inarchive-buffer_t-outbuffer-filtercallback-callback--const)( std::istream& inArchive, buffer_t& outBuffer, FilterCallback callback ) const |
| void | [extractIf](#void-extractif-stdistream-inarchive-const-tstring-outdir-filtercallback-callback--const)( std::istream& inArchive, const tstring& outDir, FilterCallback callback ) const |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
| void | [extractItems](#void-extractitems-stdistream-inarchive-bitindicesview-indices-const-tstring-outdir----const)( std::istream& inArchive, BitIndicesView indices, const tstring& outDir = {} ) const |
| void | [extractMatching](#void-extractmatching-stdistream-inarchive-const-tstring-itemfilter-buffer_t-outbuffer-filterpolicy-policy--filterpolicyinclude--const)( std::istream& inArchive, const tstring& itemFilter, buffer_t& outBuffer, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatching](#void-extractmatching-stdistream-inarchive-const-tstring-itemfilter-const-tstring-outdir---filterpolicy-policy--filterpolicyinclude--const)( std::istream& inArchive, const tstring& itemFilter, const tstring& outDir = {}, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingRegex](#void-extractmatchingregex-stdistream-inarchive-const-tstring-regex-buffer_t-outbuffer-filterpolicy-policy--filterpolicyinclude--const)( std::istream& inArchive, const tstring& regex, buffer_t& outBuffer, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingRegex](#void-extractmatchingregex-stdistream-inarchive-const-tstring-regex-const-tstring-outdir---filterpolicy-policy--filterpolicyinclude--const)( std::istream& inArchive, const tstring& regex, const tstring& outDir = {}, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractRootFolderContent](#void-extractrootfoldercontent-stdistream-inarchive-const-tstring-outdir--const)( std::istream& inArchive, const tstring& outDir ) const |
| void | [extractTo](#void-extractto-stdistream-inarchive-rawdatacallback-callback-bitindicesview-indices----const)( std::istream& inArchive, RawDataCallback callback, BitIndicesView indices = {} ) const |
| const FileCallback & | [fileCallback](#const-filecallback--filecallback-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const-noexcept)() const noexcept |
| const tstring & | [password](#const-tstring--password-const)() const |
| const PasswordCallback & | [passwordCallback](#const-passwordcallback--passwordcallback-const)() const |
| const ProgressCallback & | [progressCallback](#const-progresscallback--progresscallback-const)() const |
| const RatioCallback & | [ratioCallback](#const-ratiocallback--ratiocallback-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [test](#void-test-stdistream-inarchive-bitindicesview-indices----const)( std::istream& inArchive, BitIndicesView indices = {} ) const |
| const TotalCallback & | [totalCallback](#const-totalcallback--totalcallback-const)() const |

## Member Function Documentation

### BitExtractor( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto )

Constructs a BitExtractor object.
The Bit7zLibrary parameter is needed to have access to the functionalities of the 7z DLLs. On the contrary, the BitInFormat is required to know the format of the in_file archives.

> [!NOTE]
> When bit7z is compiled using the BIT7Z_AUTO_FORMAT macro define, the format argument has the default value BitFormat::Auto (automatic format detection of the in_file archive). Otherwise, when BIT7Z_AUTO_FORMAT is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library to use.
- **format**: the in_file archive format.

---

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, buffer_t& outBuffer, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file from the given archive to the output buffer.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outBuffer**: the output buffer where the content of the extracted file will be put.
- **index**: the index of the file to be extracted from the archive.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [BufferCallback](./bit7z#typedef-BufferCallback) callback, [BitIndicesView](./BitIndicesView) indices = {} ) const

Extracts the content of the given archive to the buffers provided by the given BufferCallback.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **callback**: the function providing the buffers.
- **indices**: (optional) the indices of the files in the archive that must be extracted.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [byte_t](./bit7z#typedef-byte_t)* outBuffer, [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) size, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outBuffer**: the pre-allocated output buffer.
- **size**: the size of the output buffer (it must be equal to the unpacked size of the item to be extracted).
- **index**: the index of the file to be extracted.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [byte_t](./bit7z#typedef-byte_t)(&) outBuffer, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outBuffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& outDir, [RenameCallback](./bit7z#typedef-RenameCallback) callback ) const

Extracts the given archive to the chosen directory, renaming the extracted items using the provided RenameCallback.

> [!NOTE]
> The callback receives the archive item being extracted and must return the path that the extracted item must have on the filesystem. If the path of the item must not change, simply return the item's path in the callback. If the item must not be extracted, return an empty string in the callback.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **outDir**: the output directory where extracted files will be put.
- **callback**: the callback to be used for renaming the extracted items.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& outDir = {} ) const

Extracts the given archive to the chosen directory.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **outDir**: the output directory where extracted files will be put.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [std::array](https://en.cppreference.com/w/cpp/container/array)< [byte_t](./bit7z#typedef-byte_t), N >& outBuffer, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outBuffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), buffer_t >& outMap ) const

Extracts the content of the given archive into a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **outMap**: the output map.

---

### void extract( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file from the given archive to the output stream.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outStream**: the (binary) stream where the content of the extracted file will be put.
- **index**: the index of the file to be extracted from the archive.

---

### void extractFolder( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& outDir, const [tstring](./bit7z#typedef-tstring)& folderPath, [FolderPathPolicy](./bit7z#enum-class-FolderPathPolicy) policy = [FolderPathPolicy](./bit7z#enum-class-FolderPathPolicy)::Strip ) const

Extracts a folder from the archive to the chosen directory.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outDir**: the output directory where the extracted folder will be put.
- **folderPath**: the path of the folder inside the archive to be extracted.
- **policy**: (optional) the path policy to be used for extracting the folder.

---

### void extractIf( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, buffer_t& outBuffer, [FilterCallback](./bit7z#typedef-FilterCallback) callback ) const

Extracts to the output buffer the first item satisfying the given filtering criteria.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outBuffer**: the output buffer where the extracted file will be put.
- **callback**: the filtering callback that specifies whether to extract an item or not.

---

### void extractIf( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& outDir, [FilterCallback](./bit7z#typedef-FilterCallback) callback ) const

Extracts to the output directory all the items that satisfy the given filtering criteria.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outDir**: the output directory where extracted files will be put.
- **callback**: the filtering callback that specifies whether to extract an item or not.

---

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.

---

### void extractItems( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [BitIndicesView](./BitIndicesView) indices, const [tstring](./bit7z#typedef-tstring)& outDir = {} ) const

Extracts the specified items from the given archive to the chosen directory.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **indices**: the indices of the files in the archive that should be extracted.
- **outDir**: the output directory where the extracted files will be placed.

---

### void extractMatching( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& itemFilter, buffer_t& outBuffer, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts from the archive to the output buffer the first file whose path matches the given wildcard pattern.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **itemFilter**: the wildcard pattern used for matching the paths of files inside the archive.
- **outBuffer**: the output buffer where to extract the file.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractMatching( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& itemFilter, const [tstring](./bit7z#typedef-tstring)& outDir = {}, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts from the archive to the output directory all the items whose paths match the given wildcard pattern.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **itemFilter**: the wildcard pattern used for matching the paths of files inside the archive.
- **outDir**: the output directory where extracted files will be put.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractMatchingRegex( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& regex, buffer_t& outBuffer, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts from the archive to the output buffer the first file whose path matches the given regex pattern.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **regex**: the regex used for matching the paths of files inside the archive.
- **outBuffer**: the output buffer where the extracted file will be put.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractMatchingRegex( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& regex, const [tstring](./bit7z#typedef-tstring)& outDir = {}, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts from the archive to the output directory all the items whose paths match the given regex pattern.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **regex**: the regex used for matching the paths of files inside the archive.
- **outDir**: the output directory where extracted files will be put.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractRootFolderContent( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [tstring](./bit7z#typedef-tstring)& outDir ) const

Extracts the content of the archive's root folder to the chosen directory.
The archive's root folder is the single top-level folder shared by all the items in the archive; its name is stripped from the extracted items' paths.

> [!NOTE]
> If the archive does not have a single root folder, a BitException is thrown.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outDir**: the output directory where the root folder's content will be put.

---

### void extractTo( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [RawDataCallback](./bit7z#typedef-RawDataCallback) callback, [BitIndicesView](./BitIndicesView) indices = {} ) const

Extracts the raw content of the archive to the given callback.

> [!NOTE]
> You can set a FileCallback to check the file being extracted.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **callback**: a function providing the extracted raw data to the user.
- **indices**: (optional) the indices of the files in the archive that must be extracted.

---

### const [FileCallback](./bit7z#typedef-FileCallback) & fileCallback() const

Returns the current file callback.

---

### [virtual] const [BitInFormat](./BitInFormat) &override format() const noexcept

Returns the archive format used by the archive opener.

---

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.

---

### [OverwriteMode](./bit7z#enum-class-OverwriteMode) overwriteMode() const noexcept

Returns the current OverwriteMode.

---

### const [tstring](./bit7z#typedef-tstring) & password() const

Returns the password used to open, extract, or encrypt the archive.

---

### const [PasswordCallback](./bit7z#typedef-PasswordCallback) & passwordCallback() const

Returns the current password callback.

---

### const [ProgressCallback](./bit7z#typedef-ProgressCallback) & progressCallback() const

Returns the current progress callback.

---

### const [RatioCallback](./bit7z#typedef-RatioCallback) & ratioCallback() const

Returns the current ratio callback.

---

### bool retainDirectories() const noexcept

Returns a boolean value indicating whether the directory structure must be preserved while extracting or compressing the archive.

---

### void setFileCallback( const [FileCallback](./bit7z#typedef-FileCallback)& callback )

Sets the function to be called when the current file being processed changes.

_Parameters_:

- **callback**: the file callback to be used.

---

### void setOverwriteMode( [OverwriteMode](./bit7z#enum-class-OverwriteMode) mode )

Sets how the handler should behave when it tries to output to an existing file or buffer.

_Parameters_:

- **mode**: the [OverwriteMode](./bit7z#enum-class-OverwriteMode) to be used by the handler.

---

### [virtual] void setPassword( const [tstring](./bit7z#typedef-tstring)& password )

Sets up a password to be used by the archive handler.
The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

> [!NOTE]
> Calling setPassword when the input archive is not encrypted does not have any effect on the extraction process.

> [!NOTE]
> Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

> [!NOTE]
> After a password has been set, it will be used for every subsequent operation. To disable the use of the password, you need to call the clearPassword method, which is equivalent to calling setPassword(L"").

_Parameters_:

- **password**: the password to be used.

---

### void setPasswordCallback( const [PasswordCallback](./bit7z#typedef-PasswordCallback)& callback )

Sets the function to be called when a password is needed to complete the ongoing operation.

_Parameters_:

- **callback**: the password callback to be used.

---

### void setProgressCallback( const [ProgressCallback](./bit7z#typedef-ProgressCallback)& callback )

Sets the function to be called when the processed size of the ongoing operation is updated.

> [!NOTE]
> The completion percentage of the current operation can be obtained by calculating `static_cast<int>((100.0 * processed_size) / total_size)`.

_Parameters_:

- **callback**: the progress callback to be used.

---

### void setRatioCallback( const [RatioCallback](./bit7z#typedef-RatioCallback)& callback )

Sets the function to be called when the input processed size and current output size of the ongoing operation are known.

> [!NOTE]
> The ratio percentage of a compression operation can be obtained by calculating `static_cast<int>((100.0 * output_size) / input_size)`.

_Parameters_:

- **callback**: the ratio callback to be used.

---

### void setRetainDirectories( bool retain ) noexcept

Sets whether the operations' output will preserve the input's directory structure or not.

_Parameters_:

- **retain**: the setting for preserving or not the input directory structure

---

### void setTotalCallback( const [TotalCallback](./bit7z#typedef-TotalCallback)& callback )

Sets the function to be called when the total size of an operation is available.

_Parameters_:

- **callback**: the total callback to be used.

---

### void test( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [BitIndicesView](./BitIndicesView) indices = {} ) const

Tests the given archive without extracting its content.
If the archive is not valid, a BitException is thrown.

_Parameters_:

- **inArchive**: the input archive to be tested.
- **indices**: (optional) the indices of the items to be tested in the archive.

---

### const [TotalCallback](./bit7z#typedef-TotalCallback) & totalCallback() const

Returns the current total callback.

---
