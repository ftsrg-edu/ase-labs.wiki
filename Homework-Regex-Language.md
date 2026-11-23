# Regex Language

This page describes the syntax of our regex files, and what a regex matches. It is the specification that your grammar, your metamodel and your matchers have to follow.

A regex file consists of *token* definitions, *pattern* definitions and a single `main` entry that names the pattern to be matched:

```
token digit = [0-9]
token start_digit = [1-9]
pattern positive = start_digit digit*
pattern integer = positive | '-' positive | '0'
main integer
```

## Token Definitions

A token definition is the `token` keyword, a name, an equals sign and its value, which is either a constant string or a character group:

```
token pi = 'pi'
token alphanumeric = [a-zA-Z0-9]
```

A constant string is enclosed in single quotes `'`, and contains at least one character. A backslash `\` escapes the next character, which then stands for itself, so `'` and `\` are written as `\'` and `\\`. There are no escape sequences: `'\n'` is the letter `n`, not a newline.

A character group is enclosed in square brackets `[]`, and consists of at least one element. An element is either a single character, or a character range: two characters delimited with a dash, where the first character does not come after the second. For example, `[abcdA-Z1-9#!?]`. A character group may start with `^`, which negates it: `[^a-zA-Z0-9]` describes the characters that are not alphanumeric.

The characters that have a syntactic role in a character group must be escaped: these are `-`, `[`, `]`, `^`, `/` and `\`. Other characters may be escaped as well, so `[\a]` is the same as `[a]`. For example, `[^\-\\]` describes every character except `-` and `\`. A character group cannot contain a space at all, not even escaped: write a space as a constant string.

## Pattern Definitions

A pattern definition is the `pattern` keyword, a name, an equals sign and an expression. Expressions are built the following ways:

- A base expression is either a reference to a token or a pattern by its name, a constant string, a character group, or the dot `.`.
- An *alternation* is `expr1 | expr2 | ... | exprN` (where 1 ≤ N).
- A *concatenation* is `expr1 expr2 ... exprN` (where 1 ≤ N).
- A single *qualifier* can be used after a base expression or a parenthesized expression: `expr?`, `expr*` and `expr+`. To use several qualifiers, add parentheses, for example `('a'?)*`.
- Parentheses can be used around expressions: `(expr)`. Without parentheses, the precedence is *alternation* < *concatenation* < *qualifier*, so `'a' 'bc'+ | [A-Z] .?` is the same as `('a' ('bc'+)) | ([A-Z] (.?))`.

## The Main Entry

The `main` entry is the `main` keyword and the name of a pattern. A regex file contains exactly one of them, and it refers to a pattern definition, not to a token definition.

## Names and Order

- A name consists of letters, digits and underscores (`_`). The keywords `token`, `pattern` and `main` cannot be used as names.
- Two definitions cannot have the same name.
- The definitions may come in any order, and the `main` entry may stand between them. A definition may refer to another definition that comes later.
- No definition may refer to itself, either directly or through other definitions (i.e. there is no recursion).
- A definition that nothing refers to is allowed, although the metamodel of Phase 1 rejects it.

## Comments and Characters

- `//` starts a comment that lasts until the end of the line, and `/*` starts a comment that lasts until the next `*/`. Comments can be placed between definitions and between the parts of a definition, but not inside constant strings and character groups.
- Regexes and inputs contain only ASCII characters.

## Semantics

A regex matches an input if the pattern named by its `main` entry matches the input from its first character to its last one. There is no substring search: a regex that matches `abc` does not match `xabcx`. The input is a sequence of ASCII characters, taken as is, so a newline at the end of a file is part of the input.

The expressions match the following ways:

- A *constant string* matches exactly the characters it contains.
- A *character group* matches a single character that belongs to the group, or, if the group is negated, a single character that does not belong to it.
- The *dot* matches any single character.
- A *reference* matches what the definition it refers to matches.
- A *concatenation* `expr1 expr2 ... exprN` matches a string if the string can be cut into N parts, where `exprK` matches the Kth part.
- An *alternation* `expr1 | expr2 | ... | exprN` matches a string if any of its operands matches it.
- The *qualifiers* `expr?`, `expr*` and `expr+` match zero or one, zero or more, and one or more occurrences of `expr` after each other.

An expression may match the empty string, and so may a whole regex: `'a'?` matches the empty input. Different expressions may match the exact same inputs: e.g.,  `'a' 'b'` and `'ab'` match the same inputs, and so do `positive | '-' positive` and `'-'? positive`.
