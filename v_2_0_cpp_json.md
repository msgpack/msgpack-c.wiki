# Using msgpack-c with JSON
msgpack-c partially supported JSON. If you use msgpack-c and [JSON for Modern C++](https://github.com/nlohmann/json#binary-formats-cbor-and-messagepack) together, most of use-cases are covered.

## conversion table

|from \ to|[MessagePack formatted byte stream](https://github.com/msgpack/msgpack/blob/master/spec.md)|[msgpack::object](v2_0_cpp_object)|[JSON](http://www.json.org/)|
|---|---|---|---|
|**[MessagePack formatted byte stream](https://github.com/msgpack/msgpack/blob/master/spec.md)**|-|[unpack](v2_0_cpp_unpacker)|Not directly supported. Create [msgpack::object](v2_0_cpp_object) first, or use other libraries such as [JSON for Modern C++](https://github.com/nlohmann/json#binary-formats-cbor-and-messagepack)|
|**[msgpack::object](v2_0_cpp_object)**|[pack](v2_0_cpp_packer)|-|apply std::ostream <<|
|**[JSON](http://www.json.org/)**|Not supported. Use other libraries such as [JSON for Modern C++](https://github.com/nlohmann/json#binary-formats-bson-cbor-messagepack-and-ubjson)|Not supported|-|