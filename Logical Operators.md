Logical Operators, as their name implies, allow to operate some logical value.

| Example   | Name | Result                                   |
| --------- | ---- | ---------------------------------------- |
| `!a`      | Not  | **true** if `a` is not `true` (falsy).   |
| `a and b` | And  | **true** if both `a` and `b` are `true`. |
| `a or b`  | Or   | **true** if either `a` or `b` is `true`. |

There are examples to use logical operators.

```js
print !true;
// Expected output: false

print false and true;
// Expected output: false

print false or true;
// Expected output: true
```

Both integers and strings are considered into boolean `true` value. And, `nil` value is considered to be a boolean `false` value.

That is to say, if given operand to `!` is a string or an integer, it will be returned to boolean `false` value.

```js
print !23;
// Expected output: false

print !"yalija";
// Expected output: false
```

If there are either string or number given as two operands for `and` and `or` operator it will returns one of the given operands.

```js
print "foo" and 23;
// Expected output: 23

print "foo" or 23;
// Expected output: foo
```
