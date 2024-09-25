An iterator for the elements contained in an archive.

```cpp
#include <bit7z/bitinputarchive.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| bool | [operator!=](#bool-operator-const-constiterator-other--const-noexcept)( const ConstIterator& other ) const noexcept |
| reference | [operator*](#reference-operator-const-noexcept)() const noexcept |
| ConstIterator & | [operator++](#constiterator--operator-noexcept)() noexcept |
| ConstIterator | [operator++](#constiterator-operator-int--noexcept)( int ) noexcept |
| pointer | [operator->](#pointer-operator--const-noexcept)() const noexcept |
| bool | [operator==](#bool-operator-const-constiterator-other--const-noexcept)( const ConstIterator& other ) const noexcept |

## Member Function Documentation

### bool operator!=( const ConstIterator& other ) const noexcept

Compares the iterator with another iterator.

_Parameters_:

- **other**: Another iterator.

Returns whether the two iterators point to the different elements in the archive or not.

---

### reference operator*() const noexcept

Accesses the pointed-to element in the archive.

Returns a reference to the pointed-to element in the archive.

---

### ConstIterator & operator++() noexcept

Advances the iterator to the next element in the archive.

Returns the iterator pointing to the next element in the archive.

---

### ConstIterator operator++( int ) noexcept

Advances the iterator to the next element in the archive.

Returns the iterator before the advancement.

---

### pointer operator->() const noexcept

Accesses the pointed-to element in the archive.

Returns a pointer to the pointed-to element in the archive.

---

### bool operator==( const ConstIterator& other ) const noexcept

Compares the iterator with another iterator.

_Parameters_:

- **other**: Another iterator.

Returns whether the two iterators point to the same element in the archive or not.

---
