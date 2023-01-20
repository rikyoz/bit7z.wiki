The [BitOutputArchive](./BitOutputArchive) class, given a creator object, allows creating new archives.

```cpp
#include <bit7z/bitoutputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-)( const BitAbstractArchiveCreator& creator ) |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-const-tstring-in_file-)( const BitAbstractArchiveCreator& creator, const tstring& in_file ) |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-const-stdvector-byte_t--in_buffer-)( const BitAbstractArchiveCreator& creator, const std::vector< byte_t >& in_buffer ) |
|  | [BitOutputArchive](#bitoutputarchive-const-bitabstractarchivecreator-creator-stdistream-in_stream-)( const BitAbstractArchiveCreator& creator, std::istream& in_stream ) |
| void | [addItems](#void-additems-const-stdvector-tstring--in_paths-)( const std::vector< tstring >& in_paths ) |
| void | [addItems](#void-additems-const-stdmap-tstring-tstring--in_paths-)( const std::map< tstring, tstring >& in_paths ) |
| void | [addFile](#void-addfile-const-tstring-in_file-const-tstring-name---)( const tstring& in_file, const tstring& name = {} ) |
| void | [addFile](#void-addfile-const-stdvector-byte_t--in_buffer-const-tstring-name-)( const std::vector< byte_t >& in_buffer, const tstring& name ) |
| void | [addFile](#void-addfile-stdistream-in_stream-const-tstring-name-)( std::istream& in_stream, const tstring& name ) |
| void | [addFiles](#void-addfiles-const-stdvector-tstring--in_files-)( const std::vector< tstring >& in_files ) |
| void | [addFiles](#void-addfiles-const-tstring-in_dir-const-tstring-filter---bool-recursive--true-)( const tstring& in_dir, const tstring& filter = "*.*", bool recursive = true ) |
| void | [addDirectory](#void-adddirectory-const-tstring-in_dir-)( const tstring& in_dir ) |
| void | [compressTo](#void-compressto-const-tstring-out_file-)( const tstring& out_file ) |
| void | [compressTo](#void-compressto-stdvector-byte_t--out_buffer-)( std::vector< byte_t >& out_buffer ) |
| void | [compressTo](#void-compressto-stdostream-out_stream-)( std::ostream& out_stream ) |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
|  | [~BitOutputArchive](#virtual-bitoutputarchive--default)() = default |

## Member Function Documentation

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator )

Constructs a BitOutputArchive object for a completely new archive.

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive.<br/>

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, const [tstring](./bit7z)& in_file )

Constructs a BitOutputArchive object, opening an (optional) input file archive.
If a non-empty input file path is passed, the corresponding archive will be opened and used as a base for the creation of the new archive. Otherwise, the class will behave as if it is creating a completely new archive.

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive and reading the (optional) input archive.
- **in_file**: (optional) the path to an input archive file.<br/>

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer )

Constructs a BitOutputArchive object, opening an input file archive from the given buffer.
If a non-empty input buffer is passed, the archive file it contains will be opened and used as a base for the creation of the new archive. Otherwise, the class will behave as if it is creating a completely new archive.

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive and reading the (optional) input archive.
- **in_buffer**: the buffer containing an input archive file.<br/>

### BitOutputArchive( const [BitAbstractArchiveCreator](./BitAbstractArchiveCreator)& creator, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream )

Constructs a BitOutputArchive object, reading an input file archive from the given [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream).

_Parameters_:

- **creator**: the reference to the [BitAbstractArchiveCreator](./BitAbstractArchiveCreator) object containing all the settings to be used for creating the new archive and reading the (optional) input archive.
- **in_stream**: the standard input stream of the input archive file.<br/>

### void addItems( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_paths )

Adds all the items that can be found by indexing the given vector of filesystem paths.

_Parameters_:

- **in_paths**: the vector of filesystem paths.<br/>

### void addItems( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [tstring](./bit7z) >& in_paths )

Adds all the items that can be found by indexing the keys of the given map of filesystem paths; the corresponding mapped values are the user-defined paths wanted inside the output archive.

_Parameters_:

- **in_paths**: map of filesystem paths with the corresponding user-defined path desired inside the output archive.<br/>

### void addFile( const [tstring](./bit7z)& in_file, const [tstring](./bit7z)& name = {} )

Adds the given file path, with an optional user-defined path to be used in the output archive.

**Note:** If a directory path is given, a BitException is thrown.

_Parameters_:

- **in_file**: the path to the filesystem file to be added to the output archive.
- **name**: (optional) user-defined path to be used inside the output archive.<br/>

### void addFile( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer, const [tstring](./bit7z)& name )

Adds the given buffer file, using the given name as a path when compressed in the output archive.

_Parameters_:

- **in_buffer**: the buffer containing the file to be added to the output archive.
- **name**: user-defined path to be used inside the output archive.<br/>

### void addFile( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream, const [tstring](./bit7z)& name )

Adds the given standard input stream, using the given name as a path when compressed in the output archive.

_Parameters_:

- **in_stream**: 
- **name**: <br/>

### void addFiles( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_files )

Adds all the files in the given vector of filesystem paths.

**Note:** Paths to directories are ignored.

_Parameters_:

- **in_files**: the vector of paths to files.<br/>

### void addFiles( const [tstring](./bit7z)& in_dir, const [tstring](./bit7z)& filter = "*.*", bool recursive = true )

Adds all the files inside the given directory path that match the given wildcard filter.

_Parameters_:

- **in_dir**: the directory where to search for files to be added to the output archive.
- **filter**: (optional) the wildcard filter to be used for searching the files.
- **recursive**: (optional) recursively search the files in the given directory and all of its subdirectories.<br/>

### void addDirectory( const [tstring](./bit7z)& in_dir )

Adds all the items inside the given directory path.

_Parameters_:

- **in_dir**: the directory where to search for items to be added to the output archive.<br/>

### void compressTo( const [tstring](./bit7z)& out_file )

Compresses all the items added to this object to the specified archive file path.

**Note:** If this object was created by passing an input archive file path, and this latter is the same as the out_file path parameter, the file will be updated.

_Parameters_:

- **out_file**: the output archive file path.<br/>

### void compressTo( [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& out_buffer )

Compresses all the items added to this object to the specified buffer.

_Parameters_:

- **out_buffer**: the output buffer.<br/>

### void compressTo( [std::ostream](https://en.cppreference.com/w/cpp/io/basic_ostream)& out_stream )

Compresses all the items added to this object to the specified buffer.

_Parameters_:

- **out_stream**: the output standard stream.<br/>

### uint32_t itemsCount() const

Returns the total number of items added to the output archive object.<br/>

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns a constant reference to the BitAbstractArchiveHandler object containing the settings for writing the output archive.<br/>

### [virtual] ~BitOutputArchive() = default

Default destructor.<br/>
