The [BitArchiveReader](./BitArchiveReader) class allows reading metadata of archives, as well as extracting them.

```cpp
#include <bit7z/bitarchivereader.hpp>
```

_inherits from **[BitAbstractArchiveOpener](./BitAbstractArchiveOpener)**, **[BitInputArchive](./BitInputArchive)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-buffer_t-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password-----delete)( const Bit7zLibrary& lib, buffer_t&& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) = delete |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-buffer_t-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password-----delete)( const Bit7zLibrary& lib, buffer_t&& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) = delete |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-bitinputarchive-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const BitInputArchive& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-bitinputarchive-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const BitInputArchive& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-bitinputarchive-inarchive-stduint32_t-subfileindex-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const BitInputArchive& inArchive, std::uint32_t subfileIndex, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-bitinputarchive-inarchive-stduint32_t-subfileindex-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const BitInputArchive& inArchive, std::uint32_t subfileIndex, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-buffer_t-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const buffer_t& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-buffer_t-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const buffer_t& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-tstring-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-const-tstring-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, const tstring& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-stdistream-inarchive-archivestartoffset-archivestart-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, std::istream& inArchive, ArchiveStartOffset archiveStart, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [BitArchiveReader](#bitarchivereader-const-bit7zlibrary-lib-stdistream-inarchive-const-bitinformat-format--bitformatauto-const-tstring-password---)( const Bit7zLibrary& lib, std::istream& inArchive, const BitInFormat& format = BitFormat::Auto, const tstring& password = {} ) |
|  | [~BitArchiveReader](#bitarchivereader-override--default)() override = default |
| bool | [archiveHasPath](#bool-archivehaspath-const-noexcept)() const noexcept |
| const tstring & | [archivePath](#const-tstring--archivepath-const-noexcept)() const noexcept |
| [std::map](https://en.cppreference.com/w/cpp/container/map)< BitProperty, BitPropVariant > | [archiveProperties](#stdmap-bitproperty-bitpropvariant--archiveproperties-const)() const |
| BitPropVariant | [archiveProperty](#bitpropvariant-archiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitInputArchive::ConstIterator | [begin](#bitinputarchiveconstiterator-begin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cbegin](#bitinputarchiveconstiterator-cbegin-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [cend](#bitinputarchiveconstiterator-cend-const-noexcept)() const noexcept |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| bool | [contains](#bool-contains-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const-noexcept)() const noexcept |
| BitInputArchive::ConstIterator | [end](#bitinputarchiveconstiterator-end-const-noexcept)() const noexcept |
| void | [extractFolderTo](#void-extractfolderto-const-tstring-outdir-const-tstring-folderpath-folderpathpolicy-policy--folderpathpolicystrip--const)( const tstring& outDir, const tstring& folderPath, FolderPathPolicy policy = FolderPathPolicy::Strip ) const |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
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
| const FileCallback & | [fileCallback](#const-filecallback--filecallback-const)() const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [filesCount](#stduint32_t-filescount-const)() const |
| BitInputArchive::ConstIterator | [find](#bitinputarchiveconstiterator-find-const-tstring-path--const-noexcept)( const tstring& path ) const noexcept |
| BitInputArchive::ConstIterator | [findByName](#bitinputarchiveconstiterator-findbyname-const-tstring-name--const-noexcept)( const tstring& name ) const noexcept |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [foldersCount](#stduint32_t-folderscount-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| const BitAbstractArchiveHandler & | [handler](#const-bitabstractarchivehandler--handler-const-noexcept)() const noexcept |
| bool | [hasEncryptedItems](#bool-hasencrypteditems-const)() const |
| bool | [isEncrypted](#bool-isencrypted-const)() const |
| bool | [isItemEncrypted](#bool-isitemencrypted-stduint32_t-index--const)( std::uint32_t index ) const |
| bool | [isItemFolder](#bool-isitemfolder-stduint32_t-index--const)( std::uint32_t index ) const |
| bool | [isMultiVolume](#bool-ismultivolume-const)() const |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| bool | [isSolid](#bool-issolid-const)() const |
| BitArchiveItemOffset | [itemAt](#bitarchiveitemoffset-itemat-stduint32_t-index--const)( std::uint32_t index ) const |
| bool | [itemHasProperty](#bool-itemhasproperty-stduint32_t-index-bitproperty-property--const)( std::uint32_t index, BitProperty property ) const |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-stduint32_t-index-bitproperty-property--const)( std::uint32_t index, BitProperty property ) const |
| [std::vector](https://en.cppreference.com/w/cpp/container/vector)< BitArchiveItemInfo > | [items](#stdvector-bitarchiveiteminfo--items-const)() const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [itemsCount](#stduint32_t-itemscount-const)() const |
| [std::vector](https://en.cppreference.com/w/cpp/container/vector)< BitArchiveItemInfo > | [itemsMatching](#stdvector-bitarchiveiteminfo--itemsmatching-const-tstring-pattern--const)( const tstring& pattern ) const |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [mainSubfileIndex](#stduint32_t-mainsubfileindex-const)() const |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const-noexcept)() const noexcept |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [packSize](#stduint64_t-packsize-const)() const |
| const tstring & | [password](#const-tstring--password-const)() const |
| const PasswordCallback & | [passwordCallback](#const-passwordcallback--passwordcallback-const)() const |
| const ProgressCallback & | [progressCallback](#const-progresscallback--progresscallback-const)() const |
| const RatioCallback & | [ratioCallback](#const-ratiocallback--ratiocallback-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| tstring | [rootFolder](#tstring-rootfolder-const)() const |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [size](#stduint64_t-size-const)() const |
| void | [test](#void-test-bitindicesview-indices----const)( BitIndicesView indices = {} ) const |
| void | [testItem](#void-testitem-stduint32_t-index--const)( std::uint32_t index ) const |
| const TotalCallback & | [totalCallback](#const-totalcallback--totalcallback-const)() const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-const-bitpropvariant-property--const)( const wchar_t* name, const BitPropVariant& property ) const |
| void | [useFormatProperty](#void-useformatproperty-const-wchar_t-name-t-value--const)( const wchar_t* name, T&& value ) const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [volumesCount](#stduint32_t-volumescount-const)() const |
### Static Public Members
| Return type | Name     |
|------------:|----------|
| bool | [isEncrypted](#static-bool-isencrypted-const-bit7zlibrary-lib-t-inarchive-const-bitinformat-format--bitformatauto--noexcept)( const Bit7zLibrary& lib, T&& inArchive, const BitInFormat& format = BitFormat::Auto ) noexcept |
| bool | [isHeaderEncrypted](#static-bool-isheaderencrypted-const-bit7zlibrary-lib-t-inarchive-const-bitinformat-format--bitformatauto--noexcept)( const Bit7zLibrary& lib, T&& inArchive, const BitInFormat& format = BitFormat::Auto ) noexcept |


## Member Function Documentation

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, buffer_t&& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} ) = delete

Deleted overload preventing the use of a temporary input buffer.
The reader keeps the archive open and reads the buffer on later extraction, so the buffer must outlive the BitArchiveReader; a temporary would dangle.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, buffer_t&& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} ) = delete

Deleted overload preventing the use of a temporary input buffer.
The reader keeps the archive open and reads the buffer on later extraction, so the buffer must outlive the BitArchiveReader; a temporary would dangle.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInputArchive](./BitInputArchive)& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the main subfile of the given archive.

> [!NOTE]
> The constructor will throw an exception if the format of the input archive doesn't have a main subfile.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input archive containing a main subfile.
- **archiveStart**: whether to search for the archive's start throughout the entire subfile stream or only at the beginning.
- **format**: the format of the main subfile.
- **password**: (optional) the password needed for opening the main subfile.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the format of the input archive doesn't have a main subfile.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInputArchive](./BitInputArchive)& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the main subfile of the given archive.

> [!NOTE]
> The constructor will throw an exception if the format of the input archive doesn't have a main subfile.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input archive containing a main subfile.
- **format**: the format of the main subfile.
- **password**: (optional) the password needed for opening the main subfile.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the format of the input archive doesn't have a main subfile.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInputArchive](./BitInputArchive)& inArchive, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) subfileIndex, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the subfile at the specified index of the given archive.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input archive containing the desired subfile.
- **subfileIndex**: the index of the subfile within the input archive.
- **archiveStart**: whether to search for the archive's start throughout the entire subfile stream or only at the beginning.
- **format**: the format of the subfile.
- **password**: (optional) the password needed for opening the subfile.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the format of the input archive doesn't support subfile streams.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [BitInputArchive](./BitInputArchive)& inArchive, [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) subfileIndex, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the subfile at the specified index of the given archive.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input archive containing the desired subfile.
- **subfileIndex**: the index of the subfile within the input archive.
- **format**: the format of the subfile.
- **password**: (optional) the password needed for opening the subfile.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the format of the input archive doesn't support subfile streams.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const buffer_t& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive in the input buffer.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input buffer containing the archive to be read.
- **archiveStart**: whether to search for the archive's start throughout the entire file or only at the beginning.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const buffer_t& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive in the input buffer.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the input buffer containing the archive to be read.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z#typedef-tstring)& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the input file archive.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the path to the archive to be read.
- **archiveStart**: whether to search for the archive's start throughout the entire file or only at the beginning.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, const [tstring](./bit7z#typedef-tstring)& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the input file archive.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the path to the archive to be read.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, [ArchiveStartOffset](./bit7z#enum-class-ArchiveStartOffset) archiveStart, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive from the standard input stream.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the standard input stream of the archive to be read.
- **archiveStart**: whether to search for the archive's start throughout the entire file or only at the beginning.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### BitArchiveReader( const [Bit7zLibrary](./Bit7zLibrary)& lib, [std::istream](https://en.cppreference.com/w/cpp/io/basic_istream)& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto, const [tstring](./bit7z#typedef-tstring)& password = {} )

Constructs a BitArchiveReader object, opening the archive from the standard input stream.

> [!NOTE]
> When bit7z is compiled using the `BIT7Z_AUTO_FORMAT` option, the format argument has the default value BitFormat::Auto (automatic format detection of the input archive). On the contrary, when `BIT7Z_AUTO_FORMAT` is not defined (i.e., no auto format detection available), the format argument must be specified.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the standard input stream of the archive to be read.
- **format**: the format of the input archive.
- **password**: (optional) the password needed for opening the input archive.

---

### ~BitArchiveReader() override = default

BitArchiveReader destructor.

> [!NOTE]
> It releases the input archive file.

---

### bool archiveHasPath() const noexcept

Returns whether the archive has a path (i.e., filesystem archive), or not (e.g., buffer archive).

---

### const [tstring](./bit7z#typedef-tstring) & archivePath() const noexcept

Returns the path to the archive (the empty string for buffer/stream archives).

---

### [std::map](https://en.cppreference.com/w/cpp/container/map)< [BitProperty](./bit7z#enum-class-BitProperty), [BitPropVariant](./BitPropVariant) > archiveProperties() const

Returns a map of all the available (i.e., non-empty) archive properties and their respective values.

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

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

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

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.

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

### const [FileCallback](./bit7z#typedef-FileCallback) & fileCallback() const

Returns the current file callback.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) filesCount() const

Returns the number of files contained in the archive.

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

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) foldersCount() const

Returns the number of folders contained in the archive.

---

### [virtual] const [BitInFormat](./BitInFormat) &override format() const noexcept

Returns the archive format used by the archive opener.

---

### const [BitAbstractArchiveHandler](./BitAbstractArchiveHandler) & handler() const noexcept

Returns the BitAbstractArchiveHandler object containing the settings for reading the archive.

---

### bool hasEncryptedItems() const

Returns true if and only if the archive has at least one encrypted item.

---

### bool isEncrypted() const

Returns true if and only if the archive has only encrypted items.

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

### bool isMultiVolume() const

Returns true if and only if the archive is composed by multiple volumes.

---

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.

---

### bool isSolid() const

Returns true if and only if the archive was created using solid compression.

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

### [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [BitArchiveItemInfo](./BitArchiveItemInfo) > items() const

Returns a vector of all the archive items as BitArchiveItem objects.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) itemsCount() const

Returns the number of items contained in the archive.

---

### [std::vector](https://en.cppreference.com/w/cpp/container/vector)< [BitArchiveItemInfo](./BitArchiveItemInfo) > itemsMatching( const [tstring](./bit7z#typedef-tstring)& pattern ) const

Gets the items whose paths match the given wildcard pattern.

_Parameters_:

- **pattern**: a wildcard pattern.

Returns the items whose paths match the given wildcard pattern.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) mainSubfileIndex() const

Returns the index of the main subfile of the archive, if any.

> [!IMPORTANT]
> The function throws a [BitException](./BitException) if the archive format doesn't have a main subfile.

---

### [OverwriteMode](./bit7z#enum-class-OverwriteMode) overwriteMode() const noexcept

Returns the current OverwriteMode.

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) packSize() const

Returns the total compressed size of the archive content.

---

### const [tstring](./bit7z#typedef-tstring) & password() const

Returns the password used to open, extract, or encrypt the archive.

---

### const [PasswordCallback](./bit7z#typedef-PasswordCallback) & passwordCallback() const

Returns the current password callback.

---

### const [ProgressCallback](./bit7z#typedef-ProgressCallback) & progressCallback() const

Returns the current progress callback.

---

### const [RatioCallback](./bit7z#typedef-RatioCallback) & ratioCallback() const

Returns the current ratio callback.

---

### bool retainDirectories() const noexcept

Returns a boolean value indicating whether the directory structure must be preserved while extracting or compressing the archive.

---

### [tstring](./bit7z#typedef-tstring) rootFolder() const

Returns the single top-level folder that contains all of the archive's items.
The archive is considered to have a root folder only when every item is contained within the same top-level folder. There is no common root folder if the items belong to different top-level folders, if the archive contains a file at its root, or if the archive is empty.

> [!NOTE]
> The returned value is the folder's name, without any trailing path separator.

Returns the name of the archive's root folder, or an empty string if the archive does not have a single common root folder.

---

### void setFileCallback( const [FileCallback](./bit7z#typedef-FileCallback)& callback )

Sets the function to be called when the current file being processed changes.

_Parameters_:

- **callback**: the file callback to be used.

---

### void setOverwriteMode( [OverwriteMode](./bit7z#enum-class-OverwriteMode) mode )

Sets how the handler should behave when it tries to output to an existing file or buffer.

_Parameters_:

- **mode**: the [OverwriteMode](./bit7z#enum-class-OverwriteMode) to be used by the handler.

---

### [virtual] void setPassword( const [tstring](./bit7z#typedef-tstring)& password )

Sets up a password to be used by the archive handler.
The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

> [!NOTE]
> Calling setPassword when the input archive is not encrypted does not have any effect on the extraction process.

> [!NOTE]
> Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

> [!NOTE]
> After a password has been set, it will be used for every subsequent operation. To disable the use of the password, you need to call the clearPassword method, which is equivalent to calling setPassword(L"").

_Parameters_:

- **password**: the password to be used.

---

### void setPasswordCallback( const [PasswordCallback](./bit7z#typedef-PasswordCallback)& callback )

Sets the function to be called when a password is needed to complete the ongoing operation.

_Parameters_:

- **callback**: the password callback to be used.

---

### void setProgressCallback( const [ProgressCallback](./bit7z#typedef-ProgressCallback)& callback )

Sets the function to be called when the processed size of the ongoing operation is updated.

> [!NOTE]
> The completion percentage of the current operation can be obtained by calculating `static_cast<int>((100.0 * processed_size) / total_size)`.

_Parameters_:

- **callback**: the progress callback to be used.

---

### void setRatioCallback( const [RatioCallback](./bit7z#typedef-RatioCallback)& callback )

Sets the function to be called when the input processed size and current output size of the ongoing operation are known.

> [!NOTE]
> The ratio percentage of a compression operation can be obtained by calculating `static_cast<int>((100.0 * output_size) / input_size)`.

_Parameters_:

- **callback**: the ratio callback to be used.

---

### void setRetainDirectories( bool retain ) noexcept

Sets whether the operations' output will preserve the input's directory structure or not.

_Parameters_:

- **retain**: the setting for preserving or not the input directory structure

---

### void setTotalCallback( const [TotalCallback](./bit7z#typedef-TotalCallback)& callback )

Sets the function to be called when the total size of an operation is available.

_Parameters_:

- **callback**: the total callback to be used.

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) size() const

Returns the total uncompressed size of the archive content.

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

### const [TotalCallback](./bit7z#typedef-TotalCallback) & totalCallback() const

Returns the current total callback.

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

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) volumesCount() const

Returns the number of volumes composing the archive.

---

### [static] bool isEncrypted( const [Bit7zLibrary](./Bit7zLibrary)& lib, T&& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto ) noexcept

Checks if the given archive contains only encrypted items.

> [!NOTE]
> A header-encrypted archive is also encrypted, but the contrary is not generally true.

> [!NOTE]
> An archive might contain both plain and encrypted files; in this case, this function will return false.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the archive to be read.
- **format**: the format of the input archive.

Returns true if and only if the archive has only encrypted items.

---

### [static] bool isHeaderEncrypted( const [Bit7zLibrary](./Bit7zLibrary)& lib, T&& inArchive, const [BitInFormat](./BitInFormat)& format = BitFormat::Auto ) noexcept

Checks if the given archive is header-encrypted or not.

_Parameters_:

- **lib**: the 7z library used.
- **inArchive**: the archive to be read.
- **format**: the format of the input archive.

Returns true if and only if the archive has at least one encrypted item.

---
