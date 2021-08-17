Basic of assignment operator is `=`. That operators will assign the variable on left side to the value that will be assigned in the right side.

The value of an assigned expression is the value assigned. That is to say, the value of `x = 2` is `2`. So that, it's legal to do a tricky thing:

```js
var x;
var y;

x = (y = 4) + 5;

print x;
// Expected output: 9

print y;
// Expected output: 4
```
