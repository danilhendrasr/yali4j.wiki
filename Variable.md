Variable is a symbolic name which is associated to a value and associated value in that variable is mutable.

Variable in yalija is represented by a legal identifier that starts with a letter or underscore (then can be followed by any number of letters, numbers or underscores). The variable name is case-sensitive.

```js
var foo = "ya";
var Foo = "lija";
print foo + Foo;
// Expected output: yalija

var 4you = "expect";
// Invalid; starts with a number.

var _4you = "expect";
// Valid; starts with an underscore.
```

Variable shouldn't be named with a reserved keyword in yalija. The keywords are listed below.

- var
- print
- and
- or
- if
- else
- for
- while
- fun
- return
- class
- this

This section has several sub-section, here they're:

1. [Variable Declaration][var-dec]
2. [Variable Assignment][var-assign]
3. [Variable Scopes][var-scope]

[var-dec]: https://github.com/danilhendrasr/yalija/wiki/Variable-Declaration
[var-assign]: https://github.com/danilhendrasr/yalija/wiki/Variable-Assignment
[var-scope]: https://github.com/danilhendrasr/yalija/wiki/Variable-Scope
