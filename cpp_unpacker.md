# msgpack::unpacker

msgpack::unpacker unpacks msgpack::object from a buffer contains [msgpack format](https://github.com/msgpack/msgpack/blob/master/spec.md#formats) data. msgpack provides the two unpack functionalities. One is used when a client controls a buffer, the other is used when a client don't want to control a buffer. Any approach uses msgpack::unpacked to access unpacked data.

## Accessing unpacked data

When you call unpacking functions, you need to pass the msgpack::unpacked object as the argument. Here is msgpack::unpacked interface for clients:

    class unpacked {
    public:
        unpacked();
        const object& get() const;
        msgpack::unique_ptr<msgpack::zone>& zone();
    };

For example:

    void some_function(const char* data, std::size_t len) {
        // Default construct msgpack::unpacked
        msgpack::unpacked result;

        // Pass the msgpack::unpacked object
        unpack(result, data, len);
        // Get msgpack::object from msgpack::unpacked (shallow copy)
        msgpack::object obj(result.get());
        // Get msgpack::zone from msgpack::unpacked (move)
        msgpack::unique_ptr<msgpack::zone> z(result.zone());
        ...


msgpack::object has a reference semantics. So copy construction and copy assignment of msgpack::object is shallow copy. msgpack::unpacked manages a lifetime of msgpack::object. msgpack::object is constructed on msgpack::zone's internal buffer. When msgpack::unpacked is destroyed, msgpack::object from the destroyed msgpack::unpacked would become a dangling reference. If you want to keep the msgpack::object's lifetime, you need to keep msgpack::unpacked's lifetime as follows:

    msgpack::unpacked some_function(const char* data, std::size_t len) {
        // Default construct msgpack::unpacked
        msgpack::unpacked result;

        // Pass the msgpack::unpacked object
        unpack(result, data, len);
        return result;
    }

You can also get msgpack::zone from msgpack::unpacked using zone(). That is for advanced use cases. In typical use cases, using msgpack::unpacked and get msgpack::object from that is good enough.

## Client controls a buffer

If msgpack user, client, has prepared a buffer that contains msgpack format data, use the following functions:

    void unpack(unpacked& result, const char* data, std::size_t len);
    void unpack(unpacked& result, const char* data, std::size_t len, std::size_t& off);

If the buffer cointains one msgpack data, just pass the buffer address and length:

    void unpack(unpacked& result, const char* data, std::size_t len);

If the buffer countains multiple msgpack data, use the following function:

    void unpack(unpacked& result, const char* data, std::size_t len, std::size_t& off);

For example:

    // Caller knows there are three msgpack data in the buffer.
    void some_function(const char* buffer, std::size_t len) {
        msgpack::unpacked result1;
        msgpack::unpacked result2;
        msgpack::unpacked result3;
        std::size_t off = 0;

        // Unpack the first msgpack data.
        // off is updated when function is retuened.
        unpack(result1, buffer, len, off);
        // Unpack the second msgpack data.
        // off is updated when function is retuened.
        unpack(result2, buffer, len, off);
        // Unpack the third msgpack data.
        // off is updated when function is retuened.
        unpack(result3, buffer, len, off);
        assert(len == off);
        ...


Those msgpack::unpack functions may throw msgpack::unpack_error.
* You get "parse error" when the buffer's msgpack data is invalid format.
* You get "insufficient bytes" when the buffer from off(offset) position contains incomplete msgpack data.

In order to use these functions, the client need to know the number of msgpack data. If it is unpredictable, then use msgpack::unpacker.

## msgpack controls a buffer

msgpack provides a buffer management functionality named msgpack::unpacker. Motivations to use msgpack::unpacker is as follows:
* msgpack data is chopped, and the client doesn't know when it will complete. This is a typical situation when you develop streaming applications.
* You want to minimize copy opperations.


[internal mechanism](http://www.slideshare.net/taka111/msgpackc)
