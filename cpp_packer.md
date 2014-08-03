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
