# Validation

The validation class consists of methods that return a boolean value or information object about the input data as a parameter.

### Email

Email validation just consists of inserting a string and generating a boolean that will show whether the email is true or false.

Regex: ```^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$```

```js
const validator = new Validation();
const isEmail = validator.email('guest@test.com');
console.log(isEmail); // true
```

