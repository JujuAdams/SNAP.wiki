### `snap_to_json(struct/array, [pretty], [alphabetizeStructs])`

*Returns:* JSON string

|Name                  |Datatype       |Purpose                                        |
|----------------------|---------------|-----------------------------------------------|
|`struct/array`        |struct or array|Struct or array to encode                      |
|`[pretty]`            |boolean        |Whether to make the JSON visually more readable|
|`[alphabetizeStructs]`|boolean        |Whether to alphabetise                         |

Turns struct and array nested data into a JSON string. The root datatype can be either a struct or an array. Setting `[pretty]` to `true` will format the JSON string in a more pleasing human-readable way, whereas setting `[alphabetizeStructs]` to `true` will output the struct variables in ascending alphabetical order. Using pretty and/or alphabetized output does incur a performance penalty.

&nbsp;

&nbsp;

### `snap_from_json(string)`

*Returns:* Struct/array

|Name    |Datatype|Purpose         |
|--------|--------|----------------|
|`string`|string  |String to decode|

Decodes a JSON string into nested struct/array data. This function will happily ignore formatting whitespace and handles `\\`, `\"`, `\n`, `\r`, and `\t` escaped characters. Also supports `true`, `false`, and `null` values.