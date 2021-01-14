### `snap_to_binary(struct/array)`

*Returns:* Buffer

|Name          |Datatype       |Purpose                  |
|--------------|---------------|-------------------------|
|`struct/array`|struct or array|Struct or array to encode|

Returns a buffer that holds binary encoded struct and array nested data. The root datatype can be either a struct or an array. This is substantially faster than [`snap_to_json()`](JSON#snap_to_jsonstructarray-pretty-alphabetizestructs).

&nbsp;

&nbsp;

### `snap_from_binary(buffer, [offset], [destroyBuffer])`

*Returns:* Struct/array

|Name             |Datatype|Purpose                                                                               |
|-----------------|--------|--------------------------------------------------------------------------------------|
|`buffer`         |string  |String to decode                                                                      |
|`[offset]`       |integer |Position in the buffer to start reading from. Defaults to `0`, the start of the buffer|
|`[destroyBuffer]`|boolean |Whether to destroy the buffer after decoding. Defaults to `false`                     |

Unpacks binary encoded struct/array data. An `[offset]` for the data within the buffer can be specified which is helpful for working with composite buffers. If `[destroyBuffer]` is set to `true` then the input buffer will be destroyed once the function has finished executing. This function is a lot faster than [`snap_from_json()`](JSON#snap_from_jsonstring).