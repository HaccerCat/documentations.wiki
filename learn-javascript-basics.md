### let's learn javascript basics! 
(taking into consideration you already know a different programming language or some js basics)

> comments 
```js
// this line is a comment! 
// this too! 
/*
    and this is a comment that we use for
    multiple lines!
*/
```

> variables
```js
const x = 0;
var y = 1;
let z = 2;
```
here, the value of x is constant, trying to change it will result in: `Uncaught TypeError: Assignment to constant variable.` or `Uncaught SyntaxError: Identifier 'x' has already been declared`
meanwhile, we can change the values of y and z:
```js
const x = 0;
var y = 1;
let z = 2;
z = 5;
y = 2 + z;
// -> y = 2 + 5 -> y = 7;
```

> calling functions and methods
```js
// 'console' is a native javascript object, and it have the method 'log' which writes to the terminal (as printf in c)

// use () to call a function 
console.log(1); // now on your terminal, number 1 will appear! 
```