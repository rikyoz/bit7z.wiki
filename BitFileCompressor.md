The [BitFileCompressor](./BitFileCompressor) class allows compressing files and directories.
The compressed archives can be saved to the filesystem, standard streams, or memory buffers.

```cpp
#include <bit7z/bitfilecompressor.hpp>
```

_inherits from **[BitCompressor](./BitCompressor)< const [tstring](./bit7z#typedef-tstring) & >**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitFileCompressor](#bitfilecompressor-const-bit7zlibrary-lib-const-bitinoutformat-format-)( const Bit7zLibrary& lib, const BitInOutFormat& format ) |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| void | [compress](#void-compress-const-stdmap-tstring-tstring--inpaths-const-tstring-outfile--const)( const std::map< tstring, tstring >& inPaths, const tstring& outFile ) const |
| void | [compress](#void-compress-const-stdmap-tstring-tstring--inpaths-stdostream-outstream--const)( const std::map< tstring, tstring >& inPaths, std::ostream& outStream ) const |
| void | [compress](#void-compress-const-stdvector-tstring--inpaths-const-tstring-outfile--const)( const std::vector< tstring >& inPaths, const tstring& outFile ) const |
| void | [compress](#void-compress-const-stdvector-tstring--inpaths-stdostream-outstream--const)( const std::vector< tstring >& inPaths, std::ostream& outStream ) const |
| void | [compressDirectory](#void-compressdirectory-const-tstring-indir-const-tstring-outfile--const)( const tstring& inDir, const tstring& outFile ) const |
| void | [compressDirectoryContents](#void-compressdirectorycontents-const-tstring-indir-const-tstring-outfile-bool-recursive--true-const-tstring-filter----const)( const tstring& inDir, const tstring& outFile, bool recursive = true, const tstring& filter = "*" ) const |
| void | [compressFile](#void-compressfile-const-tstring-infile-const-tstring-outfile-const-tstring-inputname----const)( const tstring& inFile, const tstring& outFile, const tstring& inputName = {} ) const |
| void | [compressFile](#void-compressfile-const-tstring-infile-ostream-outstream-const-tstring-inputname----const)( const tstring& inFile, ostream& outStream, const tstring& inputName = {} ) const |
| void | [compressFile](#void-compressfile-const-tstring-infile-vector-byte_t--outbuffer-const-tstring-inputname----const)( const tstring& inFile, vector< byte_t >& outBuffer, const tstring& inputName = {} ) const |
| void | [compressFiles](#void-compressfiles-const-stdvector-tstring--infiles-const-tstring-outfile--const)( const std::vector< tstring >& inFiles, const tstring& outFile ) const |
| void | [compressFiles](#void-compressfiles-const-tstring-indir-const-tstring-outfile-bool-recursive--true-const-tstring-filter----const)( const tstring& inDir, const tstring& outFile, bool recursive = true, const tstring& filter = "*" ) const |
| const BitInOutFormat & | [compressionFormat](#const-bitinoutformat--compressionformat-const-noexcept)() const noexcept |
| BitCompressionLevel | [compressionLevel](#bitcompressionlevel-compressionlevel-const-noexcept)() const noexcept |
| BitCompressionMethod | [compressionMethod](#bitcompressionmethod-compressionmethod-const-noexcept)() const noexcept |
| bool | [cryptHeaders](#bool-cryptheaders-const-noexcept)() const noexcept |
| uint32_t | [dictionarySize](#uint32_t-dictionarysize-const-noexcept)() const noexcept |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const)() const |
| tstring | [password](#tstring-password-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| void | [setCompressionLevel](#void-setcompressionlevel-bitcompressionlevel-level--noexcept)( BitCompressionLevel level ) noexcept |
| void | [setCompressionMethod](#void-setcompressionmethod-bitcompressionmethod-method-)( BitCompressionMethod method ) |
| void | [setDictionarySize](#void-setdictionarysize-uint32_t-dictionarysize-)( uint32_t dictionarySize ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setFormatProperty](#void-setformatproperty-const-wchar_t-name-const-t-value--noexcept)( const wchar_t( &name )[N], const T& value ) noexcept |
| void | [setFormatProperty](#void-setformatproperty-const-wchar_t-name-t-value--noexcept)( const wchar_t( &name )[N], T value ) noexcept |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password--override)( const tstring& password ) override |
| void | [setPassword](#void-setpassword-const-tstring-password-bool-cryptheaders-)( const tstring& password, bool cryptHeaders ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setSolidMode](#void-setsolidmode-bool-solidmode--noexcept)( bool solidMode ) noexcept |
| void | [setStoreSymbolicLinks](#void-setstoresymboliclinks-bool-storesymlinks--noexcept)( bool storeSymlinks ) noexcept |
| void | [setThreadsCount](#void-setthreadscount-uint32_t-threadscount--noexcept)( uint32_t threadsCount ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [setUpdateMode](#void-setupdatemode-bool-canupdate-)( bool canUpdate ) |
| void | [setUpdateMode](#virtual-void-setupdatemode-updatemode-mode-)( UpdateMode mode ) |
| void | [setVolumeSize](#void-setvolumesize-uint64_t-volumesize--noexcept)( uint64_t volumeSize ) noexcept |
| void | [setWordSize](#void-setwordsize-uint32_t-wordsize-)( uint32_t wordSize ) |
| bool | [solidMode](#bool-solidmode-const-noexcept)() const noexcept |
| bool | [storeSymbolicLinks](#bool-storesymboliclinks-const-noexcept)() const noexcept |
| uint32_t | [threadsCount](#uint32_t-threadscount-const-noexcept)() const noexcept |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| UpdateMode | [updateMode](#updatemode-updatemode-const-noexcept)() const noexcept |
| uint64_t | [volumeSize](#uint64_t-volumesize-const-noexcept)() const noexcept |
| uint32_t | [wordSize](#uint32_t-wordsize-const-noexcept)() const noexcept |

## Member Function Documentation

### BitFileCompressor( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInOutFormat](./BitInOutFormat)& format )

Constructs a BitFileCompressor object.
The Bit7zLibrary parameter is needed to have access to the functionalities of the 7z DLLs. On the contrary, the BitInOutFormat is required to know the format of the output archive.

_Parameters_:

- **lib**: the 7z library used.
- **format**: the output archive format.

---

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

---

### void compress( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [tstring](./bit7z#typedef-tstring) >& inPaths, const [tstring](./bit7z#typedef-tstring)& outFile ) const

Compresses the given files or directories using the specified aliases.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem. Each pair in the map must follow the following format: {"path to file in the filesystem", "alias path in the archive"}.

_Parameters_:

- **inPaths**: a map of paths and corresponding aliases.
- **outFile**: the path (relative or absolute) to the output archive file.

---

### void compress( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [tstring](./bit7z#typedef-tstring) >& inPaths, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream ) const

Compresses the given files or directories using the specified aliases.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem. Each pair in the map must follow the following format: {"path to file in the filesystem", "alias path in the archive"}.

_Parameters_:

- **inPaths**: a map of paths and corresponding aliases.
- **outStream**: the standard ostream where to output the archive file.

---

### void compress( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z#typedef-tstring) >& inPaths, const [tstring](./bit7z#typedef-tstring)& outFile ) const

Compresses the given files or directories.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem.

_Parameters_:

- **inPaths**: a vector of paths.
- **outFile**: the path (relative or absolute) to the output archive file.

---

### void compress( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z#typedef-tstring) >& inPaths, [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream ) const

Compresses the given files or directories.
The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem.

_Parameters_:

- **inPaths**: a vector of paths.
- **outStream**: the standard ostream where the archive will be output.

---

### void compressDirectory( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& outFile ) const

Compresses an entire directory.

> [!NOTE]
> This method is equivalent to compressFiles with filter set to L"".

_Parameters_:

- **inDir**: the path (relative or absolute) to the input directory.
- **outFile**: the path (relative or absolute) to the output archive file.

---

### void compressDirectoryContents( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& outFile, bool recursive = true, const [tstring](./bit7z#typedef-tstring)& filter = "*" ) const

Compresses the contents of a directory.

> [!NOTE]
> Unlike compressFiles, this method includes also the metadata of the sub-folders.

_Parameters_:

- **inDir**: the path (relative or absolute) to the input directory.
- **outFile**: the path (relative or absolute) to the output archive file.
- **recursive**: (optional) if true, it searches the contents inside the sub-folders of inDir.
- **filter**: (optional) the filter to use when searching the contents inside inDir.

---

### void compressFile( const [tstring](./bit7z#typedef-tstring)& inFile, const [tstring](./bit7z#typedef-tstring)& outFile, const [tstring](./bit7z#typedef-tstring)& inputName = {} ) const

Compresses a single file.

_Parameters_:

- **inFile**: the file to be compressed.
- **outFile**: the path (relative or absolute) to the output archive file.
- **inputName**: (optional) the name to give to the compressed file inside the output archive.

---

### void compressFile( const [tstring](./bit7z#typedef-tstring)& inFile, [ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream, const [tstring](./bit7z#typedef-tstring)& inputName = {} ) const

Compresses the input file to the output stream.

_Parameters_:

- **inFile**: the file to be compressed.
- **outStream**: the output stream.
- **inputName**: (optional) the name to give to the compressed file inside the output archive.

---

### void compressFile( const [tstring](./bit7z#typedef-tstring)& inFile, [vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& outBuffer, const [tstring](./bit7z#typedef-tstring)& inputName = {} ) const

Compresses the input file to the output buffer.

_Parameters_:

- **inFile**: the file to be compressed.
- **outBuffer**: the buffer going to contain the output archive.
- **inputName**: (optional) the name to give to the compressed file inside the output archive.

---

### void compressFiles( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z#typedef-tstring) >& inFiles, const [tstring](./bit7z#typedef-tstring)& outFile ) const

Compresses a group of files.

> [!NOTE]
> Any path to a directory or to a not-existing file will be ignored!

_Parameters_:

- **inFiles**: the path (relative or absolute) to the input files.
- **outFile**: the path (relative or absolute) to the output archive file.

---

### void compressFiles( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& outFile, bool recursive = true, const [tstring](./bit7z#typedef-tstring)& filter = "*" ) const

Compresses the files contained in a directory.

_Parameters_:

- **inDir**: the path (relative or absolute) to the input directory.
- **outFile**: the path (relative or absolute) to the output archive file.
- **recursive**: (optional) if true, it searches files inside the sub-folders of inDir.
- **filter**: (optional) the filter to use when searching files inside inDir.

---

### const [BitInOutFormat](./BitInOutFormat) & compressionFormat() const noexcept

Returns the format used for creating/updating an archive.

---

### [BitCompressionLevel](./bit7z#enum-class-BitCompressionLevel) compressionLevel() const noexcept

Returns the compression level used for creating/updating an archive.

---

### [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod) compressionMethod() const noexcept

Returns the compression method used for creating/updating an archive.

---

### bool cryptHeaders() const noexcept

Returns whether the creator crypts also the headers of archives or not.

---

### uint32_t dictionarySize() const noexcept

Returns the dictionary size used for creating/updating an archive.

---

### [FileCallback](./bit7z#typedef-FileCallback) fileCallback() const

Returns the current file callback.

---

### [virtual] const [BitInFormat](./BitInFormat) &override format() const noexcept

Returns the format used for creating/updating an archive.

---

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.

---

### [OverwriteMode](./bit7z#enum-class-OverwriteMode) overwriteMode() const

Returns the current OverwriteMode.

---

### [tstring](./bit7z#typedef-tstring) password() const

Returns the password used to open, extract, or encrypt the archive.

---

### [PasswordCallback](./bit7z#typedef-PasswordCallback) passwordCallback() const

Returns the current password callback.

---

### [ProgressCallback](./bit7z#typedef-ProgressCallback) progressCallback() const

Returns the current progress callback.

---

### [RatioCallback](./bit7z#typedef-RatioCallback) ratioCallback() const

Returns the current ratio callback.

---

### bool retainDirectories() const noexcept

Returns a boolean value indicating whether the directory structure must be preserved while extracting or compressing the archive.

---

### void setCompressionLevel( [BitCompressionLevel](./bit7z#enum-class-BitCompressionLevel) level ) noexcept

Sets the compression level to be used when creating/updating an archive.

_Parameters_:

- **level**: the compression level desired.

---

### void setCompressionMethod( [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod) method )

Sets the compression method to be used when creating/updating an archive.

_Parameters_:

- **method**: the compression method desired.

---

### void setDictionarySize( uint32_t dictionarySize )

Sets the dictionary size to be used when creating/updating an archive.

_Parameters_:

- **dictionarySize**: the dictionary size desired.

---

### void setFileCallback( const [FileCallback](./bit7z#typedef-FileCallback)& callback )

Sets the function to be called when the current file being processed changes.

_Parameters_:

- **callback**: the file callback to be used.

---

### void setFormatProperty( const wchar_t(&) name, const T& value ) noexcept

Sets a property for the output archive format as described by the 7-zip documentation (e.g., [https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm](https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm)).
For example, passing the string L"tm" with a false value while creating a .7z archive will disable storing the last modified timestamps of the compressed files.

_Parameters_:

- **name**: The string name of the property to be set.
- **value**: The value to be used for the property.

---

### void setFormatProperty( const wchar_t(&) name, T value ) noexcept

Sets a property for the output archive format as described by the 7-zip documentation (e.g., [https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm](https://sevenzip.osdn.jp/chm/cmdline/switches/method.htm)).

_Parameters_:

- **name**: The string name of the property to be set.
- **value**: The value to be used for the property.

---

### void setOverwriteMode( [OverwriteMode](./bit7z#enum-class-OverwriteMode) mode )

Sets how the handler should behave when it tries to output to an existing file or buffer.

_Parameters_:

- **mode**: the [OverwriteMode](./bit7z#enum-class-OverwriteMode) to be used by the handler.

---

### [virtual] void setPassword( const [tstring](./bit7z#typedef-tstring)& password ) override

Sets up a password for the output archives.
When setting a password, the produced archives will be encrypted using the default cryptographic method of the output format. The option "crypt headers" remains unchanged, in contrast with what happens when calling the setPassword(tstring, bool) method.

> [!NOTE]
> Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

> [!NOTE]
> After a password has been set, it will be used for every subsequent operation. To disable the use of the password, you need to call the clearPassword method (inherited from BitAbstractArchiveHandler), which is equivalent to setPassword(L"").

_Parameters_:

- **password**: the password to be used when creating/updating archives.

---

### void setPassword( const [tstring](./bit7z#typedef-tstring)& password, bool cryptHeaders )

Sets up a password for the output archive.
When setting a password, the produced archive will be encrypted using the default cryptographic method of the output format. If the format is 7z, and the option "cryptHeaders" is set to true, the headers of the archive will be encrypted, resulting in a password request every time the output file will be opened.

> [!NOTE]
> Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

> [!NOTE]
> Calling setPassword with "cryptHeaders" set to true does not have effects on formats different from 7z.

> [!NOTE]
> After a password has been set, it will be used for every subsequent operation. To disable the use of the password, you need to call the clearPassword method (inherited from BitAbstractArchiveHandler), which is equivalent to setPassword(L"").

_Parameters_:

- **password**: the password to be used when creating/updating archives.
- **cryptHeaders**: if true, the headers of the output archives will be encrypted (valid only when using the 7z format).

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

### void setSolidMode( bool solidMode ) noexcept

Sets whether to use solid compression or not.

> [!NOTE]
> Setting the solid compression mode to true has effect only when using the 7z format with multiple input files.

_Parameters_:

- **solidMode**: if true, it will be used the "solid compression" method.

---

### void setStoreSymbolicLinks( bool storeSymlinks ) noexcept

Sets whether the creator will store symbolic links as links in the output archive.

_Parameters_:

- **storeSymlinks**: if true, symbolic links will be stored as links.

---

### void setThreadsCount( uint32_t threadsCount ) noexcept

Sets the number of threads to be used when creating/updating an archive.

_Parameters_:

- **threadsCount**: the number of threads desired.

---

### void setTotalCallback( const [TotalCallback](./bit7z#typedef-TotalCallback)& callback )

Sets the function to be called when the total size of an operation is available.

_Parameters_:

- **callback**: the total callback to be used.

---

### void setUpdateMode( bool canUpdate )

Sets whether the creator can update existing archives or not.
> [!WARNING]
> Deprecated since v4.0; it is provided just for an easier transition from the old v3 API.

> [!NOTE]
> If set to false, a subsequent compression operation may throw an exception if it targets an existing archive.

_Parameters_:

- **canUpdate**: if true, compressing operations will update existing archives.

---

### [virtual] void setUpdateMode( [UpdateMode](./bit7z#enum-class-UpdateMode) mode )

Sets whether and how the creator can update existing archives or not.

> [!NOTE]
> If set to UpdateMode::None, a subsequent compression operation may throw an exception if it targets an existing archive.

_Parameters_:

- **mode**: the desired update mode.

---

### void setVolumeSize( uint64_t volumeSize ) noexcept

Sets the volumeSize (in bytes) of the output archive volumes.

> [!NOTE]
> This setting has effects only when the destination archive is on the filesystem.

_Parameters_:

- **volumeSize**: The dimension of a volume.

---

### void setWordSize( uint32_t wordSize )

Sets the word size to be used when creating/updating an archive.

_Parameters_:

- **wordSize**: the word size desired.

---

### bool solidMode() const noexcept

Returns whether the archive creator uses solid compression or not.

---

### bool storeSymbolicLinks() const noexcept

Returns whether the archive creator stores symbolic links as links in the output archive.

---

### uint32_t threadsCount() const noexcept

Returns the number of threads used when creating/updating an archive (a 0 value means that it will use the 7-zip default value).

---

### [TotalCallback](./bit7z#typedef-TotalCallback) totalCallback() const

Returns the current total callback.

---

### [UpdateMode](./bit7z#enum-class-UpdateMode) updateMode() const noexcept

Returns the update mode used when updating existing archives.

---

### uint64_t volumeSize() const noexcept

Returns the volume size (in bytes) used when creating multi-volume archives (a 0 value means that all files are going in a single archive).

---

### uint32_t wordSize() const noexcept

Returns the word size used for creating/updating an archive.

---
