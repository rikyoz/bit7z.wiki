## Callbacks
Supported callbacks are:
+ **Total callback** (signature: `void( uint64_t )`), whose argument is the total size of the archive to be extracted or of the files to be compressed (it is called at the beginning of any operation).
+ **Progress callback** (signature: `void( uint64_t )`), whose argument is the current processed size; calculating the ratio between the processed size and the total size (given by the total callback) gives the current operation progress  (e.g. `static_cast<int>( ( 100.0 * completed ) / total )`)
+ **Ratio callback** (signature: `void( uint64_t, uint64_t )`), in which the two arguments are, respectively, the input size and output size (e.g. compression ratio can be calculated as `static_cast<int>( ( 100.0 * out_size ) / in_size )`).
+ **File callback** (signature: `void( wstring )`), whose argument is the name of the file currently being processed.
+ **Password callback** (signature: `wstring()`), which is called when a password was not specified in code (e.g. through `setPassword` method) but it is needed in order to open and/or extract the archive; the callback must return a `wstring` containing the password entered by the user.

Callbacks are stored as `std::function`s, hence callbacks can be lambdas, free functions, member functions, etc...

In order to set a callback you should call the appropriate setter function (inherited by the base class [BitArchiveHandler](./BitArchiveHandler)) of the compressor or extractor class being used.

Example:
```cpp
// ...
compressor.setRatioCallback( []( uint64_t in_size, uint64_t out_size ) {
    std::cout << "Current compression ratio: " << static_cast<int>( ( 100.0 * out_size ) / in_size ) << "%" << std::endl;
} );
// ...
```

## Compression Methods
Each format supports only a limited number of compression methods, as summarized in the following table:

<table>
<thead>
<tr><th colspan=2 rowspan=2></th><th colspan=7>[[BitFormat]]</th></tr>
<tr><th>SevenZip</th><th>Zip</th><th>Tar</th><th>Wim</th><th>Xz</th><th>BZip2</th><th>GZip</th></tr>
</thead>
<tbody>
<tr>
<td rowspan=8><a href="./bit7z#enum-bitcompressionmethodbit7z">BitCompressionMethod</a></td>
</tr>
<tr>
<td>Copy</td>
<td><strong>&#10003;</strong></td>
<td><strong>&#10003;</strong></td>
<td><strong>&#10003;</strong></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>Ppmd</td>
<td><strong>&#10003;</strong></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>Lzma</td>
<td><strong>&#10003;</strong></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>Lzma2</td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
</tr>
<tr>
<td>BZip2</td>
<td><strong>&#10003;</strong></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
<td><strong>&#10003;</strong></td>
<td></td>
</tr>
<tr>
<td>Deflate</td>
<td></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><strong>&#10003;</strong></td>
</tr>
<tr>
<td>Deflate64</td>
<td></td>
<td><strong>&#10003;</strong></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>