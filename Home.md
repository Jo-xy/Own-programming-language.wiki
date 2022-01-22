# Welcome to the CTA wiki!

## Module list:
* If you want to import all standart things, import NORMALS
* Console (normal)
* Variables (normal)
* Calculations (normal)
* If (normal)
* time


## Console
* `Console.read(msg="What is 1+1? ", datatype="int");`
    * msg-parameter: shows the argument when expecting user-input
    * datatype: converts input automatically to given datatype, if that´s possible

* `Console.out("Hello world");`
    * positional argument is printed


## Variables
* use 'var name' for creating it. It has automatically an Empty-obj as value.
* to give it a specific value, write `var name = "This is a value"`
* a variable isn´t bound to a specific datatype
* when handling the variable, the 'var' isn´t needed


## Calculations
* `calc 1+23.5/17-0.765`
* keyword calc
* calculation: use  +  -  *  / (or ':')
* brackets are not allowed yet


## If
* `if (result == 11) CodeBlockName;
Console.out(True);
end CodeBlockName;
...`
* first 'if'-keyword
* then, task to check ('<', '>', 'in', '==' operators or none are allowed, but only one comparison)
* after this, the name of the codeBlock
* When the If-Block should end, write `end name;` to go on as usual after this



## time
* `time.time("%H:%M:%S");`
   * positional argument is printed
   * it can be every text, %H, %M and %S get converted to hours, minutes and seconds
* `time.date("%Y %M %D");`
   * positional argument is printed
   * it can be every text, %Y, %M and %D get converted to year, month and day (as numbers)
* `time.calendar();`
    * shows a string to describe current day (Sun Jan 2 2022)