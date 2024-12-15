The [BitInputArchive](./BitInputArchive) class, given a handler object, allows reading/extracting the content of archives.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-buffer_t-inbuffer-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, const buffer_t& inBuffer, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-fspath-arcpath-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, const fs::path& arcPath, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-tstring-infile-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, const tstring& inFile, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-stdistream-instream-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, std::istream& inStream, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
| const tstring & | [archivePath](#const-tstring--archivepath-const-noexcept)() const noexcept |
| BitPropVariant | [archiveProperty](#bitpropvariant-archiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitInputArchive::ConstIterator | [begin](#bitinputarchiveconstiterator-begin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cbegin](#bitinputarchiveconstiterator-cbegin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cend](#bitinputarchiveconstiterator-cend-const-noexcept)() const noexcept |
| bool | [contains](#bool-contains-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [end](#bitinputarchiveconstiterator-end-const-noexcept)() const noexcept |
| void | [extractTo](#void-extractto-byte_t-buffer-stdsize_t-size-uint32_t-index--0--const)( byte_t* buffer, std::size_t size, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-byte_t-buffer-uint32_t-index--0--const)( byte_t( &buffer )[N], uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir--const)( const tstring& outDir ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir-const-stdvector-uint32_t--indices--const)( const tstring& outDir, const std::vector< uint32_t >& indices ) const |
| void | [extractTo](#void-extractto-stdarray-byte_t-n--buffer-uint32_t-index--0--const)( std::array< byte_t, N >& buffer, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdmap-tstring-stdvector-byte_t---outmap--const)( std::map< tstring, std::vector< byte_t > >& outMap ) const |
| void | [extractTo](#void-extractto-stdostream-outstream-uint32_t-index--0--const)( std::ostream& outStream, uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdvector-byte_t--outbuffer-uint32_t-index--0--const)( std::vector< byte_t >& outBuffer, uint32_t index = 0 ) const |
| BitInputArchive::ConstIterator | [find](#bitinputarchiveconstiterator-find-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| bool | [isItemEncrypted](#bool-isitemencrypted-uint32_t-index--const)( uint32_t index ) const |
| bool | [isItemFolder](#bool-isitemfolder-uint32_t-index--const)( uint32_t index ) const |
| BitArchiveItemOffset | [itemAt](#bitarchiveitemoffset-itemat-uint32_t-index--const)( uint32_t index ) const |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-uint32_t-index-bitproperty-property--const)( uint32_t index, BitProperty property ) const |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| void | [test](#void-test-const)() const |
| void | [testItem](#void-testitem-uint32_t-index--const)( uint32_t index ) const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-const-bitpropvariant-property--const)( const wchar_t* name, const BitPropVariant& property ) const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-t-value--const)( const wchar_t* name, T&& value ) const |

## Member Function Documentation

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const buffer_t& inBuffer, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitInputArchive object, opening the archive given in the input buffer.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inBuffer**: the buffer containing the input archive
- **startOffset**: (optional) whether to search for the archive's start throughout the entire file or only at the beginning. The default behavior is to search at the beginning.

---

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const fs::path& arcPath, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **arcPath**: the path to the input archive file
- **startOffset**: (optional) whether to search for the archive's start throughout the entire file or only at the beginning. The default behavior is to search at the beginning.

---

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const [tstring](./bit7z#typedef-tstring)& inFile, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inFile**: the path to the input archive file
- **startOffset**: (optional) specifies whether to search for the archive's start throughout the entire file or only at the beginning. The default behavior is to search at the beginning.

---

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitInputArchive object, opening the archive by reading the given input stream.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inStream**: the standard input stream of the input archive
- **startOffset**: (optional) whether to search for the archive's start throughout the entire file or only at the beginning. The default behavior is to search at the beginning.

---

### const [tstring](./bit7z#typedef-tstring) & archivePath() const noexcept

Returns the path to the archive (the empty string for buffer/stream archives).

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

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) find( const [tstring](./bit7z#typedef-tstring)& path ) const noexcept

Find an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns an iterator to the item with the given path, or an iterator equal to the end() iterator if no item is found.

---

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns the BitAbstractArchiveHandler object containing the settings for reading the archive.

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

### uint32_t itemsCount() const

Returns the number of items contained in the archive.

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
