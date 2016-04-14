The BitCompressor class allows to compress files and directories.

    #include "bitcompressor.hpp"

## List of all members

### Public Members
|                       | Name                                                                                      |
|----------------------:|-------------------------------------------------------------------------------------------|
|                       | [BitCompressor]()( const Bit7zLibrary& lib, const BitInOutFormat& format )                |
| const BitInOutFormat& | compressionFormat()                                                                       |
| void                  | setPassword( const wstring& password, bool crypt_headers = false )                        |
| void                  | setCompressionLevel( BitCompressionLevel compression_level )                              |
| void                  | setSolidMode( bool solid_mode )                                                           |
| void                  | compress( const vector< wstring >& in_paths, const wstring& out_archive ) const           |
| void                  | compressFile( const wstring& in_file, const wstring& out_archive ) const                  |
| void                  | compressFiles( const vector< wstring >& in_files, const wstring& out_archive ) const      |
| void                  | compressFiles( const wstring& in_dir, const wstring& out_archive, const wstring& filter = L"*", bool recursive = true ) const |
| void                  | compressDirectory( const wstring& in_dir, const wstring& out_archive, bool recursive = true ) const |
| void                  | compressFile( const wstring& in_file, vector< byte_t >& out_buffer ) const                |

## Member Function Documentation

#### BitCompressor::BitCompressor( const Bit7zLibrary& lib, const BitInOutFormat& format )
Constructs a BitCompressor object.
The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitOutFormat is required in order to know the format of the output archive.

    TODO
