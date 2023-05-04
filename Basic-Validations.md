1. **Check string contains both characters & numbers**
```js
const regex = /^[a-zA-Z0-9]+$/;
expect(regex.test(prodtext)).to.be.true;

//Alternate way
const regex = new RegExp("^[a-zA-Z0-9]+$");
expect(regex.test(prodtext)).to.be.true;
```

2. **Check string that starts with F or AB and then numbers**
```js
const regex = /^(F|AB)\d+$/;

const str1 = "F1234";
const str2 = "AB56789";
const str3 = "ABCD123";
console.log(regex.test(str1)); // true
console.log(regex.test(str2)); // true
console.log(regex.test(str3)); // false
```

3. **Extract only alphabets from a string**
* /g means global, find all the matches not just the first one
* [^a-ZA-Z] means anything that's not between lower a-z and capital A-Z
```js
const str = "H3ll0 W0rld!";
const alphabetsOnly = str.replace(/[^a-zA-Z]/g, "");
console.log(alphabetsOnly); // "HllWrld"
```

4. **Extract only alphabets from a string but retain the spaces**
* We need to include `/s` to retain the spaces.
```js
const str = "H3ll0 W0rld!";
const alphabetsOnly = str.replace(/[^a-zA-Z\s]/g, "");
console.log(alphabetsOnly); // "Hll W rld"
```