### 🎭 Masks

You can customize the fields with masks and make the user experience more intuitive.

```fs-mask``` property allow adjust the right value format inside input. Each "#" represents a number.
```html
<input type="text" name="cpf" placeholder="cpf" id="cpf" fs-mask="###.###.###-##" />
```

You can use the Mask class to initialize the input auto-formatting.

```js
import { Mask } from "fieldsafe";

new Mask(
  document.getElementById("cpf")
);
```