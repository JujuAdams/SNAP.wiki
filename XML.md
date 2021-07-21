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
    type : "root",
    attributes : {
        halign : "left",
        valign : "top"
    },
    children : [
        {
            text : "Hello World!",
            type : "text"
        },
        {
            text : "Click me!",
            type : "button",
            attributes : {
                url : "http://www.jujuadams.com/"
            }
        },
        {
            text : "Or me!",
            type : "button",
            attributes : {
                url : "http://www.spiderlili.com/"
            }
        },
        {
            text : "",
            type : "empty_tag"
        }
    ]
}
```