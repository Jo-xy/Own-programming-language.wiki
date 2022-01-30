# Welcome to the CTA wiki!

## Module list:
* If you want to import all standart things, import NORMALS
* Console (normal)
* Variables (normal)
* Calculations (normal)
* If (normal)
* time


## Console module
* `Console.read(msg="What is 1+1? ", datatype="int");`
    * msg-parameter: shows the argument when expecting user-input
    * datatype: converts input automatically to given datatype, if that´s possible

* `Console.out("Hello world");`
    * positional argument is printed


## Variables module
* use 'var name' for creating it. It has automatically an Empty-obj as value.
* to give it a specific value, write `var name = "This is a value"`
* a variable isn´t bound to a specific datatype
* when handling the variable, the 'var' isn´t needed


## Calculations module
* `calc 1+23.5/17-0.765`
* keyword calc
* calculation: use  +  -  *  / (or ':')
* brackets are not allowed yet


## If module
* `if (result == 11) CodeBlockName;
Console.out(True);
end CodeBlockName;
...`
* first 'if'-keyword
* then, task to check ('<', '>', 'in', '==' operators or none are allowed, but only one comparison)
* after this, the name of the codeBlock
* When the If-Block should end, write `end name;` to go on as usual after this



## time module
* `time.time("%H:%M:%S");`
   * positional argument is printed
   * it can be every text, %H, %M and %S get converted to hours, minutes and seconds
* `time.date("%Y %M %D");`
   * positional argument is printed
   * it can be every text, %Y, %M and %D get converted to year, month and day (as numbers)
* `time.calendar();`
    * shows a string to describe current day (Sun Jan 2 2022)

## type() function
* takes one argument and returns its datatype
* make the result visible with `Console.out(type(...))`


## getIndex() function
* takes two positional arguments:
    1. the list object
    2. the index you´re looking for (as int (can also be negative))
* try this:
  `var numbers = [1, 2, 45, 765, 631, 85.5];`
  `Console.out(getIndex(numbers, 0));`
   --> 1


## setIndex() function
* takes three positional arguments:
    1. the list object
    2. the index of the value you want to change (as int (can also be negative))
    3. the new value
* try this:
  `var numbers = [1, 2, 45, 765, 631, 85.5];`
  `Console.out(getIndex(numbers, 0));`
  `setIndex(numbers, 0, 42);`
  `Console.out(getIndex(numbers, 0))`
   --> 1
   --> 42


## list constructor
* write `[:5]` to create a list with 5 times None inside
* write `[:5:"Hi"]` to crate a list with 5 times "Hi" inside