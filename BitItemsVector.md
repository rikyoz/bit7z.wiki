The [BitItemsVector](./BitItemsVector) class represents a vector of generic input items, i.e., items that can come from the filesystem, from memory buffers, or from standard streams.

```cpp
#include <bit7z/bititemsvector.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| GenericInputItemVector::const_iterator | [begin](#auto-begin-const-noexcept---genericinputitemvectorconst_iterator)() const noexcept |
| GenericInputItemVector::const_iterator | [cbegin](#auto-cbegin-const-noexcept---genericinputitemvectorconst_iterator)() const noexcept |
| GenericInputItemVector::const_iterator | [cend](#auto-cend-const-noexcept---genericinputitemvectorconst_iterator)() const noexcept |
| GenericInputItemVector::const_iterator | [end](#auto-end-const-noexcept---genericinputitemvectorconst_iterator)() const noexcept |
| void | [indexBuffer](#void-indexbuffer-const-stdvector-byte_t--inbuffer-const-tstring-name-)( const std::vector< byte_t >& inBuffer, const tstring& name ) |
| void | [indexDirectory](#void-indexdirectory-const-fspath-indir-const-tstring-filter---filterpolicy-policy--filterpolicyinclude-indexingoptions-options---)( const fs::path& inDir, const tstring& filter = {}, FilterPolicy policy = FilterPolicy::Include, IndexingOptions options = {} ) |
| void | [indexFile](#void-indexfile-const-tstring-infile-const-tstring-name---bool-followsymlinks--true-)( const tstring& inFile, const tstring& name = {}, bool followSymlinks = true ) |
| void | [indexPaths](#void-indexpaths-const-stdvector-tstring--inpaths-indexingoptions-options---)( const std::vector< tstring >& inPaths, IndexingOptions options = {} ) |
| void | [indexPathsMap](#void-indexpathsmap-const-stdmap-tstring-tstring--inpaths-indexingoptions-options---)( const std::map< tstring, tstring >& inPaths, IndexingOptions options = {} ) |
| void | [indexStream](#void-indexstream-stdistream-instream-const-tstring-name-)( std::istream& inStream, const tstring& name ) |
| const GenericInputItem & | [operator[]](#auto-operator-genericinputitemvectorsize_type-index--const---const-genericinputitem)( GenericInputItemVector::size_type index ) const |
| std::size_t | [size](#auto-size-const---stdsize_t)() const |

## Member Function Documentation

### auto begin() const noexcept -> [GenericInputItemVector](./bit7z#typedef-GenericInputItemVector)::const_iterator

Returns an iterator to the first element of the vector; if the vector is empty, the returned iterator will be equal to the end() iterator.

---

### auto cbegin() const noexcept -> [GenericInputItemVector](./bit7z#typedef-GenericInputItemVector)::const_iterator

Returns an iterator to the first element of the vector; if the vector is empty, the returned iterator will be equal to the end() iterator.

---

### auto cend() const noexcept -> [GenericInputItemVector](./bit7z#typedef-GenericInputItemVector)::const_iterator

Returns an iterator to the element following the last element of the vector; this element acts as a placeholder: attempting to access it results in undefined behavior.

---

### auto end() const noexcept -> [GenericInputItemVector](./bit7z#typedef-GenericInputItemVector)::const_iterator

Returns an iterator to the element following the last element of the vector; this element acts as a placeholder: attempting to access it results in undefined behavior.

---

### void indexBuffer( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [byte_t](./bit7z#typedef-byte_t) >& inBuffer, const [tstring](./bit7z#typedef-tstring)& name )

Indexes the given buffer, using the given name as a path when compressed in archives.

_Parameters_:

- **inBuffer**: the buffer containing the file to be indexed in the vector.
- **name**: user-defined path to be used inside archives.

---

### void indexDirectory( const fs::path& inDir, const [tstring](./bit7z#typedef-tstring)& filter = {}, [FilterPolicy](./bit7z#enum-class-FilterPolicy) policy = [FilterPolicy](./bit7z#enum-class-FilterPolicy)::Include, IndexingOptions options = {} )

Indexes the given directory, adding to the vector all the files that match the wildcard filter.

_Parameters_:

- **inDir**: the directory to be indexed.
- **filter**: (optional) the wildcard filter to be used for indexing; empty string means "index all files".
- **policy**: (optional) the filtering policy to be applied to the matched items.
- **options**: (optional) the settings to be used while indexing the given directory and all of its subdirectories.

---

### void indexFile( const [tstring](./bit7z#typedef-tstring)& inFile, const [tstring](./bit7z#typedef-tstring)& name = {}, bool followSymlinks = true )

Indexes the given file path, with an optional user-defined path to be used in output archives.

> [!NOTE]
> If a directory path is given, a BitException is thrown.

_Parameters_:

- **inFile**: the path to the filesystem file to be indexed in the vector.
- **name**: (optional) user-defined path to be used inside archives.
- **followSymlinks**: (optional) whether to follow symbolic links or not.

---

### void indexPaths( const [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [tstring](./bit7z#typedef-tstring) >& inPaths, IndexingOptions options = {} )

Indexes the given vector of filesystem paths, adding to the item vector all the files.

_Parameters_:

- **inPaths**: the vector of filesystem paths.
- **options**: (optional) the settings to be used while indexing the given directory and all of its subdirectories.

---

### void indexPathsMap( const [std::map](https://en.cppreference.com/w/cpp/container/map)< [tstring](./bit7z#typedef-tstring), [tstring](./bit7z#typedef-tstring) >& inPaths, IndexingOptions options = {} )

Indexes the given map of filesystem paths, adding to the vector all the files.

> [!NOTE]
> Map keys represent the filesystem paths to be indexed; the corresponding mapped values are the user-defined (possibly different) paths wanted inside archives.

_Parameters_:

- **inPaths**: map of filesystem paths with the corresponding user-defined path desired inside the output archive.
- **options**: (optional) the settings to be used while indexing the given directory and all of its subdirectories.

---

### void indexStream( [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inStream, const [tstring](./bit7z#typedef-tstring)& name )

Indexes the given standard input stream, using the given name as a path when compressed in archives.

_Parameters_:

- **inStream**: the standard input stream of the file to be indexed in the vector.
- **name**: user-defined path to be used inside archives.

---

### auto operator[]( [GenericInputItemVector](./bit7z#typedef-GenericInputItemVector)::size_type index ) const -> const GenericInputItem&

_Parameters_:

- **index**: the index of the desired item in the vector.

Returns a constant reference to the GenericInputItem at the given index.

---

### auto size() const -> [std::size_t](https://en.cppreference.com/w/cpp/types/size_t)

Returns the size of the items vector.

---
