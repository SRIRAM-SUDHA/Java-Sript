# Notes
JavaScript is the programming language of the web.

It can calculate, manipulate and validate data.

It can update and change both HTML and CSS.



## External JavaScript Advantages
 - It seprates the JS code from the HTML making it easier to read and maintain, cached JS can speed up the page loads

 ## JavaScript Values
 - Literals (fixed vales) - number, strings
 - Variables (variables values)

### JavaScript *keywords* are used to define actions to be performed
 - let, const and var are JS keywords used to create variables
 - JavaScript keywords are case-sensitive

### JavaScript Expressions 
 - Its a combination of the values, variables and operators, Which computes to a value

`Hyphens are not allowed in JavaScript naming convention. They are reserved for subtractions`

`JavaScript statements are composed of:

`Values, Operators, Expressions, Keywords, and Comments`

` ";" It separates the JS statemnets, Add this at the end of each executable statements.

 ### code block
 JS statements can be grouped together inside curly brackets {}. Its purpose is to exucute the code statements together

## variables
they are containers for storing the data. We can decalre them in four ways - var, let, const, Automatically

### JavaScript Identifiers 
    Variable are identified with names called identifires, 
    - Before ES6 (2015), JavaScript did not have Block Scope

    - The keyword const is a little misleading.It does not define a constant value. It defines a constant reference to a value.

    - Using a const variable before it is declared will result in a ReferenceError


If you add a number and a string, the result will be a string!

When comparing numbers with string JS conver string to number if its really a string then it will  converted into NAN which always result to the false

but when comparing string datatypes it follows its existing rule

- If default is not the last case in the switch block, remember to end the default case with a break.

Switch uses strict comparison (===).A strict comparison can only be true if both operands are of the same type.

- In JavaScript, both an empty array [ ] and an empty object { } are truthy because they are objects.

- &&= Operator: If the first value is true, the second value is assigned

- ||= If the first value is false, the second value is assigned
 
## JS loops
    - Loops are handy, if you want to run the same code over and over again, each time with a different value.


 - Comparing two different JavaScript objects always returns false.

Property access might be a little unpredictable:

It makes strings look like arrays (but they are not)
If no character is found, [ ] returns undefined, while charAt() returns an empty string.
Property access is read only, but str[0] = "A" gives no error in "sloppy mode"

### Function
 - Parameters are listed inside the parentheses in the function definition 
 - Arguments are the real values passed to, and received by the function

 - If a function is called with fewer arguments than parameters, the missing values become undefined
 - If a function does not return a value, the return value will be undefined

### JavaScript Timers
 - JavaScript timers let you run a function after a delay or repeatedly at fixed intervals
 - Pass only the function name to setTimeout().
 - setTimeout(function, milliseconds);
 - This both are same only, timers can take the arguments next to the time
 - The specified delay is the earliest time the callback can run

```javascript
    setTimeout(function() {myDisplayer("Timer")},3000);
    setTimeout(myDisplayer, 3000, "Timer");
```


### Objects
 - Objects are variables that can store both values and functions
 - JavaScript objects are collections of properties. Which can be CURD
 - Methods are actions that can be performed on objects
 - In JavaScript, the this keyword refers to an object
 - To create an object type we use an object constructor function.
 - If you call a method with parentheses, it will execute as a function oe else return function defination
 - `name = person.fullName();` `name = person.fullName;`
 - `[object Object]` appears when you try to put an object (a data structure with properties) into a context where a string is expected.

### Hosting 
 - Hoisting is JavaScript's default behavior of moving all declarations to the top of the current scope (to the top of the current script or the current function).

### Date 
 - Date are objects, the clock is not running, computer clock is runing not the js (January 01, 1970)
 - `new Date(year,month,day,hours,minutes,seconds,ms`
 - `new Date(milliseconds)`
 - Months are count from the 0 to 11, specifying anything higher than the 11 will overflow to the next year
 - UTC (Universal Time Coordinated) is the same as GMT (Greenwich Mean Time).While UTC from the atomic clocks
 - `Thu Jan 01 2015 05:30:00 GMT+0530`
 - getYear() is supposed to return a 2-digit year getYear() is deprecated. Do not use it! Use getFullYear()
 - d.getTimezoneOffset(); it give difference in minutes
 - Date.now() is a static method 

### Arrays
 - Arrays are a special type of objects. The typeof operator in JavaScript returns "object" for arrays.
 - Arrays with named indexes are called associative arrays (or hashes). JS wont support it
 - If We try to add the element to array by named indexed, It became object, but type is array and lenght is 0 as array only counts index 

```javascript
    const person = [];
    person["firstName"] = "John";
    person["lastName"] = "Doe";
    person["age"] = 46;
    person.length;     // Will return 0
    person[0];         // Will return undefined
```
 - new Array() create a empty array, while new Array(2) create array with 2 holes, new Array('h', 'j', 'm') creates array [h,j,m]
 - Using the delete operator leaves undefined holes in the array.
 - fruits.copyWithin(2, 0, 2) Copy to index 2, the elements from index 0 to 2:
 - Array.indexOf() returns -1 if the item is not found.
 - for ... of (loops over values)
 - for ... in (loops over indexes)
 - forEach (myFunction)

### Sets
 - new Set() create a array
 - add() ,  .size, has(), delete()
 - As set dont have index therfore it returns value in keys, entries function 
 - A JavaScript WeakSet is a collection of values where the values must be objects.A WeakSet holds weak references to its values.

### Maps
 - A JavaScript Map is an object that can store collections of key-value pairs, similar to a dictionary in other programming languages.
 - Create a new Map() and add  Map.set(), fruits.set("apples", 500); and get() and size, delete(), clear()
 - The Map.groupBy() method groups the elements of an iterable according to the values returned from a callback function.The return value is a Map with a key for each group, where each key is assigned to an Array of the associated elements.

- A JavaScript WeakMap is a collection of key/value pairs where the keys must be objects

### toLocaleString()
 - its a method that converts a value to a string, using local formating rules.
 - numbers, dates, arrays, currencies and percent

### Errors
    Reference Errors when a variable is not existed at the line of code
    Type Errors anna(5); anna is not a function, trying to convert the num to a uppercase
    Range Errors num.toPrecision(500);(need to be in between 1 and 100), Array(-1) 
    URI Errors,  decodeURIComponent() , decodeURI (to retain the structure) both if % is not matching correctly 
    Syntax Errors
    Eval Error (deprecated)
    Silent Errors They wont stop the execution



An ASCII value is the numeric code (0–127 in standard 7-bit ASCII) a computer uses to represent a character, such as 65 for A or 97 for a. [1] (https://en.wikipedia.org/wiki/ASCII), [2] (https://realpython.com/ref/glossary/ascii/), [3] (https://www.youtube.com/watch?v=bf9nDbrfnEE&t=182)

Key Ranges (Decimal)

• Control codes: 0–31 and 127 (DEL) — e.g., 0 (NUL), 8 (BS), 9 (HT / Tab), 10 (LF / New line), 13 (CR)
• Space & punctuation: 32 (space), 33 (!), 46 (.), 64 (@)
• Digits 0–9: 48–57 (0 = 48, 9 = 57)
• Uppercase A–Z: 65–90 (A = 65, Z = 90)
• Lowercase a–z: 97–122 (a = 97, z = 122) — always `32` higher than the matching uppercase letter [1] 