Alias for `BitExtractor< const std::vector< byte_t > & >`.<br/>

The [BitMemExtractor](./bit7z) alias allows extracting the content of in-memory archives.

```cpp
#include <bit7z/bitmemextractor.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitExtractor](#bitextractor-const-bit7zlibrary-lib-const-bitinformat-format--bitformatauto-)( const Bit7zLibrary& lib, const BitInFormat& format = BitFormat::Auto ) |
| void | [extract](#void-extract-const-stdvector-byte_t--in_archive-const-tstring-out_dir----const)( const std::vector< byte_t& > in_archive, const tstring& out_dir = {} ) const |
| void | [extract](#void-extract-const-stdvector-byte_t--in_archive-vector-byte_t--out_buffer-uint32_t-index--0--const)( const std::vector< byte_t& > in_archive, vector< byte_t >& out_buffer, uint32_t index = 0 ) const |
| void | [extract](#void-extract-const-stdvector-byte_t--in_archive-stdostream-out_stream-uint32_t-index--0--const)( const std::vector< byte_t& > in_archive, std::ostream& out_stream, uint32_t index = 0 ) const |
| void | [extract](#void-extract-const-stdvector-byte_t--in_archive-stdmap-tstring-vector-byte_t---out_map--const)( const std::vector< byte_t& > in_archive, std::map< tstring, vector< byte_t > >& out_map ) const |
| void | [extractMatching](#void-extractmatching-const-stdvector-byte_t--in_archive-const-tstring-item_filter-const-tstring-out_dir---filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > in_archive, const tstring& item_filter, const tstring& out_dir = {}, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatching](#void-extractmatching-const-stdvector-byte_t--in_archive-const-tstring-item_filter-vector-byte_t--out_buffer-filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > in_archive, const tstring& item_filter, vector< byte_t >& out_buffer, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractItems](#void-extractitems-const-stdvector-byte_t--in_archive-const-stdvector-uint32_t--indices-const-tstring-out_dir----const)( const std::vector< byte_t& > in_archive, const std::vector< uint32_t >& indices, const tstring& out_dir = {} ) const |
| void | [extractMatchingRegex](#void-extractmatchingregex-const-stdvector-byte_t--in_archive-const-tstring-regex-const-tstring-out_dir---filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > in_archive, const tstring& regex, const tstring& out_dir = {}, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingRegex](#void-extractmatchingregex-const-stdvector-byte_t--in_archive-const-tstring-regex-vector-byte_t--out_buffer-filterpolicy-policy--filterpolicyinclude--const)( const std::vector< byte_t& > in_archive, const tstring& regex, vector< byte_t >& out_buffer, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [test](#void-test-const-stdvector-byte_t--in_archive--const)( const std::vector< byte_t& > in_archive ) const |
| const BitInFormat & | [format](#virtual-const-bitinformat--format-const-noexcept-override)() const noexcept override |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| tstring | [password](#tstring-password-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const)() const |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |

## Member Function Documentation

### BitExtractor( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto )

Constructs a BitExtractor object.
The Bit7zLibrary parameter is needed to have access to the functionalities of the 7z DLLs. On the contrary, the BitInFormat is required to know the format of the in_file archives.

**Note:** When bit7z is compiled using the BIT7Z_AUTO_FORMAT macro define, the format argument has default value BitFormat::Auto (automatic format detection of the in_file archive). Otherwise, when BIT7Z_AUTO_FORMAT is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library to use.
- **format**: the in_file archive format.<br/>

### void extract( const std::vector< [byte_t](./bit7z)& > in_archive, const [tstring](./bit7z)& out_dir = {} ) const

Extracts the given archive to the chosen directory.

_Parameters_:

- **in_archive**: the input archive to be extracted.
- **out_dir**: the output directory where extracted files will be put.<br/>

### void extract( const std::vector< [byte_t](./bit7z)& > in_archive, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer, uint32_t index = 0 ) const

Extracts a file from the given archive to the output buffer.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **out_buffer**: the output buffer where the content of the extracted file will be put.
- **index**: the index of the file to be extracted from the archive.<br/>

### void extract( const std::vector< [byte_t](./bit7z)& > in_archive, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream, uint32_t index = 0 ) const

Extracts a file from the given archive to the output stream.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **out_stream**: the (binary) stream where the content of the extracted file will be put.
- **index**: the index of the file to be extracted from the archive.<br/>

### void extract( const std::vector< [byte_t](./bit7z)& > in_archive, [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) > >& out_map ) const

Extracts the content of the given archive into a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **in_archive**: the input archive to be extracted.
- **out_map**: the output map.<br/>

### void extractMatching( const std::vector< [byte_t](./bit7z)& > in_archive, const [tstring](./bit7z)& item_filter, const [tstring](./bit7z)& out_dir = {}, [FilterPolicy](./bit7z) policy = [FilterPolicy](./bit7z)::Include ) const

Extracts the files in the archive that match the given wildcard pattern to the chosen directory.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **item_filter**: the wildcard pattern used for matching the paths of files inside the archive.
- **out_dir**: the output directory where extracted files will be put.
- **policy**: the filtering policy to be applied to the matched items.<br/>

### void extractMatching( const std::vector< [byte_t](./bit7z)& > in_archive, const [tstring](./bit7z)& item_filter, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer, [FilterPolicy](./bit7z) policy = [FilterPolicy](./bit7z)::Include ) const

Extracts to the output buffer the first file in the archive matching the given wildcard pattern.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **item_filter**: the wildcard pattern used for matching the paths of files inside the archive.
- **out_buffer**: the output buffer where to extract the file.
- **policy**: the filtering policy to be applied to the matched items.<br/>

### void extractItems( const std::vector< [byte_t](./bit7z)& > in_archive, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< uint32_t >& indices, const [tstring](./bit7z)& out_dir = {} ) const

Extracts the specified items from the given archive to the chosen directory.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **indices**: the indices of the files in the archive that should be extracted.
- **out_dir**: the output directory where the extracted files will be placed.<br/>

### void extractMatchingRegex( const std::vector< [byte_t](./bit7z)& > in_archive, const [tstring](./bit7z)& regex, const [tstring](./bit7z)& out_dir = {}, [FilterPolicy](./bit7z) policy = [FilterPolicy](./bit7z)::Include ) const

Extracts the files in the archive that match the given regex pattern to the chosen directory.

**Note:** Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **regex**: the regex used for matching the paths of files inside the archive.
- **out_dir**: the output directory where extracted files will be put.
- **policy**: the filtering policy to be applied to the matched items.<br/>

### void extractMatchingRegex( const std::vector< [byte_t](./bit7z)& > in_archive, const [tstring](./bit7z)& regex, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer, [FilterPolicy](./bit7z) policy = [FilterPolicy](./bit7z)::Include ) const

Extracts the first file in the archive that matches the given regex pattern to the output buffer.

**Note:** Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **in_archive**: the input archive to extract from.
- **regex**: the regex used for matching the paths of files inside the archive.
- **out_buffer**: the output buffer where the extracted file will be put.
- **policy**: the filtering policy to be applied to the matched items.<br/>

### void test( const std::vector< [byte_t](./bit7z)& > in_archive ) const

Tests the given archive without extracting its content.
If the archive is not valid, a BitException is thrown!

_Parameters_:

- **in_archive**: the input archive to be tested.<br/>

### [virtual] const [BitInFormat](./BitInFormat) & format() const noexcept override

Returns the archive format used by the archive opener.<br/>

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.<br/>

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.<br/>

### [tstring](./bit7z) password() const

Returns the password used to open, extract, or encrypt the archive.<br/>

### bool retainDirectories() const noexcept

Returns a boolean value indicating whether the directory structure must be preserved while extracting or compressing the archive.<br/>

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.<br/>

### [TotalCallback](./bit7z) totalCallback() const

Returns the current total callback.<br/>

### [ProgressCallback](./bit7z) progressCallback() const

Returns the current progress callback.<br/>

### [RatioCallback](./bit7z) ratioCallback() const

Returns the current ratio callback.<br/>

### [FileCallback](./bit7z) fileCallback() const

Returns the current file callback.<br/>

### [PasswordCallback](./bit7z) passwordCallback() const

Returns the current password callback.<br/>

### [OverwriteMode](./bit7z) overwriteMode() const

Returns the current OverwriteMode.<br/>

### [virtual] void setPassword( const [tstring](./bit7z)& password )

Sets up a password to be used by the archive handler.
The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

**Note:** Calling setPassword when the input archive is not encrypted does not have any effect on the extraction process.

_Parameters_:

- **password**: the password to be used.<br/>

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

**Note:** This is equivalent to calling setPassword(L"").<br/>

### void setRetainDirectories( bool retain ) noexcept

Sets whether the operations' output will preserve the input's directory structure or not.

_Parameters_:

- **retain**: the setting for preserving or not the input directory structure<br/>

### void setTotalCallback( const [TotalCallback](./bit7z)& callback )

Sets the function to be called when the total size of an operation is available.

_Parameters_:

- **callback**: the total callback to be used.<br/>

### void setProgressCallback( const [ProgressCallback](./bit7z)& callback )

Sets the function to be called when the processed size of the ongoing operation is updated.

**Note:** The completion percentage of the current operation can be obtained by calculating `static_cast<int>( ( 100.0 * processed_size ) / total_size )`.

_Parameters_:

- **callback**: the progress callback to be used.<br/>

### void setRatioCallback( const [RatioCallback](./bit7z)& callback )

Sets the function to be called when the input processed size and current output size of the ongoing operation are known.

**Note:** The ratio percentage of a compression operation can be obtained by calculating `static_cast<int>( ( 100.0 * output_size ) / input_size )`.

_Parameters_:

- **callback**: the ratio callback to be used.<br/>

### void setFileCallback( const [FileCallback](./bit7z)& callback )

Sets the function to be called when the current file being processed changes.

_Parameters_:

- **callback**: the file callback to be used.<br/>

### void setPasswordCallback( const [PasswordCallback](./bit7z)& callback )

Sets the function to be called when a password is needed to complete the ongoing operation.

_Parameters_:

- **callback**: the password callback to be used.<br/>

### void setOverwriteMode( [OverwriteMode](./bit7z) mode )

Sets how the handler should behave when it tries to output to an existing file or buffer.

_Parameters_:

- **mode**: the [OverwriteMode](./bit7z) to be used by the handler.<br/>
