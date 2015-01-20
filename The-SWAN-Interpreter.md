# The SWAN Interpreter

## Or, How I Learned to Love Elliptical Evaluation

In SWAN, we view everything as an expression.  This includes the way we handle lexing and parsing or language.

# Evaluation

The basic evaluation rule is the fold:

    initial arg1 arg2 ... argn

which is evaluated as;

    ((initial arg1) arg2) ... argn

Note that all values are callable, so this is well-defined for any sequence.

# Pipeline

The pipeline is:

1. Take a JavaScript String
2. Wrap in a Swan.String
3. Which Emits Swan.Char items
4. Each Char is fed into a Syntax object which assigns it a type
5. Those are then 'folded' as an expression
6. Which emits a series of characterized Tokens
7. Which are grouped into Expressions
8. Which are evaluated to produce Values

## Syntax Example

The key to making this work is having a elegant Syntax object into which we can easily plug different syntactic Elements that know how they should be Lexed, Parsed, and Evaluated.

```
syntax_config = require 'syntax-config'
syntax_out = new Swan.World { }
syntax = new Swan.Syntax syntax_out
syntax.config syntax_config
syntax.do(new Swan.Char '.')
syntax.do(new Swan.Char 'p') 
expect syntax_out, [
 {type: 'NameSyntax', body: '.'}
 {type: 'IdentifierSyntax', body: 'p'}
]
```
Question: what happens with quoted strings?
Answer: Inefficient, but works fine.

## Lexer Example
```
lex_out = new Swan.World {}
lexer = new Swan.Lexer lex_out
syntax_pipe = new Swan.Syntax lexer # uses default syntax
s = new Swan.String ".p 1"
s.each syntax_pipe
expect lex_out.debug(), [
  {type: 'NameToken', body: 'p'}
  {type: 'Whitespace', body: ' '}
  {type: 'NumberToken', body: '1'}
]
```

## Parser Example
```
parse_out = new Swan.World { }
parser = new Swan.Parser parse_out
lex_out.each parser
expect parse_out.debug(), [
  {type: 'Expression', body:[
      {type: 'Name', body: 'p'}
      {type: 'Number', body: '1'}
    ]
  }
]
```

## Evaluator Example
```
eval_out = new Swan.World { }
eval = new Swan.Evaluator eval_out
parse_out.each eval
expect eval_out, [
  {p: 1}
]
```

# Syntax Configuration

SWAN syntax consists of a series of elements.

```
name_syntax = new SyntaxElement {
  type: 'NameSyntax'
  match: ['.']
  while: 'IdentifierSyntax'
  out_type: 'NameToken'
}

number_syntax = new SyntaxElement {
  type: 'NumberSyntax'
  match: '0123456789'.split('')
  while: 'NumberSyntax'
  out_type: 'NumberToken'
}
```

The first element to add is probably InvalidElement, which is thrown if no match is found.
Or if it matches TAB which is always illegal!!!