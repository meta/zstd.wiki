Todo list, in approximate priority order : 

- Validate big/little endianess compatibility
- Validate strict-align compatibility
- Inner seq compression loop : use index vs ptrs ? faster ? => bench
- decompression, litPtr : wrong set place ?
- save lastLLSize by using different no-overlap-copy rule/comparison ?
  + or systematic, to avoid branching ?
- HC (High Compression) version
  * start with a simple linked-list + greedy parse
  * consider using zopfli's parser
- Strengthen decoder against invalid input
  * FSE almost protected (readHeader would require another check)
  * https://github.com/Cyan4973/zstd/issues/11
- Program to test different parameters and select one per cLevel
- Program to test different parameters and select one per srcSize
- Headers more compact (warning : breaks format compatibility !)
  * Use previous block statistics
  * Pre-defined starting statistics for very small blocks (~4KB)
- Decompression mode with intermediate memory => faster ?
  * Required anyway for multithreading
- Multi threaded compression (separate search / entropy)
- Multi threaded decompression
- Document format (block format & frame format)
- ZSTD_compress*() should be able to accept maxDstSize < ZSTD_compressBound(srcSize), and nonetheless attempt to compress into this limited space, exiting with a "zero" when it cannot reach it.
  * It **must** also guarantee to not cross dstBuffer boundaries.
  * then optimize ZSTD_compressBound()
- Provide API to reach Block compression/decompression level, bypassing Frame level
  * Useful for applications which handle their own format
- Addressing mode : 
  * Straight : Done
  * Dictionary : Todo
    + Decoder : can access "ext Dict" (not just "prefix")
  * Modulo 2^n : To be evaluated (only interesting if faster than dictionary, and without side effects)
- New frame format (note : breaking change !)
  * Selectable block size
  * Provide regenerated size in header for allocation purpose (https://github.com/Cyan4973/zstd/issues/17)

### Secondary objectives : 
- Zstd Homepage : www.zstd.net
  * on fastcompression
  * linked from, and to, github homepage
  * allows linking to multiple language versions (like lz4 google code homepage)
  * and user list
- Zhuff homepage should link to zstd and say it is now deprecated
- Graphics within readme ?
- Packaging : include fse source directly within zstd source file ?
  * beware linking errors if then both fse & zstd are present in the user program (namespace issue)
- Memory access routines & types : separated into their own MEM package ?
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)

#### Research
- FSE : reconsider storing data into starting state value
- Check potential compression ratio on Literals using Huffman
  * If equivalent / close enough, build an Huff0 competitor to FSE
  * Do same exercise for other symbols (Match Length, LitLength, Offset Codes)
- Check "inline literals" (within same stream as sequences)
  * Expectation : slower, because of branches
  * If not : investigate "more than order 0" modeling
- Check predictability of literal at match+1 (==olo?)