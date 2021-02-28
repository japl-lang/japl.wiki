# About

This document is meant to give a non-ambiguous specification of JAPL's syntax using a grammar known as [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) (Extended BNF).

This document is a work in progress.

## Definitions

Beyond basic EBNF, a few extra rules can be laid out for this documment.

- `(x)*` means zero or more `x`s
- `(x)+` means one or more `x`s
- `(x)?` means zero or one `x` (not ambiguous, because `? special character ?` always has the first question mark not suffixed to anything)

## Language specification

__Note__: This document is not meant to be exhaustive on its own, as most higher-level concepts of the language will be treated informally.

The highest-level structure in JAPL is the program. A program is composed by one or more declarations.
Statements can be of different types and are defined as follows:

```
program = (declaration | comment)*
comment = single line comment | multi line comment
single line comment = '//', ? anything but a newline ?, '\n'
multi line comment = '/*', ? anything, with nested multiline comments allowed ?, ? matching '*/' ?
```

### Statements

A declaration is a variable declaration, a function declaration or a statement.

```
declaration = variable declaration | function declaration | statement
```

A variable declaration is identified by the use of the `var` keyword. For example, `var x = 4;`.

```
variable declaration = 'var', identifier, '=', expression, ';'
```

A function declaration is identified by the use of the `fun` keyword. For example, `fun f() {}`.

```
function declaration = 'fun', identifier, '(', (identifier)*, ')', block statement (* TODO: named args, varargs, default values *)
```

TODO: class statements

A statement can be an expression statement, a block statement, or other control flow or looping statements.

```
statement = expression statement | block statement | if statement | while statement | for statement | return statement (* TODO: break? *)
```

An expression statement is an expression followed by a semicolon.

```
expression statement = expression, ';'
```

A block statement is a list of declarations enclosed in curly braces.

```
block statement = '{', declaration *, '}'
```

An if statement is identified by the `if` keyword. It may have an `else` clause identified by the `else` keyword too.

```
if statement = 'if', '(', expression, ')', statement, ('else', statement)?
```

A while statement is identified by the `while` keyword.

```
while statement = 'while', '(', expression, ')', statement
```

A for statement is identified by the `for` keyword. It has three optional "parameters", the initializer, the condition and the increment.

```
for statement = 'for', '(', initializer, condition?, ';', increment?, ')', statement
initializer = declaration | ';'
condition = expression
increment = expression
```

### Expressions

There are many valid expressions in JAPL. Their precedence can be defined using EBNF.

```
expression = assignment
```

An assignment is the lowest precedence expression. In a recursive descent implementation, first consuming
an or expression, and then if the next token is `'='` checking if it is was an identifier (chain with periods) is suggested.

```
assignment = ((identifier, '.')* identifier '=' assignment) | or expression
```

An or expression is left associative (TODO, split grammar spec into syntax spec and semantic spec and specify this associativity, which is not obvious from EBNF)

```
or expression = and expression, ('or', and expression)*
```

An and expression is higher precedence than or expressions.

```
and expression = equality, ('and', equality)*
```

Equality, for example `3 == 5` or `1 != 1`.

```
equality = comparison (('==' | '!='), comparison)*
```

Comparison, for example `2 < 4`.

```
comparison = as expression (comparison operator, as expression)*
comparison operator = '<' | '>' | '<=', '>='
```

As expression, for example `a as b`.

```
as expression = is expression ('as', is expression)? (* TODO: should chaining be allowed?, the right hand side expression semantically must evaluate to a type? *)
```

Is expression, for example `a is b`.

```
is expression = term ('is', term)*
```

Terms (think addition, subtraction).

```
term = factor, (term operator, factor)*
term operator = '+' | '-'
```

TODO: binary operators

Factor (think multiplication, division, modulo).

```
factor = exponentiation, (factor operator, exponentiation)*
factor operator = '*', '/', '%'
```

TODO: integer division, binary operators

Exponentiation.

```
exponentiation = call, ('**', call)* (* TODO: ** or ^ *)
```

Function call. TODO: semantically the left hand expression must evaluate to a callable type (function, native or class or prototype?). Create a type specification.

```
call = primary, ('(', argument list?, ')' )?
```

TODO: insert new precedence for the dot operation (between primary and call)

```
primary = number | identifier | string | group
group = '(', expression, ')'
string = '"', ? any character but '"' ?, '"' (* TODO: define valid string escape sequences, multiline strings, make regular strings single line *)
number = digit+, ('.', digit+)? (* TODO: let's allow e(num) at the end *)
digit = ? 0-9 ?
identifier = letter, identchar* (* TODO: can identifiers start with an underscore? *)
letter = ? a-z A-Z ?
identchar = letter | digit | '_'
```

TODO: move number, identifier, string in a special place

TODO: missing grammar for: lists `[ elem1, elem2 ]`, tables `{ elem1 = elem2 }`, tuples (I was thinking about making return statements and assignments/var declarations aware of them syntactically to create them without parentheses, and otherwise use parentheses with commas inside). Break, continue, global/local del, return might be missing.

TODO: define how whitespace behaves

TODO: missing oop elements (classes, prototypes)

TODO: missing lambdas