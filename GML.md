### `snap_to_gml(struct/array, [alphabetizeStructs])`

*Returns:* String

|Name                  |Datatype       |Purpose                  |
|----------------------|---------------|-------------------------|
|`struct/array`        |struct or array|Struct or array to encode|
|`[alphabetizeStructs]`|boolean        |Whether to alphabetise   |

Turns a struct into a GML struct defintion, exported as a string. The root element must be a struct (not an array), but otherwise structs and arrays can be nested inside each other. Setting `[alphabetizeStructs]` to `true` will output variables in ascending alphabetical order, albeit at a performance penalty.

&nbsp;

&nbsp;

### `snap_from_gml(string)`

*Returns:* Struct/array

|Name    |Datatype|Purpose         |
|--------|--------|----------------|
|`string`|string  |String to decode|

Decodes a GML struct defintion (stored as a string) into nested struct/array data. This function will always return a struct as the root element. `snap_from_gml()` will happily ignore formatting whitespace and handles `\\`, `\"`, `\n`, `\r`, and `\t` escaped characters. Also supports `true`, `false`, and `undefined` values.