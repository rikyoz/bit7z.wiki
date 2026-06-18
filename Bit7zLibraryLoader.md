The [Bit7zLibraryLoader](./Bit7zLibraryLoader) class provides deferred and optional loading of the 7-zip shared library.
Unlike [Bit7zLibrary](./Bit7zLibrary), which loads the shared library in its constructor, [Bit7zLibraryLoader](./Bit7zLibraryLoader) allows constructing an empty loader and loading the library at a later time. It also supports unloading and reloading the library, as well as non-throwing error handling.

```cpp
#include <bit7z/bit7zlibraryloader.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [Bit7zLibraryLoader](#bit7zlibraryloader-noexcept)() noexcept |
|  | [Bit7zLibraryLoader](#bit7zlibraryloader-const-tstring-librarypath-)( const tstring& libraryPath ) |
|  | [~Bit7zLibraryLoader](#bit7zlibraryloader)() |
| bool | [isLoaded](#bool-isloaded-const-noexcept)() const noexcept |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const)() const |
| void | [load](#void-load-const-tstring-librarypath-)( const tstring& libraryPath ) |
| void | [load](#void-load-const-tstring-librarypath-stderror_code-ec--noexcept)( const tstring& libraryPath, std::error_code& ec ) noexcept |
|  | [operator const Bit7zLibrary &](#operator-const-bit7zlibrary--const)() const |
| const Bit7zLibrary * | [operator->](#const-bit7zlibrary--operator--const)() const |
| void | [unload](#void-unload-noexcept)() noexcept |

## Member Function Documentation

### Bit7zLibraryLoader() noexcept

Constructs an empty Bit7zLibraryLoader without loading any library.

---

### Bit7zLibraryLoader( const [tstring](./bit7z#typedef-tstring)& libraryPath )

Constructs a Bit7zLibraryLoader and immediately loads the specified 7-zip shared library.

_Parameters_:

- **libraryPath**: the path to the 7-zip shared library to be loaded.

---

### ~Bit7zLibraryLoader()

Destructs the Bit7zLibraryLoader, unloading the library if it was loaded.

---

### bool isLoaded() const noexcept

Checks whether a 7-zip shared library is currently loaded.

Returns true if a library is loaded, false otherwise.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const

Returns a reference to the loaded Bit7zLibrary.

Returns a const reference to the underlying Bit7zLibrary.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if no library is currently loaded.

---

### void load( const [tstring](./bit7z#typedef-tstring)& libraryPath )

Loads the specified 7-zip shared library.
If a library is already loaded, it is unloaded first.

> [!NOTE]
> A failed load leaves the loader in an unloaded state even if it was previously loaded.

_Parameters_:

- **libraryPath**: the path to the 7-zip shared library to be loaded.

---

### void load( const [tstring](./bit7z#typedef-tstring)& libraryPath, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code)& ec ) noexcept

Loads the specified 7-zip shared library (non-throwing overload).
If a library is already loaded, it is unloaded first.

> [!NOTE]
> A failed load leaves the loader in an unloaded state even if it was previously loaded.

_Parameters_:

- **libraryPath**: the path to the 7-zip shared library to be loaded.
- **ec**: an output error code indicating the result of the operation.

---

### operator const Bit7zLibrary &() const

Implicitly converts to the loaded Bit7zLibrary reference.
This allows passing a Bit7zLibraryLoader directly where a Bit7zLibrary reference is expected.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if no library is currently loaded.

---

### const [Bit7zLibrary](./Bit7zLibrary) * operator->() const

Provides pointer-like access to the loaded Bit7zLibrary.

Returns a pointer to the underlying Bit7zLibrary.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if no library is currently loaded.

---

### void unload() noexcept

Unloads the currently loaded library, if any.

---
