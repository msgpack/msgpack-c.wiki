# msgpack::packer

## Supported types

msgpack::packer packs any data to [msgpack format](https://github.com/msgpack/msgpack/blob/master/spec.md#formats). Currently, the following formats are supported:

https://github.com/msgpack/msgpack-c/tree/poc/0.6/include/msgpack/adaptor

In addition, you can pack msgpack::object.

```C++
template <typename Stream>
packer<Stream>& operator<< (packer<Stream>& o, const object& v)
```

You can add overloaded functions (operator<<) to support packing objects that have the type you want to pack as follows:

```C++
template <typename Stream>
inline packer<Stream>& operator<< (packer<Stream>& o, const the_type_you_want_to_pack& v);
```

## Buffer

You can use any classes that have the following member function:

```C++
write(const char*, std::size_t);
```

In the C++ standard library, std::stringstream has it.

```C++
std::tuple<int, bool, std::string> src(1, true, "example");
std::stringstream buffer;
msgpack::pack(buffer, src);
```

msgpack provides some buffers:

### sbuffer
sbuffer is simple buffer. It uses malloc, free, and realloc internally. When msgpack::pack is called, src is copied to buffer.

### vrefbuffer
vrefbuffer is a kind of reference buffer. When msgpack::pack is called, src might be referenced by buffer. So you can avoid copies, but you need to keep src objects until buffer's liftime will be finished.

vrefbuffer has a threshold value. If the size of serialized src object is greater or equal to threashold value, the object is referenced
```C++
#ifndef MSGPACK_VREFBUFFER_REF_SIZE
#define MSGPACK_VREFBUFFER_REF_SIZE 32
#endif

#ifndef MSGPACK_VREFBUFFER_CHUNK_SIZE
#define MSGPACK_VREFBUFFER_CHUNK_SIZE 8192
#endif

class vrefbuffer {
public:
    vrefbuffer(size_t ref_size = MSGPACK_VREFBUFFER_REF_SIZE,
               size_t chunk_size = MSGPACK_VREFBUFFER_CHUNK_SIZE);
};
```

### zbuffer

### fbuffer