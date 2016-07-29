There is a new streaming API in preparation.

_Background_ : Currently, there are 2 streaming API : 
- `ZSTD_compressContinue()` : a synchronous, bufferless streaming API, which gives full control over buffer management to users. Alas, control also means responsibility and complexity, so it's not a recommended API, only exposed for experts.
- `ZBUFF_compressContinue()` : this is a much more flexible API, freeing users from any condition on input / output buffer. The price to pay is that ZBUFF allocates and manages its own internal buffers, making it slightly slower.

Retrospectively, the better streaming API is ZBUFF, due to its ease of use.
But it's exposed into its own `zbuff.h`, and is therefore regularly missed by would-be users.

The objective is to merge ZBUFF API into `zstd.h`, and in the process makes it swap its `ZBUFF_` prefix for a `ZSTD_` one.
And while at it, improves the prototypes it contains.

Here is the current API proposition : 

```
typedef struct ZSTD_readCursor_s {
  const void* ptr;
  size_t size;
} ZSTD_readCursor;

typedef struct ZSTD_writeCursor_s {
  void* ptr;
  size_t size;
  size_t nbWrittenBytes;
} ZSTD_writeCursor;

/* streaming compression */

typedef struct ZSTD_CStream_s ZSTD_CStream;
ZSTD_CStream* ZSTD_createCStream(void);
void ZSTD_freeCStream(ZSTD_CStream* zcs);

size_t ZSTD_initCStream(ZSTD_CStream* zcs, int compressionLevel);
size_t ZSTD_compressStream(ZSTD_CStream* zcs, ZSTD_writeCursor* output, ZSTD_readCursor* input);
size_t ZSTD_flushStream(ZSTD_CStream* zcs, ZSTD_writeCursor* output);
size_t ZSTD_endStream(ZSTD_CStream* zcs, ZSTD_writeCursor* output);


/* streaming decompression */

typedef struct ZSTD_DStream_s ZSTD_DStream;
ZSTD_DStream* ZSTD_createDStream(void);
void ZSTD_freeDStream(ZSTD_DStream* zds);

size_t ZSTD_initDStream(ZSTD_DStream* zds);
size_t ZSTD_decompressStream(ZSTD_DStream* zds, ZSTD_writeCursor* output, ZSTD_readCursor* input);

```

An advantage of this construction is that `cursor` structures auto-update at each invocation,
meaning it's enough to represent them directly at next function call if there is still some work to do.
It frees user from some arithmetic.
Here is an example usage : 

```
static void compressFile(const char* fname, const char* outName, int cLevel)
{
    FILE* fin = fopen(fname, "rb");
    FILE* fout = fopon(outName, "wb");
    ZSTD_CStream* cstream = ZSTD_createCStream();
    void*  buffIn  = malloc(ZSTD_recommendedBuffSize_CIn());
    size_t buffOutSize = ZSTD_recommendedBuffSize_COut();
    void*  buffOut = malloc(buffOutSize);
    size_t read, toRead = ZSTD_recommendedBuffSize_CIn;
    
    ZSTD_initStream(cstream, cLevel);

    while( read = fread(buffIn, 1, toRead, fin) ) {
        ZSTD_readCursor cursin = { buffIn, read };
        while (cin.size) {
            ZSTD_writeCursor cursout = { buffOut, buffOutSize, 0 };
            toRead = ZSTD_compressStream(cstream, &cursin , &cursout);
            fwrite(buffOut, 1, cursout.nbBytesWritten, fout);
        }
    }

    ZSTD_writeCursor cursout = { buffOut, buffOutSize, 0 };
    ZSTD_endStream(cstream, &cursout);
    fwrite(buffOut, 1, cursout.nbBytesWritten, fout);

    fclose(fout);
    fclose(fin);
    free(buffIn);
    free(buffOut);
}
```

The question is : is this API usable enough ?

I'm especially interested in users which bind the C interface from other languages (Python, C#, Java, Rust, etc.), as this API now proposes "structures by reference" as parameters, and I have no idea if this is a source of problems for binders.