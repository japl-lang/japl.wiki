# JAPL grammar specification

This document is meant to give a non-ambiguous specification of JAPL's syntax using a grammar known as [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) (Extended BNF) and its semantics.

This document is a work in progress. The current implementation does not yet conform to this specification. Not conforming to this specification is considered a bug.

## Missing sections

Some language concepts are entirely undefined (in this manual) as of now. Some notable ones are:
- Integer division
- OOP (classes, prototypes, inheritance, constructors)...
- Global or local variable undef/del
- Generators
- Iterators
- Slicing

## Definitions

Beyond basic EBNF, a few extra rules can be laid out for this documment.

- `(x)*` means zero or more `x`s
- `(x)+` means one or more `x`s
- `(x)?` means zero or one `x`
- `(.)` is a catch-all and matches anything but newlines
- `(!)` behaves like `(.)`, but matches anything (including newlines) until it finds the terminal defined after it. For example, `(!) '*/'` will match everything until the literal character sequence `*/` is encountered
- `[x]` means a comma-separated list of non-terminals 
- `x-y` indicates a range. The elements of the range are determined by either lexicographical order (like in `a-z`) or numerical order (such as `0-9`)
- Concatenation is indicated by whitespace (and the lack of other operators, such as '|')
- Identifiers in the grammar must not contain spaces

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

digit = 0-9
letter = a-z A-Z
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
   varDecl = 'var' ['*'? identifier] ('=' [expression])? ';'
   ```
  __Note__: Variable declarations may declare multiple variables, and have multiple
  expressions on the right side. Expressions on the right side are all pushed to the
  stack.
  If any of the expressions on the right side are tuples, they are unpacked. 
  Identifiers on the left will "consume" the values one by one (declaring locals or
  globals). The last identifier on the left may be prefixed by an asterisk. If
  it is, it consumes all the rest of the values as a tuple of them.


- **Function declarations** declare a name in the current scope and bind it to a function.
- The current scope is a local scope, if it is inside a block or a function body,
  otherwise, it is the global scope.

  They are identified by the use of the `fun` keyword, optionally followed by a parenthesized list of
  positional and/or keyword arguments . For example, `fun f() {}` is a function declaration.
  When they are given default values, the expressions given are evaluated only once,
  in the (outside) scope of where the function is declared.
  Functions start a new scope. If they access any outside local variables, references
  to those  local variables are enclosed (in closures).
  ```
  funDecl = 'fun' identifier funDeclBody
  funDeclBody = ('(' [('*' | '**')? identifier ('=' expression)?] ')')? '{' decl* '}'
  ```
  __Note__: Functions with no arguments can omit the parentheses, like in `fun f {}`

  __Note__: Only parameters with a default value (the `'=' expression` clause) are
  considered keyword parameters. When such a parameter is defined, all the parameters
  after it will have to be keyword ones as well to avoid order ambiguity when compiling
  the function. This also helps mitigate reordering, which can create confusion.

  __Note__: A single asterisk `'*'` indicates positional "varargs". It must be the
  last paramter among the positional ones (so it must come before keyword parameters).
  A double asterisk `'**'` indicates keyword varargs. It must be the last parameter
  among the keyword ones (so the last overall).
 
### Statements

A statement can be an expression statement, a block statement, a control flow statement or a looping statement.

```
stmt = exprStmt | blockStmt | ifStmt | whileStmt | forStmt | returnStmt | breakStmt | continueStmt
```

An expression statement is an expression followed by a semicolon.

```
exprStmt = expression ';'
```

A block statement is a list of declarations enclosed in curly braces. Block statements
start a new (lexical) scope (locals inside them will only exist as long as the block 
statement lasts, unless they are captured by a closure).

```
blockStmt = '{' decl* '}'
```

An if statement is identified by the `if` keyword. It may also have an `else` clause, identified by the `else` keyword.
The if statement will execute the statement in its body if the expression evaluates to a truthy value, and will execute
the body of the else clause (if present) in case it does not:

```
ifStmt = 'if' '(' expression ')' statement ('else' statement)?
```

A while statement is identified by the `while` keyword. It executes its body as long as the expression enclosed in parentheses evaluates to a truthy value (the condition is checked __before__ each run of the loop):

```
whileStmt = 'while' '(' expression ')' statement
```

A for statement is identified by the `for` keyword. It has three optional "parameters" (like C for loops), the initializer, the condition and the increment (all of which are optional).
The initializer is executed at the beginning of the loop and must be a variable declaration. The second parameter is the condition, which is checked at the beginning of every iteration and makes the loop run if it evaluates to a truthy value (a truthy value is a value that is considered to be `true` when converted to a boolean). The third parameter, the increment, is run at the end of every iteration and can be any expression.
The for loop executes its body as long as its condition evaluates to a truthy value:

```
forStmt = 'for' '(' (varDecl | ';') expression ';' expression? ')' statement
```

Return statements are used to go back to the caller of a function, therefore they are 
illegal in the top-level code. They can optionally have a value to return.
They can optionally have multiple return values using commas: in this
case the return value is a tuple containing all those values. It can also unpack
tuples and lists using a prefixed asterisk. These can be combined.

```
returnStmt = 'return' '*'? expression (',' expression)* ';'
```

Continue statements must be inside loops.

```
continueStmt = 'continue' ';'
```

Break statements must be inside loops.

```
breakStmt = 'break' ';'
```

### Expressions

__Note__: The expressions are defined in a way to suit recursive descent parsers. The lowest precedence ones come first.

__Important__: All binary expressions are left associative, unless specified otherwise.

```
expression = assignExpr
```

An assignment is the lowest precedence expression. It is right associative. The `'='`
assignment operator is a simple assignment. The other assignment operators assign
the to-be-assigned and right hand side's binary operation result. Assignments evaluate
to the value assigned.

```
assignExpr = ((identifier '.')* identifier assignOp)* orExpression
assignOp = '=' | '+=' | '-=' | '*=' | '/=' | '%=' | '<<=' | '>>=' | '&=' | '^=' | '|='
```

An or expression is not only left associative, but also short circuiting (when the left handside is true, it doesn't evaluate the right hand side). If the left hand side is truthy, or expressions evaluate to the left hand side, otherwise the right hand side.

```
orExpression = andExpression ('or' andExpression)*
```

An and expression is higher precedence than or expressions. It is also left associative and short circuiting. If the left hand side is not truthy, and expressions evaluate to the left hand side, otherwise the right hand side.

```
andExpression = equality ('and' equality)*
```

Equality, for example `3 == 5` or `1 != 1`. Left associative. They evaluate to booleans. They have value semantics on built in types (numbers, strings, tables...), so they compare the contents. On other types they by default inherit the behaviour of the root object,
which is an `a is b` call.

```
equality = comparison (('==' | '!=') comparison)*
```

Comparison, for example `2 < 4`. Comparisons evaluate to the right hand side when they are true, otherwise they evaluate to false. When either hand side of a comparison is false, they must evaluate to false. When both sides of a comparison operator are number-like, they compare their numerical value. When both sides of a comparison operator are list-like (e.g. strings) they (TODO: discuss this) compare the two from the start to the end (e.g. strings as char lists, comparing the utf-8 byte(s) one by one).

```
comparison = asExpression (comparisonOp asExpression)*
comparisonOp = '<' | '>' | '<=' | '>='
```

As expression, for example `a as b`. Cannot be chained. The right hand side must be a
class.

```
asExpression = isExpression ('as' isExpression)?
```

Is expression, for example `a is b`. Identity expression. Not overrideable. Compares two values by reference.

```
isExpression = inExpression (('is' | 'notis') inExpression)*
```

In expression, for example `a in b`.

```
inExpression = bor (('in' | 'notin') bor)*
```

Bitwise Or

```
bor = bxor ('|' bxor)*
```

Bitwise Xor

```
bxor = band ('^' band)*
```

Bitwise And

```
band = bshift ('&' bshift)*
```

Bitwise Shifts

```
bshift = term (('<<' | '>>') term)*
```

Terms (think addition, subtraction). Left associative. Addition can also concatenate strings. Otherwise they work on numbers.

```
term = factor, (termOp, factor)*
termOp = '+' | '-'
```

Factor (think multiplication, division, modulo). Multiplication works with strings and integers (`"a" * 8 == "aaaaaaaa" //is true`). Otherwise they work on numbers.

