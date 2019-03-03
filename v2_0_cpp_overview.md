# msgpack-c

This is a documentation of msgpack-c

This documentation focuses on C++11 and C++03.

## How to use

```
git clone https://github.com/msgpack/msgpack-c.git cd msgpack-c
```

Add msgpack-c/include as an include path for your project.

```
g++ -Ipath_to_msgpack-c/include your_program.cpp
```

## C++11 support

When you set the C++11 or later compiler option, msgpack-c enables
C++11 functionalities.

```
g++ -std=c++11 -Ipath_to_msgpack-c/include your_program.cpp
```

## Test and Install

### Configure
```
cmake .
```

If you want to test C++11 support, execute
```
cmake -DMSGPACK_CXX11=ON .
```

### Build libraries for C and tests.

```
make
```

### Execute tests.

```
make test
```

### Install

```
sudo make install
```

## Users guide

* [configure](v2_0_cpp_configure)
* [pack](v2_0_cpp_packer)
* [unpack](v2_0_cpp_unpacker)
* [object](v2_0_cpp_object)
* [adaptor](v2_0_cpp_adaptor)
* [API versioning](v2_0_cpp_versioning)
* [zone](v1_2_zone)
