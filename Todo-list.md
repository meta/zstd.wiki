Todo list, in approximate priority order : 

- Frame format evolutions : 
  + Selectable block size (?)
- C11 cli, async io and compression/decompression
- fast modes (negative clevels)
  - raw literals mode ?
- Multi threaded compression
- Multi threaded decompression
- Optimize ZSTD_compressBound()
- Format documentation (block format & frame format)

### Secondary objectives : 
- Automatically detects `*.zst` files for decompression (?)
- Zstd Homepage : www.zstd.net
  * allows linking to multiple language versions (like lz4 google code homepage)
  * and user list
- Windows installer

#### Research
- Repcode at 2 bytes ?
- offset : model last bits for nice power of 2 distances ?
  + 2 vs 3, 4 vs 5.6.7, etc.
  + beware of decoding speed
- Check predictability of literal at match+1
- remove fse / huff0 symbols from public list
  + use MEM_STATIC methodology, like xxHash
- Consider a stronger compression scheme for literals
  + but fast enough
- Uncoupling literals & sequence blocks
- Check "inline literals" (within same stream as sequences)
  * Expectation : slower, because of branches
  * Requires to track multiple streams (Huff0 speed design)
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)
