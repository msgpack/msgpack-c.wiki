# msgpack::unpacker

The msgpack::unpacker unpacks msgpack::object from a buffer contains [msgpack format](https://github.com/msgpack/msgpack/blob/master/spec.md#formats) data.

## Client controls a buffer

If msgpack user, client, has prepared a buffer that contains msgpack format data, use the following functions:

    void unpack(unpacked& result, const char* data, std::size_t len);
    void unpack(unpacked& result, const char* data, std::size_t len, std::size_t& off);

If the buffer cointains one msgpack data, just pass the buffer address and length:

    void unpack(unpacked& result, const char* data, std::size_t len);

If the buffer countains multiple msgpack data, use the following function:

    void unpack(unpacked& result, const char* data, std::size_t len, std::size_t& off);

For example,

    void some_function(const char* data, std::size_t len) {
        msgpack::unpacked result1;
        msgpack::unpacked result2;
        msgpack::unpacked result3;
        std::size_t off = 0;

        // Unpack the first msgpack data
        void unpack(result1, data, len, off);
        // Unpack the second msgpack data
        void unpack(result2, data, len, off);
        // Unpack the third msgpack data
        void unpack(result3, data, len, off);
        ...


Those msgpack::unpack functions may throw msgpack::unpack_error.
* You get "parse error" when the buffer's msgpack data is invalid format.
* You get "insufficient bytes" when the buffer from off(offset) position contains incomplete msgpack data.

In order to use these functions, the client need to know the number of msgpack data. If it is unpredictable, then use msgpack::unpacker.

## msgpack controls a buffer



[internal mechanism](http://www.slideshare.net/taka111/msgpackc)
