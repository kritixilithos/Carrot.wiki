Carrot is a stack-based esoteric programming language built for code golfing.

---

#Stack

Now it is worth noting that the language is built from misnomers. By "stack", I mean just a placeholder where data is stored, something like a variable. There are many types of stacks: string (also called "stack"), int (stackI), float (stackF) and array (stackA). However, only one is used at a time. You can also switch between stacks using certain operators.

#Data types

Carrot has several data types which are used

- **c^rrot**: this is the first data type implemented in Carrot and the whole language is based around this date type. The c^rrot  generally follows this format: `data^` where the caret `^` is used to indicate the end of `c^rrot`. Every character in a c^rrot is pushed to the stack

- **String**: this is a string. `"data"`

- **Number**: numbers in Carrot are always floats (misnamed as ints). `-12.56`

- **Regex**: a regular expression is in the form: `/pattern/flags`. It uses JavaScript regex

#Operators

Operators depend on the stack type [and the datatype given as an argument to itself]. Nilads only depend on the stack type, while Monads depend on the datatype as well.