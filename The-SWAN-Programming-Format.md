# The SWAN Programming Format
## Coding Without Language

### Introduction 

The SWAN Format is an alternative to traditional programming languages.  It has:
- No grammar
- No keywords
- No globals
- No reserved words
- No special forms

There are pre-defined operators, but they don't really have any special treatment by the language.

Instead, it has a robust runtime built around:
- Ubiquitous Scope (inheritance)
- Consistent Evaluation (group and fold)
- Generalized Abstraction (rather than a bunch of special cases)
- Symmetry of Code and Data (homoiconicity) 
- Explicit State Management (why instruction sets are evil)

### The Approach

The syntax is thus just a thin veneer on top of the semantics, rather than vice versa.

We built our syntax and runtime together to allow a very elegant and efficient way of performing evaluation.  It sounds crazy, but it should make sense by the time we're done.

### Our Philosophy

The goal is not to make programming painless, but rather to concentrate the pain where it does the most good. You should need to (and be able to) worry about what really maters WHEN it really matters, but not otherwise.

Examples:
- calling conventions (assembly vs. C)
- cache sizes and policies
- copy-on-write semantics

Right now, you either must worry about certain things all the time (i.e., when doing assembly) or can never worry about them at all (e.g., in a high-level language).

### The Format

The SWAN Format is a variation on the ASCII Property List popularized by NeXTSTEP and now used by Java, JSON, etc. This is basically what we did in rudimentary form with CSON files in The Hour of NODE.

In a traditional Property List, there are separate entities for, e.g.:
- dictionary
- array
- string
- number
- etc.

#### Aggregates

In SWAN, there are three basic aggregates, which function as both dictionaries and arrays:
- Lazy evaluation: "{ closure }"
- Boxed expressions: "[ tuple ]"
- Unboxed expressions: "( group )"

#### Separators

There are two different separators used to separate elements of those aggregates:
- non-enumerable: "statement ;" # dictionary-ish
- enumerale:      "expression ,"     # array-ish

This is another key insight. Virtually every real-world data structure has both a header of named properties and a variable-length list or tree of anonymous items (e.g., TCP, HTTP, HTML, etc.).

#### Whitespace

In addition, spaces and newlines can serve as terminators.  Tabs, however, are forbidden and will throw a fatal error. :-)

#### Identifiers

Everything else is just an identifier.  A sequence of identifiers is an expression.

That is it. That is the entire data format. Everything is just particular types of identifiers.
