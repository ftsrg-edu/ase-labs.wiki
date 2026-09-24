# Regex Matching - Recursive Backtracking

A matcher answers a yes-or-no question: does the regex match the whole input? The parts of the regex answer smaller versions of it, and they have to cooperate, because no part can tell on its own how much of the input it should consume.

Take `pattern p = 'a'* 'ab'` and the input `aab`. If the repetition eats as much as it can, it stops at position 2, `'ab'` has a single character left, and the match fails. But the match is there: leave one `a` to `'ab'`, and everything fits. So `'a'*` has to be able to hand back its second iteration once it turns out that what comes after it cannot match.

In general, recursive backtracking does this by recursively traversing all permutations of "consuming" input tokens, skipping whenever it gets stuck on an unconsumable token.

## The shape of the recursion

The matcher follows the structure of the regex rather than the structure of the input. Matching an expression means matching the expressions inside it, so the recursion has the same shape as the regex: a concatenation matches its elements one after the other, an alternation tries each of its branches, a repetition matches its body again and again, and a reference continues inside the definition it names.

Each step of the recursion needs two things. The first is the position in the input where it starts. The second is what still has to match after it, and this is the one that makes backtracking possible. When the repetition above finishes its second iteration at position 2, it cannot tell whether stopping there was right, because that depends on `'ab'`. It has to ask, and when the answer is no, it takes the iteration back and asks again from position 1.

So a step does not return how much it consumed. It reaches a position where it could stop, hands that position to the rest of the regex, and succeeds only if the rest succeeds as well. If the rest fails, the step looks for its next possibility and tries again, and it reports failure only once it runs out of possibilities. The whole regex matches when the pattern named by `main` can be matched from position 0.

The individual constructs are then short. Starting at position `p`:

- A constant string succeeds at `p + n`, where `n` is its length, if those `n` characters stand at `p`.
- A character group succeeds at `p + 1` if the character at `p` belongs to the group, or does not belong to it when the group is negated. 
- The dot succeeds at `p + 1` if there is any character at `p`.
- A reference recurses into the definition it names.
- A concatenation recurses into its first element, and what still has to match becomes the remaining elements followed by whatever had to match before.
- An alternation recurses into each branch in turn, with the same position and the same remainder, until one of them succeeds.
- `e?` first tries `e`, then tries nothing at all.
- `e*` tries one iteration of `e` followed by `e*` again, then tries nothing at all. `e+` is one iteration of `e` followed by `e*`.

Only the concatenation and the repetitions grow the remainder, and only they can backtrack. Everything else either fits at its position or does not.

## Expressing this in Java

The part of the description that is not obvious to write down is "what still has to match", because it is behaviour rather than data. In Java it is a function from a position to a boolean: given that I stopped here, can everything after me match? `java.util.function.IntPredicate` has exactly that shape, and `test(position)` reads as the question itself.

A part of a regex then takes a position and such a function, and answers whether the two together can succeed. That is a functional interface of your own:

```java
@FunctionalInterface
interface Part {
    boolean match(int position, IntPredicate next);
}
```

A lambda builds the remainder as the recursion descends. For a concatenation `e1 e2` with remainder `next`, match `e1` from the current position and hand it a new remainder that matches `e2` and only then continues with `next`:

```java
e1.match(position, p -> e2.match(p, next));
```

Repetitions apply the same idea to themselves, and an alternation is a loop over the branches that returns on the first one that succeeds. A method returning `boolean` per construct is enough, because the lambdas already remember where to continue, so there is no stack of choices to maintain by hand.

At the top, matching the whole input means starting at position 0 with a remainder that accepts only the end:

```java
match(input, 0, end -> end == input.length());
```

The single-character constructs need no lambda at all, only a test on the character followed by `next.test(position + 1)`. Notice that the character group, the negated group and the dot differ from one another in that test alone, so they are one piece of code with a condition passed in rather than three.

## Where the recursion stops

Two things keep the recursion finite. A definition may not refer to itself, directly or through other definitions, so following references always reaches a definition that refers to nothing. And every construct except the repetitions either consumes a character or hands the work on to a smaller expression.

The repetitions need one extra rule, because an iteration that matched the empty string leaves the position where it was, and the next iteration is then the same question over again. A repetition whose body consumed nothing must not iterate again. Without that rule `('a'?)*` never terminates, since its body matches the empty string at any position as often as it is asked. The [Regex Semantics](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Semantics) page describes the same thing from the other side: repeating something that matches the empty string adds nothing to what the regex accepts.

## Details that are easy to get wrong

- There is no substring search. An expression that succeeds before the end of the input has matched a prefix, not the regex, and only the top level may declare a match.
- The empty input is a valid input, and some regexes match it. The first thing a matcher does cannot be to read a character.
- The order of the branches of an alternation changes how long the search takes, never whether it succeeds.
- A repetition that has several ways to split the input has to be able to offer all of them, not only the longest one. This is the case the example at the top of this page is about.
