The `if` block is one of most important features of any programming language. It allows to execute conditional expression. The structure of `if` statement in yalija is looks like `if` in the most of programming language.

```js
if (condition) {
  expressions;
}
```

The `if` statements will execute condition which is evaluated into boolean `true` value. If the given condition are evaluated into boolean `true` value, yalija will ignore it.

As described in [logical operators](https://github.com/danilhendrasr/yalija/wiki/Logical-Operators), either `true` or `false` condition may be vary. The strings and integers are considered into boolean `true` value, and the `nil` are considered into boolean `false` value.

```js
var condition;

if (condition) {
  print "OK";
}
// This will do nothing. Expressions in the if block ignored.

condition = true;

if (condition) {
  print "OK";
}
// Expected output: OK

```

The expression of condition allows us to do some operation in it. Logical, comparison or assignment operation are legally to do.

```js
var us;

// Assignment
if (us = 5) {
  print us;
}
// Expected output: 5


// Comparison
if (9 > 10) {
  print "9 is bigger than 10";
}
// Expression ignored. Condition expression considered into false.


// Logical
if (true or false) {
  print "OK"
}
// Expected output: OK. Condition expression considered into true.
```

`If` statements can be nested infinitely within any other. This is provides complete flexibility for conditional execution for the expressions.
