|`+` the plus operator|**stack mode**|**string**|**number**|
|-----------------|---|-----|---|
|**argument type**|   |     | |
|**string**           |   |concatenation|concatenation (stackMode becomes string)|
|**number**           |   |concatenation|addition|
|`-` the minus operator|**stack mode**|**string**|**number**|
|**argument type**|   |     | |
|**string**           |   |remove all instances of argument|remove all instances of argument from stack string while converting to string mode|
|**number**           |   |remove first <argument> characters from stack|subtraction|
|`*` the times operator|**stack mode**|**string**|**number**|
|**argument type**|   |     | |
|**string**           |   |...|...|
|**number**           |   |string multi-duplication|multiplication|
|`/` the slash operator|**stack mode**|**string**|**number**|
|**argument type**|   |     | |
|**string**           |   |...|...|
|**number**           |   |move character at index <argument>|float division|
|**regex**            |   |return matches of regex and convert to array mode| |