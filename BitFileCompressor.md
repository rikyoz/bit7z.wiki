The [BitFileCompressor](./BitFileCompressor) class allows compressing files and directories.
The compressed archives can be saved to the filesystem, standard streams, or memory buffers.

```cpp
#include <bit7z/bitfilecompressor.hpp>
```

_inherits from **[BitCompressor](./BitCompressor)< const [tstring](./bit7z) & >**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitFileCompressor](#bitfilecompressor-const-bit7zlibrary-lib-const-bitinoutformat-format-)( const Bit7zLibrary& lib, const BitInOutFormat& format ) |
| void | [compress](#void-compress-const-stdvector-tstring--in_paths-const-tstring-out_file--const)( const std::vector< tstring >& in_paths, const tstring& out_file ) const |
| void | [compress](#void-compress-const-stdmap-tstring-tstring--in_paths-const-tstring-out_file--const)( const std::map< tstring, tstring >& in_paths, const tstring& out_file ) const |
| void | [compressFiles](#void-compressfiles-const-stdvector-tstring--in_files-const-tstring-out_file--const)( const std::vector< tstring >& in_files, const tstring& out_file ) const |
| void | [compressFiles](#void-compressfiles-const-tstring-in_dir-const-tstring-out_file-bool-recursive--true-const-tstring-filter----const)( const tstring& in_dir, const tstring& out_file, bool recursive = true, const tstring& filter = "*" ) const |
| void | [compressDirectory](#void-compressdirectory-const-tstring-in_dir-const-tstring-out_file--const)( const tstring& in_dir, const tstring& out_file ) const |
| void | [compress](#void-compress-const-stdvector-tstring--in_paths-stdostream-out_stream--const)( const std::vector< tstring >& in_paths, std::ostream& out_stream ) const |
| void | [compress](#void-compress-const-stdmap-tstring-tstring--in_paths-stdostream-out_stream--const)( const std::map< tstring, tstring >& in_paths, std::ostream& out_stream ) const |
| void | [compressFile](#void-compressfile-const-tstring-in_file-const-tstring-out_file-const-tstring-input_name----const)( const tstring& in_file, const tstring& out_file, const tstring& input_name = {} ) const |
| void | [compressFile](#void-compressfile-const-tstring-in_file-vector-byte_t--out_buffer-const-tstring-input_name----const)( const tstring& in_file, vector< byte_t >& out_buffer, const tstring& input_name = {} ) const |
| void | [compressFile](#void-compressfile-const-tstring-in_file-ostream-out_stream-const-tstring-input_name----const)( const tstring& in_file, ostream& out_stream, const tstring& input_name = {} ) const |
| const BitInFormat & | [format](#virtual-const-bitinformat--format-const-noexcept-override)() const noexcept override |
| const BitInOutFormat & | [compressionFormat](#const-bitinoutformat--compressionformat-const-noexcept)() const noexcept |
| bool | [cryptHeaders](#bool-cryptheaders-const-noexcept)() const noexcept |
| BitCompressionLevel | [compressionLevel](#bitcompressionlevel-compressionlevel-const-noexcept)() const noexcept |
| BitCompressionMethod | [compressionMethod](#bitcompressionmethod-compressionmethod-const-noexcept)() const noexcept |
| uint32_t | [dictionarySize](#uint32_t-dictionarysize-const-noexcept)() const noexcept |
| uint32_t | [wordSize](#uint32_t-wordsize-const-noexcept)() const noexcept |
| bool | [solidMode](#bool-solidmode-const-noexcept)() const noexcept |
| UpdateMode | [updateMode](#updatemode-updatemode-const-noexcept)() const noexcept |
| uint64_t | [volumeSize](#uint64_t-volumesize-const-noexcept)() const noexcept |
| uint32_t | [threadsCount](#uint32_t-threadscount-const-noexcept)() const noexcept |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password--override)( const tstring& password ) override |
| void | [setPassword](#void-setpassword-const-tstring-password-bool-crypt_headers-)( const tstring& password, bool crypt_headers ) |
| void | [setCompressionLevel](#void-setcompressionlevel-bitcompressionlevel-level--noexcept)( BitCompressionLevel level ) noexcept |
| void | [setCompressionMethod](#void-setcompressionmethod-bitcompressionmethod-method-)( BitCompressionMethod method ) |
| void | [setDictionarySize](#void-setdictionarysize-uint32_t-dictionary_size-)( uint32_t dictionary_size ) |
| void | [setWordSize](#void-setwordsize-uint32_t-word_size-)( uint32_t word_size ) |
| void | [setSolidMode](#void-setsolidmode-bool-solid_mode--noexcept)( bool solid_mode ) noexcept |
| void | [setUpdateMode](#virtual-void-setupdatemode-updatemode-mode-)( UpdateMode mode ) |
| void | [setUpdateMode](#void-setupdatemode-bool-can_update-)( bool can_update ) |
| void | [setVolumeSize](#void-setvolumesize-uint64_t-volume_size--noexcept)( uint64_t volume_size ) noexcept |
| void | [setThreadsCount](#void-setthreadscount-uint32_t-threads_count--noexcept)( uint32_t threads_count ) noexcept |
| void | [setFormatProperty](#void-setformatproperty-const-wchar_t-name-t-value--noexcept)( const wchar_t( &name )[N], T value ) noexcept |
| void | [setFormatProperty](#void-setformatproperty-const-wchar_t-name-const-t-value--noexcept)( const wchar_t( &name )[N], const T& value ) noexcept |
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
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |

## Member Function Documentation

### BitFileCompressor( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInOutFormat](./BitInOutFormat)& format )

Constructs a BitFileCompressor object.
The Bit7zLibrary parameter is needed to have access to the functionalities of the 7z DLLs. On the contrary, the BitInOutFormat is required to know the format of the output archive.

_Parameters_:

- **lib**: the 7z library used.
- **format**: the output archive format.<br/>

### void compress( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_paths, const [tstring](./bit7z)& out_file ) const

Compresses the given files or directories.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem.

_Parameters_:

- **in_paths**: a vector of paths.
- **out_file**: the path (relative or absolute) to the output archive file.<br/>

### void compress( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [tstring](./bit7z) >& in_paths, const [tstring](./bit7z)& out_file ) const

Compresses the given files or directories using the specified aliases.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem. Each pair in the map must follow the following format: {"path to file in the filesystem", "alias path in the archive"}.

_Parameters_:

- **in_paths**: a map of paths and corresponding aliases.
- **out_file**: the path (relative or absolute) to the output archive file.<br/>

### void compressFiles( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_files, const [tstring](./bit7z)& out_file ) const

Compresses a group of files.

**Note:** Any path to a directory or to a not-existing file will be ignored!

_Parameters_:

- **in_files**: the path (relative or absolute) to the input files.
- **out_file**: the path (relative or absolute) to the output archive file.<br/>

### void compressFiles( const [tstring](./bit7z)& in_dir, const [tstring](./bit7z)& out_file, bool recursive = true, const [tstring](./bit7z)& filter = "*" ) const

Compresses the files contained in a directory.

_Parameters_:

- **in_dir**: the path (relative or absolute) to the input directory.
- **out_file**: the path (relative or absolute) to the output archive file.
- **recursive**: (optional) if true, it searches files inside the sub-folders of in_dir.
- **filter**: (optional) the filter to use when searching files inside in_dir.<br/>

### void compressDirectory( const [tstring](./bit7z)& in_dir, const [tstring](./bit7z)& out_file ) const

Compresses an entire directory.

**Note:** This method is equivalent to compressFiles with filter set to L"".

_Parameters_:

- **in_dir**: the path (relative or absolute) to the input directory.
- **out_file**: the path (relative or absolute) to the output archive file.<br/>

### void compress( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_paths, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream ) const

Compresses the given files or directories.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem.

_Parameters_:

- **in_paths**: a vector of paths.
- **out_stream**: the standard ostream where the archive will be output.<br/>

### void compress( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [tstring](./bit7z) >& in_paths, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream ) const

Compresses the given files or directories using the specified aliases.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem. Each pair in the map must follow the following format: {"path to file in the filesystem", "alias path in the archive"}.

_Parameters_:

- **in_paths**: a map of paths and corresponding aliases.
- **out_stream**: the standard ostream where to output the archive file.<br/>

### void compressFile( const [tstring](./bit7z)& in_file, const [tstring](./bit7z)& out_file, const [tstring](./bit7z)& input_name = {} ) const

Compresses a single file.

_Parameters_:

- **in_file**: the file to be compressed.
- **out_file**: the path (relative or absolute) to the output archive file.
- **input_name**: (optional) the name to give to the compressed file inside the output archive.<br/>

### void compressFile( const [tstring](./bit7z)& in_file, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer, const [tstring](./bit7z)& input_name = {} ) const

Compresses the input file to the output buffer.

_Parameters_:

- **in_file**: the file to be compressed.
- **out_buffer**: the buffer going to contain the output archive.
- **input_name**: (optional) the name to give to the compressed file inside the output archive.<br/>

### void compressFile( const [tstring](./bit7z)& in_file, [ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream, const [tstring](./bit7z)& input_name = {} ) const

Compresses the input file to the output stream.

_Parameters_:

- **in_file**: the file to be compressed.
- **out_stream**: the output stream.
- **input_name**: (optional) the name to give to the compressed file inside the output archive.<br/>

### [virtual] const [BitInFormat](./BitInFormat) & format() const noexcept override

Returns the format used for creating/updating an archive.<br/>

### const [BitInOutFormat](./BitInOutFormat) & compressionFormat() const noexcept

Returns the format used for creating/updating an archive.<br/>

### bool cryptHeaders() const noexcept

Returns whether the creator crypts also the headers of archives or not.<br/>

### [BitCompressionLevel](./bit7z) compressionLevel() const noexcept

Returns the compression level used for creating/updating an archive.<br/>

### [BitCompressionMethod](./bit7z) compressionMethod() const noexcept

Returns the compression method used for creating/updating an archive.<br/>

### uint32_t dictionarySize() const noexcept

Returns the dictionary size used for creating/updating an archive.<br/>

### uint32_t wordSize() const noexcept

Returns the word size used for creating/updating an archive.<br/>

### bool solidMode() const noexcept

Returns whether the archive creator uses solid compression or not.<br/>

### [UpdateMode](./bit7z) updateMode() const noexcept

Returns the update mode used when updating existing archives.<br/>

### uint64_t volumeSize() const noexcept

Returns the volume size (in bytes) used when creating multi-volume archives (a 0 value means that all files are going in a single archive).<br/>

### uint32_t threadsCount() const noexcept

Returns the number of threads used when creating/updating an archive (a 0 value means that it will use the 7-zip default value).<br/>

### [virtual] void setPassword( const [tstring](./bit7z)& password ) override

Sets up a password for the output archives.
When setting a password, the produced archives will be encrypted using the default cryptographic method of the output format. The option "crypt headers" remains unchanged, in contrast with what happens when calling the setPassword(tstring, bool) method.

**Note:** Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

_Parameters_:

- **password**: the password to be used when creating/updating archives.<br/>

### void setPassword( const [tstring](./bit7z)& password, bool crypt_headers )

Sets up a password for the output archive.
When setting a password, the produced archive will be encrypted using the default cryptographic method of the output format. If the format is 7z, and the option "crypt_headers" is set to true, the headers of the archive will be encrypted, resulting in a password request every time the output file will be opened.

**Note:** Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

_Parameters_:

- **password**: the password to be used when creating/updating archives.
- **crypt_headers**: if true, the headers of the output archives will be encrypted (valid only when using the 7z format).<br/>

### void setCompressionLevel( [BitCompressionLevel](./bit7z) level ) noexcept

Sets the compression level to be used when creating/updating an archive.

_Parameters_:

- **level**: the compression level desired.<br/>

### void setCompressionMethod( [BitCompressionMethod](./bit7z) method )

Sets the compression method to be used when creating/updating an archive.

_Parameters_:

- **method**: the compression method desired.<br/>

### void setDictionarySize( uint32_t dictionary_size )

Sets the dictionary size to be used when creating/updating an archive.

_Parameters_:

- **dictionary_size**: the dictionary size desired.<br/>

### void setWordSize( uint32_t word_size )

Sets the word size to be used when creating/updating an archive.

_Parameters_:

- **word_size**: the word size desired.<br/>

### void setSolidMode( bool solid_mode ) noexcept

Sets whether to use solid compression or not.

**Note:** Setting the solid compression mode to true has effect only when using the 7z format with multiple input files.

_Parameters_:

- **solid_mode**: if true, it will be used the "solid compression" method.<br/>

### [virtual] void setUpdateMode( [UpdateMode](./bit7z) mode )

Sets whether and how the creator can update existing archives or not.

**Note:** If set to UpdateMode::None, a subsequent compression operation may throw an exception if it targets an existing archive.

_Parameters_:

- **mode**: the desired update mode.<br/>

### void setUpdateMode( bool can_update )

Sets whether the creator can update existing archives or not.
**Deprecated**: since v4.0; it is provided just for an easier transition from the old v3 API.

**Note:** If set to false, a subsequent compression operation may throw an exception if it targets an existing archive.

_Parameters_:

- **can_update**: if true, compressing operations will update existing archives.<br/>

### void setVolumeSize( uint64_t volume_size ) noexcept

Sets the volume_size (in bytes) of the output archive volumes.

**Note:** This setting has effects only when the destination archive is on the filesystem.

_Parameters_:

- **volume_size**: The dimension of a volume.<br/>

### void setThreadsCount( uint32_t threads_count ) noexcept

Sets the number of threads to be used when creating/updating an archive.

_Parameters_:

- **threads_count**: the number of threads desired.<br/>

### void setFormatProperty( const wchar_t(&) name, T value ) noexcept

Sets a property for the output archive format as described by the 7-zip documentation (e.g.
[https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm](https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm)).

_Parameters_:

- **name**: The string name of the property to be set.
- **value**: The value to be used for the property.<br/>

### void setFormatProperty( const wchar_t(&) name, const T& value ) noexcept

Sets a property for the output archive format as described by the 7-zip documentation (e.g.
[https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm](https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm)).

_Parameters_:

- **name**: The string name of the property to be set.
- **value**: The value to be used for the property.<br/>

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
