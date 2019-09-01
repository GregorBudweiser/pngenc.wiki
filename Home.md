# Welcome to the **pngenc** Wiki

Sometimes you need to save png files and sometimes it has to be fast.
In that case you should check out _pngenc_. Focusing on speed over compression it can easily output png files to a SSD Drive in full-hd resolution @60Hz on an first generation i7!

_pngenc_ is written in C (multi-threaded with OpenMP) and supports both uncompressed and "huffman only" compressed modes. It is well suited for natural images.
For synthetic images the compression ratio may not be optimal (but still a lot better than uncompressed).

The source can be compiled with MSVC, GCC and Clang. No dependencies other than the c standard library.

Moreover _pngenc_ is easy to use!

### Typical Runtimes

24bit FullHD @ i7 860 (save to /dev/null):
* Uncompressed: ~5ms
* Compressed: ~9ms
 
24bit FullHD @ i7 860 (save to SSD, ~500MB/s):
* Uncompressed: ~7ms
* Compressed: ~11ms

Compare this to libjpeg-turbo:
24bit FullHD @ i7 860 (save to SSD, ~500MB/s):
* Quality 100%: ~22ms
* Quality 75%: ~12ms