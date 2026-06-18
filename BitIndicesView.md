A non-owning, read-only view over a contiguous sequence of archive item indices.
[BitIndicesView](./BitIndicesView) is essentially a C++11-compatible equivalent of `std::span< const [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) >`. It implicitly converts from the most common index containers (a single index, an [IndicesVector](./bit7z#typedef-IndicesVector), a C array, a [std::array](https://en.cppreference.com/w/cpp/container/array), or an initializer list), so that the extraction and testing methods can accept any of them through a single parameter type.

```cpp
#include <bit7z/bitindicesview.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| constexpr | [BitIndicesView](#constexpr-bitindicesview-noexcept)() noexcept |
|  | [BitIndicesView](#bitindicesview-const-indicesvector-indices--noexcept)( const IndicesVector& indices ) noexcept |
| constexpr | [BitIndicesView](#constexpr-bitindicesview-const-stdarray-u-n--indices--noexcept)( const std::array< U, N >& indices ) noexcept |
| constexpr | [BitIndicesView](#constexpr-bitindicesview-const_reference-index--noexcept)( const_reference index ) noexcept |
| constexpr | [BitIndicesView](#constexpr-bitindicesview-element_type-indices--noexcept)( element_type( &indices )[N] ) noexcept |
|  | [BitIndicesView](#bitindicesview-stdinitializer_list-value_type--indices--noexcept)( std::initializer_list< value_type > indices ) noexcept |
| iterator | [begin](#iterator-begin-const-noexcept)() const noexcept |
| const_iterator | [cbegin](#const_iterator-cbegin-const-noexcept)() const noexcept |
| const_iterator | [cend](#const_iterator-cend-const-noexcept)() const noexcept |
| const_pointer | [data](#const_pointer-data-const-noexcept)() const noexcept |
| bool | [empty](#bool-empty-const-noexcept)() const noexcept |
| iterator | [end](#iterator-end-const-noexcept)() const noexcept |
| size_type | [size](#size_type-size-const-noexcept)() const noexcept |

## Member Function Documentation

### constexpr BitIndicesView() noexcept

Constructs an empty BitIndicesView.

---

### BitIndicesView( const [IndicesVector](./bit7z#typedef-IndicesVector)& indices ) noexcept

Constructs a BitIndicesView referencing the indices stored in the given vector.

> [!NOTE]
> This constructor can't be constexpr until C++20 due to [std::vector](https://en.cppreference.com/w/cpp/container/vector)'s methods.

_Parameters_:

- **indices**: the vector of indices to be viewed.

---

### constexpr BitIndicesView( const [std::array](https://en.cppreference.com/w/cpp/container/array)< U, N >& indices ) noexcept

Constructs a BitIndicesView referencing the indices stored in the given [std::array](https://en.cppreference.com/w/cpp/container/array).

_Parameters_:

- **indices**: the array of indices to be viewed.

---

### constexpr BitIndicesView( const_reference index ) noexcept

Constructs a BitIndicesView referencing a single index.

_Parameters_:

- **index**: the single index to be viewed.

---

### constexpr BitIndicesView( element_type(&) indices ) noexcept

Constructs a BitIndicesView referencing the indices stored in the given C array.

_Parameters_:

- **indices**: the array of indices to be viewed.

---

### BitIndicesView( [std::initializer_list](https://en.cppreference.com/w/cpp/utility/initializer_list)< value_type > indices ) noexcept

Constructs a BitIndicesView referencing the indices in the given initializer list.

_Parameters_:

- **indices**: the initializer list of indices to be viewed.

---

### iterator begin() const noexcept

Returns an iterator to the beginning of the viewed indices.

---

### const_iterator cbegin() const noexcept

Returns a const iterator to the beginning of the viewed indices.

---

### const_iterator cend() const noexcept

Returns a const iterator to the end of the viewed indices.

---

### const_pointer data() const noexcept

Returns a pointer to the beginning of the viewed indices.

---

### bool empty() const noexcept

Returns true if and only if the view does not reference any index.

---

### iterator end() const noexcept

Returns an iterator to the end of the viewed indices.

---

### size_type size() const noexcept

Returns the number of viewed indices.

---
