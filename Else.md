When the condition becomes falsy, it will ignored by `if` block. But, how to executes several expressions while the `true` condition is not met? The `else` expression will be answer.

The structure can be written like this:

```js
if (condition) {
  // Expressions when condition is true.
} else {
  // Expressions when condition is falsy.
}
```

If block will be run when the condition becomes true. Otherwise, it will run the given expressions on else block.

For example, the following code will compare between two numbers with implementation of if-else.

```js
// True condition
if (9 > 5) {
  print "9 is greater than 5";
} else {
  print "9 isn't greater than 5";
}
// Expected output: 9 is greater than 5


// Falsy condition
if (9 < 5) {
  print "9 is lesser than 5";
} else {
  print "9 isn't lesser than 5";
}
// Expected output: 9 isn't lesser than 5
```
