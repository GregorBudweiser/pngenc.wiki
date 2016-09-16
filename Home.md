# Welcome to the **pngenc** Wiki

Sometimes you need to save png files and sometimes it has to be fast.
In this case you should check out _pngenc_. Focusing on speed over compression it can output png files in full-hd resolution @30Hz on a i7!

_pngenc_ is written in C (single threaded) and has Java bindings available.
It supports uncompressed and "huffman only" compressed modes. It is well suited for natural images.
For synthetic images the compression ratio may not be optimal (but still a lot better than uncompressed).

Moreover _pngenc_ is easy to use!

### Typical Runtimes

24bit FullHD @ i7 860 (save to /dev/null):
 * Uncompressed: 11ms
 * Compressed: 28ms
 
24bit FullHD @ i7 4770 (save to /dev/null):
 * Uncompressed: 8ms
* Compressed: 19ms