```
factor = unary (factorOp, unary)*
factorOp = '*' | '/' | '%'
```

Unary operators have lower precedence than exponentiation! `-2 ** 2 == -4`. This is the
right mathematical intution, that JAPL follows.

The `-` unary operator negates numerically. The `not` unary operator negates logically
(based on falsiness). The `~` negates bitwise.

```
unary = unaryOp? exponentiation
unaryOp = '-' | 'not' | '~'
```

Exponentiation. Right associative. Only works on numbers.

```
exponentiation = suffixUnary ('**' suffixUnary)*
```

Function call or indexing. Function call only works on callable types (functions, natives
and different object types that can be constructed). Indexing only works on container
types (strings, sequences, tables, ...). Both can be overridden for custom types.
The double-plus or double-minus are syntactic sugar for `+= 1` and `-= 1`. The
dot operator is a class field/method access operator.

__Note__: Named arguments must come after positional ones when calling. A tuple or
a list can be unpacked using a prefixed single asterisk. It must come after all 
positional arguments There can be multiple unpacked after each other, but they all
must be after all regular arguments. A table can be unpacked to keyword args using 
a prefixed  double asterisk. It must come after all keyword arguments. Multiple can 
be unpacked likewise.

```
suffixUnary = suffixUnary suffixOp*
suffixOp = indexing | funCalling | '++' | '--' | dotOp

indexing = '[' argument (',' argument)* ')'

funCalling = '(' namedArgument, (',' namedArgument)* ')'

dotOp = '.' identifier

argument = expression
namedArgument = ('*' | '**')? (identifier '=')? argument
```

Primary expressions are usually simple values, identifiers, or parenthesized expressions.
The notes about scope at function declarations apply to lambdas. Identifiers are bound
compile time to a specific local variable, a specific upvalue (in closures), or to
globals by name otherwise.

The identifier `_` is special, because when it comes up in assignments, it is never
assigned to. The values are just discarded. Declaring a variable or function or class
with the name `_` is a compile error.

```
primary = number | identifier | string | group | lambda | list | table | tuple
group = '(' expression ')'
identifier = (letter identchar*) | ('_' identchar+) | '_'
identchar = letter | digit | '_'
number = digit+ ('.', digit+)? ('e' digit+)?
lambda = 'lambda' funDeclBody
list = '[' [expression] ']'
table = '{' [expression '=' expression] '}'
tuple = '(' expression? ',' [expression] ')'
```

### Strings

Strings can be roughly defined like this:

```
string = singleLineString | multiLineString
singleLineString = '"' ? any character but an unescaped '"' or a newline ? '"'
multiLineString = '"""' ? any character sequence, but an unescaped '"""' ? '"""'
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
