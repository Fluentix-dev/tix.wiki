# Data types

We refer to those data types as **primitive data types** because they are *built-in* to the language itself.

All primitive data types has different purposes and uses, but some share the same behaviors. There are 3 types of data type behaviors including:
- Comparable: data types that can do comparison operations: `==`, `!=`;
- Addable: data types that extends the behaviors of *Comparison* and now be able to do addition (`+`) operator (often for *joining*);
- Math: data types that extends the *Comparison* behavior and can do additional **mathematical** operations: `+`, `-`, `*`, `/`, `%`;


Those are the 9 primitive data types Tix provides (*as of 18/3/2026*):
1. *Math* - [`int`](https://github.com/Fluentix-dev/tix/wiki/Integers): Represents an integer value with a range of `-2^63` up until `2^63 - 1` (guaranteed at least 64 bits, may vary). This is the equivalence of C++'s `long long` data type.
2. *Math* - [`double`](https://github.com/Fluentix-dev/tix/wiki/Doubles): Represents a floating point value with the maximum of approximately `1.7976931348623157 * 10^308`, and the smallest positive value is approximately `4.9 * 10^-324`. This is the equivalence of C++'s `double` data type.
3. *Addable* - [`string`](https://github.com/Fluentix-dev/tix/wiki/Strings): Represents a string
4. *Math* - [`boolean`](https://github.com/Fluentix-dev/tix/wiki/Booleans): Represents a boolean, with `2` different value: `true` and `false`
5. *Comparable* - [`null_type`](https://github.com/Fluentix-dev/tix/wiki/Null): Represents a `null` value
6. *Comparable* - [`function`](https://github.com/Fluentix-dev/tix/wiki/Functions): Represents a function (not implemented, base data type for built-in functions)
7. *Comparable* - [`builtin_func`](https://github.com/Fluentix-dev/tix/wiki/Built%E2%80%90in-functions): Represents a built-in function in `tix`
8. *Comparable* - [`module`](https://github.com/Fluentix-dev/tix/wiki/Modules): Represents a module in `tix`
9. *Comparable* - [`type`](https://github.com/Fluentix-dev/tix/wiki/Types): Represents a type in `tix`

Please do note that arithmetic operations on number data types may wrap around or causing unexpected results, these behaviors are the same as C++'s behavior.