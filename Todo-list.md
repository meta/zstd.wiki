Todo list, in approximate priority order : 

- dictBuilder : accept directory as input
- automated CI tests on different CPU target using Qemu
  + arm ok, but powerpc unsupported on default Travis VM
- Frame format evolutions : 
  + Provide regenerated size in header for allocation purpose (#17)
    * to be done for 0.6
  + increase maxBits in 64-bits mode (warning : impact on frame header)
  + Selectable block size (?)
- C11 cli, async io and compression/decompression
- fast modes (negative clevels)
  - raw literals mode ?
- Headers more compact (warning : breaks format compatibility !)
  * Use previous block statistics
  * Pre-defined starting statistics for very small blocks (~4KB)
- Multi threaded compression
- Multi threaded decompression
- Optimize ZSTD_compressBound()
- Format documentation (block format & frame format)

### Secondary objectives : 
- Automatically detects `*.zst` files for decompression (?)
- Sparse FS support
- external malloc/free (callback interface)
- Zstd Homepage : www.zstd.net
  * allows linking to multiple language versions (like lz4 google code homepage)
  * and user list
- Windows installer

#### Research
- Repcode at 2 bytes ? minmatch 3 bytes ?
- Review & optimize length codes
- offset : model last bits for nice power of 2 distances ?
  + 2 vs 3, 4 vs 5.6.7, etc.
  + beware of decoding speed
- Check predictability of literal at match+1
- remove fse / huff0 symbols from public list
  + use MEM_STATIC methodology, like xxHash
- Consider single-symbol huff0 decoder for prepared tables
  + if used only once
  + but impact on decoding function (currently hardwired to 1x4)
- Consider a stronger compression scheme for literals
  + but fast enough
- Uncoupling literals & sequence blocks
- Check "inline literals" (within same stream as sequences)
  * Expectation : slower, because of branches
  * Requires to track multiple streams (Huff0 speed design)
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)
