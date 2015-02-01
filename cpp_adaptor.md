# adaptors

When you want to pack to msgpack::object from a various type object, you need an adaptor. Converting to msgpack::object from a various type object and vice versa, it requires an adaptor too.

See [conversion](cpp_object#conversion).

## predefined adaptors

msgpack-c provides predefined adaptors.


https://github.com/msgpack/msgpack/blob/master/spec.md

| C++ type          | msgpack::object type        |
|:----------------- |:--------------------------- |
| bool              | bool                        |
| char*             | str                         |
| std::deque        | array                       |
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

https://github.com/msgpack/msgpack-c/tree/master/include/msgpack/adaptor

## defining custom adaptors
