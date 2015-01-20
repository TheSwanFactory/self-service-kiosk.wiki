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

The syntax is thus just a thin veneer on top of the semantics, rather than vice versa.

### Our Philosophy

The goal is not to make programming painless, but rather to concentrate the pain where it does the most good. You should need to (and be able to) worry about what really maters WHEN it really matters, but not otherwise.

Examples:
- calling conventions (assembly vs. C)
- cache sizes and policies
- copy-on-write semantics

Right now, you either must worry about certain things all the time (i.e., when doing assembly) or can never worry about them at all (e.g., in a high-level language).
