The [BitInputArchive](./BitInputArchive) class, given a handler object, allows reading/extracting the content of archives.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-bit7zfspath-arcpath-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, const bit7zfs::path& arcPath, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-buffer_t-inbuffer-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, const buffer_t& inBuffer, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-const-tstring-infile-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, const tstring& inFile, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitInputArchive](#bitinputarchive-const-bitabstractarchivehandler-handler-stdistream-instream-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveHandler& handler, std::istream& inStream, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
| bool | [archiveHasPath](#bool-archivehaspath-const-noexcept)() const noexcept |
| const tstring & | [archivePath](#const-tstring--archivepath-const-noexcept)() const noexcept |
| BitPropVariant | [archiveProperty](#bitpropvariant-archiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitInputArchive::ConstIterator | [begin](#bitinputarchiveconstiterator-begin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cbegin](#bitinputarchiveconstiterator-cbegin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cend](#bitinputarchiveconstiterator-cend-const-noexcept)() const noexcept |
| bool | [contains](#bool-contains-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [end](#bitinputarchiveconstiterator-end-const-noexcept)() const noexcept |
| void | [extractFolderTo](#void-extractfolderto-const-tstring-outdir-const-tstring-folderpath-folderpathpolicy-policy--folderpathpolicystrip--const)( const tstring& outDir, const tstring& folderPath, FolderPathPolicy policy = FolderPathPolicy::Strip ) const |
| void | [extractMatchingRegexTo](#void-extractmatchingregexto-buffer_t-outbuffer-const-tstring-regex-filterpolicy-policy--filterpolicyinclude--const)( buffer_t& outBuffer, const tstring& regex, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingRegexTo](#void-extractmatchingregexto-const-tstring-outdir-const-tstring-regex-filterpolicy-policy--filterpolicyinclude--const)( const tstring& outDir, const tstring& regex, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingTo](#void-extractmatchingto-buffer_t-outbuffer-const-tregex-regex-filterpolicy-policy--filterpolicyinclude--const)( buffer_t& outBuffer, const tregex& regex, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingTo](#void-extractmatchingto-buffer_t-outbuffer-const-tstring-itemfilter-filterpolicy-policy--filterpolicyinclude--const)( buffer_t& outBuffer, const tstring& itemFilter, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingTo](#void-extractmatchingto-const-tstring-outdir-const-tregex-regex-filterpolicy-policy--filterpolicyinclude--const)( const tstring& outDir, const tregex& regex, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractMatchingTo](#void-extractmatchingto-const-tstring-outdir-const-tstring-itemfilter-filterpolicy-policy--filterpolicyinclude--const)( const tstring& outDir, const tstring& itemFilter, FilterPolicy policy = FilterPolicy::Include ) const |
| void | [extractRootFolderContentTo](#void-extractrootfoldercontentto-const-tstring-outdir--const)( const tstring& outDir ) const |
| void | [extractTo](#void-extractto-buffer_t-outbuffer-filtercallback-filtercallback--const)( buffer_t& outBuffer, FilterCallback filterCallback ) const |
| void | [extractTo](#void-extractto-buffer_t-outbuffer-stduint32_t-index--0--const)( buffer_t& outBuffer, std::uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-buffercallback-callback-bitindicesview-indices----const)( BufferCallback callback, BitIndicesView indices = {} ) const |
| void | [extractTo](#void-extractto-byte_t-outbuffer-stdsize_t-size-stduint32_t-index--0--const)( byte_t* outBuffer, std::size_t size, std::uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-byte_t-outbuffer-stduint32_t-index--0--const)( byte_t( &outBuffer )[N], std::uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir-bitindicesview-indices----const)( const tstring& outDir, BitIndicesView indices = {} ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir-filtercallback-filtercallback--const)( const tstring& outDir, FilterCallback filterCallback ) const |
| void | [extractTo](#void-extractto-const-tstring-outdir-renamecallback-renamecallback--const)( const tstring& outDir, RenameCallback renameCallback ) const |
| void | [extractTo](#void-extractto-rawdatacallback-callback-bitindicesview-indices----const)( RawDataCallback callback, BitIndicesView indices = {} ) const |
| void | [extractTo](#void-extractto-stdarray-byte_t-n--outbuffer-stduint32_t-index--0--const)( std::array< byte_t, N >& outBuffer, std::uint32_t index = 0 ) const |
| void | [extractTo](#void-extractto-stdmap-tstring-buffer_t--outmap--const)( std::map< tstring, buffer_t >& outMap ) const |
| void | [extractTo](#void-extractto-stdostream-outstream-stduint32_t-index--0--const)( std::ostream& outStream, std::uint32_t index = 0 ) const |
| BitInputArchive::ConstIterator | [find](#bitinputarchiveconstiterator-find-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| BitInputArchive::ConstIterator | [findByName](#bitinputarchiveconstiterator-findbyname-const-tstring-name--const-noexcept)( const tstring& name ) const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| bool | [isItemEncrypted](#bool-isitemencrypted-stduint32_t-index--const)( std::uint32_t index ) const |
| bool | [isItemFolder](#bool-isitemfolder-stduint32_t-index--const)( std::uint32_t index ) const |
| BitArchiveItemOffset | [itemAt](#bitarchiveitemoffset-itemat-stduint32_t-index--const)( std::uint32_t index ) const |
| bool | [itemHasProperty](#bool-itemhasproperty-stduint32_t-index-bitproperty-property--const)( std::uint32_t index, BitProperty property ) const |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-stduint32_t-index-bitproperty-property--const)( std::uint32_t index, BitProperty property ) const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [itemsCount](#stduint32_t-itemscount-const)() const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [mainSubfileIndex](#stduint32_t-mainsubfileindex-const)() const |
| tstring | [rootFolder](#tstring-rootfolder-const)() const |
| void | [test](#void-test-bitindicesview-indices----const)( BitIndicesView indices = {} ) const |
| void | [testItem](#void-testitem-stduint32_t-index--const)( std::uint32_t index ) const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-const-bitpropvariant-property--const)( const wchar_t* name, const BitPropVariant& property ) const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-t-value--const)( const wchar_t* name, T&& value ) const |

## Member Function Documentation

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const bit7zfs::path& arcPath, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitInputArchive object, opening the input file archive.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **arcPath**: the path to the input archive file
- **startOffset**: (optional) whether to search for the archive's start throughout the entire file or only at the beginning. The default behavior is to search at the beginning.

---

### BitInputArchive( const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler)& handler, const buffer_t& inBuffer, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitInputArchive object, opening the archive given in the input buffer.

_Parameters_:

- **handler**: the reference to the [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) object containing all the settings to be used for reading the input archive
- **inBuffer**: the buffer containing the input archive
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

### bool archiveHasPath() const noexcept

Returns whether the archive has a path (i.e., filesystem archive), or not (e.g., buffer archive).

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

### void extractFolderTo( const [tstring](./bit7z#typedef-tstring)& outDir, const [tstring](./bit7z#typedef-tstring)& folderPath, [FolderPathPolicy](./bit7z#enum-class-FolderPathPolicy) policy = [FolderPathPolicy](./bit7z#enum-class-FolderPathPolicy)::Strip ) const

Extracts a folder from the archive to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted folder will be put.
- **folderPath**: the path of the folder inside the archive to be extracted.
- **policy**: (optional) the path policy to be used for extracting the folder.

---

### void extractMatchingRegexTo( buffer_t& outBuffer, const [tstring](./bit7z#typedef-tstring)& regex, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output buffer the first file in the archive that matches the given regex pattern.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **outBuffer**: the output buffer where the extracted file will be put.
- **regex**: the regex used for matching the paths of files inside the archive.
- **policy**: (optional) the filtering policy to be applied to the matched items.

---

### void extractMatchingRegexTo( const [tstring](./bit7z#typedef-tstring)& outDir, const [tstring](./bit7z#typedef-tstring)& regex, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output directory all the items whose paths match the given regex pattern.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **outDir**: the output directory where extracted files will be put.
- **regex**: the regex used for matching the paths of files inside the archive.
- **policy**: (optional) the filtering policy to be applied to the matching items.

---

### void extractMatchingTo( buffer_t& outBuffer, const [tregex](./bit7z#typedef-tregex)& regex, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output buffer the first file in the archive that matches the given regex pattern.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **outBuffer**: the output buffer where the extracted file will be put.
- **regex**: the regex used for matching the paths of files inside the archive.
- **policy**: (optional) the filtering policy to be applied to the matched items.

---

### void extractMatchingTo( buffer_t& outBuffer, const [tstring](./bit7z#typedef-tstring)& itemFilter, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output buffer the first file whose path matches the given wildcard pattern.

_Parameters_:

- **outBuffer**: the output buffer where to extract the file.
- **itemFilter**: the wildcard pattern used for matching the paths of files inside the archive.
- **policy**: (optional) the filtering policy to be applied to the matched items.

---

### void extractMatchingTo( const [tstring](./bit7z#typedef-tstring)& outDir, const [tregex](./bit7z#typedef-tregex)& regex, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output directory all the items whose paths match the given regex pattern.

> [!NOTE]
> Available only when compiling bit7z using the BIT7Z_REGEX_MATCHING preprocessor define.

_Parameters_:

- **outDir**: the output directory where extracted files will be put.
- **regex**: the regex used for matching the paths of files inside the archive.
- **policy**: (optional) the filtering policy to be applied to the matching items.

---

### void extractMatchingTo( const [tstring](./bit7z#typedef-tstring)& outDir, const [tstring](./bit7z#typedef-tstring)& itemFilter, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include ) const

Extracts to the output directory all the items whose paths match the given wildcard pattern.

_Parameters_:

- **outDir**: the output directory where extracted files will be put.
- **itemFilter**: the wildcard pattern used for matching the paths of items inside the archive.
- **policy**: (optional) the filtering policy to be applied to the matching items.

---

### void extractRootFolderContentTo( const [tstring](./bit7z#typedef-tstring)& outDir ) const

Extracts the content of the archive's root folder to the chosen directory.
The archive's root folder is the single top-level folder shared by all the items in the archive; its name is stripped from the extracted items' paths.

> [!NOTE]
> If the archive does not have a single root folder, a BitException is thrown.

_Parameters_:

- **outDir**: the output directory where the root folder's content will be put.

---

### void extractTo( buffer_t& outBuffer, [FilterCallback](./bit7z#typedef-FilterCallback) filterCallback ) const

Extracts to the output buffer the first item satisfying the given filtering criteria.

_Parameters_:

- **outBuffer**: the output buffer where the extracted file will be put.
- **filterCallback**: the filtering callback that specifies whether to extract an item or not.

---

### void extractTo( buffer_t& outBuffer, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the output buffer.

_Parameters_:

- **outBuffer**: the output buffer where the content of the archive will be put.
- **index**: (optional) the index of the file to be extracted.

---

### void extractTo( [BufferCallback](./bit7z#typedef-BufferCallback) callback, [BitIndicesView](./BitIndicesView) indices = {} ) const

Extracts the content of the archive to the buffers provided by the given BufferCallback.

_Parameters_:

- **callback**: the function providing the buffers.
- **indices**: (optional) the indices of the files in the archive that must be extracted.

---

### void extractTo( [byte_t](./bit7z#typedef-byte_t)* outBuffer, [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) size, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **outBuffer**: the pre-allocated output buffer.
- **size**: the size of the output buffer (it must be equal to the unpacked size of the item to be extracted).
- **index**: the index of the file to be extracted.

---

### void extractTo( [byte_t](./bit7z#typedef-byte_t)(&) outBuffer, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **outBuffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.

---

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir, [BitIndicesView](./BitIndicesView) indices = {} ) const

Extracts the specified items to the chosen directory.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.
- **indices**: (optional) the indices of the files in the archive that must be extracted.

---

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir, [FilterCallback](./bit7z#typedef-FilterCallback) filterCallback ) const

Extracts to the output directory all the items that satisfy the given filtering criteria.

_Parameters_:

- **outDir**: the output directory where extracted files will be put.
- **filterCallback**: the filtering callback that specifies whether to extract an item or not.

---

### void extractTo( const [tstring](./bit7z#typedef-tstring)& outDir, [RenameCallback](./bit7z#typedef-RenameCallback) renameCallback ) const

Extracts the archive to the chosen directory, specifying the names of the extracted items via a RenameCallback.

> [!NOTE]
> The callback receives the archive item being extracted and must return the path that the extracted item must have on the filesystem. If the path of the item must not change, simply return the item's path in the callback. If the item must not be extracted, return an empty string in the callback.

_Parameters_:

- **outDir**: the output directory where the extracted files will be put.
- **renameCallback**: the callback that returns the names for the extracted files.

---

### void extractTo( [RawDataCallback](./bit7z#typedef-RawDataCallback) callback, [BitIndicesView](./BitIndicesView) indices = {} ) const

Extracts the raw content of the archive to the given callback.

> [!NOTE]
> You can set a FileCallback to check the file being extracted.

_Parameters_:

- **callback**: a function providing the extracted raw data to the user.
- **indices**: (optional) the indices of the files in the archive that must be extracted.

---

### void extractTo( [std::array](https://en.cppreference.com/w/cpp/container/array)< [byte_t](./bit7z#typedef-byte_t), N >& outBuffer, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the pre-allocated output buffer.

_Parameters_:

- **outBuffer**: the pre-allocated output buffer.
- **index**: the index of the file to be extracted.

---

### void extractTo( [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), buffer_t >& outMap ) const

Extracts the content of the archive to a map of memory buffers, where the keys are the paths of the files (inside the archive), and the values are their decompressed contents.

_Parameters_:

- **outMap**: the output map.

---

### void extractTo( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& outStream, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index = 0 ) const

Extracts a file to the output stream.

_Parameters_:

- **outStream**: the (binary) stream where the content of the archive will be put.
- **index**: the index of the file to be extracted.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) find( const [tstring](./bit7z#typedef-tstring)& path ) const noexcept

Find an item in the archive that has the given path.

_Parameters_:

- **path**: the path to be searched in the archive.

Returns an iterator to the item with the given path, or an iterator equal to the end() iterator if no item is found.

---

### [BitInputArchive::ConstIterator](./BitInputArchive::ConstIterator) findByName( const [tstring](./bit7z#typedef-tstring)& name ) const noexcept

Find an item in the archive that has the given name (last component of its path within the archive).

_Parameters_:

- **name**: the name to be searched in the archive.

Returns an iterator to the item with the given name, or an iterator equal to the end() iterator if no item is found.

---

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns the BitAbstractArchiveHandler object containing the settings for reading the archive.

---

### bool isItemEncrypted( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index ) const

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is encrypted.

---

### bool isItemFolder( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index ) const

_Parameters_:

- **index**: the index of an item in the archive.

Returns true if and only if the item at the given index is a folder.

---

### [BitArchiveItemOffset](./BitArchiveItemOffset) itemAt( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index ) const

Retrieve the item at the given index.

_Parameters_:

- **index**: the index of the item to be retrieved.

Returns the item at the given index within the archive.

---

### bool itemHasProperty( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Checks whether the item at the given index has the specified property.

_Parameters_:

- **index**: the index (in the archive) of the item.
- **property**: the property to be checked for existence.

Returns true if the item has the property, false otherwise.

---

### [BitPropVariant](./BitPropVariant) itemProperty( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index, [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified property of an item in the archive.

_Parameters_:

- **index**: the index (in the archive) of the item.
- **property**: the property to be retrieved.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) itemsCount() const

Returns the number of items contained in the archive.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) mainSubfileIndex() const

Returns the index of the main subfile of the archive, if any.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the archive format doesn't have a main subfile.

---

### [tstring](./bit7z#typedef-tstring) rootFolder() const

Returns the single top-level folder that contains all of the archive's items.
The archive is considered to have a root folder only when every item is contained within the same top-level folder. There is no common root folder if the items belong to different top-level folders, if the archive contains a file at its root, or if the archive is empty.

> [!NOTE]
> The returned value is the folder's name, without any trailing path separator.

Returns the name of the archive's root folder, or an empty string if the archive does not have a single common root folder.

---

### void test( [BitIndicesView](./BitIndicesView) indices = {} ) const

Tests the archive without extracting its content.

_Parameters_:

- **indices**: (optional) the indices of the items to be tested.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the archive is not valid.

---

### void testItem( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index ) const

Tests the archive item at the given index without extracting it.

_Parameters_:

- **index**: the index of the item to be tested.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the index is not valid, or the item at the given index is not valid, or the whole archive is not valid.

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
