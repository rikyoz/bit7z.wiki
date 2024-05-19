Alias for `BitExtractor< const std::vector< byte_t > & >`.<br/>

The [BitMemExtractor](./bit7z#typedef-BitMemExtractor) alias allows extracting the content of in-memory archives.

```cpp
#include <bit7z/bitmemextractor.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitExtractor](#bitextractor-const-bit7zlibrary-lib-const-bitinformat-format--bitformatauto-)( const Bit7zLibrary& lib, const BitInFormat& format = BitFormat::Auto ) |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| void | [extract](#void-extract-const-stdvector-byte_t--inarchive-const-tstring-outdir----const)( const std::vector< byte_t& > inArchive, const tstring& outDir = {} ) const |
| void | [extract](#void-extract-const-stdvector-byte_t--inarchive-stdmap-tstring-vector-byte_t---outmap--const)( const std::vector< byte_t& > inArchive, std::map< tstring, vector< byte_t > >& outMap ) const |
| void | [extract](#void-extract-const-stdvector-byte_t--inarchive-stdostream-outstream-uint32_t-index--0--const)( const std::vector< byte_t& > inArchive, std::ostream& outStream, uint32_t index = 0 ) const |
| void | [extract](#void-extract-const-stdvector-byte_t--inarchive-vector-byte_t--outbuffer-uint32_t-index--0--const)( const std::vector< byte_t& > inArchive, vector< byte_t >& outBuffer, uint32_t index = 0 ) const |
| const BitInFormat & | [extractionFormat](#auto-extractionformat-const-noexcept---const-bitinformat)() const noexcept |
| void | [extractItems](#void-extractitems-const-stdvector-byte_t--inarchive-const-stdvector-uint32_t--indices-const-tstring-outdir----const)( const std::vector< byte_t& > inArchive, const std::vector< uint32_t >& indices, const tstring& outDir = {} ) const |
| void | [extractMatching](#void-extractmatching-const-stdvector-byte_t--inarchive-const-tstring-itemfilter-const-tstring-outdir---filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > inArchive, const tstring& itemFilter, const tstring& outDir = {}, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatching](#void-extractmatching-const-stdvector-byte_t--inarchive-const-tstring-itemfilter-vector-byte_t--outbuffer-filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > inArchive, const tstring& itemFilter, vector< byte_t >& outBuffer, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingRegex](#void-extractmatchingregex-const-stdvector-byte_t--inarchive-const-tstring-regex-const-tstring-outdir---filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > inArchive, const tstring& regex, const tstring& outDir = {}, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingRegex](#void-extractmatchingregex-const-stdvector-byte_t--inarchive-const-tstring-regex-vector-byte_t--outbuffer-filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > inArchive, const tstring& regex, vector< byte_t >& outBuffer, FilterPolicy policy = FilterPolicy::Include ) const |
| FileCallback | [fileCallback](#auto-filecallback-const---filecallback)() const |
| const BitInFormat &override | [format](#virtual-auto-format-const-noexcept---const-bitinformatoverride)() const noexcept |
| bool | [isPasswordDefined](#auto-ispassworddefined-const-noexcept---bool)() const noexcept |
| const Bit7zLibrary & | [library](#auto-library-const-noexcept---const-bit7zlibrary)() const noexcept |
| OverwriteMode | [overwriteMode](#auto-overwritemode-const---overwritemode)() const |
| tstring | [password](#auto-password-const---tstring)() const |
| PasswordCallback | [passwordCallback](#auto-passwordcallback-const---passwordcallback)() const |
| ProgressCallback | [progressCallback](#auto-progresscallback-const---progresscallback)() const |
| RatioCallback | [ratioCallback](#auto-ratiocallback-const---ratiocallback)() const |
| bool | [retainDirectories](#auto-retaindirectories-const-noexcept---bool)() const noexcept |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [test](#void-test-const-stdvector-byte_t--inarchive--const)( const std::vector< byte_t& > inArchive ) const |
| TotalCallback | [totalCallback](#auto-totalcallback-const---totalcallback)() const |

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

### void extract( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, const [tstring](./bit7z#typedef-tstring)& outDir = {} ) const

Extracts the given archive to the chosen directory.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **outDir**: the output directory where extracted files will be put.

---

### void extract( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) > >& outMap ) const

Extracts the content of the given archive into a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **inArchive**: the input archive to be extracted.
- **outMap**: the output map.

---

### void extract( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream, uint32_t index = 0 ) const

Extracts a file from the given archive to the output stream.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outStream**: the (binary) stream where the content of the extracted file will be put.
- **index**: the index of the file to be extracted from the archive.

---

### void extract( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& outBuffer, uint32_t index = 0 ) const

Extracts a file from the given archive to the output buffer.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **outBuffer**: the output buffer where the content of the extracted file will be put.
- **index**: the index of the file to be extracted from the archive.

---

### auto extractionFormat() const noexcept -> const [BitInFormat](./BitInFormat)&

Returns the archive format used by the archive opener.

---

### void extractItems( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< uint32_t >& indices, const [tstring](./bit7z#typedef-tstring)& outDir = {} ) const

Extracts the specified items from the given archive to the chosen directory.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **indices**: the indices of the files in the archive that should be extracted.
- **outDir**: the output directory where the extracted files will be placed.

---

### void extractMatching( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, const [tstring](./bit7z#typedef-tstring)& itemFilter, const [tstring](./bit7z#typedef-tstring)& outDir = {}, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts the files in the archive that match the given wildcard pattern to the chosen directory.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **itemFilter**: the wildcard pattern used for matching the paths of files inside the archive.
- **outDir**: the output directory where extracted files will be put.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractMatching( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, const [tstring](./bit7z#typedef-tstring)& itemFilter, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& outBuffer, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output buffer the first file in the archive matching the given wildcard pattern.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **itemFilter**: the wildcard pattern used for matching the paths of files inside the archive.
- **outBuffer**: the output buffer where to extract the file.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractMatchingRegex( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, const [tstring](./bit7z#typedef-tstring)& regex, const [tstring](./bit7z#typedef-tstring)& outDir = {}, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts the files in the archive that match the given regex pattern to the chosen directory.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **regex**: the regex used for matching the paths of files inside the archive.
- **outDir**: the output directory where extracted files will be put.
- **policy**: the filtering policy to be applied to the matched items.

---

### void extractMatchingRegex( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive, const [tstring](./bit7z#typedef-tstring)& regex, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& outBuffer, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts the first file in the archive that matches the given regex pattern to the output buffer.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **inArchive**: the input archive to extract from.
- **regex**: the regex used for matching the paths of files inside the archive.
- **outBuffer**: the output buffer where the extracted file will be put.
- **policy**: the filtering policy to be applied to the matched items.

---

### auto fileCallback() const -> [FileCallback](./bit7z#typedef-FileCallback)

Returns the current file callback.

---

### [virtual] auto format() const noexcept -> const [BitInFormat](./BitInFormat)&override

Returns the archive format used by the archive opener.

---

### auto isPasswordDefined() const noexcept -> bool

Returns a boolean value indicating whether a password is defined or not.

---

### auto library() const noexcept -> const [Bit7zLibrary](./Bit7zLibrary)&

Returns the Bit7zLibrary object used by the handler.

---

### auto overwriteMode() const -> [OverwriteMode](./bit7z#enum-class-OverwriteMode)

Returns the current OverwriteMode.

---

### auto password() const -> [tstring](./bit7z#typedef-tstring)

Returns the password used to open, extract, or encrypt the archive.

---

### auto passwordCallback() const -> [PasswordCallback](./bit7z#typedef-PasswordCallback)

Returns the current password callback.

---

### auto progressCallback() const -> [ProgressCallback](./bit7z#typedef-ProgressCallback)

Returns the current progress callback.

---

### auto ratioCallback() const -> [RatioCallback](./bit7z#typedef-RatioCallback)

Returns the current ratio callback.

---

### auto retainDirectories() const noexcept -> bool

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

### void test( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t)& > inArchive ) const

Tests the given archive without extracting its content.
If the archive is not valid, a BitException is thrown!

_Parameters_:

- **inArchive**: the input archive to be tested.

---

### auto totalCallback() const -> [TotalCallback](./bit7z#typedef-TotalCallback)

Returns the current total callback.

---
