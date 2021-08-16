Variable is a symbolic name which is associated to a value and associated value in that variable is mutable.

Variable in Yalija is represented by a legal identifier that starts with a letter or underscore (then can be followed by any number of letters, numbers or underscores). The variable name is case-sensitive.

## Variable Declaration

Variable can be declared with `var` syntax and followed by a variable name. It can be any legal identifier.

```js
var x;
// Variable 'x' declared.
```

## Variable Assignment

### Syntax

Variable declaration has a following pattern:

```
var varName [= value];
```

**`varName`**, stands for variable name. It can be any legal identifier.

**`value` (Optional)**, stands for variable's value. It can be any legal expression. Default value is `nil`.

### Usage

According to that pattern, variables can be assigned along with their declaration or not.

```js
var x = 21;
print x;
// Expected output: 21

// Other way...
var y;
y = 2;
print y;
// Expected output: 2
```

Variable can be reassigned to other value.

```js
var x = 2;
print x;
// Expected output: 2

x = 3;
print x;
// Expected output: 3
```

... or to the other data type.

```js
var x = 2;
print x;
// Expected output: 2

x = "test";
print x;
// Expected output: test
```

But, when a variable declared without assignment, it will automatically assigned to default value, `nil`.

```js
var x;
print x;
// Expected output: nil
```

## Variable Scopes

The variable declaration statement declares a block-scoped local variable, optionally initializing it to a value.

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
