The Mascara class will represent a dynamic and more intuitive way of validating data, with methods that will allow you to visualize the combination in real time.

### fmatch

The ```fmatch``` function will handle the data from the passed inputs according to the configuration you want.

```js
let email = document.forms.myform.email;
let cpf   = document.forms.myform.cpf;
      
const fieldSafeMask = new Mask();

fieldSafeMask
        
    .fmatch(email, 'EMAIL', {
        success: 'This is a valid email',
        failure: 'This email is not valid',
        response: '#email'
    })

    .fmatch(cpf, 'CPF', {
        success: 'This is a valid CPF number',
        failure: 'This CPF format is not valid',
        response: '#cpf'
    })
```

The "response" parameter indicates which element should display the final message, error or success.
As a second parameter, the function receives a string indicating which type of data it wants to validate, such as: ```EMAIL```.

_Definition:_

```js
fmatch(input, match, options);
```

Finally, we added a method to validate all form fields once the form has been submitted.

```js
function submitForm(e) {        
    e.preventDefault();

    const status = fieldSafeMask.validate();
    console.log(status);
}
```
or
```js
function submitForm(e) {        
    e.preventDefault();

    fieldSafeMask.validate((status) => {
        console.log(status);
    });
}
```
