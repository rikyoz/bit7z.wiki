An iterator for the elements contained in an archive.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| const_iterator & | [operator++](#const_iterator--operator-noexcept)() noexcept |
| const_iterator | [operator++](#const_iterator-operator-int--noexcept)( int ) noexcept |
| bool | [operator==](#bool-operator-const-const_iterator-other--const-noexcept)( const const_iterator& other ) const noexcept |
| bool | [operator!=](#bool-operator-const-const_iterator-other--const-noexcept)( const const_iterator& other ) const noexcept |
| reference | [operator*](#reference-operator-noexcept)() noexcept |
| pointer | [operator->](#pointer-operator--noexcept)() noexcept |

## Member Function Documentation

### const_iterator & operator++() noexcept

Advances the iterator to the next element in the archive.

Returns the iterator pointing to the next element in the archive.<br/>

### const_iterator operator++( int ) noexcept

Advances the iterator to the next element in the archive.

Returns the iterator before the advancement.<br/>

### bool operator==( const const_iterator& other ) const noexcept

Compares the iterator with another iterator.

_Parameters_:

- **other**: Another iterator.

Returns whether the two iterators point to the same element in the archive or not.<br/>

### bool operator!=( const const_iterator& other ) const noexcept

Compares the iterator with another iterator.

_Parameters_:

- **other**: Another iterator.

Returns whether the two iterators point to the different elements in the archive or not.<br/>

### reference operator*() noexcept

Accesses the pointed-to element in the archive.

Returns a reference to the pointed-to element in the archive.<br/>

### pointer operator->() noexcept

Accesses the pointed-to element in the archive.

Returns a pointer to the pointed-to element in the archive.<br/>
