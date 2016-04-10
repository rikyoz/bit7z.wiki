~~~~~~~~~~~~~{.cpp}
#include "include/bitextractor.hpp"     //needed to extract archives from the filesystem
#include "include/bitmemextractor.hpp"  //needed to extract archives from memory
#include "include/bitcompressor.hpp"    //needed to create new archives on the filesystem
#include "include/bitmemcompressor.hpp" //needed to create new archives in memory
#include "include/bitexception.hpp"
...
try {
	using namespace bit7z;

	//code using bit7z
} catch ( const BitException& e ) {
	//do something with e.what()...
}
~~~~~~~~~~~~~