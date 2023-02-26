Class responsible for filtering and cleaning an entry according to the rules of the used method.

```add_slashes```
Add backslash when contains quote, backslash, apostrophe.

```js
const sanitization = new Sanitization();
let output = sanitization.add_slashes('Hello'World');
console.log(output); // Hello\'World 
```

The intent of this section is to cause some characters to be escaped or removed in the data output.

```escape_special_chars```
Add backslash when contains special chars 

```js
const sanitization = new Sanitization();
let output = sanitization.escape_special_chars('Hello #World');
console.log(output); // Hello World 
```

```remove_numeric``` Remove all numeric characters 

```js
const sanitization = new Sanitization();
let output = sanitization.remove_numeric('test1234');
console.log(output); // test
```

```remove_special_chars``` Remove all special chars 

```js
const sanitization = new Sanitization();
let output = sanitization.remove_special_chars('test#-=');
console.log(output); // test
```
