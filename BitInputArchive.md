The [BitInputArchive](./BitInputArchive) class, given a handler object, allows reading/extracting the content of archives.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-tstring-in_file-)( const BitAbstractArchiveHandler& handler, const tstring& in_file ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-fspath-arc_path-)( const BitAbstractArchiveHandler& handler, const fs::path& arc_path ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-stdvector-byte_t--in_buffer-)( const BitAbstractArchiveHandler& handler, const std::vector< byte_t >& in_buffer ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-stdistream-in_stream-)( const BitAbstractArchiveHandler& handler, std::istream& in_stream ) |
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

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const [tstring](./bit7z)& in_file )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **in_file**: the path to the input archive file<br/>

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const fs::path& arc_path )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **arc_path**: the path to the input archive file<br/>

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer )

Constructs a BitInputArchive object, opening the archive given in the input buffer.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **in_buffer**: the buffer containing the input archive<br/>

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream )

Constructs a BitInputArchive object, opening the archive by reading the given input stream.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **in_stream**: the standard input stream of the input archive<br/>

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
