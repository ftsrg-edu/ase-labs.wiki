# Homework Phase 3: Benchmarking and Final Delivery

*Deadline: 11 Dec 2026 (Friday!)*

In the third phase you will perform various measurements with your implementation and a separate reference implementation we provide. As the final submission, please make sure the project follows the previous phases as well. Your final report should be in a Jupyter Notebook, also containing the benchmark result analysis.

## The reference implementations

`libs/regex-reference-1.0.0.jar` holds our matchers for the five regexes we provide in `regex-patterns`, in five algorithms. You reach them through `MatcherFactory.create`, which takes a `Regex` and an `Algorithm` and gives you a `Matcher`, the same interface your generated classes implement.

**`BACKTRACKING`** is the recursive algorithm you implemented, generated per regex the way yours is. It tries the possibilities of the regex one after the other and takes them back when what follows cannot match. Nothing is prepared in advance, so it starts instantly, but a regex that can split an input in many ways makes it try all of them, and its recursion goes as deep as the input is long.

**`POSITION_SET`** turns the regex into an automaton and follows every possibility at once, as the set of states the automaton could be in, advancing the whole set by one character at a time. It never takes anything back and never recurses, so its cost is the length of the input times the size of the automaton, whatever the regex looks like.

**`LAZY_DFA`** follows the same set of states, but remembers which set follows which on a given character, so a set it has seen before costs a single lookup.

**`DFA`** computes the whole table of state sets before it sees any input, so matching is one lookup per character no matter how complicated the regex is. The table can be exponentially larger than the regex, which is what the preparation measurement shows and what limits the approach.

**`JAVA_REGEX`** is the regex engine of the Java library, given the same regex translated into its syntax. It is a backtracking engine with a many optimisations, so it is a useful reference for how much a mature implementation of the first algorithm can do.

**Measure the construction as well as the matching.** The five differ as much in what they do before they see an input as in what they do with it.

## Task 1: Measurement

Answer three questions with your measurements.

- How does your matcher compare with ours, running the same algorithm?
- How do the algorithms compare, and where does each stop being usable?
- How many inputs does a matcher have to answer before an expensive construction pays off?

Measure over the regexes in `regex-patterns` and every input in `inputs`, matching and not matching alike. The five regexes were chosen to behave differently from one another, and have different complexity to them.

### Matchers never matching

Some combinations have no result, and this is expected. A recursive matcher runs out of stack somewhere above a thousand characters. An ambiguous regex can take longer than the age of the universe on an input of thirty characters. Determinizing a large automaton ahead of time may not fit in memory.

Three consequences for your benchmark:

- **Bound every measurement.** Give each combination a budget in your `@Setup`, run the work on a separate thread, and fail the trial when the budget is spent.
- **Make the budget far larger than the times you expect to measure.** The call in `@Setup` is the first one, before anything is JIT compiled, so it can be orders of magnitude slower than the measured calls. A budget close to the measured times rejects matchers that work perfectly well and merely have not warmed up yet, and leaves an empty column that looks like a limitation of the algorithm. A second or two for matching is the right order of magnitude.
- **A failed combination leaves no row in the results.** JMH writes nothing to the Json for it, compare the results with the expected list.

### Running the benchmarks

These are microbenchmarks, so use JMH from the `src/jmh` source set and run them with `./gradlew jmh`, as in [Practice 8](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-8-%E2%80%90-Benchmarking).

- Build the inputs and the matchers in a `@Setup` method and vary the parameters with `@Param`, so the same benchmark code runs on every configuration.
- Consume every result with a `Blackhole`, otherwise the JIT compiler may remove the code you wanted to measure.
- Do not integrate the benchmarking into your Action workflow.

The defaults are meant for a handful of benchmarks and you have a few hundred combinations, so the iteration settings need choosing rather than leaving alone. JMH runs ten-second iterations by default, which turns this matrix into hours. The following finishes in about ten minutes and gives results you can draw conclusions from:

```kotlin
jmh {
    warmupIterations = 3
    warmup = "1s"
    iterations = 6
    timeOnIteration = "300ms"
    fork = 1
    forceGC = true
}
```

## Task 2: Conclusions and final report

Write the report as a Jupyter notebook that produces its own tables and plots with pandas and matplotlib, the way [Practice 9](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-9-%E2%80%90-Data-analysis) does.

Commit the notebook as an `.ipynb` file with its output cells saved so that it can be read without running it. Writing it in Colab is fine, but a copy in someone's Drive is not a delivery: download it into the repository.

Please also move everything over into the notebook from `report.md`:

- The screenshots of your Refinery domain model and of a few generated instance models, from the first phase.
- The final architecture, and where the line falls between your generated and your handwritten code.
- The three questions, and the setup you answered them with: machine, JDK, JMH parameters, and which regexes and inputs you used.
- The results, as plots or tables, on a logarithmic scale where the values span orders of magnitude, together with the combinations that produced no result.
- What the numbers mean: what in an algorithm explains where it wins and where it loses, and where your matcher differs from ours.
- The threats to validity: what could make your conclusions wrong.
- What changed since the earlier phases, and what you would do differently if the regexes were much larger.

## The final state

You may change anything from the earlier phases, and we encourage it, please implement any feedback from the previous check-in points.

## Scoring

TODO: we need to specify these.

## Background materials

- Laboratory material:
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-8-%E2%80%90-Benchmarking
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-9-%E2%80%90-Data-analysis
- JMH: https://github.com/openjdk/jmh
- pandas: https://pandas.pydata.org/docs/
- matplotlib: https://matplotlib.org/stable/users/index.html
