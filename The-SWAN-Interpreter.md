# The SWAN Interpreter

## Or, How I Learned to Love Elliptical Evaluation

In SWAN, we view everything as an expression.  This includes the way we handle lexing and parsing or language.

# Evaluation

The basic evaluation rule is the fold:

    initial arg1 arg2 ... argn

which is evaluated as;

    ((initial arg1) arg2) ... argn

Note that all values are callable, so this is well-defined for any sequence.

# Lexing

The lexing pipeline is:

1. Take a JavaScript String
2. Wrap in a Swan.String
3. Which Emits Swan.Char items
4. Each Char is fed into a "Characterizer" which assigns it a type
5. Those are then 'folded' as an expression
6. Which emits a series of characterized Tokens

## Example
```
out = new Swan.World { }
lexer = new Swan.Lexer env
s = new Swan.String ".p 1"
s.each lexer
expect out.debug(), [
  {type: 'NameToken', value: 'p'}
  {type: 'Whitespace', value ' '}
  {type: 'Number', value '1'}
]
```
