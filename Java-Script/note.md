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