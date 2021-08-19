When the condition has multiple true values, its OK to express it with multiple `if` block, as exampled below.

```js
var x = 8;

if (x == 8) {
  print "eight";
}

if (x == 7) {
  print "seven";
} else {
  print "neither seven nor eight";
}

// Expected output: eight
```

But, second if block will be ran when in the first `if` block `x` variable has been mutated.

```js
var x = 8;

if (x == 8) {
  print "eight";
  x = 7;
}
// Expected output: eight


if (x == 7) {
  print "seven";
} else {
  print "neither seven nor eight";
}
// Expected output: seven
```

In order to avoid it, `else if` syntax introduced. This example will explain that.

```js
var x = 8;

if (x == 8) {
  print "eight";
  x = 7;
} else if (x == 7) {
  print "seven";
} else {
  print "neither seven nor eight";
}
// Expected output: eight
```
