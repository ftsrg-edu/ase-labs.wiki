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

**`BACKTRACKING`** is the recursive algorithm you implemented, generated per regex the way yours is. It tries the possibilities of the regex one after the other and takes them back when what follows cannot match. Nothing is prepared in advance, so it starts instantly, but a regex that can split an input in many ways makes it try all of them, and its recursion goes as deep as the input is long.

**`POSITION_SET`** turns the regex into an automaton and follows every possibility at once, as the set of states the automaton could be in, advancing the whole set by one character at a time. It never takes anything back and never recurses, so its cost is the length of the input times the size of the automaton, whatever the regex looks like.

**`LAZY_DFA`** follows the same set of states, but remembers which set follows which on a given character, so a set it has seen before costs a single lookup. It prepares nothing and pays while it matches, and the payment stops once the inputs stop producing new sets. A regex whose sets almost never repeat never gets the benefit.

**`DFA`** computes the whole table of state sets before it sees any input, so matching is one lookup per character no matter how complicated the regex is. The table can be exponentially larger than the regex, which is what the preparation measurement shows and what limits the approach.

**`JAVA_REGEX`** is the regex engine of the Java library, given the same regex translated into its syntax. It is a backtracking engine with a great many optimisations, so it is a useful yardstick for how much a mature implementation of the first algorithm can do.

**Measure the construction as well as the matching.** The five differ as much in what they do before they see an input as in what they do with it.

## Task 1: Measuring

Answer three questions with your measurements.

**How does your matcher compare with ours, running the same algorithm?** Both are recursive backtracking generated from the same regex, so what is left is how each is written.

**How do the algorithms compare, and where does each stop being usable?** Every one of them has inputs it handles well and inputs it does not. Find the boundaries.

**How many inputs does a matcher have to answer before an expensive construction pays off?** This is particularly relevant with the algorithms that preprocess the data during construction time.

Measure over the regexes in `regex-patterns` and every input in `inputs`, matching and not matching alike. The five regexes were chosen to behave differently from one another, and have different complexity to them.

### Matchers that cannot answer

Some combinations have no result, and this is expected. A recursive matcher runs out of stack somewhere above a thousand characters. An ambiguous regex can take longer than the age of the universe on an input of thirty characters. Determinizing a large automaton ahead of time may not fit in memory.

Three consequences for your benchmark:

- **Bound every measurement.** Give each combination a budget in your `@Setup`, run the work on a separate thread, and fail the trial when the budget is spent. A backtracking matcher never checks whether it has been interrupted, so the thread cannot be stopped; make it a daemon and abandon it, so that the fork can still exit.
- **Make the budget far larger than the times you expect to measure.** The call in `@Setup` is the first one, before anything is compiled, so it can be orders of magnitude slower than the measured calls. A budget close to the measured times rejects matchers that work perfectly well and merely have not warmed up yet, and leaves an empty column that looks like a limitation of the algorithm. A second or two for matching is the right order of magnitude.
- **A failed combination leaves no row in the results.** JMH writes nothing to the JSON for it, so the absence is not visible unless you look for it.

### Running the benchmarks

These are microbenchmarks, so use JMH from the `src/jmh` source set and run them with `./gradlew jmh`, as in [Practice 8](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-8-%E2%80%90-Benchmarking).

- Build the inputs and the matchers in a `@Setup` method and vary the parameters with `@Param`, so the same benchmark code runs on every configuration.
- Consume every result with a `Blackhole`, otherwise the JIT compiler may remove the code you wanted to measure.
- Write the results into a JSON file, which is the input of your report.
- Do not measure on a shared machine, and never on a CI runner. Close other applications, and write down what you measured on.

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

The reasoning behind those numbers matters more than the numbers themselves:

- **Warmup decides whether the measurement means anything**, and it is the setting most people cut first. With too little of it the JIT compiler is still working during the measured iterations, and the per-iteration values fall steadily instead of scattering around a mean. Look at `rawData` in the JSON: a series like `1214, 1140, 948, 744, 649` is not noise, it is a benchmark that never warmed up, and more measuring will not fix it.
- **The number of measured iterations decides the error bar.** JMH computes the confidence interval from the samples, so three samples give a wide interval even when the data is perfectly steady. Prefer more, shorter iterations over fewer, longer ones.
- **`forceGC` between iterations** removes a source of variance you are not trying to measure.
- **A `@Timeout` on the benchmark class** is the backstop for whatever your budget does not catch. The default is ten minutes per iteration, which a single pathological combination can spend on its own.

Judge the settings by the output rather than by the clock. JMH prints every score as `value ± error`, and where the error is a large fraction of the score, that combination needs more warmup or more iterations. Sub-microsecond scores are the exception: there a wide relative error is unavoidable and harmless.

## Task 2: The report

Write the report as a Jupyter notebook that reads the JSON and produces its own tables and plots with pandas and matplotlib, the way [Practice 9](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-9-%E2%80%90-Data-analysis) does.

**The notebook belongs in your repository**, as an `.ipynb` file committed next to the JSON it reads, with its output cells saved so that it can be read without running it. Writing it in Colab is fine, but a copy in someone's Drive is not a delivery: download it into the repository, and make sure the path it loads the JSON from is the one in the repository rather than an upload or a mounted Drive. We should be able to clone your repository, open the notebook, and re-run it against the committed measurements.

It is the final delivery of the whole project, so it carries the artifacts of the earlier phases as well. It should contain:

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
