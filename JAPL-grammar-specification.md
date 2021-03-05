# JAPL grammar specification

This document is meant to give a non-ambiguous specification of JAPL's syntax using a grammar known as [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) (Extended BNF) and its semantics.

This document is a work in progress. The current implementation does not yet conform to this specification. Not conforming to this specification is considered a bug.

## Missing sections

Some language concepts are entirely undefined (in this manual) as of now. Some notable ones are:
- Scope, closures
- Lambdas
- Integer division
- Bitwise operations
- OOP (classes, prototypes, inheritance, constructors)...
- Collections
  - Lists (`[ elem1, elem2]`)
  - Tables (`{ elem1 = elem2 }`)
  - Tuples (`return x, y`; `x, y = someFun()`; `var x, y = someFun();`; `("h", 2)`)
- Dot operation
- Named arguments when calling
- Return, break and continue statements
- Global or local variable undef/del
- Generators
- Iterators
- Splicing

## Definitions

Beyond basic EBNF, a few extra rules can be laid out for this documment.

- `(x)*` means zero or more `x`s
- `(x)+` means one or more `x`s
- `(x)?` means zero or one `x`
- `(.)` is a catch-all and matches anything but newlines
- `(!)` behaves like `(.)`, but matches anything (including newlines) until it finds the terminal defined after it. For example, `(!) '*/'` will match everything until the literal character sequence `*/` is encountered
- `[x]` means a comma-separated list of non-terminals 
- `x-y` indicates a range. The elements of the range are determined by either lexicographical order (like in `a-z`) or numerical order (such as `0-9`)

## Language specification

__Note__: This document is not meant to be exhaustive on its own, as most higher-level concepts of the language will be treated informally.

### JAPL source code

JAPL source code can be stored in utf-8 (without BOM) encoded files with LF (`\n`) line endings. The source code is the main vector of distribution of JAPL programs. The read-eval-print loop is also a valid way to execute JAPL code.

### Comments

Single line comments start with a double slash (`//`) and end with a newline `\n`.
Multiline comments start with a slash and an asterisk (`/*`), and end with a (matching) asterisk and a slash (`*/`). They can be nested indefinitely.

### Whitespace

JAPL does not care about the use of whitespaces. Spaces, newlines, return carriages and tabs are all considered whitespace (only `\n` has some meaning when debugging). However,
whitespaces separate tokens. The whitespace is not indicated in the syntax defintion, however it is important.

__Tip__: As a general rule of thumb, when two tokens mean something when they are not separated by a space, JAPL will probably read them as one.

### Character classes

Important character classes are defined below.

```

digit = ? 0-9 ?
letter = ? a-z A-Z ?
```

### The program

The highest-level structure in JAPL is the program. A program is composed by one or more declarations.

```
program = (decl)*
```

### Declarations

A declaration encompasses all statements and all the different kinds of declarations and is defined as follows:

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
  When they are given default values, the expressions given are evaluated only once,
  in the (outside) scope of where the function is declared.
  ```
  funDecl = 'fun' identifier ('(' [identifier ('=' expression)?] ')')? '{' statement '}'
  ```
  __Note__: Functions with no arguments can omit the parentheses, like in `fun f {}`

  __Note__: When an argument is defined as a keyword argument, all the arguments after it
  will have to be keyword ones as well to avoid order ambiguity when compiling the function
 
### Statements

A statement can be an expression statement, a block statement, a control flow statement or a looping statement.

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

__Note__: The expressions are defined in a way to suit recursive descent parsers. The lowest precedence ones come first.

__Important__: All binary expressions are left associative.

```
expression = assignExpr
```

An assignment is the lowest precedence expression.


```
assignExpr = ((identifier, '.')* identifier '=')* orExpression
```

