### `foreach(data, method, [dsType])`

*Returns:* N/A (`undefined`)

|Name      |Datatype                                                                                              |Purpose                                                      |
|----------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
|`data`    |struct, array, or ds index                                                                            |Data to iterate over                                         |
|`method`  |method                                                                                                |Function/method to call for each element of the provided data|
|`[dsType]`|[ds_type](https://docs.yoyogames.com/source/dadiospice/002_reference/data%20structures/ds_exists.html)|Data structure type, see below                               |

Executes a function call for each element of the given struct/array. This iterator is shallow and will not also iterate over nested structs/arrays (though you can of course call `foreach()` inside the specified method). This function can also iterate over all members of a ds_map, ds_list, or ds_grid - you will need to specify a value for `[dsType]` to iterate over a data structure.

`function` is passed the following parameters:
```GML
 arg0   -  Value found in the given struct/array
 arg1   -  0-indexed index of the value e.g. =0 for the first element, =1 for the second element etc.
 arg2   -  When iterating over structs, the name of the variable that contains the given value; otherwise <undefined>
```

The order that values are sent into `method` is guaranteed for arrays (starting at index 0 and ascending), but is not guaranteed for structs due to the behaviour of GameMaker's internal hashmap.

&nbsp;

&nbsp;

### `string_from_file(filename)`

*Returns:* String, the contents of the file

|Name      |Datatype|Purpose                 |
|----------|--------|------------------------|
|`filename`|string  |Path to the file to load|

Convenience function that returns a string that contains all the data in the given file.

&nbsp;

&nbsp;

### `snap_deep_copy(struct/array)`

*Returns:* Struct/array

|Name          |Datatype       |Purpose                |
|--------------|---------------|-----------------------|
|`struct/array`|struct or array|Struct or array to copy|

Returns a copy of the given `struct/array`, including a copy of any nested structs and arrays.

&nbsp;

&nbsp;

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

&nbsp;

&nbsp;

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

&nbsp;

&nbsp;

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

Decodes a [YAML](https://en.wikipedia.org/wiki/YAML) string into nested struct/array data. If `[replaceKeywords]` is set to `true` (the default) then the following keywords will be turned into their associated numeric values: `true`, `false`, `undefined`. `snap_from_json()` is not a full implementation of the [YAML](https://en.wikipedia.org/wiki/YAML) spec and doesn't try to be. This parser doesn't support:
1. Single quote `'` delimited strings (you must use double quotes `"`)
2. Block scalars using `|` and `>` prefixes
3. Anchors, documents, directives, nodes... all the weird extra stuff.

&nbsp;

&nbsp;

### `snap_to_binary(struct/array)`

*Returns:* Buffer

|Name          |Datatype       |Purpose                  |
|--------------|---------------|-------------------------|
|`struct/array`|struct or array|Struct or array to encode|

Returns a buffer that holds binary encoded struct and array nested data. The root datatype can be either a struct or an array. This is substantially faster than `snap_to_json()`.

&nbsp;

&nbsp;

### `snap_from_binary(buffer, [offset], [destroyBuffer])`

*Returns:* Struct/array

|Name             |Datatype|Purpose                                                                               |
|-----------------|--------|--------------------------------------------------------------------------------------|
|`buffer`         |string  |String to decode                                                                      |
|`[offset]`       |integer |Position in the buffer to start reading from. Defaults to `0`, the start of the buffer|
|`[destroyBuffer]`|boolean |Whether to destroy the buffer after decoding. Defaults to `false`                     |

Unpacks binary encoded struct/array data. An `[offset]` for the data within the buffer can be specified which is helpful for working with composite buffers. If `[destroyBuffer]` is set to `true` then the input buffer will be destroyed once the function has finished executing. This function is a lot faster than `snap_from_json_string()`.

&nbsp;

&nbsp;

### `snap_to_messagepack(struct/array)`

*Returns:* Buffer

|Name          |Datatype       |Purpose                  |
|--------------|---------------|-------------------------|
|`struct/array`|struct or array|Struct or array to encode|

Returns a buffer that holds a binary representation of struct and array nested data according to the [messagepack](https://msgpack.org/index.html) specification. The root datatype can any datatype. This function is slower then the proprietary `snap_to_binary()`, but the [messagepack](https://msgpack.org/index.html) format is widely used and tends to output slightly smaller buffers.

&nbsp;

&nbsp;

### `snap_from_messagepack(buffer, [offset], [destroyBuffer])`

*Returns:* Struct/array

|Name             |Datatype|Purpose                                                                               |
|-----------------|--------|--------------------------------------------------------------------------------------|
|`buffer`         |string  |String to decode                                                                      |
|`[offset]`       |integer |Position in the buffer to start reading from. Defaults to `0`, the start of the buffer|
|`[destroyBuffer]`|boolean |Whether to destroy the buffer after decoding. Defaults to `false`                     |

Unpacks [messagepack](https://msgpack.org/index.html) binary data into a struct/array data. An `[offset]` for the data within the buffer can be specified which is helpful for working with composite buffers. If `[destroyBuffer]` is set to `true` then the input buffer will be destroyed once the function has finished executing. `snap_from_messagepack()` is a little slower than `snap_from_binary()`.

&nbsp;

&nbsp;

### `snap_to_xml(struct/array, [alphabetizeStructs])`

*Returns:* String

|Name                  |Datatype       |Purpose                  |
|----------------------|---------------|-------------------------|
|`struct/array`        |struct or array|Struct or array to encode|
|`[alphabetizeStructs]`|boolean        |Whether to alphabetise   |

Turns struct and array nested data into a XML string. The data must be structured as above in GML example for `snap_from_xml()`. Setting `[alphabetizeStructs]` to `true` will output child element in ascending alphabetical order. Using an alphabetized output incurs a performance penalty.

&nbsp;

&nbsp;

### `snap_from_xml(string)`

*Returns:* Struct/array

|Name    |Datatype|Purpose         |
|--------|--------|----------------|
|`string`|string  |String to decode|

Decodes a XML string into nested struct/array data. Each XML element is  struct. Element attributes are stored inside a sub-struct called `_attr`. Child elements are stored using their name as the member variable name in the parent. If more than one element with the same name exists then they are put into an array. If an element's content is a string then it is stored under the member variable `_text`. If an element has neither attributes nor children nor content then it is stored as an empty struct. The XML prolog is stored in a struct in the root struct under the member variable `_prolog`.

This is a bit wordy, so here's an example. The following XML and struct/array literal are interchangable:

```XML
<root halign="left" valign="top">
    <text>Hello World!</text>
    <button url="http://www.jujuadams.com/">Click me!</button>
    <button url="http://www.spiderlili.com/">Or me!</button>
    <empty_tag></empty_tag>
</root>
```

```GML
{
    root : {
        _attr : {
            halign : "left",
            valign : "top",
        },
        text : {
            _text : "Hello World!"
        },
        button : [
            {
                _attr : {
                    url   : "http://www.jujuadams.com/
                },
                _text : "Click me!"
            },
            {
                _attr : {
                    url   : "http://www.spiderlili.com/
                },
                text : "Or me!"
            }
        ],
        empty_tag : {}
     }
 }
```

&nbsp;

&nbsp;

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

&nbsp;

&nbsp;

### `snap_from_ini_string(string, [tryReal])`

*Returns:* String

|Name       |Datatype|Purpose               |
|-----------|--------|----------------------|
|`string`   |string  |String to decode      |
|`[tryReal]`|boolean |Whether to alphabetise|

Parses a string representation of an .ini file into nested structs: sections are stored as nested structs inside the root struct. Setting `[tryReal]` to `true` (the default value) will instruct the function to attempt to turn any values into real numbers if possible.

_**N.B.** This script is only intended to read the .ini files and strings that GM generates using the native `ini_close()` function. This is not a full implementation of an .ini specification (not that an official one really exists)._

&nbsp;

&nbsp;

### `snap_from_ini_file(filename, [tryReal])`

*Returns:* Struct/array

|Name       |Datatype|Purpose                 |
|-----------|--------|------------------------|
|`filename` |string  |Path to the file to load|
|`[tryReal]`|boolean |Whether to alphabetise  |

Convenience function that loads an .ini file from disk and passes it into `snap_from_ini_string()`.