# msgpack-c poc/0.6 branch
This is a documentation of msgpack-c poc/0.6 branch. This documentation focuses on C++11 and C++03.

## How to use

    git clone https://github.com/msgpack/msgpack-c.git
    cd msgpack-c
    git checkout poc/0.6

Add msgpack-c/include as an include path for your project.

    g++ -Ipath_to_msgpack-c/include your_program.cpp

## C++11 support

When you set the C++11 or later compiler option, msgpack-c enables C++11 functionalities.

    g++ -std=c++11 -Ipath_to_msgpack-c/include your_program.cpp

## Using msgpack

* [pack](cpp_packer)
* [unpack](cpp_unpacker)
* object
* zone
* adaptor
