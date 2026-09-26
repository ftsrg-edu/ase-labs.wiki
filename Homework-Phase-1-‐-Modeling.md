# Homework Phase 1: Modeling

*Deadline: 25 Oct 2026 (Sunday)*

In the first phase, the goal is to set up the project, and to model the domain of the homework, the regexes described by the [Regex Language](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Language) page. The phase consists of two tasks: 1) setting up the build and the continuous integration of the project, which then runs the tests of your models, and 2) modeling regexes with a graph domain model in Refinery and with a Langium grammar.

## Task 1: Build and continuous integration

The skeleton contains the two model subprojects, `regex-metamodel` and `regex-language`, and the build logic in `buildSrc`, but the build itself is not set up yet. Start with this task: the tests of your models run as part of the build, so Task 2 needs a working build, and so does trying out your grammar in VSCode.

We use Gradle 9.7.1 and JDK 25. You can do the following steps in any order, but we suggest this one:

- Initialize the Gradle project, and make sure that the outputs of the build do not end up in your repository on GitHub.
- Include the two subprojects in the [root settings file](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle#%EF%B8%8F-specify-the-build-logic-of-subprojects).
- Try to build the project, and follow the error messages. The build logic in `buildSrc` takes its dependencies from a [version catalog](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle#%EF%B8%8F-specify-the-used-dependencies), which you have to write:

  ```toml
  [versions]
  node = "22.12.0"
  junit = "5.12.2"

  [libraries]
  plugin-node = { group = "com.github.node-gradle", name = "gradle-node-plugin", version = "7.1.0" }
  jinjava = { group = "com.hubspot.jinjava", name = "jinjava", version = "2.8.4" }
  jackson-databind = { group = "com.fasterxml.jackson.core", name = "jackson-databind", version = "2.20.1" }
  junit-bom = { group = "org.junit", name = "junit-bom", version.ref = "junit" }
  junit-jupiter = { group = "org.junit.jupiter", name = "junit-jupiter" }
  junit-platform-launcher = { group = "org.junit.platform", name = "junit-platform-launcher" }
  assertj = { group = "org.assertj", name = "assertj-core", version = "3.27.3" }
  ```

  The `node` version and the `plugin-node`, `jinjava` and `jackson-databind` libraries are the ones `buildSrc` looks up by name, so keep those names. Node.js is downloaded by Gradle, you only have to give it the version. The JUnit and AssertJ entries are for the tests of your own Java subprojects, and their names are up to you.
- The metamodel subproject needs Refinery as well: its test sources tell you which libraries. These come from the `refinery` version catalog of the Refinery settings plugin, which `settings.gradle.kts` already applies for you.
- Only the metamodel subproject needs a build file from you. The language subproject already has one, because it drives Node.js and the Langium generator, which is infrastructure outside the scope of this homework.
- Make the build report the test coverage of your Java subprojects after every test run.

The project gains further subprojects in the next phases, so write your build logic to be reusable from the start.

You do not have to understand how the plugins in `buildSrc` work, or read their sources at all. Most of them belong to the code generation of the [second phase](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Phase-2-%E2%80%90-Code-Generation-and-Implementation), which describes how you use them, so nothing applies them yet. Leave them where they are, and keep the names of the catalog entries they look up.

Once the build works, set up continuous integration with GitHub Actions. Your workflow should build the project and run its tests. While we usually use a workflow trigger that runs the workflow automatically on every push and pull request event, use a `workflow_dispatched` trigger, now. This allows us to rate limit the frequency of running your GitHub Actions workflow (once in a 5-hour window). Push and pull request triggers are disabled anyway, so you will not be able to use push and pull request triggers. If you want to test your GitHub Actions workflow more frequently, you may add an other *remote* to your local repository which is owned by your personal GitHub account: there you will not have any rate limits, naturally. Feel free to consult an AI chatbot for adding and using multiple remotes for a repository if you need this option. Run your workflow on the latest Ubuntu and Windows runners alike in a *matrix build*, and it should keep the coverage reports of a build as workflow *artifacts* so that they can be downloaded afterwards. The state of the build should be visible in the README of your repository with a status badge.

## Task 2: Metamodel and language

In this task, you model regexes twice: as a graph domain model in Refinery, and as a Langium grammar.

The two models will look rather similar structurally, and they may seem redundant, but they serve different purposes. The grammar parses regex files, and in the second phase it also feeds the code generator. The Refinery model describes the same domain as a graph, where you can express the constraints that a sensible regex has to satisfy, and generate instance models that satisfy them. Start with whichever you prefer: once you have one of them, the other one is mostly straightforward. Working on both in parallel is not advised, as every change you make has to be reflected in the other model, so it is easier to do that once at the end.

A few differences between the two models are worth noting:

- The Langium grammar is textual, while the Refinery model is (also) visual.
- Refinery has no notion of lists: a multiplicity greater than one describes an unordered *set*. This matters for concatenation, where the order is important, so you have to model it with a linked list, where every element has an optional pointer to the next one.
- The grammar has to describe the regexes to the last character, including escaping and the terminals, while the Refinery model can be more abstract. It can simply say that we have constant strings, without caring about the quotes around them or the escaping inside them: Refinery is capable of reasoning about strings, but that is not what it is for.
- In the Refinery model you can express logical constraints about a sensible regex, as you will see below, while Langium is very limited in this respect.

In both models, make sure you understand the difference between containment and referencing, as the two have to be modeled differently.

Both models come with a simple way to test them without writing any code: you only add files to the right folders, and the build runs them. We suggest writing these files based on the specification *before* you model the corresponding part, so that they fail at first, and pass once your model handles them.

### Refinery model

You may ignore the character-level details in the Refinery model, such as escaping or the syntactical characters. Where an enumeration fits the domain better than a class hierarchy, use one, for example `enum E { a, b, c }`.

When you are ready with the metamodel and you want to generate instances, you will need *scope* limits on the number of generated objects: an overall scope such as `1..50`, so that the generator does not keep adding new regex elements forever, and scopes per class, such as a minimum for the definitions and a maximum for the elements of a character group, which keep the generated models interesting.

Put these limits only where you generate models, for example below your metamodel in the web editor, and never into `regex.refinery` itself. You may save the scope limits in a separate Refinery file. The metamodel also checks your example models (and the example models in our hidden tests), which describe regexes of any size, so do not restrict its multiplicities, such as a character group with `1..4` elements instead of `1..*`.

Your metamodel should also not allow the following, using an error predicate and helper predicates if needed:

- an unused pattern or token definition, which is not reachable from the main pattern via references, and
- a circular reference between pattern definitions, where a pattern refers to itself, directly or through other patterns.

Model generation will most likely time out at first. The generator keeps adding new token and pattern definitions that nothing uses, and your error predicate only rejects such a model at the very end, when it is certain that those definitions are indeed unused, so the generation spends a long time in branches of the design space that lead nowhere.

A proper containment hierarchy, with the `contains` keyword, already prevents most elements from being inserted on their own: an element of a character group cannot appear without the definition that contains it. References to token and pattern definitions are a different matter, as several patterns may use the same definition, so they cannot be modeled with containment, and you have to guide the generation yourself.

The `import builtin::strategy.` import gives you the tools for this. Annotate the classes of the pattern and token definitions, or their common abstract ancestor, with `@decide(false)`, which stops the generator from inserting new objects of those classes on their own. Then add a *decision rule* that creates a new definition, where the `@focus` annotation marks the object that the rule adds to the model:

```
decision rule addDefinition(@focus Definition def, Reference ref) ==>
    reference(ref, def)
    // + set other relationships if needed
    //   (e.g., if there is a set of all definitions in your model)
    .
```

The generation may still be slow, because of the endless copies of character group elements, for example, so you can give this decision rule a higher priority with `@priority(1)` — default priority is 0.

Put a screenshot of your domain model and of a few generated instance models into your repository.

**Tests:** every model in `regex-metamodel/src/test/refinery/consistent` must be consistent with your metamodel, and every model in `regex-metamodel/src/test/refinery/inconsistent/<name>` must violate the error predicate called `<name>`. Each model is a `.problem` file starting with `import regex.`. Add at least one consistent model, and at least one violating model for each of your error predicates. The tests also check that your metamodel has no errors, and that Refinery can generate a model from it.

### Langium grammar

The skeleton contains the `regex-language` subproject with everything except the grammar, so you only write the parser rules in `regex-language/src/regex.langium`. The README of the subproject describes the other files, and how to try out your language in VSCode.

The terminals are already in the grammar file: `ID` is meant for the token and pattern names, `STRING_LITERAL` for the constant strings, and `CHARACTER` and `ESCAPED_CHARACTER` for the elements of the character groups, where the last two are only recognized between `[` and `]`. Do not rename the grammar or the terminals, as the rest of the subproject relies on their names.

**Tests:** every regex file in `regex-language/test/valid` must be accepted by your grammar, and every regex file in `regex-language/test/invalid` must be rejected. Add at least three accepted and three rejected regex files. However, we encourage you to add much more test files so that you test all "corner cases" of the [Regex Language](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Language) specification.

### Team regex

Your team is also assigned a specific regex that you should use as integration tests throughout this project. The regex of your team is described in `REGEX.md` in your repository. Its description is not necessarily over-specified: feel free to decide the details it leaves open, but please document your decisions in your report. This is also the first place where what a regex matches matters, so read the [Regex Semantics](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Semantics) page as well.

Write your team regex both as a regex file in `regex-language/test/valid`, and as an instance model in `regex-metamodel/src/test/refinery/consistent`, so that both of your models are tested on it.

## Deliverables

The check-in at the end of this phase is worth 10 points:

- The Gradle project is properly configured for the current phase, `./gradlew build` succeeds, and a GitHub Actions workflow runs it on your pull request. (3p)
- Your Refinery metamodel loads without errors, it is consistent, at least one example model of a real regex is consistent with it, and you have violating examples for your error predicates. (3p)
- Your Langium grammar is parsed, it accepts at least three real regex files and rejects at least three invalid regex files in the tests. (3p)
- The regex of your team is written as a regex file, and the decisions you potentially made are documented in the repository (e.g., `report.md`). (1p)

## Background materials

- Laboratory material:
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-2-%E2%80%90-GitHub-Actions
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-3-%E2%80%90-Graph-Modeling
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-4-%E2%80%90-Textual-editors
- Refinery documentation: https://refinery.tools/
- Langium documentation: https://langium.org/docs/
- Gradle documentation: https://docs.gradle.org/current/userguide/userguide.html
- GitHub Actions documentation: https://docs.github.com/en/actions
