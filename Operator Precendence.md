The operator precendence determines how tight it binds two expressions together. This also the rules for running operation order. For example, the result of `5 + 2 * 3` is `11`, not `21`. It happens because the `*` (multiplication) operator has higher precendence than the `+` (addition) operator. If necessary, parentheses may be used to force precendence. For example, the result of `(5 + 2) * 3` is `21`, not `11`.

When operators have equal precedence their association decides how the operators are grouped. For example, `-` is left-associative, so `3 - 2 - 1` is equal to `(3 - 2) - 1` and its result is `0`. `=` is right-associative, so when expressed `a = b = c`, it will be grouped like this `a = (b = c)`.

When non-associative operator that having equal precendence, it can't be used next to each other. For example, `1 < 2 > 1` is not allowed, because they have same prcendence. But, when expressed `1 <= 1 == 1`, it is legally allowed, because `==` operator has lower precendence than `<=`.

## The Precendence

The following table lists the operators in order of precendence. This operator list was ascended from highest precendence to lowest precendence. Operators on the same line have equal precendence, in which case association decides grouping.

| Associativity | Operator    | Additional Information  |
| ------------- | ----------- | ----------------------- |
| right         | `-`         | arithmetic (unary -)    |
| right         | `!`         | logical                 |
| left          | `* /`       | arithmetic              |
| left          | `+ -`       | arithmetic (binary + -) |
| left          | `< <= > >=` | comparison              |
| left          | `== !=`     | comparison              |
| right         | `=`         | assignment              |
| (n/a)         | `print`     | print                   |
| left          | `and`       | logical                 |
| left          | `or`        | logical                 |
