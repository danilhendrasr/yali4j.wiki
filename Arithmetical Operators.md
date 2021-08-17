Arithmetical operators does basic arithmetical operation. The list of supported arithmetical operators listed below:

| Example | Name           | Result                 |
| ------- | -------------- | ---------------------- |
| `-a`    | Negation       | Opposite of a.         |
| `a + b` | Addition       | Sum of a and b.        |
| `a - b` | Subtraction    | Difference of a and b. |
| `a * b` | Multiplication | Product of a and b.    |
| `a / b` | Division       | Quotient of a and b.   |

The division operator `/` returns float number unless the two operands are integers which is evenly divisible. In which case, an integer value will be returned.

Example of code:

```js
print -2 + 5;
// Expected output: 3

print 2 * -3;
// Expected output: -6

print 5 - 3 * -5;
// Expected output: 20

print 5 / 32;
// Expected output: 0.15625
```

## Joining the String

Arithmetical `+` operator not only works for sum up between two integers. It also used to concatenate two strings. This is an example to concatenate two strings:

```js
var foo = "ya";
var baz = "lija";

print foo + baz;
// Expected output: yalija

print "hello " + "world";
// Expected output: hello world
```

But, it can be illegal when that operator used to combine two different data types.

```js
var foo = "ya";
var baz = 223;

print foo + baz;
// There will be error returned
```
