The [BitInputArchive](./BitInputArchive) class, given a handler object, allows reading/extracting the content of archives.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-fspath-arcpath-)( const BitAbstractArchiveHandler& handler, const fs::path& arcPath ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-stdvector-byte_t--inbuffer-)( const BitAbstractArchiveHandler& handler, const std::vector< byte_t >& inBuffer ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-tstring-infile-)( const BitAbstractArchiveHandler& handler, const tstring& inFile ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-stdistream-instream-)( const BitAbstractArchiveHandler& handler, std::istream& inStream ) |
| const tstring & | [archivePath](#auto-archivepath-const-noexcept---const-tstring)() const noexcept |
| BitPropVariant | [archiveProperty](#auto-archiveproperty-bitproperty-property--const---bitpropvariant)( BitProperty property ) const |
| BitInputArchive::ConstIterator | [begin](#auto-begin-const-noexcept---bitinputarchiveconstiterator)() const noexcept |
| BitInputArchive::ConstIterator | [cbegin](#auto-cbegin-const-noexcept---bitinputarchiveconstiterator)() const noexcept |
| BitInputArchive::ConstIterator | [cend](#auto-cend-const-noexcept---bitinputarchiveconstiterator)() const noexcept |
| bool | [contains](#auto-contains-const-tstring-path--const-noexcept---bool)( const tstring& path ) const noexcept |
| const BitInFormat & | [detectedFormat](#auto-detectedformat-const-noexcept---const-bitinformat)() const noexcept |
| BitInputArchive::ConstIterator | [end](#auto-end-const-noexcept---bitinputarchiveconstiterator)() const noexcept |
| void | [extractTo](#void-extractto-byte_t-buffer-stdsize_t-size-uint32_t-index--0--const)( byte_t* buffer, std::size_t size, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-byte_t-buffer-uint32_t-index--0--const)( byte_t( &buffer )[N], uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir--const)( const tstring& outDir ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir-const-stdvector-uint32_t--indices--const)( const tstring& outDir, const std::vector< uint32_t >& indices ) const |
| void | [extractTo](#void-extractto-stdarray-byte_t-n--buffer-uint32_t-index--0--const)( std::array< byte_t, N >& buffer, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdmap-tstring-stdvector-byte_t---outmap--const)( std::map< tstring, std::vector< byte_t > >& outMap ) const |
| void | [extractTo](#void-extractto-stdostream-outstream-uint32_t-index--0--const)( std::ostream& outStream, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdvector-byte_t--outbuffer-uint32_t-index--0--const)( std::vector< byte_t >& outBuffer, uint32_t index = 0 ) const |
| BitInputArchive::ConstIterator | [find](#auto-find-const-tstring-path--const-noexcept---bitinputarchiveconstiterator)( const tstring& path ) const noexcept |
| const BitAbstractArchiveHandler & | [handler](#auto-handler-const-noexcept---const-bitabstractarchivehandler)() const noexcept |
| bool | [isItemEncrypted](#auto-isitemencrypted-uint32_t-index--const---bool)( uint32_t index ) const |
| bool | [isItemFolder](#auto-isitemfolder-uint32_t-index--const---bool)( uint32_t index ) const |
| BitArchiveItemOffset | [itemAt](#auto-itemat-uint32_t-index--const---bitarchiveitemoffset)( uint32_t index ) const |
| BitPropVariant | [itemProperty](#auto-itemproperty-uint32_t-index-bitproperty-property--const---bitpropvariant)( uint32_t index, BitProperty property ) const |
| uint32_t | [itemsCount](#auto-itemscount-const---uint32_t)() const |
| void | [test](#void-test-const)() const |
| void | [testItem](#void-testitem-uint32_t-index--const)( uint32_t index ) const |

## Member Function Documentation

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const fs::path& arcPath )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **arcPath**: the path to the input archive file<br/>

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& inBuffer )

Constructs a BitInputArchive object, opening the archive given in the input buffer.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inBuffer**: the buffer containing the input archive<br/>

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const [tstring](./bit7z#typedef-tstring)& inFile )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inFile**: the path to the input archive file<br/>

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream )

Constructs a BitInputArchive object, opening the archive by reading the given input stream.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inStream**: the standard input stream of the input archive<br/>

### auto archivePath() const noexcept -> const [tstring](./bit7z#typedef-tstring)&

Returns the path to the archive (the empty string for buffer/stream archives).<br/>

### auto archiveProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const -> [BitPropVariant](./BitPropVariant)

Gets the specified archive property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified.<br/>

### auto begin() const noexcept -> [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator)

Returns an iterator to the first element of the archive; if the archive is empty, the returned iterator will be equal to the end() iterator.<br/>

### auto cbegin() const noexcept -> [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator)

Returns an iterator to the first element of the archive; if the archive is empty, the returned iterator will be equal to the end() iterator.<br/>

### auto cend() const noexcept -> [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator)

Returns an iterator to the element following the last element of the archive; this element acts as a placeholder: attempting to access it results in undefined behavior.<br/>

### auto contains( const [tstring](./bit7z#typedef-tstring)& path ) const noexcept -> bool

Find if there is an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns true if and only if an item with the given path exists in the archive.<br/>

### auto detectedFormat() const noexcept -> const [BitInFormat](./BitInFormat)&

Returns the detected format of the file.<br/>

### auto end() const noexcept -> [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator)

Returns an iterator to the element following the last element of the archive; this element acts as a placeholder: attempting to access it results in undefined behavior.<br/>

### void extractTo( [byte_t](./bit7z#typedef-byte_t)* buffer, [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) size, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **size**: the size of the output buffer (it must be equal to the unpacked size of the item to be extracted).
- **index**: the index of the file to be extracted.<br/>

### void extractTo( [byte_t](./bit7z#typedef-byte_t)(&) buffer, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.<br/>

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir ) const

Extracts the archive to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.<br/>

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< uint32_t >& indices ) const

Extracts the specified items to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.
- **indices**: the array of indices of the files in the archive that must be extracted.<br/>

### void extractTo( [std::array](https://en.cppreference.com/w/cpp/container/array)< [byte_t](./bit7z#typedef-byte_t), N >& buffer, uint32_t index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **buffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.<br/>

### void extractTo( [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) > >& outMap ) const

Extracts the content of the archive to a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **outMap**: the output map.<br/>

### void extractTo( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream, uint32_t index = 0 ) const

Extracts a file to the output stream.

_Parameters_:

- **outStream**: the (binary) stream where the content of the archive will be put.
- **index**: the index of the file to be extracted.<br/>

### void extractTo( [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& outBuffer, uint32_t index = 0 ) const

Extracts a file to the output buffer.

_Parameters_:

- **outBuffer**: the output buffer where the content of the archive will be put.
- **index**: the index of the file to be extracted.<br/>

### auto find( const [tstring](./bit7z#typedef-tstring)& path ) const noexcept -> [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator)

Find an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns an iterator to the item with the given path, or an iterator equal to the end() iterator if no item is found.<br/>

### auto handler() const noexcept -> const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)&

Returns the BitAbstractArchiveHandler object containing the settings for reading the archive.<br/>

### auto isItemEncrypted( uint32_t index ) const -> bool

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is encrypted.<br/>

### auto isItemFolder( uint32_t index ) const -> bool

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is a folder.<br/>

### auto itemAt( uint32_t index ) const -> [BitArchiveItemOffset](./BitArchiveItemOffset)

Retrieve the item at the given index.

_Parameters_:

- **index**: the index of the item to be retrieved.

Returns the item at the given index within the archive.<br/>

### auto itemProperty( uint32_t index, [BitProperty](./bit7z#enum-class-BitProperty) property ) const -> [BitPropVariant](./BitPropVariant)

Gets the specified property of an item in the archive.

_Parameters_:

- **index**: the index (in the archive) of the item.
- **property**: the property to be retrieved.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property.<br/>

### auto itemsCount() const -> uint32_t

Returns the number of items contained in the archive.<br/>

### void test() const

Tests the archive without extracting its content.
If the archive is not valid, a BitException is thrown!<br/>

### void testItem( uint32_t index ) const

Tests the item at the given index inside the archive without extracting it.
If the archive is not valid, or there's no item at the given index, a BitException is thrown!

_Parameters_:

- **index**: the index of the file to be tested.<br/>