An or expression is not only left associative, but also short circuiting (when the left handside is true, it doesn't evaluate the right hand side). If the left hand side is truthy, or expressions evaluate to the left hand side, otherwise the right hand side.

```
orExpression = andExpression, ('or', andExpression)*
```

An and expression is higher precedence than or expressions. It is also left associative and short circuiting. If the left hand side is not truthy, and expressions evaluate to the left hand side, otherwise the right hand side.

```
andExpression = equality, ('and', equality)*
```

Equality, for example `3 == 5` or `1 != 1`. Left associative. They evaluate to booleans. They have value semantics on simple types (booleans, number types...) and on strings. On other types they have reference semantics.

```
equality = comparison (('==' | '!='), comparison)*
```

Comparison, for example `2 < 4`. Comparisons evaluate to the right hand side when they are true, otherwise they evaluate to false. When either hand side of a comparison is false, they must evaluate to false. When both sides of a comparison operator are number-like, they compare their numerical value. When both sides of a comparison operator are list-like (e.g. strings) they (TODO: discuss this) compare the two from the start to the end (e.g. strings as char lists, comparing the utf-8 byte(s) one by one).

```
comparison = as expression (comparison operator, as expression)*
comparison operator = '<' | '>' | '<=', '>='
```

As expression, for example `a as b`. Cannot be chained. TODO: define behaviour and valid left/right hand sides.

```
as expression = is expression ('as', is expression)?
```

Is expression, for example `a is b`. Equality, but compares by reference. TODO: define behaviour more specifically.

```
is expression = term ('is', term)*
```

Terms (think addition, subtraction). Left associative. Addition can also concatenate strings. Otherwise they work on numbers.

```
term = factor, (term operator, factor)*
term operator = '+' | '-'
```

Factor (think multiplication, division, modulo). Multiplication works with strings and integers (`"a" * 8 == "aaaaaaaa" //is true`). Otherwise they work on numbers.

```
factor = exponentiation, (factor operator, exponentiation)*
factor operator = '*', '/', '%'
```

Exponentiation. Left associative. Only works on numbers.

```
exponentiation = call, ('**', call)*
```

Function call. Only works on callable types (functions, natives and different object types that can be constructed).

```
call = primary, ('(', argumentList?, ')' )?
argumentList = argument, (',', argument)*
argument = expression
```

```
primary = number | identifier | string | group
group = '(', expression, ')'
identifier = letter, identchar* (* TODO: can identifiers start with an underscore? *)
identchar = letter | digit | '_'
number = digit+, ('.', digit+)?, ('e', digit+)?
```

### Strings

Strings can be roughly defined like this:

```
string = singleLineString | multiLineString
singleLineString = '"', ? any character but '"' or a '\n' ?, '"'
multiLineString = '"""', ? any character sequence, but '"""' ?, '"""'
```

Additional considerations:

- multi line strings may contain newlines defined by the line feed character `\n`. The carriage return character `\r` may come only before the newline character `\n`, and it is ignored.
- Strings will not contain any other ascii control character (ascii codes 0 to 31) other than line feeds (or carriage returns preceding line feeds) in multi line strings. Any such character must raise a compiler error.
- The following string escape sequences must work:
  - `\b` Backspace (hex 08)
  - `\e` Escape (hex 1b)
  - `\f` Form feed (hex 0C)
  - `\n` Line feed (hex 0a)
  - `\r` Carriage return (hex 0d)
  - `\t` Tab (hex 09)
  - `\\` Backslash (hex 5c)
  - `\'` Apostrophe (hex 27) (if we ever allow strings with single quotes)
  - `\"` Quoation mark (hex 22)
  - `\0` Represents a null byte (hex 00)
  - `\xHH` Represents a byte of hex value of HH
  - `\uxxxx` Represents a utf8 16 bits hex value
  - `\Uxxxxxxxx` Represents a utf8 32 bits hex value

__Note__: Invalid escape sequences must be recognized as compiler errors, and must not allow the execution of code.

__Note__: When files are read/written and text is printed/read from the console on windows, `\n` gets replaced by `\r\n` (or vice versa), so that the JAPL side always deals with `\n` only. This behavior should be a thing of the standard library, and optional.