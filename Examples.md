##Hello, World!

    Hello, World!^

The program starts in c^rrot mode where every character is just sent to output. The `^` at the end is to signify the end of c^rrot mode. The `^` can be removed in this case and still produce the same results.

##Cat

    #

In c^rrot mode, there are some special characters, like `#`. The `#` is always replaced with the input. Here in this example, the `^` at the end is removed since it is not necessary.

##Addition

    #^A + 

*note trailing space*

First we set the stack to the input using `#^`. Then we use `A ` to convert the stack mode to array (`A` is the only operator that accepts an argument) and split on spaces. After that, we sum up all the elements by using `+ `. When in array mode and when a space ` ` is given as argument to the `+` operator, all the elements in the array are summed.