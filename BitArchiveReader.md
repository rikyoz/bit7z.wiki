The [BitArchiveReader](./BitArchiveReader) class allows reading metadata of archives, as well as extracting them.

```cpp
#include <bit7z/bitarchivereader.hpp>
```

_inherits from **[BitAbstractArchiveOpener](./BitAbstractArchiveOpener)**, **[BitInputArchive](./BitInputArchive)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-buffer_t-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const buffer_t& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-stdvector-byte_t--inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const std::vector< byte_t >& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-tstring-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-tstring-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-stdistream-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, std::istream& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-stdistream-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, std::istream& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [~BitArchiveReader](#bitarchivereader-override--default)() override = default |
| const tstring & | [archivePath](#const-tstring--archivepath-const-noexcept)() const noexcept |
| [map](https://en.cppreference.com/w/cpp/container/map)< BitProperty, BitPropVariant > | [archiveProperties](#map-bitproperty-bitpropvariant--archiveproperties-const)() const |
| BitPropVariant | [archiveProperty](#bitpropvariant-archiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitInputArchive::ConstIterator | [begin](#bitinputarchiveconstiterator-begin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cbegin](#bitinputarchiveconstiterator-cbegin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cend](#bitinputarchiveconstiterator-cend-const-noexcept)() const noexcept |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| bool | [contains](#bool-contains-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [end](#bitinputarchiveconstiterator-end-const-noexcept)() const noexcept |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
| void | [extractTo](#void-extractto-byte_t-buffer-stdsize_t-size-uint32_t-index--0--const)( byte_t* buffer, std::size_t size, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-byte_t-buffer-uint32_t-index--0--const)( byte_t( &buffer )[N], uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir--const)( const tstring& outDir ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir-const-stdvector-uint32_t--indices--const)( const tstring& outDir, const std::vector< uint32_t >& indices ) const |
| void | [extractTo](#void-extractto-stdarray-byte_t-n--buffer-uint32_t-index--0--const)( std::array< byte_t, N >& buffer, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdmap-tstring-stdvector-byte_t---outmap--const)( std::map< tstring, std::vector< byte_t > >& outMap ) const |
| void | [extractTo](#void-extractto-stdostream-outstream-uint32_t-index--0--const)( std::ostream& outStream, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdvector-byte_t--outbuffer-uint32_t-index--0--const)( std::vector< byte_t >& outBuffer, uint32_t index = 0 ) const |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| uint32_t | [filesCount](#uint32_t-filescount-const)() const |
| BitInputArchive::ConstIterator | [find](#bitinputarchiveconstiterator-find-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| uint32_t | [foldersCount](#uint32_t-folderscount-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| bool | [hasEncryptedItems](#bool-hasencrypteditems-const)() const |
| bool | [isEncrypted](#bool-isencrypted-const)() const |
| bool | [isItemEncrypted](#bool-isitemencrypted-uint32_t-index--const)( uint32_t index ) const |
| bool | [isItemFolder](#bool-isitemfolder-uint32_t-index--const)( uint32_t index ) const |
| bool | [isMultiVolume](#bool-ismultivolume-const)() const |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| bool | [isSolid](#bool-issolid-const)() const |
| BitArchiveItemOffset | [itemAt](#bitarchiveitemoffset-itemat-uint32_t-index--const)( uint32_t index ) const |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-uint32_t-index-bitproperty-property--const)( uint32_t index, BitProperty property ) const |
| [vector](https://en.cppreference.com/w/cpp/container/vector)< BitArchiveItemInfo > | [items](#vector-bitarchiveiteminfo--items-const)() const |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const)() const |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |
| tstring | [password](#tstring-password-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| uint64_t | [size](#uint64_t-size-const)() const |
| void | [test](#void-test-const)() const |
| void | [testItem](#void-testitem-uint32_t-index--const)( uint32_t index ) const |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-const-bitpropvariant-property--const)( const wchar_t* name, const BitPropVariant& property ) const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-t-value--const)( const wchar_t* name, T&& value ) const |
| uint32_t | [volumesCount](#uint32_t-volumescount-const)() const |
### Static Public Members
| Return type | Name     |
|------------:|----------|
| bool | [isEncrypted](#static-bool-isencrypted-const-bit7zlibrary-lib-t-inarchive-const-bitinformat-format--bitformatauto-)( const Bit7zLibrary& lib, T&& inArchive, const BitInFormat& format = BitFormat::Auto ) |
| bool | [isHeaderEncrypted](#static-bool-isheaderencrypted-const-bit7zlibrary-lib-t-inarchive-const-bitinformat-format--bitformatauto-)( const Bit7zLibrary& lib, T&& inArchive, const BitInFormat& format = BitFormat::Auto ) |


## Member Function Documentation

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const buffer_t& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive in the input buffer.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input buffer containing the archive to be read.
- **archiveStart**: whether to search for the archive's start throughout the entire file or only at the beginning.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive in the input buffer.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input buffer containing the archive to be read.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z#typedef-tstring)& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the input file archive.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the path to the archive to be read.
- **archiveStart**: whether to search for the archive's start throughout the entire file or only at the beginning.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z#typedef-tstring)& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the input file archive.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the path to the archive to be read.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive from the standard input stream.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the standard input stream of the archive to be read.
- **archiveStart**: whether to search for the archive's start throughout the entire file or only at the beginning.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive from the standard input stream.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the standard input stream of the archive to be read.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### ~BitArchiveReader() override = default

BitArchiveReader destructor.

> [!NOTE]
> It releases the input archive file.

---

### const [tstring](./bit7z#typedef-tstring) & archivePath() const noexcept

Returns the path to the archive (the empty string for buffer/stream archives).

---

### [map](https://en.cppreference.com/w/cpp/container/map)< [BitProperty](./bit7z#enum-class-BitProperty), [BitPropVariant](./BitPropVariant) > archiveProperties() const

Returns a map of all the available (i.e., non-empty) archive properties and their respective values.

---

### [BitPropVariant](./BitPropVariant) archiveProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified archive property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) begin() const noexcept

Returns an iterator to the first element of the archive; if the archive is empty, the returned iterator will be equal to the end() iterator.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) cbegin() const noexcept

Returns an iterator to the first element of the archive; if the archive is empty, the returned iterator will be equal to the end() iterator.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) cend() const noexcept

Returns an iterator to the element following the last element of the archive; this element acts as a placeholder: attempting to access it results in undefined behavior.

---

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

---

### bool contains( const [tstring](./bit7z#typedef-tstring)& path ) const noexcept

Find if there is an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns true if and only if an item with the given path exists in the archive.

---

### const [BitInFormat](./BitInFormat) & detectedFormat() const noexcept

Returns the detected format of the file.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) end() const noexcept

Returns an iterator to the element following the last element of the archive; this element acts as a placeholder: attempting to access it results in undefined behavior.

---

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.

---

### void extractTo( [byte_t](./bit7z#typedef-byte_t)* buffer, [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) size, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **size**: the size of the output buffer (it must be equal to the unpacked size of the item to be extracted).
- **index**: the index of the file to be extracted.

---

### void extractTo( [byte_t](./bit7z#typedef-byte_t)(&) buffer, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.

---

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir ) const

Extracts the archive to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.

---

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< uint32_t >& indices ) const

Extracts the specified items to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.
- **indices**: the array of indices of the files in the archive that must be extracted.

---

### void extractTo( [std::array](https://en.cppreference.com/w/cpp/container/array)< [byte_t](./bit7z#typedef-byte_t), N >& buffer, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.

---

### void extractTo( [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) > >& outMap ) const

Extracts the content of the archive to a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **outMap**: the output map.

---

### void extractTo( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream, uint32_t index = 0 ) const

Extracts a file to the output stream.

_Parameters_:

- **outStream**: the (binary) stream where the content of the archive will be put.
- **index**: the index of the file to be extracted.

---

### void extractTo( [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& outBuffer, uint32_t index = 0 ) const

Extracts a file to the output buffer.

_Parameters_:

- **outBuffer**: the output buffer where the content of the archive will be put.
- **index**: the index of the file to be extracted.

---

### [FileCallback](./bit7z#typedef-FileCallback) fileCallback() const

Returns the current file callback.

---

### uint32_t filesCount() const

Returns the number of files contained in the archive.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) find( const [tstring](./bit7z#typedef-tstring)& path ) const noexcept

Find an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns an iterator to the item with the given path, or an iterator equal to the end() iterator if no item is found.

---

### uint32_t foldersCount() const

Returns the number of folders contained in the archive.

---

### [virtual] const [BitInFormat](./BitInFormat) &override format() const noexcept

Returns the archive format used by the archive opener.

---

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns the BitAbstractArchiveHandler object containing the settings for reading the archive.

---

### bool hasEncryptedItems() const

Returns true if and only if the archive has at least one encrypted item.

---

### bool isEncrypted() const

Returns true if and only if the archive has only encrypted items.

---

### bool isItemEncrypted( uint32_t index ) const

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is encrypted.

---

### bool isItemFolder( uint32_t index ) const

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is a folder.

---

### bool isMultiVolume() const

Returns true if and only if the archive is composed by multiple volumes.

---

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.

---

### bool isSolid() const

Returns true if and only if the archive was created using solid compression.

---

### [BitArchiveItemOffset](./BitArchiveItemOffset) itemAt( uint32_t index ) const

Retrieve the item at the given index.

_Parameters_:

- **index**: the index of the item to be retrieved.

Returns the item at the given index within the archive.

---

### [BitPropVariant](./BitPropVariant) itemProperty( uint32_t index, [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified property of an item in the archive.

_Parameters_:

- **index**: the index (in the archive) of the item.
- **property**: the property to be retrieved.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property.

---

### [vector](https://en.cppreference.com/w/cpp/container/vector)< [BitArchiveItemInfo](./BitArchiveItemInfo) > items() const

Returns a vector of all the archive items as BitArchiveItem objects.

---

### uint32_t itemsCount() const

Returns the number of items contained in the archive.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.

---

### [OverwriteMode](./bit7z#enum-class-OverwriteMode) overwriteMode() const

Returns the current OverwriteMode.

---

### uint64_t packSize() const

Returns the total compressed size of the archive content.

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

### uint64_t size() const

Returns the total uncompressed size of the archive content.

---

### void test() const

Tests the archive without extracting its content.
If the archive is not valid, a BitException is thrown!

---

### void testItem( uint32_t index ) const

Tests the item at the given index inside the archive without extracting it.
If the archive is not valid, or there's no item at the given index, a BitException is thrown!

_Parameters_:

- **index**: the index of the file to be tested.

---

### [TotalCallback](./bit7z#typedef-TotalCallback) totalCallback() const

Returns the current total callback.

---

### void useFormatProperty( const wchar_t* name, const [BitPropVariant](./BitPropVariant)& property ) const

Use the given format property to read the archive.

_Parameters_:

- **name**: the name of the property.
- **property**: the property value.

---

### void useFormatProperty( const wchar_t* name, T&& value ) const

Use the given format property to read the archive.

_Parameters_:

- **name**: the name of the property.
- **value**: the property value.

---

### uint32_t volumesCount() const

Returns the number of volumes composing the archive.

---

### [static] bool isEncrypted( const [Bit7zLibrary](./Bit7zLibrary)& lib, T&& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto )

Checks if the given archive contains only encrypted items.

> [!NOTE]
> A header-encrypted archive is also encrypted, but the contrary is not generally true.

> [!NOTE]
> An archive might contain both plain and encrypted files; in this case, this function will return false.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the archive to be read.
- **format**: the format of the input archive.

Returns true if and only if the archive has only encrypted items.

---

### [static] bool isHeaderEncrypted( const [Bit7zLibrary](./Bit7zLibrary)& lib, T&& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto )

Checks if the given archive is header-encrypted or not.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the archive to be read.
- **format**: the format of the input archive.

Returns true if and only if the archive has at least one encrypted item.

---
