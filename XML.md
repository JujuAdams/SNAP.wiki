### `snap_to_xml(struct, [alphabetize])`

*Returns:* String

|Name           |Datatype|Purpose                                                                                  |
|---------------|--------|-----------------------------------------------------------------------------------------|
|`struct`       |struct  |Struct to encode. This struct must be formatted in a specific way (see `snap_from_xml()`)|
|`[alphabetize]`|boolean |Whether to alphabetise attributes. Defaults to `false`                                   |

Turns struct data into an XML string. The data must be structured as below, see `snap_from_xml()`. Setting `[alphabetize]` to `true` will output attributes in ascending alphabetical order (by key). Using an alphabetized output incurs a performance penalty.

&nbsp;

&nbsp;

### `snap_from_xml(string)`

*Returns:* Struct/array

|Name    |Datatype|Purpose         |
|--------|--------|----------------|
|`string`|string  |String to decode|

Decodes a XML string into nested struct/array data. Each XML element is a struct. Element attributes are stored inside a sub-struct called `.attributes`. Child elements are stored in an array under the `.children` member variable. If an element's content is a string then it is stored under the member variable `.text`. If an element has neither attributes nor children nor content then it is stored as an empty struct. The XML prolog is stored in a struct in the root struct under the member variable `.prolog`.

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