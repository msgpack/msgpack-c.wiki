# msgpack-c C version users guide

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
The buffers store packed byte data. msgpack-c provides four buffers. [sbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/sbuffer.h), [fbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/fbuffer.h), [zbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/zbuffer.h), and [vrefbuffer](https://github.com/msgpack/msgpack-c/blob/master/include/msgpack/vrefbuffer.h).

#### Initialize and Destroy
|Buffer|Initialize|Destroy|
|---|---|---|
|sbuffer|msgpack_sbuffer_init|msgpack_sbuffer_destroy|
|zbuffer|msgpack_zbuffer_init|msgpack_zbuffer_destroy|
|vrefbuffer|msgpack_vrefbuffer_init|msgpack_vrefbuffer_destroy|
|fbuffer|fopen|fclose|

