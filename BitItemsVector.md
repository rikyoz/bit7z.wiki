The [BitItemsVector](./BitItemsVector) class represents a vector of generic input items, i.e., items that can come from the filesystem, from memory buffers, or from standard streams.

```cpp
#include <bit7z/bititemsvector.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| void | [indexDirectory](#void-indexdirectory-const-fspath-in_dir-const-tstring-filter---indexingoptions-options---)( const fs::path& in_dir, const tstring& filter = {}, IndexingOptions options = {} ) |
| void | [indexPaths](#void-indexpaths-const-stdvector-tstring--in_paths-indexingoptions-options---)( const std::vector< tstring >& in_paths, IndexingOptions options = {} ) |
| void | [indexPathsMap](#void-indexpathsmap-const-stdmap-tstring-tstring--in_paths-indexingoptions-options---)( const std::map< tstring, tstring >& in_paths, IndexingOptions options = {} ) |
| void | [indexFile](#void-indexfile-const-tstring-in_file-const-tstring-name---)( const tstring& in_file, const tstring& name = {} ) |
| void | [indexBuffer](#void-indexbuffer-const-stdvector-byte_t--in_buffer-const-tstring-name-)( const std::vector< byte_t >& in_buffer, const tstring& name ) |
| void | [indexStream](#void-indexstream-stdistream-in_stream-const-tstring-name-)( std::istream& in_stream, const tstring& name ) |
| [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) | [size](#stdsize_t-size-const)() const |
| const GenericInputItem & | [operator[]](#const-genericinputitem--operator-genericinputitemvectorsize_type-index--const)( GenericInputItemVector::size_type index ) const |
| GenericInputItemVector::const_iterator | [begin](#genericinputitemvectorconst_iterator-begin-const-noexcept)() const noexcept |
| GenericInputItemVector::const_iterator | [end](#genericinputitemvectorconst_iterator-end-const-noexcept)() const noexcept |
| GenericInputItemVector::const_iterator | [cbegin](#genericinputitemvectorconst_iterator-cbegin-const-noexcept)() const noexcept |
| GenericInputItemVector::const_iterator | [cend](#genericinputitemvectorconst_iterator-cend-const-noexcept)() const noexcept |

## Member Function Documentation

### void indexDirectory( const fs::path& in_dir, const [tstring](./bit7z)& filter = {}, IndexingOptions options = {} )

Indexes the given directory, adding to the vector all the files that match the wildcard filter.

_Parameters_:

- **in_dir**: the directory to be indexed.
- **filter**: (optional) the wildcard filter to be used for indexing; empty string means "index all files".
- **options**: (optional) the settings to be used while indexing the given directory and all of its subdirectories.<br/>

### void indexPaths( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z) >& in_paths, IndexingOptions options = {} )

Indexes the given vector of filesystem paths, adding to the item vector all the files.

_Parameters_:

- **in_paths**: the vector of filesystem paths.
- **options**: (optional) the settings to be used while indexing the given directory and all of its subdirectories.<br/>

### void indexPathsMap( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z), [tstring](./bit7z) >& in_paths, IndexingOptions options = {} )

Indexes the given map of filesystem paths, adding to the vector all the files.

**Note:** Map keys represent the filesystem paths to be indexed; the corresponding mapped values are the user-defined (possibly different) paths wanted inside archives.

_Parameters_:

- **in_paths**: map of filesystem paths with the corresponding user-defined path desired inside the output archive.
- **options**: (optional) the settings to be used while indexing the given directory and all of its subdirectories.<br/>

### void indexFile( const [tstring](./bit7z)& in_file, const [tstring](./bit7z)& name = {} )

Indexes the given file path, with an optional user-defined path to be used in output archives.

**Note:** If a directory path is given, a BitException is thrown.

_Parameters_:

- **in_file**: the path to the filesystem file to be indexed in the vector.
- **name**: (optional) user-defined path to be used inside archives.<br/>

### void indexBuffer( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z) >& in_buffer, const [tstring](./bit7z)& name )

Indexes the given buffer, using the given name as a path when compressed in archives.

_Parameters_:

- **in_buffer**: the buffer containing the file to be indexed in the vector.
- **name**: user-defined path to be used inside archives.<br/>

### void indexStream( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& in_stream, const [tstring](./bit7z)& name )

Indexes the given standard input stream, using the given name as a path when compressed in archives.

_Parameters_:

- **in_stream**: the standard input stream of the file to be indexed in the vector.
- **name**: user-defined path to be used inside archives.<br/>

### [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) size() const

Returns the size of the items vector.<br/>

### const GenericInputItem & operator[]( [GenericInputItemVector](./bit7z)::size_type index ) const

_Parameters_:

- **index**: the index of the desired item in the vector.

Returns a constant reference to the GenericInputItem at the given index.<br/>

### [GenericInputItemVector](./bit7z)::const_iterator begin() const noexcept

Returns an iterator to the first element of the vector. If the vector is empty, the returned iterator will be equal to the end() iterator.<br/>

### [GenericInputItemVector](./bit7z)::const_iterator end() const noexcept

Returns an iterator to the element following the last element of the vector. This element acts as a placeholder; attempting to access it results in undefined behavior.<br/>

### [GenericInputItemVector](./bit7z)::const_iterator cbegin() const noexcept

Returns an iterator to the first element of the vector. If the vector is empty, the returned iterator will be equal to the end() iterator.<br/>

### [GenericInputItemVector](./bit7z)::const_iterator cend() const noexcept

Returns an iterator to the element following the last element of the vector. This element acts as a placeholder; attempting to access it results in undefined behavior.<br/>
