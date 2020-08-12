Zstandard CLI is introducing a new command line option `--patch-from`, which leverages existing compressors, dictionaries and long range match finder to deliver a high speed engine for producing and applying patches to files.

`--patch-from` is based on dictionary compression. It will consider a previous version of a file as a dictionary, to better compress a new version of same file. This operation preserves fast `zstd` speeds at lower compression levels. To this ends, it also increases the previous maximum limit for dictionaries from 32 MB to 2 GB, and automatically uses the long range match finder when needed (though it can also be manually overruled).
`--patch-from` can also be combined with multi-threading mode at a very minimal compression ratio loss.

Example usage:

```
`# create the patch
zstd --patch-from=<oldfile> <newfile> -o <patchfile>

# apply the patch
zstd -d --patch-from=<oldfile> <patchfile> -o <newfile>`
```

Benchmarks:
We compared `zstd` to `bsdiff`, a popular industry grade diff engine. Our test corpus were tarballs of different versions of source code from popular GitHub repositories. Specifically:

```
`repos = {
    # ~31mb (small file)
    "zstd": {"url": "https://github.com/facebook/zstd", "dict-branch": "refs/tags/v1.4.2", "src-branch": "refs/tags/v1.4.3"},
    # ~273mb (medium file)
    "wordpress": {"url": "https://github.com/WordPress/WordPress", "dict-branch": "refs/tags/5.3.1", "src-branch": "refs/tags/5.3.2"},
    # ~1.66gb (large file)
    "llvm": {"url": "https://github.com/llvm/llvm-project", "dict-branch": "refs/tags/llvmorg-9.0.0", "src-branch": "refs/tags/llvmorg-9.0.1"}
}`
```


`--patch-from` on level 19 (with chainLog=30 and targetLength=4kb) is comparable with `bsdiff` when comparing patch sizes.
![patch-size-bsdiff-vs-zstd-19](https://raw.githubusercontent.com/wiki/facebook/zstd/images/patch-size-bsdiff-vs-zstd-19.png)


 `--patch-from` greatly outperforms `bsdiff` in speed even on its slowest setting of level 19 boasting an average speedup of ~7X. `--patch-from` is >200X faster on level 1 and >100X faster (shown below) on level 3 vs `bsdiff` while still delivering patch sizes less than 0.5% of the original file size.
 
![speed-bsdiff-vs-zstd-19](https://raw.githubusercontent.com/wiki/facebook/zstd/images/speed-bsdiff-vs-zstd-19.png)
 
![speed-bsdiff-vs-zstd-19-1](https://raw.githubusercontent.com/wiki/facebook/zstd/images/speed-bsdiff-vs-zstd-19-1.png)

And of course, there is no change to the fast zstd decompression speed.

### PatchFrom vs. SmartVersion vs. Xdelta (for wiki)

After releasing `--patch-from`, we were made aware of two other popular diff engines by the community: SmartVersion and Xdelta. SmartVersion is a file versioning tool that produces patches with the help of Zstd compression. Xdelta is a binary diff engine that is optimized for patch creation speed. 

In our new benchmarks comparing the three, we looked at three metrics: patch size, patch creation speed, and patch extraction speed. And we used two main data sets: binary data (eg: clang) and text data (eg: clang source code). Measurements were made using the default parameters of each program and the parameters that optimize for patch creation speed. Note zstd-default is the same as Zstd on level 3.

The full benchmark with reproduction details can be found [here](https://docs.google.com/spreadsheets/d/1vNtE9zsk_eoa2-C74SNT35XsQdCzw308CCCL57XLJMQ/edit?usp=sharing) and the highlights are visualized below. 
Our general takeaway is this: 
all three tools are excellent diff engines with clear advantages (especially in speed) over the popular bsdiff. Patch sizes for both binary and text data produced by all three are pretty comparable with Xdelta underperforming Zstd and SmartVersion only slightly [1]. For patch creation speed, Xdelta is the clear winner for text data and Zstd is the clear winner for binary data [2]. And for Patch Extraction Speed (ie. decompression), Zstd is fastest in all scenarios [3]. 

[1] 
![Patch Size _ Default Parameters](https://user-images.githubusercontent.com/750081/90076633-16ec5600-dcb5-11ea-9050-070fdaa60e65.png)

[2] 
![Patch Creation Speed (MB_s) _ Default Parameters](https://user-images.githubusercontent.com/750081/90076664-31263400-dcb5-11ea-913d-34131d19a1cd.png)

[3] 
![Patch Extraction Speed (MB_s) _ Default Parameters](https://user-images.githubusercontent.com/750081/90076682-3f745000-dcb5-11ea-8495-9605e231bc7d.png)