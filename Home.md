# FieldSafe
## 🔒 Security and reliability of the data in your form.

- A general-purpose library when it comes to data validation.
- This package allows you to easily validate a wide range of existing data formats.

<img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExYjM4NmJhNjgyN2UwODZmNGYxMzg5MjMzNmVmZDZhMjJmMGFiZmExOCZjdD1n/BCynwkFZDX85SsXSuR/giphy.gif">

## Install

__NPM__
```bash
$ npm install fieldsafe
```
```js
import { email } from "fieldsafe";

const isEmail = email("marco@fieldsafe.com");
console.log(isEmail); // true
```

or:

__CDN__
```html
<script src="https://unpkg.com/fieldsafe@1.0.8/dist/fieldsafe.umd.js"></script>
```
```html
<script type="module">
const { email } = FieldSafe;

const isEmail = email("marco@fieldsafe.com");
console.log(isEmail); // true
</script>
```
