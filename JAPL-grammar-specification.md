# About

This document is meant to give a non-ambiguous specification of JAPL's syntax using a grammar known as EBNF (Extended BNF).

## Definitions

- `(x)*` means 0 or more `x`s
- `(x)+` means one or more `x`s
- `|` is used to indicate alternatives (`(a|b)` means either `a` or `b`. Order doesn't matter)
- Keywords and literals are enclosed in single quotes, like `'if'`
- Non-terminals follow the `camelCase` naming convention
- Terminals follow the `snake_case` convention
- Parentheses are used for grouping and serve the purpose of allowing a lower-precedence expression where a higher one is expected

## Language specification

__Note__: This document is not meant to be exhaustive on its own, as most higher-level concepts of the language will be treated informally.

The highest-level structure in JAPL is the program. A program is composed by one or more statements.
Statements can be of different types and are defined as follows:
- An **expression statement** is an expression followed by a semicolon: `1 + 1;` is an example of that
- A **declaration statement** is a statement that declares a name in the current scope, such as `fun f() {}`
- A **statement list** is a sequence of statements enclosed in braces (`{}`) such as `{var x = 2;x = x + 1;}`
- A **control flow statement** is a statement that changes the control flow of the program, such as `if (name == "JAPL) print("Yay!");`
- A **loop statement** is a statement that causes the program to repeat a unit of code a given amount of times, such as `for (;;) {print("infinite!");}`



TODO

