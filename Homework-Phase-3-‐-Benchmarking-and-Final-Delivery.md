# Homework Phase 3: Benchmarking and Final Delivery

*Deadline: 11 Dec 2026 (Friday!)*

In the third phase you will perform various measurements with your implementation and a separate reference implementation we provide. You will need to write a report describing the results.

## Merging the new skeleton

As in the previous phase, start by taking the new files from the skeleton:

```shell
git fetch upstream
git merge upstream/main
```

## The reference implementations

`libs/regex-reference-1.0.0.jar` holds our matchers for the five regexes in `regex-patterns`, in five algorithms. You reach them through `MatcherFactory.create`, which takes a `Regex` and an `Algorithm` and gives you a `Matcher`, the same interface your generated classes implement.

- `BACKTRACKING` is the recursive algorithm you implemented, generated per regex the way yours is.
- `POSITION_SET` follows every possibility at once over a set of states held in a bit set.
- `LAZY_DFA` builds the states of a deterministic automaton while it matches, and reuses them afterwards.
- `DFA` builds the whole deterministic automaton in its constructor, before it sees any input.
- `JAVA_REGEX` is the regex engine of the Java library, translated from the same regex.

**Measure the construction as well as the matching.** The five differ as much in what they do before they see an input as in what they do with it.

## Task 1: Measuring

Answer three questions with your measurements.

**How does your matcher compare with ours, running the same algorithm?** Both are recursive backtracking generated from the same regex, so what is left is how each is written.

**How do the algorithms compare, and where does each stop being usable?** Every one of them has inputs it handles well and inputs it does not. Find the boundaries.

**How many inputs does a matcher have to answer before an expensive construction pays off?** This is particularly relevant with the algorithms that preprocess the data during construction time.

Measure over the regexes in `regex-patterns` and every input in `inputs`, matching and not matching alike. The five regexes were chosen to behave differently from one another, and have different complexity to them.

### Matchers that cannot answer

Some combinations have no result, and this is expected. A recursive matcher runs out of stack somewhere above a thousand characters. An ambiguous regex can take longer than the age of the universe on an input of thirty characters. Determinizing a large automaton ahead of time may not fit in memory.

Two consequences for your benchmark:

- **Bound every measurement.** Give each combination a budget in your `@Setup`, and fail it when the budget is spent.
- **A failed combination leaves no row in the results.** JMH writes nothing to the JSON for it, so the absence is not visible unless you look for it. 

### Running the benchmarks

Use JMH, as in the practice sessions.

- Build the inputs and the matchers in a `@Setup` method and vary the parameters with `@Param`, so the same benchmark code runs on every configuration.
- Consume every result with a `Blackhole`, otherwise the JIT compiler may remove the code you wanted to measure.
- Use forks and warmup iterations, and set a fixed heap size, so the garbage collector behaves the same way in every run.
- Write the results into a JSON file, which is the input of your report.
- Do not measure on a shared machine, and never on a CI runner. Close other applications, and write down what you measured on.

A run of a quarter of an hour is normal. If yours takes much longer, reduce the iteration counts before the coverage.

## Task 2: The report

Write the report as a Jupyter notebook that reads the JSON and produces its own tables and plots with pandas and matplotlib. It is the final delivery of the whole project, so it carries the artifacts of the earlier phases as well. It should contain:

- The screenshots of your Refinery domain model and of a few generated instance models, from the first phase.
- The final architecture, and where the line falls between your generated and your handwritten code.
- The three questions, and the setup you answered them with: machine, JDK, JMH parameters, and which regexes and inputs you used.
- The results, as plots or tables, on a logarithmic scale where the values span orders of magnitude, together with the combinations that produced no result.
- What the numbers mean: what in an algorithm explains where it wins and where it loses, and where your matcher differs from ours.
- The threats to validity: what could make your conclusions wrong.
- What changed since the earlier phases, and what you would do differently if the regexes were much larger.

Every plot needs a sentence saying what it shows.

## The final state

You may change anything from the earlier phases, and we encourage it. The feedback you received on your pull requests belongs here: what we asked for in the earlier reviews, we expect to see addressed.

At the deadline the project should build from a clean checkout with one command, regenerate everything it generates, and pass its tests and its workflow. Generated code should never need editing by hand, and the repository should be free of leftovers such as commented out experiments, unused subprojects or committed generated files.

## Deliverables

The final submission is worth 30 points. The first three cover this phase, the last two the project as a whole:

- The benchmarks, covering the regexes, the inputs and the comparison with the reference. (6p)
- The measurement data, in a form we can reproduce. (4p)
- The report, with the analysis and the conclusions. (10p)
- The final state of the project: the build, the workflow, the tests and the documentation, with the review feedback of the earlier phases addressed. (6p)
- The quality of the solution as a whole: whether the models, the grammar, the generator and the handwritten code fit together. (4p)

A submission without reproducible measurements cannot receive more than half of the points of this phase.

## Background materials

- Laboratory material:
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-8-%E2%80%90-Benchmarking
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-9-%E2%80%90-Data-analysis
- JMH: https://github.com/openjdk/jmh
- pandas: https://pandas.pydata.org/docs/
- matplotlib: https://matplotlib.org/stable/users/index.html
