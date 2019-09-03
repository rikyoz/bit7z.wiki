The BitArchiveInfo class allows to retrieve metadata information of archives and their content. 

```cpp
#include "bitarchiveinfo.hpp"
```

_inherits from **[BitArchiveOpener](./BitArchiveOpener)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitArchiveInfo](#bitarchiveinfo-const-bit7zlibrary-lib-const-wstring-in_file-const-bitinformat-formatbitformatauto-)( const Bit7zLibrary &lib, const wstring &in_file, const BitInFormat &format=BitFormat::Auto ) |
|  | [BitArchiveInfo](#bitarchiveinfo-const-bit7zlibrary-lib-const-vector-byte_t--in_buffer-const-bitinformat-formatbitformatauto-)( const Bit7zLibrary &lib, const vector< byte_t > &in_buffer, const BitInFormat &format=BitFormat::Auto ) |
|  | [BitArchiveInfo](#bitarchiveinfo-const-bit7zlibrary-lib-stdistream-in_stream-const-bitinformat-formatbitformatauto-)( const Bit7zLibrary &lib, std::istream &in_stream, const BitInFormat &format=BitFormat::Auto ) |
|  | [~BitArchiveInfo](#virtual-bitarchiveinfo-override)() override |
| map< BitProperty, BitPropVariant > | [archiveProperties](#map-bitproperty-bitpropvariant--archiveproperties-const)() const |
| vector< BitArchiveItem > | [items](#vector-bitarchiveitem--items-const)() const |
| uint32_t | [foldersCount](#uint32_t-folderscount-const)() const |
| uint32_t | [filesCount](#uint32_t-filescount-const)() const |
| uint64_t | [size](#uint64_t-size-const)() const |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |
| bool | [hasEncryptedItems](#bool-hasencrypteditems-const)() const |
| uint32_t | [volumesCount](#uint32_t-volumescount-const)() const |
| bool | [isMultiVolume](#bool-ismultivolume-const)() const |
| bool | [isSolid](#bool-issolid-const)() const |
| const BitInFormat & | [format](#virtual-const-bitinformat--format-const-override)() const override |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const)() const |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const)() const |
| const wstring | [password](#const-wstring-password-const)() const |
| bool | [isPasswordDefined](#bool-ispassworddefined-const)() const |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| void | [setPassword](#virtual-void-setpassword-const-wstring-password-)( const wstring &password ) |
| void | [clearPassword](#void-clearpassword)() |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback &callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback &callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback &callback ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback &callback ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback &callback ) |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const)() const |
| BitPropVariant | [getArchiveProperty](#bitpropvariant-getarchiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitPropVariant | [getItemProperty](#bitpropvariant-getitemproperty-uint32_t-index-bitproperty-property--const)( uint32_t index, BitProperty property ) const |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| bool | [isItemFolder](#bool-isitemfolder-uint32_t-index--const)( uint32_t index ) const |
| bool | [isItemEncrypted](#bool-isitemencrypted-uint32_t-index--const)( uint32_t index ) const |


## Member Function Documentation

#### BitArchiveInfo( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, const [BitInFormat](./BitInFormat) &format=BitFormat::Auto )
Constructs a BitArchiveInfo object, opening the input file archive.

**Note:** When bit7z is compiled using the BIT7Z_AUTO_FORMAT macro define, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the other hand, when BIT7Z_AUTO_FORMAT is not defined (i.e. no auto format detection available) the format argument must be specified.

<br/>

#### BitArchiveInfo( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, const [BitInFormat](./BitInFormat) &format=BitFormat::Auto )
Constructs a BitArchiveInfo object, opening the archive in the input buffer.

**Note:** When bit7z is compiled using the BIT7Z_AUTO_FORMAT macro define, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the other hand, when BIT7Z_AUTO_FORMAT is not defined (i.e. no auto format detection available) the format argument must be specified.

<br/>

#### BitArchiveInfo( const [Bit7zLibrary](./Bit7zLibrary) &lib, std::[istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream, const [BitInFormat](./BitInFormat) &format=BitFormat::Auto )
Constructs a BitArchiveInfo object, opening the archive from the standard input stream.

**Note:** When bit7z is compiled using the BIT7Z_AUTO_FORMAT macro define, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the other hand, when BIT7Z_AUTO_FORMAT is not defined (i.e. no auto format detection available) the format argument must be specified.

<br/>

#### [virtual] ~BitArchiveInfo() override
BitArchiveInfo destructor.

**Note:** It releases the input archive file. 

<br/>

#### map< [BitProperty](./bit7z), [BitPropVariant](./BitPropVariant) > archiveProperties() const
Returns a map of all the available (i.e. non empty) archive properties and their respective values. 

<br/>

#### vector< [BitArchiveItem](./BitArchiveItem) > items() const
Returns a vector of all the archive items as BitArchiveItem objects. 

<br/>

#### uint32_t foldersCount() const
Returns the number of folders contained in the archive. 

<br/>

#### uint32_t filesCount() const
Returns the number of files contained in the archive. 

<br/>

#### uint64_t size() const
Returns the total uncompressed size of the archive content. 

<br/>

#### uint64_t packSize() const
Returns the total compressed size of the archive content. 

<br/>

#### bool hasEncryptedItems() const
Returns true if and only if the archive has at least one encrypted item. 

<br/>

#### uint32_t volumesCount() const
Returns the number of volumes composing the archive. 

<br/>

#### bool isMultiVolume() const
Returns true if and only if the archive is composed by multiple volumes. 

<br/>

#### bool isSolid() const
Returns true if and only if the archive was created using solid compression. 

<br/>

#### [virtual] const [BitInFormat](./BitInFormat) & format() const override
Returns the archive format used by the archive opener. 

<br/>

#### const [BitInFormat](./BitInFormat) & extractionFormat() const
Returns the archive format used by the archive opener. 

<br/>

#### const [Bit7zLibrary](./Bit7zLibrary) & library() const
Returns the Bit7zLibrary object used by the handler. 

<br/>

#### const wstring password() const
Returns the password used to open, extract or encrypt the archive. 

<br/>

#### bool isPasswordDefined() const
Returns true if a password is defined, false otherwise. 

<br/>

#### [TotalCallback](./bit7z) totalCallback() const
Returns the current total callback. 

<br/>

#### [ProgressCallback](./bit7z) progressCallback() const
Returns the current progress callback. 

<br/>

#### [RatioCallback](./bit7z) ratioCallback() const
Returns the current ratio callback. 

<br/>

#### [FileCallback](./bit7z) fileCallback() const
Returns the current file callback. 

<br/>

#### [PasswordCallback](./bit7z) passwordCallback() const
Returns the current password callback. 

<br/>

#### [virtual] void setPassword( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &password )
Sets up a password to be used by the archive handler.

The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

**Note:** Calling setPassword when the input archive is not encrypted does not have effect on the extraction process.

<br/>

#### void clearPassword()
Clear the current password used by the handler.

Calling clearPassword() will disable the encryption/decryption of archives.

**Note:** This is equivalent to calling setPassword(L""). 

<br/>

#### void setTotalCallback( const [TotalCallback](./bit7z) &callback )
Sets the callback to be called when the total size of an operation is available.

<br/>

#### void setProgressCallback( const [ProgressCallback](./bit7z) &callback )
Sets the callback to be called when the processed size of the ongoing operation is updated.

**Note:** The percentage of completition of the current operation can be obtained by calculating static_cast<int>( ( 100.0 * processed_size ) / total_size ).

<br/>

#### void setRatioCallback( const [RatioCallback](./bit7z) &callback )
Sets the callback to be called when the input processed size and current output size of the ongoing operation are known.

**Note:** The ratio percentage of a compression operation can be obtained by calculating static_cast<int>( ( 100.0 * output_size ) / input_size ).

<br/>

#### void setFileCallback( const [FileCallback](./bit7z) &callback )
Sets the callback to be called when the currently file being processed changes.

<br/>

#### void setPasswordCallback( const [PasswordCallback](./bit7z) &callback )
Sets the callback to be called when a password is needed to complete the ongoing operation.

<br/>

#### const [BitInFormat](./BitInFormat) & detectedFormat() const
Returns the detected format of the file. 

<br/>

#### [BitPropVariant](./BitPropVariant) getArchiveProperty( [BitProperty](./bit7z) property ) const
Gets the specified archive property.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified. 

<br/>

#### [BitPropVariant](./BitPropVariant) getItemProperty( uint32_t index, [BitProperty](./bit7z) property ) const
Gets the specified property of an item in the archive.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property. 

<br/>

#### uint32_t itemsCount() const
Returns the number of items contained in the archive. 

<br/>

#### bool isItemFolder( uint32_t index ) const
Returns true if and only if the item at index is a folder. 

<br/>

#### bool isItemEncrypted( uint32_t index ) const
Returns true if and only if the item at index is encrypted. 

<br/>

