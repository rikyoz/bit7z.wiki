**bit7z** has six main classes:
+ [**BitExtractor**](https://github.com/rikyoz/bit7z/wiki/BitExtractor), which can be used to extract the content of file archives to the filesystem or memory.
+ [**BitMemExtractor**](https://github.com/rikyoz/bit7z/wiki/BitMemExtractor), usable to extract the content of in-memory archives to the filesystem or memory.
+ [**BitCompressor**](https://github.com/rikyoz/bit7z/wiki/BitCompressor), suitable to compress files into file/in-memory archives.
+ [**BitMemCompressor**](https://github.com/rikyoz/bit7z/wiki/BitMemCompressor), appropriate for compressing the content of memory buffers into file/in-memory archives.
+ [**BitArchiveInfo**](https://github.com/rikyoz/bit7z/wiki/BitArchiveInfo) and [**BitArchiveItem**](https://github.com/rikyoz/bit7z/wiki/BitArchiveItem), which can be used to read metadata of archives and of their content.

## Examples

Below are a few examples that show how to use some of the main features of bit7z:

### Extracting files from an archive

```cpp
Bit7zLibrary lib( L"7za.dll" );
BitExtractor extractor( lib, BitFormat::SevenZip );

//extracts a simple archive
extractor.extract( L"path/to/archive.7z", L"output/dir/" );

//extracts a specific file from the archive
extractor.extractMatching( L"path/to/archive.7z", L"file.pdf", L"output/dir/" );

//extracts the first file of an archive to a buffer
vector<byte_t> buffer;
extractor.extract( L"path/to/archive.7z", buffer );

//extracts an encrypted archive
extractor.setPassword( L"password" );
extractor.extract( L"path/to/another/archive.7z", L"output/dir/" );
```

### Compressing files into an archive

```cpp
Bit7zLibrary lib( L"7z.dll" );
BitCompressor compressor( lib, BitFormat::Zip );

std::vector<std::wstring> files = { L"path/to/file1.jpg", L"path/to/file2.pdf" };
//creates a simple zip archive of two files
compressor.compress( files, L"output_archive.zip" );

std::map<std::wstring, std::wstring> files_map = { { L"path/to/file1.jpg",L"alias/path/file1.jpg" },
 { L"path/to/file2.pdf", L"alias/path/file2.pdf" } };
//creates a zip archive with a custom directory structure
compressor.compress( files_map, L"output_archive2.zip" );

//compresses a directory
compressor.compressDirectory( L"dir/path/", L"dir_archive.zip" );

//creates an encrypted zip archive of two files
compressor.setPassword( L"password" );
compressor.compressFiles( files, L"protected_archive.zip" );

//compresses a single file into a buffer
vector<byte_t> buffer;
BitCompressor compressor2( lib, BitFormat::BZip2 );
compressor2.compressFile( files[0], buffer );
```

### Reading archive metadata

```cpp
Bit7zLibrary lib( L"7za.dll" );
BitArchiveInfo info( lib, L"archive.7z", BitFormat::SevenZip );

//printing archive metadata
wcout << L"Archive properties" << endl;
wcout << L" Items count: "   << info.itemsCount() << endl;
wcout << L" Folders count: " << info.foldersCount() << endl;
wcout << L" Files count: "   << info.filesCount() << endl;
wcout << L" Size: "          << info.size() << endl;
wcout << L" Packed size: "   << info.packSize() << endl;
wcout << endl;

//printing archive items metadata
wcout << L"Archive items";
auto arc_items = info.items();
for ( auto& item : arc_items ) {
    wcout << endl;
    wcout << L" Item index: "   << item.index() << endl;
    wcout << L"  Name: "        << item.name() << endl;
    wcout << L"  Extension: "   << item.extension() << endl;
    wcout << L"  Path: "        << item.path() << endl;
    wcout << L"  IsDir: "       << item.isDir() << endl;
    wcout << L"  Size: "        << item.size() << endl;
    wcout << L"  Packed size: " << item.packSize() << endl;
}
```