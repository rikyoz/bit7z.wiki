An iterator for the elements contained in an archive.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| bool | [operator!=](#auto-operator-const-constiterator-other--const-noexcept---bool)( const ConstIterator& other ) const noexcept |
| reference | [operator*](#auto-operator-const-noexcept---reference)() const noexcept |
| ConstIterator & | [operator++](#auto-operator-noexcept---constiterator)() noexcept |
| ConstIterator | [operator++](#auto-operator-int--noexcept---constiterator)( int ) noexcept |
| pointer | [operator->](#auto-operator--const-noexcept---pointer)() const noexcept |
| bool | [operator==](#auto-operator-const-constiterator-other--const-noexcept---bool)( const ConstIterator& other ) const noexcept |

## Member Function Documentation

### auto operator!=( const ConstIterator& other ) const noexcept -> bool

Compares the iterator with another iterator.

_Parameters_:

- **other**: Another iterator.

Returns whether the two iterators point to the different elements in the archive or not.<br/>

### auto operator*() const noexcept -> reference

Accesses the pointed-to element in the archive.

Returns a reference to the pointed-to element in the archive.<br/>

### auto operator++() noexcept -> ConstIterator&

Advances the iterator to the next element in the archive.

Returns the iterator pointing to the next element in the archive.<br/>

### auto operator++( int ) noexcept -> ConstIterator

Advances the iterator to the next element in the archive.

Returns the iterator before the advancement.<br/>

### auto operator->() const noexcept -> pointer

Accesses the pointed-to element in the archive.

Returns a pointer to the pointed-to element in the archive.<br/>

### auto operator==( const ConstIterator& other ) const noexcept -> bool

Compares the iterator with another iterator.

_Parameters_:

- **other**: Another iterator.

Returns whether the two iterators point to the same element in the archive or not.<br/>
