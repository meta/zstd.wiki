Todo list, in approximate priority order : 

- Separate zstd tests into "fast" and "long" parts
- External Dictionary API
  + Bufferless mode completed.
  + Accessible from command line
- compress / decompress multiple files
- C11 cli, async io and compression/decompression
- automated CI tests on different CPU target using Qemu
  + heterogeneous compress / decompress tests (cross-platform compatibility)
- fast modes (negative clevels)
  - raw literals mode ?
- increase maxBits in 64-bits mode (warning : impact on frame header)
- Headers more compact (warning : breaks format compatibility !)
  * Use previous block statistics
  * Pre-defined starting statistics for very small blocks (~4KB)
- Multi threaded compression (separate search / entropy)
- Multi threaded decompression
- Optimize ZSTD_compressBound()
- Provide API to reach Block compression/decompression level, bypassing Frame level
  * Useful for applications which handle their own format
- Dictionary builder
- Frame format evolutions : 
  * Provide regenerated size in header for allocation purpose (#17)
  * Selectable block size
- Document format (block format & frame format)

### Secondary objectives : 
- Automatically detects `*.zst` files for decompression
- Zstd Homepage : www.zstd.net
  * on fastcompression
  * linked from, and to, github homepage
  * allows linking to multiple language versions (like lz4 google code homepage)
  * and user list
- Zhuff homepage should link to zstd and say it is now deprecated
- Packaging : include fse source directly within zstd source file ?
  * beware linking errors if then both fse & zstd are present in the user program (namespace issue)

#### Research
- Review / optimize code lengths
- FSE : reconsider storing data into starting state value
- Consider a stronger compression scheme for literals
  * but fast enough
- Check "inline literals" (within same stream as sequences)
  * Expectation : slower, because of branches
  * Requires to track multiple streams (Huff0 speed design)
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)
- Check predictability of literal at match+1 (==olo?)
- Addressing mode : 
  * Modulo 2^n : To be evaluated (only interesting if faster than dictionary, and without side effects)
