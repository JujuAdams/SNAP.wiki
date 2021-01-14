### `snap_to_messagepack(struct/array)`

*Returns:* Buffer

|Name          |Datatype       |Purpose                  |
|--------------|---------------|-------------------------|
|`struct/array`|struct or array|Struct or array to encode|

Returns a buffer that holds a binary representation of struct and array nested data according to the [messagepack](https://msgpack.org/index.html) specification. The root datatype can any datatype. This function is slower then the proprietary [`snap_to_binary()`](Binary#snap_to_binarystructarray), but the [messagepack](https://msgpack.org/index.html) format is widely used and tends to output slightly smaller buffers.

&nbsp;

&nbsp;

### `snap_from_messagepack(buffer, [offset], [destroyBuffer])`

*Returns:* Struct/array

|Name             |Datatype|Purpose                                                                               |
|-----------------|--------|--------------------------------------------------------------------------------------|
|`buffer`         |string  |String to decode                                                                      |
|`[offset]`       |integer |Position in the buffer to start reading from. Defaults to `0`, the start of the buffer|
|`[destroyBuffer]`|boolean |Whether to destroy the buffer after decoding. Defaults to `false`                     |

Unpacks [messagepack](https://msgpack.org/index.html) binary data into a struct/array data. An `[offset]` for the data within the buffer can be specified which is helpful for working with composite buffers. If `[destroyBuffer]` is set to `true` then the input buffer will be destroyed once the function has finished executing. `snap_from_messagepack()` is a little slower than [`snap_from_binary()`](Binary#snap_from_binarybuffer-offset-destroybuffer).