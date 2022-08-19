- ### start
let's learn javascript basics! 
(taking into consideration you already know a different programming language or some js basics)



`### comments`


```js
// this line is a comment! 
// this too! 
/*
    and this is a comment that we use for
    multiple lines!
*/
```



`### variables`


```js
const x = 'I am a string value of a constant variable!';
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



`### calling functions and methods`


```js
// 'console' is a native javascript object, and it have the method 'log' which writes to the terminal (as printf in c)

// use () to call a function 
console.log(1); // now on your terminal, number 1 will appear! 
```



`### defining your own functions!`

```js
// there are multiple ways to define functions
function x() {
    return 0;
} 
var y = (arg1) => {
    return 1 + arg1;
} 
var z = function(arg1) {
    return 1 - arg1;
} 
(function() {
    console.log(z(y(x())));
    // this will call x first, which returns 0, and use the returned value as an argument when calling y, which returns 1 + 0 = 1, and use it as an argument when calling z, which returns 1 - 1 = 0, then use 0 as an argument for console.log, so basically this code shows the number 0 in your terminal.
})() // defining a function that call itself after being defined
```



`### JSON`


```js
// this shows how create a json object in javascript and use what's in it 
var x = {
    y: 0,
    z: function(...args) {
        x.show(...args);
    }, 
    show: console.log
}
x.show(x.y + 1);
x.show(x['y'] + 1);
x.z(1, 2, 3);
```


`### Arrays`

```js
var x = [];
x.push(5);
console.log(x); // [ 5 ]
console.log(x[0]); // gets the item at index 0, which is 5
console.log(x[1]); // x have only 1 item, so it logs 'undefined'
x.push(6);
// can be: x.forEach(function(item) {...});
x.forEach(item => {
    console.log(item + 1);
}); // logs 6 then 7.
```


`### handling errors`
```js
try {
    console.log(x);
} catch(e) {
    console.log(e); // this will log 'ReferenceError: x is not defined'
}
```



`### classes and constructors`


```js
class MyClass {
    // constructor function will be called automatically when using 'new' 
    constructor(arg1) {
        this.a = arg1;
    } 
    show_a() {
        console.log('a:', this.a);
    } 
}

// now to create an instance for our class, we call it with 'new' 
var instance = new MyClass(0);
instance.show_a(); // Logs "a: 0"!
instance.a = 5;
instance.show_a(); // Logs "a: 5"
```

