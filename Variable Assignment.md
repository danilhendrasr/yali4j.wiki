Variables can be assigned along with their declaration or not.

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
