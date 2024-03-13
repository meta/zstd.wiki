Zstandard, in typical configurations, assumes that using several MB for compression and decompression is acceptable.
This page discusses how to tune Zstandard in memory constrained environments. Typically, this is in embedded code, mobile code, or cases where than can be many Zstandard compression & decompression contexts, like when using streaming compression on a server to communicate with many clients concurrently.

## Querying memory usage

To determine Zstandard's total memory usage for any Zstandard context object, including `ZSTD_CCtx`, `ZSTD_CStream`, `ZSTD_DCtx`, and `ZSTD_DStream`, you can use `ZSTD_sizeof_Object()`. E.g. `ZSTD_sizeof_CCtx(ZSTD_CCtx* cctx)`. You must call this function after you use the context object, because it reports the current memory usage.

```c
void doCompress(ZSTD_CCtx* cctx);

void compressAndMesaureMemory(ZSTD_CCtx* cctx)
{
  doCompress(cctx);
  fprintf(stderr, "Memory usage of ZSTD_CCtx is %zu\n", ZSTD_sizeof_CCtx(cctx));
}
```
 
## Decompression

### Single-shot

Zstandard single-shot decompression, via `ZSTD_decompress()` or `ZSTD_decompressDCtx()`, use a fixed amount of memory independent of the frame being decompressed, or any parameters. The memory usage can be queried via `ZSTD_sizeof_DCtx()`.

### Streaming

Zstandard streaming decompression needs to allocate a buffer to store the history window. This buffer is `Window_Size + 2 * Block_Maximum_Size`. It also needs to allocate a buffer of `Block_Maximum_Size` to buffer one compressed block.

The maximum allowed `Window_Size` and `Block_Maximum_Size` can be controlled by `ZSTD_d_maxWindowLog` and `ZSTD_d_maxBlockSize` respectively. Setting these parameters limits the frames that will be accepted by the decompressor, so the compressor must be configured to respect these limitations.

#### `ZSTD_d_maxWindowLog`

This parameter controls the maximum allowed window size that the decompressor will accept. The decoder defaults to 27, which means it will allocate up to 128 MB. The standard recommends setting this value to at least 23 for maximum compatibility.

The compressor won't generate frames with window sizes > 128MB, unless explicitly told to by setting `ZSTD_c_windowLog`. If you set `ZSTD_d_maxWindowLog` you must ensure that the compressor sets `ZSTD_c_windowLog` to a value no greater than the selected `maxWindowLog`, otherwise the decompressor may reject the compressed frame.

The `Block_Maximum_Size = min(128 KB, Window_Size)`, so by setting the `Window_Size` to less than 128 KB, you can also shrink the `Block_Maximum_Size`.

#### `ZSTD_d_maxBlockSize`

This parameter allows the decoder to limit the `Block_Maximum_Size` independently of the `Window_Size`. The decompressor allocates `Window_Size + 3 * Block_Maximum_Size`, so when the `Window_Size` shrinks the `Block_Maximum_Size` makes up a significant portion of the memory allocated.

For example, in a streaming compression use case where one client is receiving compressed data from many servers, one might choose a `Window_Size = 128 KB` to balance compression ratio and memory usage. However, the decoder will still need 512 KB of memory usage. If `ZSTD_d_maxBlockSize` is set to 4KB, maybe because packets are expected to be less than 4KB, then the memory usage shrinks dramatically to 140 KB.

Setting this parameter means that you are explicitly rejecting valid Zstandard frames, so you must coordinate with the compressor. The compressor must also set `ZSTD_c_maxBlockSize` to a value no greater than the value of `ZSTD_d_maxBlockSize`. Otherwise the compressor will almost certainly generate blocks that are larger than the maximum block size, and the decompressor will reject the frame.