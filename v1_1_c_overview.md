# msgpack-c C version users guide

`This document is under construction.`

## How to use
Include msgpack.hpp header file.
```C
#include <msgpack.hpp>
```
Link msgpack library.
When you use UNIX, the library name is `libmsgpack.a`. When you use Windows, the library name is `msgpack.lib` for static link and `msgpack_import.lib` for dynamic link.

## Packing
When you pack your data, use buffers and a packer.
```C
msgpack_sbuffer sbuf; /* buffer */
msgpack_packer pk;    /* packer */

msgpack_sbuffer_init(&sbuf); /* initialize buffer */
msgpack_packer_init(&pk, &sbuf, msgpack_sbuffer_write); /* initialize packer */
```

### Buffers
The buffers store packed byte data. The buffers are used by packer. msgpack-c provides four buffers. [sbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/sbuffer.h), [fbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/fbuffer.h), [zbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/zbuffer.h), and [vrefbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/vrefbuffer.h).

`sbuffer` is a simple memory buffer. It uses `malloc`, `realloc`, and `free`. `fbuffer` is a file buffer. It uses FILE structure in C standard library. `zbuffer` is a compressing buffer using zlib. So packed data is compressed. `vrefbuffer` is an iovec based buffer. So packed data is stored as iovec.

#### Initialize, Destroy, and Write
All buffers have at least three functions. Initialize, Destroy, and Write.

|Buffer|Initialize|Destroy|Write|
|---|---|---|---|
|sbuffer|[msgpack_sbuffer_init](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/sbuffer.h#L41)|[msgpack_sbuffer_destroy](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/sbuffer.h#L46)|[msgpack_sbuffer_write](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/sbuffer.h#L67)|
|zbuffer|[msgpack_zbuffer_init](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/zbuffer.h#L47)|[msgpack_zbuffer_destroy](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/zbuffer.h#L49)|[msgpack_zbuffer_write](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/zbuffer.h#L68)|
|vrefbuffer|[msgpack_vrefbuffer_init](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/vrefbuffer.h#L74)|[msgpack_vrefbuffer_destroy](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/vrefbuffer.h#L77)|[msgpack_vrefbuffer_write](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/vrefbuffer.h#L82)|
|fbuffer|fopen|fclose|[msgpack_fbuffer_write](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/fbuffer.h#L34)|

When you initialize packer, you pass a pointer to the buffer as the second argument, and pass write function pointer as the third argument. Packer calls the write function through the pointer internally.

The buffers have additional buffer specific functions. Please check the source code. 

### Packer


