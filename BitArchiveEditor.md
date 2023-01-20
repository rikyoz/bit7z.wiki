The [BitArchiveEditor](./BitArchiveEditor) class allows creating new file archives or updating old ones.
Update operations supported are the addition of new items, as well as renaming/updating/deleting old items;

```cpp
#include <bit7z/bitarchiveeditor.hpp>
```

_inherits from **[BitArchiveWriter](./BitArchiveWriter)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitArchiveEditor](#bitarchiveeditor-const-bit7zlibrary-lib-const-tstring-in_file-const-bitinoutformat-format-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& in_file, const BitInOutFormat& format, const tstring& password = {} ) |
| void | [setUpdateMode](#virtual-void-setupdatemode-updatemode-mode--override)( UpdateMode mode ) override |
| void | [renameItem](#void-renameitem-uint32_t-index-const-tstring-new_path-)( uint32_t index, const tstring& new_path ) |
| void | [renameItem](#void-renameitem-const-tstring-old_path-const-tstring-new_path-)( const tstring& old_path, const tstring& new_path ) |
| void | [updateItem](#void-updateitem-uint32_t-index-const-tstring-in_file-)( uint32_t index, const tstring& in_file ) |
| void | [updateItem](#void-updateitem-uint32_t-index-const-stdvector-byte_t--in_buffer-)( uint32_t index, const std::vector< byte_t >& in_buffer ) |
| void | [updateItem](#void-updateitem-uint32_t-index-stdistream-in_stream-)( uint32_t index, std::istream& in_stream ) |
| void | [updateItem](#void-updateitem-const-tstring-item_path-const-tstring-in_file-)( const tstring& item_path, const tstring& in_file ) |
| void | [updateItem](#void-updateitem-const-tstring-item_path-const-stdvector-byte_t--in_buffer-)( const tstring& item_path, const std::vector< byte_t >& in_buffer ) |
| void | [updateItem](#void-updateitem-const-tstring-item_path-istream-in_stream-)( const tstring& item_path, istream& in_stream ) |
| void | [deleteItem](#void-deleteitem-uint32_t-index-)( uint32_t index ) |
| void | [deleteItem](#void-deleteitem-const-tstring-item_path-)( const tstring& item_path ) |
| void | [applyChanges](#void-applychanges)() |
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
| void | [addItems](#void-additems-const-stdvector-tstring--in_paths-)( const std::vector< tstring >& in_paths ) |
| void | [addItems](#void-additems-const-stdmap-tstring-tstring--in_paths-)( const std::map< tstring, tstring >& in_paths ) |
| void | [addFile](#void-addfile-const-tstring-in_file-const-tstring-name---)( const tstring& in_file, const tstring& name = {} ) |
| void | [addFile](#void-addfile-const-stdvector-byte_t--in_buffer-const-tstring-name-)( const std::vector< byte_t >& in_buffer, const tstring& name ) |
| void | [addFile](#void-addfile-stdistream-in_stream-const-tstring-name-)( std::istream& in_stream, const tstring& name ) |
| void | [addFiles](#void-addfiles-const-stdvector-tstring--in_files-)( const std::vector< tstring >& in_files ) |
| void | [addFiles](#void-addfiles-const-tstring-in_dir-const-tstring-filter---bool-recursive--true-)( const tstring& in_dir, const tstring& filter = "*.*", bool recursive = true ) |
| void | [addDirectory](#void-adddirectory-const-tstring-in_dir-)( const tstring& in_dir ) |
| void | [compressTo](#void-compressto-const-tstring-out_file-)( const tstring& out_file ) |
| void | [compressTo](#void-compressto-stdvector-byte_t--out_buffer-)( std::vector< byte_t >& out_buffer ) |
| void | [compressTo](#void-compressto-stdostream-out_stream-)( std::ostream& out_stream ) |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |

## Member Function Documentation

### BitArchiveEditor( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z)& in_file, const [BitInOutFormat](./BitInOutFormat)& format, const [tstring](./bit7z)& password = {} )

Constructs a BitArchiveEditor object, reading the given archive file path.

_Parameters_:

- **lib**: the 7z library to use.
- **in_file**: the path to an input archive file.
- **format**: the input/output archive format.
- **password**: (optional) the password needed to read the input archive.<br/>

### [virtual] void setUpdateMode( [UpdateMode](./bit7z) mode ) override

Sets how the editor performs the update of the items in the archive.

**Note:** BitArchiveEditor doesn't support UpdateMode::None.

_Parameters_:

- **mode**: the desired update mode (either [UpdateMode](./bit7z)::Append or [UpdateMode](./bit7z)::Overwrite).<br/>

### void renameItem( uint32_t index, const [tstring](./bit7z)& new_path )

Requests to change the path of the item at the specified index with the given one.

_Parameters_:

- **index**: the index of the item to be renamed.
- **new_path**: the new path (in the archive) desired for the item.<br/>

### void renameItem( const [tstring](./bit7z)& old_path, const [tstring](./bit7z)& new_path )

Requests to change the path of the item from old_path to the new_path.

_Parameters_:

- **old_path**: the old path (in the archive) of the item to be renamed.
- **new_path**: the new path (in the archive) desired for the item.<br/>

### void updateItem( uint32_t index, const [tstring](./bit7z)& in_file )

Requests to update the content of the item at the specified index with the data from the given file.

_Parameters_:

- **index**: the index of the item to be updated.
- **in_file**: the path to the file containing the new data for the item.<br/>

### void updateItem( uint32_t index, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer )

Requests to update the content of the item at the specified index with the data from the given buffer.

_Parameters_:

- **index**: the index of the item to be updated.
- **in_buffer**: the buffer containing the new data for the item.<br/>

### void updateItem( uint32_t index, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream )

Requests to update the content of the item at the specified index with the data from the given stream.

_Parameters_:

- **index**: the index of the item to be updated.
- **in_stream**: the stream of new data for the item.<br/>

### void updateItem( const [tstring](./bit7z)& item_path, const [tstring](./bit7z)& in_file )

Requests to update the content of the item at the specified path with the data from the given file.

_Parameters_:

- **item_path**: the path (in the archive) of the item to be updated.
- **in_file**: the path to the file containing the new data for the item.<br/>

### void updateItem( const [tstring](./bit7z)& item_path, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer )

Requests to update the content of the item at the specified path with the data from the given buffer.

_Parameters_:

- **item_path**: the path (in the archive) of the item to be updated.
- **in_buffer**: the buffer containing the new data for the item.<br/>

### void updateItem( const [tstring](./bit7z)& item_path, [istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream )

Requests to update the content of the item at the specified path with the data from the given stream.

_Parameters_:

- **item_path**: the path (in the archive) of the item to be updated.
- **in_stream**: the stream of new data for the item.<br/>

### void deleteItem( uint32_t index )

Marks the item at the given index as deleted.

_Parameters_:

- **index**: the index of the item to be deleted.<br/>

### void deleteItem( const [tstring](./bit7z)& item_path )

Marks the item at the given path (in the archive) as deleted.

_Parameters_:

- **item_path**: the path (in the archive) of the item to be deleted.<br/>

### void applyChanges()

Applies the requested changes (i.e., rename/update/delete operations) to the input archive.<br/>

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

### void addItems( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_paths )

Adds all the items that can be found by indexing the given vector of filesystem paths.

_Parameters_:

- **in_paths**: the vector of filesystem paths.<br/>

### void addItems( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [tstring](./bit7z) >& in_paths )

Adds all the items that can be found by indexing the keys of the given map of filesystem paths; the corresponding mapped values are the user-defined paths wanted inside the output archive.

_Parameters_:

- **in_paths**: map of filesystem paths with the corresponding user-defined path desired inside the output archive.<br/>

### void addFile( const [tstring](./bit7z)& in_file, const [tstring](./bit7z)& name = {} )

Adds the given file path, with an optional user-defined path to be used in the output archive.

**Note:** If a directory path is given, a BitException is thrown.

_Parameters_:

- **in_file**: the path to the filesystem file to be added to the output archive.
- **name**: (optional) user-defined path to be used inside the output archive.<br/>

### void addFile( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer, const [tstring](./bit7z)& name )

Adds the given buffer file, using the given name as a path when compressed in the output archive.

_Parameters_:

- **in_buffer**: the buffer containing the file to be added to the output archive.
- **name**: user-defined path to be used inside the output archive.<br/>

### void addFile( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream, const [tstring](./bit7z)& name )

Adds the given standard input stream, using the given name as a path when compressed in the output archive.

_Parameters_:

- **in_stream**: 
- **name**: <br/>

### void addFiles( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_files )

Adds all the files in the given vector of filesystem paths.

**Note:** Paths to directories are ignored.

_Parameters_:

- **in_files**: the vector of paths to files.<br/>

### void addFiles( const [tstring](./bit7z)& in_dir, const [tstring](./bit7z)& filter = "*.*", bool recursive = true )

Adds all the files inside the given directory path that match the given wildcard filter.

_Parameters_:

- **in_dir**: the directory where to search for files to be added to the output archive.
- **filter**: (optional) the wildcard filter to be used for searching the files.
- **recursive**: (optional) recursively search the files in the given directory and all of its subdirectories.<br/>

### void addDirectory( const [tstring](./bit7z)& in_dir )

Adds all the items inside the given directory path.

_Parameters_:

- **in_dir**: the directory where to search for items to be added to the output archive.<br/>

### void compressTo( const [tstring](./bit7z)& out_file )

Compresses all the items added to this object to the specified archive file path.

**Note:** If this object was created by passing an input archive file path, and this latter is the same as the out_file path parameter, the file will be updated.

_Parameters_:

- **out_file**: the output archive file path.<br/>

### void compressTo( [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer )

Compresses all the items added to this object to the specified buffer.

_Parameters_:

- **out_buffer**: the output buffer.<br/>

### void compressTo( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream )

Compresses all the items added to this object to the specified buffer.

_Parameters_:

- **out_stream**: the output standard stream.<br/>

### uint32_t itemsCount() const

Returns the total number of items added to the output archive object.<br/>

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns a constant reference to the BitAbstractArchiveHandler object containing the settings for writing the output archive.<br/>
