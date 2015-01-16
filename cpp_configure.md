# configuration

## MSGPACK_USE_LEGACY_NAME_AS_FLOAT

According to the msgpack format, that supports IEE 754 single or double precision floating-point number:
https://github.com/msgpack/msgpack/blob/master/spec.md#float-format-family

msgpack-c provides the API to access to the float format family.
When you use msgpack::object, 'type' data member is 'msgpack::type::FLOAT' in C++ and 'MSGPACK_OBJECT_FLOAT' in C. The union field name is 'f64'.
But it used to have different names.

| old name              | new name             |
| --------------------- | -------------------- |
| msgpack::type::DOUBLE | msgpack::type::FLOAT |
| MSGPACK_OBJECT_DOUBLE | MSGPACK_OBJECT_FLOAT |
| dec                   | f64                  |

When you define the macro MSGPACK_USE_LEGACY_NAME_AS_FLOAT, both the old name and the new name are available. Otherwise only the new name is available.

See the following commit:
https://github.com/msgpack/msgpack-c/commit/737e6703df2cad06cfb16e3e0e34a02ec5212c38
