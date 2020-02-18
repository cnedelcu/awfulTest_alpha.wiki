## sources 

* **Best**: [javascript.info](https://javascript.info)

* [code combat - learn JS by playing games](https://codecombat.com/)

* [kindsonthegenius documentation](https://www.kindsonthegenius.com/)

* https://sdras.github.io/array-explorer/

* https://jsbin.com/

* https://scotch.io/

* https://repl.it/



## what is javascript

* JavaScript was initially created to “make web pages alive”.

* The programs in this language are called scripts. They can be written right in a web page’s HTML and run automatically as the page loads.

* Scripts are provided and executed as plain text. They don’t need special preparation or compilation to run.

* Modern JavaScript can now execute also on the server.

## good practice
* use VSC editor
   * live server plugin
* use Chrome console
* can-I-use-it site

## “script” tag

HTML with JS (not recommended)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    //comment
    <script>
      console.log('hello world')
</script>
</body>
</html>

```

## separation of concerns (recomended)
HTML
```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
   <body>
      <script src="/path/to/script.js"></script>
   </body>
</html>
```

**index.js**

```js
console.log('hello world')
```

## Code structure

* One-line comments start with two forward slash characters //. 
* Multiline comments start with a forward slash and an asterisk /* and end with an asterisk and a forward slash */.
* A semicolon may be omitted in most cases when a line break exists.
* Statements are syntax constructs and commands that perform actions.

```js
alert('Hello'); 
alert('World');
```
* "use strict"; Strict Mode is a new feature in ECMAScript 5 that allows you to place a program, or a function, in a "strict" operating context. This strict context prevents certain actions from being taken and throws more exceptions.

## variable

A variable is a “named storage” for data.

* best practice - use let instead of var.

* variables can't use reserved words
* variables must be meaningful
* stay away from abbreviations or short names like
* Make names maximally descriptive and concise
* they can't start with a number
* can't contain space or hyphen
* the name must contain letters, digits, or the symbols $ and _
* it's recommended you use camelCase (clientName)
* const if you don't need to reassign a variable
* There is a widespread practice to use constants as aliases for difficult-to-remember values that are known prior to execution.


## Data types

* A variable in JavaScript can contain any data. A variable can at one moment be a string and at another be a number (dynamically typed).
* primitives: string, number, boolean, undefined, null (type of object)
* The number type represents both integer and floating point numbers
```js
let n=1000;
let f=24.1
```
*  “special numeric values” which also belong to this data type: Infinity, -Infinity and NaN
* Infinity represents the mathematical Infinity ∞. NaN represents a computational error.
The special value undefined also stands apart. It makes a type of its own, just like null.
* The value null represents the intentional absence of any object value. The special null value does not belong to any of the types described above.

* The meaning of undefined is “value is not assigned”.
* A string in JavaScript must be surrounded by quotes. 
   *  ‘ ’,  “ ” , `  ` - they are identical except for when escaping. 
```js
alert("It's \"study\" time.");
alert('It\'s "study" time.');
```
   * Backticks are “extended functionality” quotes. They allow us to embed variables and expressions into a string by wrapping them in ${…}
   * The expression inside ${…} is evaluated and the result becomes a part of the string. We can put anything in there
* The boolean type has only two values: true and false.
* objects represent complex structures.
* The symbol type is used to create unique identifiers for objects.
* The typeof operator allows us to see which type is stored in a variable.
  * For null returns "object" – this is an error in the language, it’s not actually an object.

## Type Conversions

* String conversion happens when we need the string form of a value.

```js
let value = true;
alert(typeof value); // boolean

value = String(value); // now value is a string "true"
alert(typeof value); // string
```
* Numeric conversion happens in mathematical functions and expressions automatically.
   * undefined is NaN as a number, not 0

```js
alert( "6" / "2" ); // 3, strings are converted to numbers
```
      * Number(value) function to explicitly convert a value to a number
* boolean conversion
     * Values that are intuitively “empty”, like 0, an empty string, null, undefined, and NaN, become false.
     * Other values become true.
     * "0" and space-only strings like " " are true as a boolean.

## Operators
* “unary”, “binary”, “operand”
   * “unary”, “binary”, “operand”
   * An operator is unary if it has a single operand.
   * An operator is binary if it has two operands.
* String concatenation, binary +
   * the plus operator + sums numbers.
   * exception if the binary + is applied to strings, it merges/concatenates them
* Numeric conversion, unary +

***
primitives vs reference types

dot notation

let person = {
name='john';
age=25;
};

person.name= 'Mark';

console.log(person.name)

broket notation

person['name'] ='steve';


object: can contain multiple related variables 


array

let color = ['red', 'blu'];
let color[2] = 'yellow';
console.log(color[1]);

function:

function easy(name) {
console.log('hello' + name);
}

easy();

hard to understand: Currying, closures, this keyword, event loop.


other resurses:

https://eloquentjavascript.net/
