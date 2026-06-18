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
|  | [BitArchiveEditor](#bitarchiveeditor-const-bit7zlibrary-lib-const-tstring-infile-const-bitinoutformat-format-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& inFile, const BitInOutFormat& format, const tstring& password = {} ) |
| void | [addDirectory](#void-adddirectory-const-tstring-indir-)( const tstring& inDir ) |
| void | [addDirectoryContents](#void-adddirectorycontents-const-tstring-indir-const-tstring-filter-bool-recursive-)( const tstring& inDir, const tstring& filter, bool recursive ) |
| void | [addDirectoryContents](#void-adddirectorycontents-const-tstring-indir-const-tstring-filter---filterpolicy-policy--filterpolicyinclude-bool-recursive--true-)( const tstring& inDir, const tstring& filter = "*", FilterPolicy policy = FilterPolicy::Include, bool recursive = true ) |
| BitInputItem & | [addFile](#bitinputitem--addfile-buffer_t-inbuffer-const-tstring-name---delete)( buffer_t&& inBuffer, const tstring& name ) = delete |
| BitInputItem & | [addFile](#bitinputitem--addfile-const-buffer_t-inbuffer-const-tstring-name-)( const buffer_t& inBuffer, const tstring& name ) |
| BitInputItem & | [addFile](#bitinputitem--addfile-const-tstring-infile-const-tstring-name---)( const tstring& inFile, const tstring& name = {} ) |
| BitInputItem & | [addFile](#bitinputitem--addfile-stdistream-instream-const-tstring-name-)( std::istream& inStream, const tstring& name ) |
| void | [addFiles](#void-addfiles-const-stdvector-tstring--infiles-)( const std::vector< tstring >& inFiles ) |
| void | [addFiles](#void-addfiles-const-tstring-indir-const-tstring-filter-bool-recursive-)( const tstring& inDir, const tstring& filter, bool recursive ) |
| void | [addFiles](#void-addfiles-const-tstring-indir-const-tstring-filter---filterpolicy-policy--filterpolicyinclude-bool-recursive--true-)( const tstring& inDir, const tstring& filter = "*", FilterPolicy policy = FilterPolicy::Include, bool recursive = true ) |
| void | [addItems](#void-additems-const-stdmap-tstring-tstring--inpaths-)( const std::map< tstring, tstring >& inPaths ) |
| void | [addItems](#void-additems-const-stdvector-stdpair-tstring-tstring---inpaths-)( const std::vector< std::pair< tstring, tstring > >& inPaths ) |
| void | [addItems](#void-additems-const-stdvector-tstring--inpaths-)( const std::vector< tstring >& inPaths ) |
| void | [applyChanges](#void-applychanges)() |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| const BitInOutFormat & | [compressionFormat](#const-bitinoutformat--compressionformat-const-noexcept)() const noexcept |
| BitCompressionLevel | [compressionLevel](#bitcompressionlevel-compressionlevel-const-noexcept)() const noexcept |
| BitCompressionMethod | [compressionMethod](#bitcompressionmethod-compressionmethod-const-noexcept)() const noexcept |
| void | [compressTo](#void-compressto-buffer_t-outbuffer-)( buffer_t& outBuffer ) |
| void | [compressTo](#void-compressto-const-tstring-outfile-)( const tstring& outFile ) |
| void | [compressTo](#void-compressto-stdostream-outstream-)( std::ostream& outStream ) |
| const BitAbstractArchiveCreator & | [creator](#const-bitabstractarchivecreator--creator-const-noexcept)() const noexcept |
| bool | [cryptHeaders](#bool-cryptheaders-const-noexcept)() const noexcept |
| void | [deleteItem](#void-deleteitem-const-tstring-itempath-deletepolicy-policy--deletepolicyitemonly-)( const tstring& itemPath, DeletePolicy policy = DeletePolicy::ItemOnly ) |
| void | [deleteItem](#void-deleteitem-stduint32_t-index-deletepolicy-policy--deletepolicyitemonly-)( std::uint32_t index, DeletePolicy policy = DeletePolicy::ItemOnly ) |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [dictionarySize](#stduint32_t-dictionarysize-const-noexcept)() const noexcept |
| const FileCallback & | [fileCallback](#const-filecallback--filecallback-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [itemsCount](#stduint32_t-itemscount-const)() const |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const-noexcept)() const noexcept |
| const tstring & | [password](#const-tstring--password-const)() const |
| const PasswordCallback & | [passwordCallback](#const-passwordcallback--passwordcallback-const)() const |
| const ProgressCallback & | [progressCallback](#const-progresscallback--progresscallback-const)() const |
| const RatioCallback & | [ratioCallback](#const-ratiocallback--ratiocallback-const)() const |
| void | [renameItem](#void-renameitem-const-tstring-oldpath-const-tstring-newpath-)( const tstring& oldPath, const tstring& newPath ) |
| void | [renameItem](#void-renameitem-stduint32_t-index-const-tstring-newpath-)( std::uint32_t index, const tstring& newPath ) |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| void | [setCompressionLevel](#void-setcompressionlevel-bitcompressionlevel-level--noexcept)( BitCompressionLevel level ) noexcept |
| void | [setCompressionMethod](#void-setcompressionmethod-bitcompressionmethod-method-)( BitCompressionMethod method ) |
| void | [setDictionarySize](#void-setdictionarysize-stduint32_t-dictionarysize-)( std::uint32_t dictionarySize ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setFormatProperty](#void-setformatproperty-const-wchar_t-name-const-t-value--noexcept)( const wchar_t( &name )[N], const T& value ) noexcept |
| void | [setFormatProperty](#void-setformatproperty-const-wchar_t-name-t-value--noexcept)( const wchar_t( &name )[N], T value ) noexcept |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password--override)( const tstring& password ) override |
| void | [setPassword](#void-setpassword-const-tstring-password-bool-cryptheaders-)( const tstring& password, bool cryptHeaders ) |
| void | [setPassword](#void-setpassword-const-tstring-password-encryptionscope-scope-)( const tstring& password, EncryptionScope scope ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setSolidMode](#void-setsolidmode-bool-solidmode--noexcept)( bool solidMode ) noexcept |
| void | [setStoreCreationTime](#void-setstorecreationtime-bool-storecreationtime--noexcept)( bool storeCreationTime ) noexcept |
| void | [setStoreLastAccessTime](#void-setstorelastaccesstime-bool-storelastaccesstime--noexcept)( bool storeLastAccessTime ) noexcept |
| void | [setStoreLastWriteTime](#void-setstorelastwritetime-bool-storelastwritetime--noexcept)( bool storeLastWriteTime ) noexcept |
| void | [setStoreOpenFiles](#void-setstoreopenfiles-bool-storeopenfiles--noexcept)( bool storeOpenFiles ) noexcept |
| void | [setStoreSymbolicLinks](#void-setstoresymboliclinks-bool-storesymlinks--noexcept)( bool storeSymlinks ) noexcept |
| void | [setThreadsCount](#void-setthreadscount-stduint32_t-threadscount--noexcept)( std::uint32_t threadsCount ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [setUpdateMode](#void-setupdatemode-bool-canupdate-)( bool canUpdate ) |
| void | [setUpdateMode](#virtual-void-setupdatemode-updatemode-mode--override)( UpdateMode mode ) override |
| void | [setVolumeSize](#void-setvolumesize-stduint64_t-volumesize--noexcept)( std::uint64_t volumeSize ) noexcept |
| void | [setWordSize](#void-setwordsize-stduint32_t-wordsize-)( std::uint32_t wordSize ) |
| bool | [solidMode](#bool-solidmode-const-noexcept)() const noexcept |
| bool | [storeCreationTime](#bool-storecreationtime-const-noexcept)() const noexcept |
| bool | [storeLastAccessTime](#bool-storelastaccesstime-const-noexcept)() const noexcept |
| bool | [storeLastWriteTime](#bool-storelastwritetime-const-noexcept)() const noexcept |
| bool | [storeOpenFiles](#bool-storeopenfiles-const-noexcept)() const noexcept |
| bool | [storeSymbolicLinks](#bool-storesymboliclinks-const-noexcept)() const noexcept |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [threadsCount](#stduint32_t-threadscount-const-noexcept)() const noexcept |
| const TotalCallback & | [totalCallback](#const-totalcallback--totalcallback-const)() const |
| void | [updateItem](#void-updateitem-const-tstring-itempath-buffer_t-inbuffer---delete)( const tstring& itemPath, buffer_t&& inBuffer ) = delete |
| void | [updateItem](#void-updateitem-const-tstring-itempath-const-buffer_t-inbuffer-)( const tstring& itemPath, const buffer_t& inBuffer ) |
| void | [updateItem](#void-updateitem-const-tstring-itempath-const-tstring-infile-)( const tstring& itemPath, const tstring& inFile ) |
| void | [updateItem](#void-updateitem-const-tstring-itempath-stdistream-instream-)( const tstring& itemPath, std::istream& inStream ) |
| void | [updateItem](#void-updateitem-stduint32_t-index-buffer_t-inbuffer---delete)( std::uint32_t index, buffer_t&& inBuffer ) = delete |
| void | [updateItem](#void-updateitem-stduint32_t-index-const-buffer_t-inbuffer-)( std::uint32_t index, const buffer_t& inBuffer ) |
| void | [updateItem](#void-updateitem-stduint32_t-index-const-tstring-infile-)( std::uint32_t index, const tstring& inFile ) |
| void | [updateItem](#void-updateitem-stduint32_t-index-stdistream-instream-)( std::uint32_t index, std::istream& inStream ) |
| UpdateMode | [updateMode](#updatemode-updatemode-const-noexcept)() const noexcept |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [volumeSize](#stduint64_t-volumesize-const-noexcept)() const noexcept |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [wordSize](#stduint32_t-wordsize-const-noexcept)() const noexcept |

## Member Function Documentation

### BitArchiveEditor( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z#typedef-tstring)& inFile, const [BitInOutFormat](./BitInOutFormat)& format, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveEditor object, reading the given archive file path.

_Parameters_:

- **lib**: the 7z library to use.
- **inFile**: the path to an input archive file.
- **format**: the input/output archive format.
- **password**: (optional) the password needed to read the input archive.

---

### void addDirectory( const [tstring](./bit7z#typedef-tstring)& inDir )

Adds the given directory path and all its content.

_Parameters_:

- **inDir**: the path of the directory to be added to the archive.

---

### void addDirectoryContents( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& filter, bool recursive )

Adds the contents of the given directory path.
This function iterates through the specified directory and adds its contents based on the provided wildcard filter. Optionally, the operation can be recursive, meaning it will include subdirectories and their contents.

_Parameters_:

- **inDir**: the directory where to search for files to be added to the output archive.
- **filter**: the wildcard filter to be used for searching the files.
- **recursive**: recursively search the files in the given directory and all of its subdirectories.

---

### void addDirectoryContents( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& filter = "*", [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include, bool recursive = true )

Adds the contents of the given directory path.
This function iterates through the specified directory and adds its contents based on the provided wildcard filter and policy. Optionally, the operation can be recursive, meaning it will include subdirectories and their contents.

_Parameters_:

- **inDir**: the directory where to search for files to be added to the output archive.
- **filter**: (optional) the wildcard filter to be used for searching the files.
- **recursive**: (optional) recursively search the files in the given directory and all of its subdirectories.
- **policy**: (optional) the filtering policy to be applied to the matched items.

---

### [BitInputItem](./BitInputItem) & addFile( buffer_t&& inBuffer, const [tstring](./bit7z#typedef-tstring)& name ) = delete

Deleted overload preventing the addition of a temporary buffer.
The added item only keeps a reference to the buffer, which is read later when compressing; a temporary would dangle, so passing one is rejected at compile time.

---

### [BitInputItem](./BitInputItem) & addFile( const buffer_t& inBuffer, const [tstring](./bit7z#typedef-tstring)& name )

Adds the given buffer file, using the given name as a path when compressed in the output archive.

_Parameters_:

- **inBuffer**: the buffer containing the file to be added to the output archive.
- **name**: user-defined path to be used inside the output archive.

Returns a reference to the input item just added, valid until the next call that adds items to the archive.

---

### [BitInputItem](./BitInputItem) & addFile( const [tstring](./bit7z#typedef-tstring)& inFile, const [tstring](./bit7z#typedef-tstring)& name = {} )

Adds the given file path, with an optional user-defined path to be used in the output archive.

> [!NOTE]
> If a directory path is given, a BitException is thrown.

_Parameters_:

- **inFile**: the path to the filesystem file to be added to the output archive.
- **name**: (optional) user-defined path to be used inside the output archive.

Returns a reference to the input item just added, valid until the next call that adds items to the archive.

---

### [BitInputItem](./BitInputItem) & addFile( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream, const [tstring](./bit7z#typedef-tstring)& name )

Adds the given standard input stream, using the given name as a path when compressed in the output archive.

_Parameters_:

- **inStream**: the input stream to be added.
- **name**: the name of the file inside the output archive.

Returns a reference to the input item just added, valid until the next call that adds items to the archive.

---

### void addFiles( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z#typedef-tstring) >& inFiles )

Adds all the files in the given vector of filesystem paths.

> [!NOTE]
> Paths to directories are ignored.

_Parameters_:

- **inFiles**: the vector of paths to files.

---

### void addFiles( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& filter, bool recursive )

Adds all the files inside the given directory path that match the given wildcard filter.

_Parameters_:

- **inDir**: the directory where to search for files to be added to the output archive.
- **filter**: the wildcard filter to be used for searching the files.
- **recursive**: recursively search the files in the given directory and all of its subdirectories.

---

### void addFiles( const [tstring](./bit7z#typedef-tstring)& inDir, const [tstring](./bit7z#typedef-tstring)& filter = "*", [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include, bool recursive = true )

Adds all the files inside the given directory path that match the given wildcard filter.

_Parameters_:

- **inDir**: the directory where to search for files to be added to the output archive.
- **filter**: (optional) the wildcard filter to be used for searching the files.
- **recursive**: (optional) recursively search the files in the given directory and all of its subdirectories.
- **policy**: (optional) the filtering policy to be applied to the matched items.

---

### void addItems( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [tstring](./bit7z#typedef-tstring) >& inPaths )

Adds all the items that can be found by indexing the keys of the given filesystem paths map; the corresponding mapped values are the user-defined paths wanted inside the output archive.

_Parameters_:

- **inPaths**: map of filesystem paths with the corresponding user-defined path desired inside the output archive.

---

### void addItems( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [std::pair](https://en.cppreference.com/w/cpp/utility/pair)< [tstring](./bit7z#typedef-tstring), [tstring](./bit7z#typedef-tstring) > >& inPaths )

Adds all the items that can be found by indexing the keys of the given filesystem paths map; the corresponding mapped values are the user-defined paths wanted inside the output archive.

_Parameters_:

- **inPaths**: map of filesystem paths with the corresponding user-defined path desired inside the output archive.

---

### void addItems( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z#typedef-tstring) >& inPaths )

Adds all the items that can be found by indexing the given vector of filesystem paths.

_Parameters_:

- **inPaths**: the vector of filesystem paths.

---

### void applyChanges()

Applies the requested changes (i.e., rename/update/delete operations) to the input archive.

---

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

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

### void compressTo( buffer_t& outBuffer )

Compresses all the items added to this object to the specified buffer.

_Parameters_:

- **outBuffer**: the output buffer.

---

### void compressTo( const [tstring](./bit7z#typedef-tstring)& outFile )

Compresses all the items added to this object to the specified archive file path.

> [!NOTE]
> If this object was created by passing an input archive file path, and this latter is the same as the outFile path parameter, the file will be updated.

_Parameters_:

- **outFile**: the output archive file path.

---

### void compressTo( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream )

Compresses all the items added to this object to the specified buffer.

_Parameters_:

- **outStream**: the output standard stream.

---

### const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) & creator() const noexcept

Returns a constant reference to the BitAbstractArchiveHandler object containing the settings for writing the output archive.

---

### bool cryptHeaders() const noexcept

Returns whether the creator crypts also the headers of archives or not.

---

### void deleteItem( const [tstring](./bit7z#typedef-tstring)& itemPath, [DeletePolicy](./bit7z#enum-class-DeletePolicy) policy = [DeletePolicy](./bit7z#enum-class-DeletePolicy)::ItemOnly )

Marks as deleted the archive's item(s) with the specified path.

> [!NOTE]
> By default, if the marked item is a folder, only its metadata will be deleted, not the files within it. To delete the folder contents as well, set the `policy` to `DeletePolicy::RecurseDirs`.

> [!NOTE]
> The specified path must not begin with a path separator.

> [!NOTE]
> A path with a trailing separator will _only_ be considered if the policy is DeletePolicy::RecurseDirs, and will only match folders; with DeletePolicy::ItemOnly, no item will match a path with a trailing separator.

> [!NOTE]
> Generally, archives may contain multiple items with the same paths. If this is the case, all matching items will be marked as deleted according to the specified policy.

_Parameters_:

- **itemPath**: the path (in the archive) of the item to be deleted.
- **policy**: the policy to be used when deleting items.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the specified path is empty or invalid, or if no matching item could be found.

---

### void deleteItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, [DeletePolicy](./bit7z#enum-class-DeletePolicy) policy = [DeletePolicy](./bit7z#enum-class-DeletePolicy)::ItemOnly )

Marks as deleted the item at the given index.

> [!NOTE]
> By default, if the item is a folder, only its metadata is deleted, not the files within it. If instead the policy is set to DeletePolicy::RecurseDirs, then the items within the folder will also be deleted.

_Parameters_:

- **index**: the index of the item to be deleted.
- **policy**: the policy to be used when deleting items.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the index is invalid.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) dictionarySize() const noexcept

Returns the dictionary size used for creating/updating an archive.

---

### const [FileCallback](./bit7z#typedef-FileCallback) & fileCallback() const

Returns the current file callback.

---

### [virtual] const [BitInFormat](./BitInFormat) &override format() const noexcept

Returns the format used for creating/updating an archive.

---

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns a constant reference to the BitAbstractArchiveHandler object containing the settings for writing the output archive.

---

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) itemsCount() const

Returns the total number of items added to the output archive object.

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

### void renameItem( const [tstring](./bit7z#typedef-tstring)& oldPath, const [tstring](./bit7z#typedef-tstring)& newPath )

Requests to change the path of the item from oldPath to the newPath.

_Parameters_:

- **oldPath**: the old path (in the archive) of the item to be renamed.
- **newPath**: the new path (in the archive) desired for the item.

---

### void renameItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, const [tstring](./bit7z#typedef-tstring)& newPath )

Requests to change the path of the item at the specified index with the given one.

_Parameters_:

- **index**: the index of the item to be renamed.
- **newPath**: the new path (in the archive) desired for the item.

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

### void setDictionarySize( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) dictionarySize )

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

> [!WARNING]
> **Deprecated:** Since v4.1. Please use the overloaded function that takes an EncryptionScope enumerator.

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

### void setPassword( const [tstring](./bit7z#typedef-tstring)& password, [EncryptionScope](./bit7z#enum-class-EncryptionScope) scope )

Sets up a password for the output archive, specifying the encryption scope.
When setting a password, the produced archive will be encrypted using the default cryptographic method of the output format. If the format is 7z and the scope is EncryptionScope::DataAndHeaders, the archive headers will also be encrypted, resulting in a password request every time the output file will be opened.

> [!NOTE]
> Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

> [!NOTE]
> Using EncryptionScope::DataAndHeaders does not have effects on formats other than 7z.

> [!NOTE]
> After a password has been set, it will be used for every subsequent operation. To disable the use of the password, you need to call the clearPassword method (inherited from BitAbstractArchiveHandler), which is equivalent to setPassword(L"").

_Parameters_:

- **password**: the password to be used when creating/updating archives.
- **scope**: the scope of encryption; use [EncryptionScope](./bit7z#enum-class-EncryptionScope)::DataAndHeaders to also encrypt the archive headers (valid only for the 7z format).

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

### void setStoreCreationTime( bool storeCreationTime ) noexcept

Sets whether the creator will store creation timestamps of items.

_Parameters_:

- **storeCreationTime**: if true, creation timestamps of items will be stored in the output archive.

---

### void setStoreLastAccessTime( bool storeLastAccessTime ) noexcept

Sets whether the creator will store last access timestamps of items.

_Parameters_:

- **storeLastAccessTime**: if true, last access timestamps of items will be stored in the output archive.

---

### void setStoreLastWriteTime( bool storeLastWriteTime ) noexcept

Sets whether the creator will store last write timestamps of items.

> [!NOTE]
> By default, all archive formats store last write timestamps; pass false to suppress them.

_Parameters_:

- **storeLastWriteTime**: if false, last write timestamps will be omitted from the output archive.

---

### void setStoreOpenFiles( bool storeOpenFiles ) noexcept

Sets whether the creator will attempt to compress files that are locked by other processes.
When enabled, the creator opens files with shared read/write access on Windows, which is equivalent to 7-zip's -ssw switch. This allows compressing files that another process has open for writing.

> [!NOTE]
> On non-Windows platforms this setting has no effect.

_Parameters_:

- **storeOpenFiles**: if true, the creator will attempt to compress files open by other processes.

---

### void setStoreSymbolicLinks( bool storeSymlinks ) noexcept

Sets whether the creator will store symbolic links as links in the output archive.

_Parameters_:

- **storeSymlinks**: if true, symbolic links will be stored as links.

---

### void setThreadsCount( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) threadsCount ) noexcept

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

> [!WARNING]
> **Deprecated:** since v4.0. It is provided just for an easier transition from the old v3 API.

Sets whether the creator can update existing archives or not.

> [!NOTE]
> If set to false, a subsequent compression operation may throw an exception if it targets an existing archive.

_Parameters_:

- **canUpdate**: if true, compressing operations will update existing archives.

---

### [virtual] void setUpdateMode( [UpdateMode](./bit7z#enum-class-UpdateMode) mode ) override

Sets how the editor performs the update of the items in the archive.

> [!NOTE]
> BitArchiveEditor doesn't support UpdateMode::None.

_Parameters_:

- **mode**: the desired update mode (either [UpdateMode](./bit7z#enum-class-UpdateMode)::Append or [UpdateMode](./bit7z#enum-class-UpdateMode)::Overwrite).

---

### void setVolumeSize( [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) volumeSize ) noexcept

Sets the volumeSize (in bytes) of the output archive volumes.

> [!NOTE]
> This setting has effects only when the destination archive is on the filesystem.

_Parameters_:

- **volumeSize**: The dimension of a volume.

---

### void setWordSize( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) wordSize )

Sets the word size to be used when creating/updating an archive.

_Parameters_:

- **wordSize**: the word size desired.

---

### bool solidMode() const noexcept

Returns whether the archive creator uses solid compression or not.

---

### bool storeCreationTime() const noexcept

Returns true if the creator has been explicitly configured to store creation timestamps of items.

---

### bool storeLastAccessTime() const noexcept

Returns true if the creator has been explicitly configured to store last access timestamps of items.

---

### bool storeLastWriteTime() const noexcept

Returns true if the creator has been explicitly configured to store last write timestamps of items.

---

### bool storeOpenFiles() const noexcept

Returns whether the creator will attempt to compress files that are locked by other processes.

---

### bool storeSymbolicLinks() const noexcept

Returns whether the archive creator stores symbolic links as links in the output archive.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) threadsCount() const noexcept

Returns the number of threads used when creating/updating an archive (a zero value means that it will use the 7-zip default value).

---

### const [TotalCallback](./bit7z#typedef-TotalCallback) & totalCallback() const

Returns the current total callback.

---

### void updateItem( const [tstring](./bit7z#typedef-tstring)& itemPath, buffer_t&& inBuffer ) = delete

Deleted overload preventing the update from a temporary buffer.
The new data is only referenced and read later when applying changes, so the buffer must outlive the editor; a temporary would dangle.

---

### void updateItem( const [tstring](./bit7z#typedef-tstring)& itemPath, const buffer_t& inBuffer )

Requests to update the content of the item at the specified path with the data from the given buffer.

_Parameters_:

- **itemPath**: the path (in the archive) of the item to be updated.
- **inBuffer**: the buffer containing the new data for the item.

---

### void updateItem( const [tstring](./bit7z#typedef-tstring)& itemPath, const [tstring](./bit7z#typedef-tstring)& inFile )

Requests to update the content of the item at the specified path with the data from the given file.

_Parameters_:

- **itemPath**: the path (in the archive) of the item to be updated.
- **inFile**: the path to the file containing the new data for the item.

---

### void updateItem( const [tstring](./bit7z#typedef-tstring)& itemPath, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream )

Requests to update the content of the item at the specified path with the data from the given stream.

_Parameters_:

- **itemPath**: the path (in the archive) of the item to be updated.
- **inStream**: the stream of new data for the item.

---

### void updateItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, buffer_t&& inBuffer ) = delete

Deleted overload preventing the update from a temporary buffer.
The new data is only referenced and read later when applying changes, so the buffer must outlive the editor; a temporary would dangle.

---

### void updateItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, const buffer_t& inBuffer )

Requests to update the content of the item at the specified index with the data from the given buffer.

_Parameters_:

- **index**: the index of the item to be updated.
- **inBuffer**: the buffer containing the new data for the item.

---

### void updateItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, const [tstring](./bit7z#typedef-tstring)& inFile )

Requests to update the content of the item at the specified index with the data from the given file.

_Parameters_:

- **index**: the index of the item to be updated.
- **inFile**: the path to the file containing the new data for the item.

---

### void updateItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream )

Requests to update the content of the item at the specified index with the data from the given stream.

_Parameters_:

- **index**: the index of the item to be updated.
- **inStream**: the stream of new data for the item.

---

### [UpdateMode](./bit7z#enum-class-UpdateMode) updateMode() const noexcept

Returns the update mode used when updating existing archives.

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) volumeSize() const noexcept

Returns the volume size (in bytes) used when creating multi-volume archives (a zero value means that all files are going in a single archive).

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) wordSize() const noexcept

Returns the word size used for creating/updating an archive.

---
