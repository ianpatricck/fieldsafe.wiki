The validation class consists of methods that return a boolean value or information object about the input data as a parameter.

### Email

Email validation just consists of inserting a string and generating a boolean that will show whether the email is true or false.

Regex: ```^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$```

```js
const validator = new Validation();
const isEmail = validator.email('guest@test.com');
console.log(isEmail); // true
```

### Password

The password validation method takes two parameters, the first one will be the password string and the second one will be an object containing validation options.

```js
const validator = new Validation();
const password = validator.password('My#password2', {
    min: 8,
    max: 16,
    special_chars: true,
    numbers: true,
    lowercase_quantity: 1,
    uppercase_quantity: 1,
});

console.log(password); // true
```

The method will return ```true``` if the entered password matches the specifications, otherwise it will return an object with status and error message.

### Zip Code 

It just takes a string from the Zip Code and returns ```true``` if accepted.
Note that the function will only validate the Zip Code format

```js
const validator = new Validation();
const cep = validator.zipcode_br('58081-390');
console.log(cep); // true
```

available options:

- ```zipcode_br```
- ```zipcode_ar```
- ```zipcode_us```
- ```zipcode_ca```

### CPF

It just takes a string from the CPF and returns ```true``` if accepted.

Regex: ```^\d{3}\.\d{3}\.\d{3}-\d{2}$```

```js
const validator = new Validation();
const cpf = validator.cpf('435.327.820-73');
console.log(cpf); // true
```

### CNPJ

It just takes a string from the CNPJ and returns ```true``` if accepted.

Regex: ```^\d{2}\.\d{3}\.\d{3}\/\d{4}\-\d{2}$```

```js
const validator = new Validation();
const cnpj = validator.cnpj('74.462.024/0001-07');
console.log(cnpj); // true
```

### Phone number

```js
console.log(validator.phone_br('(12) 34567-8901'));    // true
console.log(validator.phone_us('(123) 123-4567'));     // true
console.log(validator.phone_ca('+1 234 567-8901'));    // true
console.log(validator.phone_ar('(123) 12 123-4567'));  // true
```

### Credit card

```js
const validator = new Validation();
let isMastercard = validator.mastercard('5234816933291409');

console.log(isMastercard);  // true
```

available functions:

- ```mastercard()```
- ```visa()```
- ```american_express()```
- ```elo()```
- ```hiper_card()```

### IPV4 and IPV6

```js
const validator = new Validation();

const ipv4 = document.forms.myform.ipv4.value;
const ipv6 = document.forms.myform.ipv6.value;

console.log(validator.ipv4(ipv4));
console.log(validator.ipv6(ipv6));
```

