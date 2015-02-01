# adaptors

When you want to pack to msgpack::object from a various type object, you need an adaptor. Converting to msgpack::object from a various type object and vice versa, it requires an adaptor too.

See [conversion](cpp_object#conversion).

## predefined adaptors

msgpack-c provides predefined adaptors.


https://github.com/msgpack/msgpack/blob/master/spec.md

| C++ type | msgpack::object type |
|:-------- |:-------------------- |
| bool     | bool                 |
| char*    | str                  |

https://github.com/msgpack/msgpack-c/tree/master/include/msgpack/adaptor

## defining custom adaptors
