The variable declaration statement `var` in yalija declares a block-scoped local variable, optionally initializing it to a value.

```js
var i = 1;

if (i == 1) {
  var i = 2;

  print i;
  // Expected output: 2
}

print i;
// Expected output: 1
```

Variable can be reassigned inside the block as long as it's been declared.

```js
var i = 1;

if (i == 1) {
  i = 2;

  print i;
  // Expected output: 2
}

print i;
// Expected output: 2
```

However, variable was declared inside a block can't be accessed inside another block.

```js
if (true) {
  i = 2;

  print i;
  // Expected output: 2
}

if (true) {
  print i;
  // Will return an error: Undefined variable 'i'.
}
```
