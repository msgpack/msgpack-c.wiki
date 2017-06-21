# Using msgpack-c with json
msgpack-c partially supported json.

## conversion table

|from \ to|MessagePack formatted byte stream|[msgpack::object](v2_0_cpp_object)|json|
|---|---|---|---|
|**MessagePack formatted byte stream**|-|[unpack](v2_0_cpp_unpacker)|not directly supported. Create [msgpack::object](v2_0_cpp_object) first.|
|**[msgpack::object]((v2_0_cpp_object))**|[pack](v2_0_cpp_packer)|-|apply std::ostream <<|
|**json**|not supported. Use other libraries such as [JSON for Modern C++](https://github.com/nlohmann/json#binary-formats-cbor-and-messagepack)|not supported|-|