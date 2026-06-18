The [BitNestedArchiveReader](./BitNestedArchiveReader) class allows reading and extracting nested archives (e.g., the tarball inside a .tar.gz archive).

```cpp
#include <bit7z/bitnestedarchivereader.hpp>
```

_inherits from **[BitAbstractArchiveOpener](./BitAbstractArchiveOpener)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitNestedArchiveReader](#bitnestedarchivereader-const-bit7zlibrary-lib-const-bitinputarchive-parentarchive-const-bitinformat-format-const-tstring-password---)( const Bit7zLibrary& lib, const BitInputArchive& parentArchive, const BitInFormat& format, const tstring& password = {} ) |
|  | [BitNestedArchiveReader](#bitnestedarchivereader-const-bit7zlibrary-lib-const-bitinputarchive-parentarchive-stduint32_t-index-const-bitinformat-format-const-tstring-password---)( const Bit7zLibrary& lib, const BitInputArchive& parentArchive, std::uint32_t index, const BitInFormat& format, const tstring& password = {} ) |
| BitPropVariant | [archiveProperty](#bitpropvariant-archiveproperty-bitproperty-property--const)( BitProperty property ) const |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const-noexcept)() const noexcept |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
| void | [extractTo](#void-extractto-const-tstring-outdir--const)( const tstring& outDir ) const |
| void | [extractTo](#void-extractto-stdmap-tstring-buffer_t--outmap--const)( std::map< tstring, buffer_t >& outMap ) const |
| const FileCallback & | [fileCallback](#const-filecallback--filecallback-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-stduint32_t-index-bitproperty-property--const)( std::uint32_t index, BitProperty property ) const |
| [std::vector](https://en.cppreference.com/w/cpp/container/vector)< BitArchiveItemInfo > | [items](#stdvector-bitarchiveiteminfo--items-const)() const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [itemsCount](#stduint32_t-itemscount-const)() const |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [maxMemoryUsage](#stduint64_t-maxmemoryusage-const-noexcept)() const noexcept |
| [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) | [openCount](#stdsize_t-opencount-const)() const |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const-noexcept)() const noexcept |
| const tstring & | [password](#const-tstring--password-const)() const |
| const PasswordCallback & | [passwordCallback](#const-passwordcallback--passwordcallback-const)() const |
| const ProgressCallback & | [progressCallback](#const-progresscallback--progresscallback-const)() const |
| const RatioCallback & | [ratioCallback](#const-ratiocallback--ratiocallback-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setMaxMemoryUsage](#void-setmaxmemoryusage-stduint64_t-value--noexcept)( std::uint64_t value ) noexcept |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [test](#void-test-const)() const |
| const TotalCallback & | [totalCallback](#const-totalcallback--totalcallback-const)() const |

## Member Function Documentation

### BitNestedArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInputArchive](./BitInputArchive)& parentArchive, const [BitInFormat](./BitInFormat)& format, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitNestedArchiveReader object of the first item in the parent archive.

> [!NOTE]
> The constructor doesn't open the archive, it will be opened only when needed.

_Parameters_:

- **lib**: the 7z library used.
- **parentArchive**: the parent archive containing the nested archive.
- **format**: the format of the nested archive.
- **password**: (optional) the password needed for opening the nested archive.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the format is BitFormat::Auto (automatic format detection of nested archives is not supported).

---

### BitNestedArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInputArchive](./BitInputArchive)& parentArchive, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, const [BitInFormat](./BitInFormat)& format, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitNestedArchiveReader object.

> [!NOTE]
> The constructor doesn't open the archive, it will be opened only when needed.

_Parameters_:

- **lib**: the 7z library used.
- **parentArchive**: the parent archive containing the nested archive.
- **index**: the index of the nested archive within the parent archive.
- **format**: the format of the nested archive.
- **password**: (optional) the password needed for opening the nested archive.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the format is BitFormat::Auto (automatic format detection of nested archives is not supported).

---

### [BitPropVariant](./BitPropVariant) archiveProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified archive property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified.

---

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

---

### const [BitInFormat](./BitInFormat) & detectedFormat() const noexcept

Returns the detected format of the file.

---

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.

---

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir ) const

Extracts the archive to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.

---

### void extractTo( [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), buffer_t >& outMap ) const

Extracts the content of the archive to a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **outMap**: the output map.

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

### [BitPropVariant](./BitPropVariant) itemProperty( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified property of an item in the archive.

_Parameters_:

- **index**: the index (in the archive) of the item.
- **property**: the property to be retrieved.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property.

---

### [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [BitArchiveItemInfo](./BitArchiveItemInfo) > items() const

Returns a vector of all the archive items as BitArchiveItem objects.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) itemsCount() const

Returns the number of items contained in the archive.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) maxMemoryUsage() const noexcept

Returns the max memory usage limit applied while extracting the parent archive.

---

### [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) openCount() const

Returns the number of times the parent archive was extracted, and the nested archive was opened.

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

### void setMaxMemoryUsage( [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Sets the max memory usage limit to be used while extracting the parent archive.

_Parameters_:

- **value**: the max memory limit to be used (in bytes).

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

### void test() const

Tests the archive without extracting its content.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the archive is not valid.

---

### const [TotalCallback](./bit7z#typedef-TotalCallback) & totalCallback() const

Returns the current total callback.

---
