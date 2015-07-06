# adaptors

When you want to pack to msgpack::object from a various type object, you need an adaptor. Converting to msgpack::object from a various type object and vice versa, it requires an adaptor too.

See [conversion](v1_1_cpp_object#conversion).

## predefined adaptors

msgpack-c provides predefined adaptors for C++ primitive types and standard libraries.

| C++ type          | msgpack::object type        |
|:----------------- |:--------------------------- |
| bool              | bool                        |
| char*             | str                         |
| std::deque        | array                       |
| char              | positive/negative integer   |
| signed ints *1    | positive/negative integer   |
| unsigned ints *2  | positive integer            |
| std::list         | array                       |
| std::map          | array                       |
| std::pair         | array                       |
| std::set          | array                       |
| std::string       | str                         |
| std::vector       | array                       |
| std::vector&lt;char&gt; | bin                         |

| C++11 type         | msgpack::object type        |
|:------------------ |:--------------------------- |
| std::array         | array                       |
| std::array&lt;char&gt;   | bin                         |
| std::forward_list  | array                       |
| std::tuple         | array                       |
| std::array         | array                       |
| std::unordered_map | array                       |
| std::unordered_set | array                       |

| boost type         | msgpack::object type        |
|:------------------ |:--------------------------- |
| string_ref         | str                         |
| optional           | depends on optional type    |
| fusion sequence    | array                       |

When you use the adaptors for boost containers, you need to define MSGPACK_USE_BOOST.

*1 signed ints
signed char, signed short, signed int, signed long, signed long long

*2 unsigned ints
unsigned char, unsigned short, unsigned int, signed long, signed long long


msgpack::object type is defined as follows:
https://github.com/msgpack/msgpack/blob/master/spec.md

These adaptors are defined in the following directory:
https://github.com/msgpack/msgpack-c/tree/master/include/msgpack/adaptor

## defining custom adaptors

### classes

#### intrusive approach
When you want to adapt your class to msgpack, use MSGPACK_DEFINE macro.

```C++
#include <msgpack.hpp>

struct your_class {
    int a;
    std::string b;
    MSGPACK_DEFINE(a, b);
};

// ...
```

The macro MSGPACK_DEFINE provides packing, converting to msgpack object with zone, and converting to your_class from msgpack::object functionalities. your_class is packed/converted as msgpack array.


https://github.com/msgpack/msgpack-c/blob/master/example/cpp03/class_intrusive.cpp


When you want to adapt your class with its base classes ,use MSGPACK_BASE macro.

```C++
#include <msgpack.hpp>

struct your_class : base1, base2 {
    int a;
    std::string b;
    // You can choose any order. It is represented to the msgpack array elements order.
    MSGPACK_DEFINE(b, MSGPACK_BASE(base2), a, MSGPACK_BASE(base1));
};

// ...
```

#### non-intrusive approach
When you don't want to modify your class, you can use non-intrusive approach. msgpack-c provides the following four functor class templates. Those templates are in the namespace msgpack::adaptor.

##### convert
Converting from msgpack::object to T.
```C++
template <typename T>
struct convert {
    msgpack::object const& operator()(msgpack::object const&, T&) const;
};
```

##### pack
Packing from T into msgpack::packer<Stream>.
```C++
template <typename T>
struct pack {
    template <typename Stream>
    msgpack::packer<Stream>& operator()(msgpack::packer<Stream>&, T const&) const;
};
```

##### object
Set msgpack::object by T.
```C++
template <typename T>
struct object {
    void operator()(msgpack::object&, T const&) const;
};
```

##### object_with_zone
  * Set msgpack::object::with_zone by T.
```C++
template <typename T>
struct object_with_zone {
    void operator()(msgpack::object::with_zone&, T const&) const;
};
```

In order to add packing/conversion supports for your custom types, you need to specialize the templates.

Here are templates that are specialized to 'your_type'.
```C++
template <>
struct convert<your_type> {
    msgpack::object const& operator()(msgpack::object const&, your_type&) const {
        // your implementation
    }
};
template <>
struct pack<your_type> {
    template <typename Stream>
    msgpack::packer<Stream>& operator()(msgpack::packer<Stream>&, your_type const&) const {
        // your implementation
    }
};
template <>
struct object<your_type> {
    void operator()(msgpack::object&, your_type const&) const {
        // your implementation
    }
};
template <>
struct object_with_zone<your_type> {
    void operator()(msgpack::object::with_zone&, your_type const&) const {
        // your implementation
    }
};
```

You don't need to specialize all the templates. When you want to support pack only, then you can specialze only the pack template.

Example:

```C++
#include <msgpack.hpp>

struct your_class {
    int a;
    std::string b;
};

namespace msgpack {
MSGPACK_API_VERSION_NAMESPACE(MSGPACK_DEFAULT_API_NS) {
namespace adaptor {

// Place class template specialization here
template<>
struct convert<my_class> {
    msgpack::object const& operator()(msgpack::object const& o, my_class& v) const {
        if (o.type != msgpack::type::ARRAY) throw msgpack::type_error();
        if (o.via.array.size != 2) throw msgpack::type_error();
        v = my_class(
            o.via.array.ptr[0].as<std::string>(),
            o.via.array.ptr[1].as<int>());
        return o;
    }
};

template<>
struct pack<my_class> {
    template <typename Stream>
    packer<Stream>& operator()(msgpack::packer<Stream>& o, my_class const& v) const {
        // packing member variables as an array.
        o.pack_array(2);
        o.pack(v.get_name());
        o.pack(v.get_age());
        return o;
    }
};

template <>
struct object_with_zone<my_class> {
    void operator()(msgpack::object::with_zone& o, my_class const& v) const {
        o.type = type::ARRAY;
        o.via.array.size = 2;
        o.via.array.ptr = static_cast<msgpack::object*>(
            o.zone.allocate_align(sizeof(msgpack::object) * o.via.array.size));
        o.via.array.ptr[0] = msgpack::object(v.get_name(), o.zone);
        o.via.array.ptr[1] = msgpack::object(v.get_age(), o.zone);
    }
};

} // namespace adaptor
} // MSGPACK_API_VERSION_NAMESPACE(MSGPACK_DEFAULT_API_NS)
} // namespace msgpack
```

https://github.com/msgpack/msgpack-c/blob/master/example/cpp03/class_non_intrusive.cpp

#### non default constructible class support (C++11 only)
You might want to convert to a class that doesn't have default constructor from a msgpack::object. In order to do that, you can use 'as' class template specialization.

Here is a non default constructible class:
```C++
struct no_def_con {
    no_def_con() = delete;
    no_def_con(int i):i(i) {}
    int i;
    MSGPACK_DEFINE(i);
};
```

Define 'as' class template specialization as follows:
```C++
namespace msgpack {
MSGPACK_API_VERSION_NAMESPACE(MSGPACK_DEFAULT_API_NS) {
namespace adaptor {
template <>
struct as<no_def_con> {
    no_def_con operator()(msgpack::object const& o) const {
        if (o.type != msgpack::type::ARRAY) throw msgpack::type_error();
        if (o.via.array.size != 1) throw msgpack::type_error();
        return no_def_con(o.via.array.ptr[0].as<int>());
    }
};
} // adaptor
} // MSGPACK_API_VERSION_NAMESPACE(MSGPACK_DEFAULT_API_NS)
} // msgpack
```

Then, you can convert to your class form msgpack::object as follows:
```C++
   msgpack::object o = /*...*/
   no_def_con ndc = o.as<no_def_con>();
```

### enums

When you want to adapt enum or enum class to msgpack, use MSGPACK_ADD_ENUM macro.

```C++
#include <msgpack.hpp>

enum your_enum {
    elem1,
    elem2
};

MSGPACK_ADD_ENUM(your_enum);

enum class your_enum_class {
    elem1,
    elem2
};

MSGPACK_ADD_ENUM(your_enum_class);

// ...
```

You need to use MSGPACK_ADD_ENUM in the global namespace.

The macro MSGPACK_DEFINE provides [packing](v1_1_cpp_packer#packing-enums), converting to msgpack object with or without zone, and converting to your_enum from msgpack::object functionalities. your_enum is packed/converted as msgpack positive/negative integer.

See an [example](https://github.com/msgpack/msgpack-c/blob/master/example/cpp03/enum.cpp).
