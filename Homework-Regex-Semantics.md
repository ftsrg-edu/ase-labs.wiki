# Regex Semantics

This page describes what a regex matches. The syntax of the regex files is described on the [Regex Language](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Language) page.

A regex matches an input if the pattern named by its `main` entry matches the input from its first character to its last one. There is no substring search: a regex that matches `abc` does not match `xabcx`. The input is a sequence of ASCII characters, taken as it is, so a newline at the end of a file is part of the input.

The expressions match the following ways:

- A *constant string* matches exactly the characters it contains.
- A *character group* matches a single character that belongs to the group, or, if the group is negated, a single character that does not belong to it.
- The *dot* matches any single character.
- A *reference* matches what the definition it refers to matches.
- A *concatenation* `expr1 expr2 ... exprN` matches a string if the string can be cut into N parts, where `exprK` matches the Kth part.
- An *alternation* `expr1 | expr2 | ... | exprN` matches a string if any of its operands matches it.
- The *qualifiers* `expr?`, `expr*` and `expr+` match zero or one, zero or more, and one or more occurrences of `expr` after each other.

An expression may match the empty string, and so may a whole regex: `'a'?` matches the empty input. Different expressions may match the exact same inputs: e.g.,  `'a' 'b'` and `'ab'` match the same inputs, and so do `positive | '-' positive` and `'-'? positive`.
