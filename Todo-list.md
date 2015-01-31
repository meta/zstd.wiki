Todo list, in approximate priority order : 

- Visual Directory
  * Prepared project file for people using Visual compiler
- Fullbench test : internal datagen, P0
  * Don't rely on external datagen (avoiding to created temporary files) : bring improvements directly within internal datagen
    + Subsidiary question : would it be better to have a single datagen code linked from all projects requiring it ?
- Compression : Match search & Encoding phases should be clearly separated into the API
- HC (High Compression) version
  * start with a simple linked-list + greedy parse
- Strengthen decoder against invalid input
  * FSE already protected
  * https://github.com/Cyan4973/zstd/issues/11
- Program to test different parameters and select one per cLevel
- Program to test different parameters and select one per srcSize
- More efficient header (using previous order)
  * Break format compatibility
- Decompression mode with intermediate memory => faster ?
  * Required anyway for multithreading
- Multi threaded compression (separate search / entropy)
- Multi threaded decompression
- Document format

Secondary objectives : 
- Zhuff : homepage should link to zstd
- zStd homepage on fastcompression ?
- Packaging : include fse code within zstd source file ?
- zstd, Zstd or zStd ?
- Graphics within readme ?
- Xp : single forward stream, for inplace decompression ?
  * Break format compatibility (or add one ?)

