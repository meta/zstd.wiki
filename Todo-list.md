Todo list, in approximate priority order : 

- Fullbench test : internal datagen, P0
  * Don't rely on external datagen (avoiding to created temporary files) : bring improvements directly within internal datagen
    + Subsidiary question : would it be better to have a single datagen code linked from all projects requiring it ?
- ZSTD_decompressContinue : should be able to decode current compressed block without waiting for header from next compressed block
- HC (High Compression) version
  * start with a simple linked-list + greedy parse
- Strengthen decoder against invalid input
  * FSE almost protected (readHeader would require another check)
  * https://github.com/Cyan4973/zstd/issues/11
- Program to test different parameters and select one per cLevel
- Program to test different parameters and select one per srcSize
- More efficient header (using previous order)
  * Break format compatibility
- Decompression mode with intermediate memory => faster ?
  * Required anyway for multithreading
- Multi threaded compression (separate search / entropy)
- Multi threaded decompression
- Document format (block format & frame format)
- ZSTD_compress*() should be able to accept maxDstSize < ZSTD_compressBound(srcSize), and nonetheless attempt to compress into this limited space, exiting with a "zero" when it cannot reach it.
  * It **must** also guarantee to not cross dstBuffer boundaries.
- Provide API to reach Block compression/decompression level, bypassing Frame level
  * Useful for applications which handle their own format
- Addressing mode : 
  * Straight : Done
  * Dictionary : Todo
  * Modulo 2^n : To be evaluated (only interesting if faster than dictionary, and without side effects)

Secondary objectives : 
- Zstd Homepage : www.zstd.net
  * on fastcompression
  * linked from, and to, github homepage
  * allows linking to multiple language versions (like lz4 google code homepage)
  * and user list
- Zhuff homepage should link to zstd and say it is now deprecated
- Graphics within readme ?
- Packaging : include fse source directly within zstd source file ?
- Memory access routines & types : separated into their own MEM package ?
- Pre-configured entropy tables, for very short messages ?
  * break block format
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)

