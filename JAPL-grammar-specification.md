# About

This document is meant to give a non-ambiguous specification of JAPL's syntax using a grammar known as [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) (Extended BNF).

This document is a work in progress.

## Definitions

Beyond basic EBNF, a few extra rules can be laid out for this documment.

- `(x)*` means zero or more `x`s
- `(x)+` means one or more `x`s
- `(x)?` means zero or one `x`
- `(.)` is a catch-all and matches anything but newlines
- `(!)` behaves like `(.)`, but matches anything (including newlines) until it finds the terminal defined after it. For example, `(!) '*/'` will match everything until the literal character sequence `*/` is encountered
- `[x]` means a comma-separated list of non-terminals 

## Language specification

__Note__: This document is not meant to be exhaustive on its own, as most higher-level concepts of the language will be treated informally.

The highest-level structure in JAPL is the program. A program is composed by one or more declarations.

```
program = (decl)*
comment = singleLineComment | multiLineComment
singleLineComment = '//'(.)*
multiLineComment = '/*' (!) '*/'
```
__Note__: Multiline comments can be nested (such as `/* this /* that */ some stuff*/`), but leaving an unterminated `/*` is a syntax error

### Declarations

A declaration is the highest-precedence statement and is defines as follows:

```
decl = varDecl | funDecl | classDecl | statement
```

JAPL currently has 3 types of declarations:
- **Variable declarations** declare a name in the current scope and bind it to a value.

  They are identified by the use of the `var` keyword, like `var x = 4;`.
  If the variable isn't initialized when it is declared, it automatically assumes the value `nil`, like in `var y;`.
   ```
   varDecl = 'var' identifier ('=' expression)? ';'
   ```
- **Function declarations** declare a name in the current scope and bind it to a function.

  They are identified by the use of the `fun` keyword, optionally followed by a parenthesized list of
  positional and/or keyword arguments . For example, `fun f() {}` is a function declaration.
  ```
  funDecl = 'fun' identifier ('(' [identifier ('=' expression)?] ')')? '{' statement '}'
  ```
  __Note__: Functions with no arguments can omit the parentheses, like in `fun f {}`

  __Note__: When an argument is defined as a keyword argument, all the arguments after it
  will have to be keyword ones as well to avoid order ambiguity when compiling the function

- **Class declarations** declare a name in the current scope and bind it to a class.
  TODO
 
### Statements

A statement can be an expression statement, a block statement, a control flow statement or a looping statements.

```
stmt = exprStmt | blockStmt | ifStmt | whileStmt | forStmt | returnStmt | breakStmt | continueStmt
```

An expression statement is an expression followed by a semicolon.

```
exprStmt = expression ';'
```

A block statement is a list of declarations enclosed in curly braces.

```
blockStmt = '{' decl* '}'
```

An if statement is identified by the `if` keyword. It may also have an `else` clause, identified by the `else` keyword.

```
ifStmt = 'if' '(' expression ')' statement ('else' statement)?
```

A while statement is identified by the `while` keyword.

```
whileStmt = 'while' '(' expression ')' statement
```

A for statement is identified by the `for` keyword. It has three optional "parameters" (like C for loops), the initializer, the condition and the increment (all of which are optional).
The initializer is executed at the beginning of the loop and must be a variable declaration. The second parameter is the condition, which is checked at the beginning of every iteration and makes the loop run if it evaluates to a truthy value (a truthy value is a value that is considered to be `true` when converted to a boolean). The third parameter, the increment, is run at the end of every iteration and can be any expression.

```
forStmt = 'for', '(', (varDecl|) ';' expression ';' expression? ')' statement
```

### Expressions


An assignment is the lowest precedence expression.


```
assignExpr = ((identifier, '.')* identifier '=' expression) | or expression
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