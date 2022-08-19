>### official documentation (recommended)
[frida's javascript api official documentation](https://frida.re/docs/javascript-api)


run your codes using frida gadget or frida server. I'll be using python to run them. 
```
pip install frida
```

```js
// script.js
console.log('Hello from frida!');
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```



>### CModule
we use CModule to use our c codes without the need of compiling to binary (refer to frida docs for more info)


```js
// script.js
var x = new CModule(`
int y() {
    return 0;
}
`); // returns JSON object with all the functions and stuff in it's c code as keys, and their addresses as values
console.log(JSON.stringify(x))
/*
{"y":"0x72caa21000","_etext":"0x72caa21044","_edata":"0x72caa21048","_end":"0x72caa21048","__preinit_array_start":"0x72caa21048","__preinit_array_end":"0x72caa21048","__init_array_start":"0x72caa21048","__init_array_end":"0x72caa21048","__fini_array_start":"0x72caa21048","__fini_array_end":"0x72caa21048"}
*/
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```


>### Module$findExportByName


```js
// script.js
console.log('address of pthread_cond_signal native function in libc.so:', Module.findExportByName('libc.so', 'pthread_cond_signal'));
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```



>### Memory$allocUtf8String
```js
// allocate a string to memory and return a pointer for it
var mystr = Memory.allocUtf8String('Hello from frida!');
console.log(mystr);
console.log(mystr.readUtf8String());
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```



>### NativeFunction 


```js
// script.js
// make it possible to call a native function as a javascript function, using the function address, and defining it's return type and args types
var printf = new NativeFunction(Module.findExportByName('libc.so', 'printf'), 'void', ['pointer']);
printf(Memory.allocUtf8String('Hello from frida!\n'));
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```



>### NativeCallback
```js
// script.js

// return a pointer to a native function that run the javascript function in it.

// first arg is javascript function, 2nd is the return type, 3rd is array representing args types

var ncb = new NativeCallback(function(a1) {
    console.log(a1.readUtf8String())
}, 'void', ['pointer']);

var ncb_func = new NativeFunction(ncb, 'void', ['pointer']);

ncb_func(Memory.allocUtf8String("HaccerCat"));
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```


>### NativePointer
```js
// script.js
// create a pointer object from an integer
console.log(new NativePointer(5)); // 0x5
// as a shortcut for 'new NativePointer', you can use ptr() 
console.log(ptr(5) instanceof NativePointer); // true
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```



>### Interceptor

> Interceptor$attach
```js
// script.js
var CApi = new CModule(`
#include <stdio.h>
void y(char *v) {
	for (int i = 0; i <= sizeof(v); i++) {
		printf("%c", v[i]);
	}
	printf("%s", "\n");
}
`);

// first arg is an address, 2nd is json object of callbacks, or a function. 
Interceptor.attach(CApi.printf, {
    onEnter(args) {
        if (args[0].readUtf8String() === "%c") console.log("printf was called, first arg:", args[0].readUtf8String(), "second arg:", String.fromCharCode(args[1].toInt32()));
    }
});
var y = new NativeFunction(CApi.y, 'void', ['pointer']);
y(Memory.allocUtf8String('HaccerCat')); // calls y and active our Interceptor hook!
/*
HaccerCat
printf was called, first arg: %c second arg: H
printf was called, first arg: %c second arg: a
printf was called, first arg: %c second arg: c
printf was called, first arg: %c second arg: c
printf was called, first arg: %c second arg: e
printf was called, first arg: %c second arg: r
printf was called, first arg: %c second arg: C
printf was called, first arg: %c second arg: a
printf was called, first arg: %c second arg: t
*/
```

> Interceptor$replace
```js
// script.js
var CApi = new CModule(`
#include <stdio.h>
void y(int a1, char *v) {
 if (a1 == 0) printf("before intercepting\n");
 if (a1 == 1) printf("after intercepting\n");
	for (int i = 0; i <= sizeof(v); i++) {
		printf("%i", v[i]);
	}
	printf("%s", "\n");
}
`);

var printf = new NativeFunction(CApi.printf, 'void', ['pointer', 'pointer'])
var y = new NativeFunction(CApi.y, 'void', ['int', 'pointer']); 

y(0, Memory.allocUtf8String('HaccerCat'));

// first arg is an address, 2nd is a function by it's address (or a NativeCallback). 
Interceptor.replace(printf, new NativeCallback(function(arg1, arg2) {
    if (arg1.readUtf8String() == "%i") arg1 = Memory.allocUtf8String("%c");
    printf(arg1, arg2);
}, 'void', ['pointer', 'pointer']));

y(1, Memory.allocUtf8String('HaccerCat'));
```
```py
import frida
file = open("script.js", "r")
script = file.read() 
file.close() 
del file
frida.attach(0).create_script(script).load()
```


