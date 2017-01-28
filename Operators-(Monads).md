|`+` the plus operator|**stack mode**|**string**|**number**|**array**|
|-----------------|---|-----|---|---|
|**argument type**|   |     | |
|**string**           |   |concatenation|concatenation (stackMode becomes string)|
|**number**           |   |concatenation|addition|
|**space**            |   |   |   |sums up all the elements of the array (stackMode becomes float)|
|`-` the minus operator|
|**string**           |   |remove all instances of argument|remove all instances of argument from stack string while converting to string mode|
|**number**           |   |remove first <argument> characters from stack|subtraction|
|`*` the times operator|
|**string**           |   |...|...|
|**number**           |   |string multi-duplication|multiplication|
|`/` the slash operator|
|**string**           |   |...|...|
|**number**           |   |move character at index <argument>|float division|
|**regex**            |   |return matches of regex and convert to array mode| |