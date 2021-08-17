Comparison operator allows to compare between two values. The comparison operation returns one of the boolean values, true or false.

| Example  | Name             | Result                                        |
| -------- | ---------------- | --------------------------------------------- |
| `a == b` | Equal            | **true** if `a` is equal to `b`.              |
| `a != b` | Inequal          | **true** if `a` is inequal to `b`.            |
| `a < b`  | Lesser than      | **true** if `a` is strictly lesser than `b`.  |
| `a > b`  | Greater than     | **true** if `a` is strictly greater than `b`. |
| `a <= b` | Lesser or Equal  | **true** if `a` is lesser or equal to `b`.    |
| `a >= b` | Greater or Equal | **true** if `a` is greater or equal to `b`.   |

## Equality and Inequality

Both equality and inequality operators can be used for comparing string, number, boolean, or another type datas.

If given two operands are string, the comparison is done by comparing the string, is it same words or not. This examples will clearly explain it:

```js
var foo = "yalija";
var baz = "yalija";

print foo == baz;
// Expected output: true

print foo != baz;
// Expected output: false

var bar = "mark";

print foo == bar;
// Expected output: false

print baz != bar;
// Expected output: true
```

This rule also implemented to compare between two integers.

```js
var foo = 23;
var baz = 25;

print foo == baz;
// Expected output: false

print foo != baz;
// Expected output: true
```

But, when the given operands are not in same data type, such as one operand is a number and the other one is numerical number. Then, the comparison will be done with data type comparation. Like this example:

```js
var foo = 23;
var baz = "23";

print foo == baz;
// Expected output: false

print foo != baz;
// Expected output: true
```
