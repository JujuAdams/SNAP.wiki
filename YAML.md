### `snap_to_yaml(struct/array, [alphabetizeStructs])`

*Returns:* JSON string

|Name                  |Datatype       |Purpose                  |
|----------------------|---------------|-------------------------|
|`struct/array`        |struct or array|Struct or array to encode|
|`[alphabetizeStructs]`|boolean        |Whether to alphabetise   |

Turns struct and array nested data into a YAML string. The root datatype can be either a struct or an array. Setting `[alphabetizeStructs]` to `true` will output the struct variables in ascending alphabetical order. Using alphabetized output does incur a performance penalty.

&nbsp;

&nbsp;

### `snap_from_yaml(string, [replaceKeywords])`

*Returns:* Struct/array

|Name               |Datatype|Purpose                               |
|-------------------|--------|--------------------------------------|
|`string`           |string  |String to decode                      |
|`[replaceKeywords]`|boolean |Whether to replace keywords, see below|

Decodes a [YAML](https://en.wikipedia.org/wiki/YAML) string into nested struct/array data. If `[replaceKeywords]` is set to `true` (the default) then the following keywords will be turned into their associated numeric values: `true`, `false`, `undefined`. `snap_from_yaml()` is not a full implementation of the [YAML](https://en.wikipedia.org/wiki/YAML) spec and doesn't try to be. This parser doesn't support:
1. Single quote `'` delimited strings (you must use double quotes `"`)
2. Block scalars using `|` and `>` prefixes
3. Anchors, documents, directives, nodes... all the weird extra stuff.