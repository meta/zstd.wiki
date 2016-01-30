Todo list, in approximate priority order : 

- C11 cli, async io and compression/decompression
- automated CI tests on different CPU target using Qemu
  + heterogeneous compress / decompress tests (cross-platform compatibility)
- fast modes (negative clevels)
  - raw literals mode ?
- increase maxBits in 64-bits mode (warning : impact on frame header)
- Headers more compact (warning : breaks format compatibility !)
  * Use previous block statistics
  * Pre-defined starting statistics for very small blocks (~4KB)
- Multi threaded compression
- Multi threaded decompression
- Optimize ZSTD_compressBound()
- Dictionary builder
- Frame format evolutions : 
  * Provide regenerated size in header for allocation purpose (#17)
  * Selectable block size (?)
- Document format (block format & frame format)

### Secondary objectives : 
- Automatically detects `*.zst` files for decompression
- Sparse FS support
- external malloc/free (callback interface)
- Zstd Homepage : www.zstd.net
  * allows linking to multiple language versions (like lz4 google code homepage)
  * and user list
- Windows installer

#### Research
- fse / huff0 without external symbols
  + include *.c directly ?
- Repcode at 2 bytes ? minmatch 3 bytes ?
- Review & optimize length codes
- FSE : reconsider storing data into starting state value
  + Special case : ABBBBB....
- Consider single-symbol huff0 decoder for prepared tables
  + if used only once
  + but impact on decoding function (currently hardwired to 1x4)
- Consider a stronger compression scheme for literals
  + but fast enough
- Uncoupling literals & sequence blocks
- offset : model last bits for nice power of 2 distances ?
  + 2 vs 3
  + 4 vs 5.6.7, etc.
- Check "inline literals" (within same stream as sequences)
  * Expectation : slower, because of branches
  * Requires to track multiple streams (Huff0 speed design)
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)
- Check predictability of literal at match+1
