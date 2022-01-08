# Welcome to the CTA wiki!

## Module list:
* Console
* Variables
* Calculations
* time


## Console
* Console.read(<msg="What is 1+1? "><datatype="int">);
    * msg-parameter: shows the argument when expecting user-input
    * datatype: converts input automatically to given datatype, if that´s possible

* Console.out("Hello world");
    * positional argument is printed


## Variables
* use 'var name' for creating it. It has automatically an Empty-obj as value.
* to give it a specific value, write 'var name = "This is a value"'
* a variable isn´t bound to a specific datatype
* when handling the variable, the 'var' isn´t needed


## Calculations
* calc 1+23.5/17-0.765
* keyword calc
* calculation: use '+' '-' '*' '/'(or ':')
* brackets are not allowed yet


## time
* time.time("%H:%M:%S");
   * positional argument is printed
   * it can be every text, %H, %M and %S get converted to hours, minutes and seconds
* time.date("%Y %M %D")
   * positional argument is printed
   * it can be every text, %Y, %M and %D get converted to year, month and day (as numbers)
* time.calendar();
    * shows a string to describe current day (Sun Jan 2 2022)