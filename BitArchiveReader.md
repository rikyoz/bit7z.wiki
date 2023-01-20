The [BitArchiveReader](./BitArchiveReader) class allows reading metadata of archives, as well as extracting them.

```cpp
#include <bit7z/bitarchivereader.hpp>
```

_inherits from **[BitAbstractArchiveOpener](./BitAbstractArchiveOpener)**, **[BitInputArchive](./BitInputArchive)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-tstring-in_archive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& in_archive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-stdvector-byte_t--in_archive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const std::vector< byte_t >& in_archive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-stdistream-in_archive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, std::istream& in_archive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [~BitArchiveReader](#bitarchivereader-override--default)() override = default |
| [map](https://en.cppreference.com/w/cpp/container/map)< BitProperty, BitPropVariant > | [archiveProperties](#map-bitproperty-bitpropvariant--archiveproperties-const)() const |
| [vector](https://en.cppreference.com/w/cpp/container/vector)< BitArchiveItemInfo > | [items](#vector-bitarchiveiteminfo--items-const)() const |
| uint32_t | [foldersCount](#uint32_t-folderscount-const)() const |
| uint32_t | [filesCount](#uint32_t-filescount-const)() const |
| uint64_t | [size](#uint64_t-size-const)() const |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |
| bool | [hasEncryptedItems](#bool-hasencrypteditems-const)() const |
| uint32_t | [volumesCount](#uint32_t-volumescount-const)() const |
| bool | [isMultiVolume](#bool-ismultivolume-const)() const |
| bool | [isSolid](#bool-issolid-const)() const |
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
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const-noexcept)() const noexcept |
| BitPropVariant | [archiveProperty](#bitpropvariant-archiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-uint32_t-index-bitproperty-property--const)( uint32_t index, BitProperty property ) const |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| bool | [isItemFolder](#bool-isitemfolder-uint32_t-index--const)( uint32_t index ) const |
| bool | [isItemEncrypted](#bool-isitemencrypted-uint32_t-index--const)( uint32_t index ) const |
| const tstring & | [archivePath](#const-tstring--archivepath-const-noexcept)() const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| void | [extract](#void-extract-const-tstring-out_dir-const-stdvector-uint32_t--indices----const)( const tstring& out_dir, const std::vector< uint32_t >& indices = {} ) const |
| void | [extract](#void-extract-stdvector-byte_t--out_buffer-uint32_t-index--0--const)( std::vector< byte_t >& out_buffer, uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdarray-byte_t-n--buffer-uint32_t-index--0--const)( std::array< byte_t, N >& buffer, uint32_t index = 0 ) const |
| void | [extract](#void-extract-byte_t-buffer-uint32_t-index--0--const)( byte_t( &buffer )[N], uint32_t index = 0 ) const |
| void | [extract](#void-extract-byte_t-buffer-stdsize_t-size-uint32_t-index--0--const)( byte_t* buffer, std::size_t size, uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdostream-out_stream-uint32_t-index--0--const)( std::ostream& out_stream, uint32_t index = 0 ) const |
| void | [extract](#void-extract-stdmap-tstring-stdvector-byte_t---out_map--const)( std::map< tstring, std::vector< byte_t > >& out_map ) const |
| void | [test](#void-test-const)() const |
| BitInputArchive::const_iterator | [begin](#bitinputarchiveconst_iterator-begin-const-noexcept)() const noexcept |
| BitInputArchive::const_iterator | [end](#bitinputarchiveconst_iterator-end-const-noexcept)() const noexcept |
| BitInputArchive::const_iterator | [cbegin](#bitinputarchiveconst_iterator-cbegin-const-noexcept)() const noexcept |
| BitInputArchive::const_iterator | [cend](#bitinputarchiveconst_iterator-cend-const-noexcept)() const noexcept |
| BitInputArchive::const_iterator | [find](#bitinputarchiveconst_iterator-find-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| bool | [contains](#bool-contains-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |

## Member Function Documentation

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z)& in_archive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z)& password = {} )

Constructs a BitArchiveReader object, opening the input file archive.

**Note:** When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **in_archive**: the path to the archive to be read.
- **format**: the format of the input archive.
- **password**: the password needed for opening the input archive.<br/>

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_archive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z)& password = {} )

Constructs a BitArchiveReader object, opening the archive in the input buffer.

**Note:** When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **in_archive**: the input buffer containing the archive to be read.
- **format**: the format of the input archive.
- **password**: the password needed for opening the input archive.<br/>

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_archive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z)& password = {} )

Constructs a BitArchiveReader object, opening the archive from the standard input stream.

**Note:** When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **in_archive**: the standard input stream of the archive to be read.
- **format**: the format of the input archive.
- **password**: the password needed for opening the input archive.<br/>

### ~BitArchiveReader() override = default

BitArchiveReader destructor.

**Note:** It releases the input archive file.<br/>

### [map](https://en.cppreference.com/w/cpp/container/map)< [BitProperty](./bit7z), [BitPropVariant](./BitPropVariant) > archiveProperties() const

Returns a map of all the available (i.e., non-empty) archive properties and their respective values.<br/>

### [vector](https://en.cppreference.com/w/cpp/container/vector)< [BitArchiveItemInfo](./BitArchiveItemInfo) > items() const

Returns a vector of all the archive items as BitArchiveItem objects.<br/>

### uint32_t foldersCount() const

Returns the number of folders contained in the archive.<br/>

### uint32_t filesCount() const

Returns the number of files contained in the archive.<br/>

### uint64_t size() const

Returns the total uncompressed size of the archive content.<br/>

### uint64_t packSize() const

Returns the total compressed size of the archive content.<br/>

### bool hasEncryptedItems() const

Returns true if and only if the archive has at least one encrypted item.<br/>

### uint32_t volumesCount() const

Returns the number of volumes composing the archive.<br/>

### bool isMultiVolume() const

Returns true if and only if the archive is composed by multiple volumes.<br/>

### bool isSolid() const

Returns true if and only if the archive was created using solid compression.<br/>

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

### const [BitInFormat](./BitInFormat) & detectedFormat() const noexcept

Returns the detected format of the file.<br/>

### [BitPropVariant](./BitPropVariant) archiveProperty( [BitProperty](./bit7z) property ) const

Gets the specified archive property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified.<br/>

### [BitPropVariant](./BitPropVariant) itemProperty( uint32_t index, [BitProperty](./bit7z) property ) const

Gets the specified property of an item in the archive.

_Parameters_:

- **index**: the index (in the archive) of the item.
- **property**: the property to be retrieved.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property.<br/>

### uint32_t itemsCount() const

Returns the number of items contained in the archive.<br/>

### bool isItemFolder( uint32_t index ) const

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is a folder.<br/>

### bool isItemEncrypted( uint32_t index ) const

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is encrypted.<br/>

### const [tstring](./bit7z) & archivePath() const noexcept

Returns the path to the archive (the empty string for buffer/stream archives).<br/>

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns the BitAbstractArchiveHandler object containing the settings for reading the archive.<br/>

### void extract( const [tstring](./bit7z)& out_dir, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< uint32_t >& indices = {} ) const

Extracts the specified items to the chosen directory.

_Parameters_:

- **out_dir**: the output directory where the extracted files will be put.
- **indices**: the array of indices of the files in the archive that must be extracted.<br/>

### void extract( [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer, uint32_t index = 0 ) const

Extracts a file to the output buffer.

_Parameters_:

- **out_buffer**: the output buffer where the content of the archive will be put.
- **index**: the index of the file to be extracted.<br/>

### void extract( [std::array](https://en.cppreference.com/w/cpp/container/array)< [byte_t](./bit7z), N >& buffer, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.<br/>

### void extract( [byte_t](./bit7z)(&) buffer, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.<br/>

### void extract( [byte_t](./bit7z)* buffer, [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) size, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **size**: the size of the output buffer (it must be equal to the unpacked size of the item to be extracted).
- **index**: the index of the file to be extracted.<br/>

### void extract( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream, uint32_t index = 0 ) const

Extracts a file to the output stream.

_Parameters_:

- **out_stream**: the (binary) stream where the content of the archive will be put.
- **index**: the index of the file to be extracted.<br/>

### void extract( [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) > >& out_map ) const

Extracts the content of the archive to a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **out_map**: the output map.<br/>

### void test() const

Tests the archive without extracting its content.
If the archive is not valid, a BitException is thrown!<br/>

### [BitInputArchive::const_iterator](./BitInputArchive::const_iterator) begin() const noexcept

Returns an iterator to the first element of the archive. If the archive is empty, the returned iterator will be equal to the end() iterator.<br/>

### [BitInputArchive::const_iterator](./BitInputArchive::const_iterator) end() const noexcept

Returns an iterator to the element following the last element of the archive. This element acts as a placeholder; attempting to access it results in undefined behavior.<br/>

### [BitInputArchive::const_iterator](./BitInputArchive::const_iterator) cbegin() const noexcept

Returns an iterator to the first element of the archive. If the archive is empty, the returned iterator will be equal to the end() iterator.<br/>

### [BitInputArchive::const_iterator](./BitInputArchive::const_iterator) cend() const noexcept

Returns an iterator to the element following the last element of the archive. This element acts as a placeholder; attempting to access it results in undefined behavior.<br/>

### [BitInputArchive::const_iterator](./BitInputArchive::const_iterator) find( const [tstring](./bit7z)& path ) const noexcept

Find an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns an iterator to the item with the given path, or an iterator equal to the end() iterator if no item is found.<br/>

### bool contains( const [tstring](./bit7z)& path ) const noexcept

Find if there is an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns true if and only if an item with the given path exists in the archive.<br/>
