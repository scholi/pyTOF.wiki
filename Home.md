# Documentation
See details here: [[documentation]]

# ionTOF file format ITM, ITA and ITS

Here will be described a few informations about the fileformat used by ionTOF in their ITA,ITM and ITS files.
Fortunately for us all the files use the same data structure.

Please note that the file format is not document by ionToF and all the following informations were found by statistics and trial and error and may not be completely accurate.

## Notation
* < > brackets will be used to denote a hexadecimal representation of bytes.
* (content(12)) will denote a block of 12 bytes with undefined content and type.
* [slen(4)] will denote a block of 4 bytes where the value slen is a value stored as an int32.
* [pos(8)] will denote a block of 8 bytes where the value pos is a value stored as an int64.
* |x(4/8)| will denote a block of 4/8 bytes where the value x is a value stored as a float32/double64.
* {name(slen)} string of length slen encoded in byte
* {name(slen)}(UTF16) a string encoded on slen bytes using the UTF-16 encoding
* x(12) will represent a padding of 12 bytes (non-necessary 0). The meaning of those bytes are just unknown to my knowledge.

## Header
The first 8 bytes are "ITStrF01" and are the header of the file.

## Block
The rest is followed by blocks of Data all starting by five bytes, where the second to the fifth correspond to <19000000>(hex). The first byte is what I call the block type and usually take the value <00>,<01>,<03> or <80>(hex). The <00> type encode a key and a value, the 01 and 03 types stores a list of block names and their position in the binary file and finally blocks <80> store binary data usually compressed with zlib.

The first block is the root block of type 01 and store the position of all its sub-blocks.

### Blocks <xx 19 00 00 00>
<xx 19 00 00 00> [slen(4)] x(4) [num(4)] [size1(4)] [size2(4)] {block_name(slen)} (content(size1))

size1 and size2 are found to be always identical. The content of the block is of unknown type.

### Block <00 19 00 00 00>
The block type 00 contains only some values associated with the block_name.
It usually contains (num) values of (size1/num) bytes each. If the size1/num = 1,2,4 the values are usually integers, if size1/num = 8 the values are usually double otherwise it's mainly UTF-16 string.

### Block <01 19 00 00 00> and <03 19 00 00 00>
The difference between the types 01 and 03 is not so clear. Usually types 03 are found inside blocks of type 01.

<01 19 00 00 00> [slen(4)] x(4) [num(4)] [size1(4)] [size2(4)] {block_name(slen)} [inner_block_length(4)] ...

To be continued...