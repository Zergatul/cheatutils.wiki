# Introduction

Scripting language was designed to be Java-like but more noob-friendly. API methods are also designed to be noob-proof. It should be hard to crash the game if you write stupid script.

You can see language grammar file here: https://github.com/Zergatul/cheatutils/blob/master/src/main/java/com/zergatul/cheatutils/ScriptingLanguage.jj

# Lexical analysis
## Operators
The following tokens are operators:

```
+       -       *       /       %
~       !       &&      ||
<       >       <=      >=      ==      !=
```


# Data model
## Types
### `boolean`
Boolean value, same as in Java. Default value `false`.
### `int`
32-bit signed integer value, same as in Java. Default value `0`.
### `float`
64-bit floating point value, same as `double` in Java. Default value `0.0`.
### `string`
Immutable string, like in Java. As opposed to Java cannot be `null`, can be compared with `==` or `!=` operators.

# Expressions
## Conversions