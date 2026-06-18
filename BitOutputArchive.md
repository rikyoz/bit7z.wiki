The [BitOutputArchive](./BitOutputArchive) class, given a creator object, allows creating new archives.

```cpp
#include <bit7z/bitoutputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-)( const BitAbstractArchiveCreator& creator ) |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-buffer_t-inbuffer-archivestartoffset-startoffset--archivestartoffsetnone---delete)( const BitAbstractArchiveCreator& creator, buffer_t&& inBuffer, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) = delete |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-const-buffer_t-inbuffer-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveCreator& creator, const buffer_t& inBuffer, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-const-tstring-infile-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveCreator& creator, const tstring& inFile, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-stdistream-instream-archivestartoffset-startoffset--archivestartoffsetnone-)( const BitAbstractArchiveCreator& creator, std::istream& inStream, ArchiveStartOffset startOffset = ArchiveStartOffset::None ) |
|  | [~BitOutputArchive](#virtual-bitoutputarchive)() |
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
| void | [compressTo](#void-compressto-buffer_t-outbuffer-)( buffer_t& outBuffer ) |
| void | [compressTo](#void-compressto-const-tstring-outfile-)( const tstring& outFile ) |
| void | [compressTo](#void-compressto-stdostream-outstream-)( std::ostream& outStream ) |
| const BitAbstractArchiveCreator & | [creator](#const-bitabstractarchivecreator--creator-const-noexcept)() const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [itemsCount](#stduint32_t-itemscount-const)() const |

## Member Function Documentation

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator )

Constructs a BitOutputArchive object for a completely new archive.

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive.

---

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, buffer_t&& inBuffer, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None ) = delete

Deleted overload preventing the use of a temporary input buffer.
The input archive's bytes are read lazily while compressing (to copy retained items), so the buffer must outlive the BitOutputArchive; a temporary would dangle.

---

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, const buffer_t& inBuffer, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitOutputArchive object, opening an input file archive from the given buffer.
If a non-empty input buffer is passed, the archive file it contains will be opened and used as a base for the creation of the new archive. Otherwise, the class will behave as if it is creating a completely new archive.

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive and reading the (optional) input archive.
- **inBuffer**: the buffer containing an input archive file.
- **startOffset**: (optional) where to search the start of the input archive within the input file.

---

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, const [tstring](./bit7z#typedef-tstring)& inFile, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitOutputArchive object, opening an (optional) input file archive.
If a non-empty input file path is passed, the corresponding archive will be opened and used as a base for the creation of the new archive. Otherwise, the class will behave as if it is creating a completely new archive.

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive and reading the (optional) input archive.
- **inFile**: (optional) the path to an input archive file.
- **startOffset**: (optional) where to search the start of the input archive within the input file.

---

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) startOffset = [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset)::None )

Constructs a BitOutputArchive object, reading an input file archive from the given [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream).

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive and reading the (optional) input archive.
- **inStream**: the standard input stream of the input archive file.
- **startOffset**: (optional) where to search the start of the input archive within the input file.

---

### [virtual] ~BitOutputArchive()

Default destructor.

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

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns a constant reference to the BitAbstractArchiveHandler object containing the settings for writing the output archive.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) itemsCount() const

Returns the total number of items added to the output archive object.

---
