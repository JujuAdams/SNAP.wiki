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