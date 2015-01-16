We are experimenting with implementing portions of SWAN (Scoped Worlds Abstraction Notation) as part of our web framework.

The heart of SWAN is an "elliptical evaluator", a next-generation version of Lisp's meta-circular interpreter.

Unlike traditional compilers which have separate vertical silos for lexers, parsers, and evaluators, the SWAN interpreter is organized horizontally. Each syntactic element has its own orthogonal module which handles tokenization, grouping, evaluation, and presentation.

The SWAN interpreter has both a source ("compile-time") context and a destination ("run-time") context.  The source context defines the language elements and runtime, while the destination environment provides a set of initial values.

# Example

In CoffeeScript, the SWAN interpreter will typically look something like:
```
env = {a: 1, name: "me"}
eval = swan(env)
source = ".p {.value a, .owner `not' me}"
source.each eval
expect env.body[0], ".p {.value 1, .owner `not me'}"
```

# Elements

Each element is responsible for providing the following behaviors:
1. When given a character, return a tokenizer if it accepts that character, else null
2. The tokenizer aggregates characters until it sees a non-accepted character or terminal, at which point it passes a token to the out parameter (typically the grouper)
3. The grouper creates an expression on first invocation, and creates new expressions or statements for terminals (',' or ';', respectively) or sub-expressions for tuples ('('), groups ('[') or closures ('{').  It also pops the stack for closing elements (')', ']' and '}').
4. Expressions are fed to the evaluator, which dereferences names and folds expressions.
5. The resulting values are usually fed to a printer, which stringifies them using something like a 'to_s' method

I also like to do Documentation-Driven Development, where we create a tutorial using ';' for the input prompt and '#' for the output prompt, which then serves as the acceptance test.  This can be implemented as additional pipeline stages, though it can be useful to have null values that track the original source code's expectations, for comparison. 

# Router

This is common enough it should probably be an actual subclass of World:
 - Take a list of items as its body.  
 - Each new input is tested against each item until one matches.
 - return the non-null output from calling that item with the input
