### `snap_to_csv(array2D, [cellDelimiter], [stringDelimiter])`

*Returns:* CSV string

|Name               |Datatype|Purpose                          |
|-------------------|--------|---------------------------------|
|`array2D`          |2D array|2D array to encode               |
|`[cellDelimiter]`  |boolean |Cell delimiter. Defaults to `,`  |
|`[stringDelimiter]`|boolean |String delimiter. Defaults to `"`|

Turns a 2D array into a CSV string. The 2D array must not contain further nested structs or arrays. The cell and string delimiters can be specified for compatibility with various different languages.

**N.B.** This function expects the input array to be column-major i.e. `array[column][row]` / `array[y][x]`

&nbsp;

&nbsp;

### `snap_from_csv(array2D, [cellDelimiter], [stringDelimiter])`

*Returns:* 2D array

|Name               |Datatype|Purpose                          |
|-------------------|--------|---------------------------------|
|`string`           |string  |String to decode                 |
|`[cellDelimiter]`  |boolean |Cell delimiter. Defaults to `,`  |
|`[stringDelimiter]`|boolean |String delimiter. Defaults to `"`|


Decodes a CSV string into a 2D array. All values unpacked from the CSV string will be stored as strings - unfortunately, issues with `try...catch` in GMS2.3.0 runtime 23.1.1.146 prevent automatic detection of numeric values. As above, the cell and string delimiters can be defined, though they are limited to the first 127 ASCII characters.

**N.B.** The 2D array that this function creates is column-major i.e. `array[column][row]` / `array[y][x]`