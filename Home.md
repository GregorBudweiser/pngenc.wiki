# Welcome to the **pngenc** Wiki

Sometimes you need to save png files and sometimes it has to be fast.
In this case you should check out _pngenc_. Focusing on speed over compression it can easily output png files in full-hd resolution @30Hz on an first generation i7!
A fourth generation i7 4770 reaches almost 60Hz!

_pngenc_ is written in C (single threaded) and has Java bindings available.
It supports uncompressed and "huffman only" compressed modes. It is well suited for natural images.
For synthetic images the compression ratio may not be optimal (but still a lot better than uncompressed).

Moreover _pngenc_ is easy to use!

### Typical Runtimes

24bit FullHD @ i7 860 (save to /dev/null):
* Uncompressed: 8ms
* Compressed: 22ms
 
24bit FullHD @ i7 4770 (save to /dev/null):
* Uncompressed: 6ms
* Compressed: 17ms