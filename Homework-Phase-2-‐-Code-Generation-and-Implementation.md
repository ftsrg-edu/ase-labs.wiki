# Homework Phase 2: Code Generation and Implementation

*Deadline: 22 Nov 2026 (Sunday)*

In the second phase, your regexes become Java code: a regex file is parsed with the grammar of the first phase, the parsed model is passed to a Jinja template, the template writes a Java class that matches inputs against that regex, and the class is compiled into the command-line application of the project.

```text
regex file -> Langium parser -> model -> Jinja template -> Java code -> regex application
```

The phase consists of two tasks: 1) generating the matchers and implementing the matching, and 2) testing the application end to end.

## Merging the new skeleton

Every phase adds files to the skeleton, and you get them from the repository the skeleton comes from. Add it as a second remote, once, in your own repository:

```shell
git remote add upstream https://github.com/ftsrg-ase/ase-2026-homework-skeleton.git
```

From then on, each phase starts by fetching it and merging the new files into your branch:

```shell
git fetch upstream
git merge upstream/main
```

The skeleton only adds files, so a conflict means you have edited something that also changed on our side. Resolve it the usual way, keeping your work, and commit the merge. Do this before you start on the tasks below, since they describe files that arrive with it.

## Task 1: Matchers from regexes

The application in `regex-cli` matches its standard input against the regex you name:

```shell
./gradlew :regex-cli:installDist
regex-cli/build/install/regex/bin/regex Email < input.txt
```

It prints `true` and exits with 0 if the regex matches the whole input, prints `false` and exits with 1 if it does not, and exits with 2 on wrong arguments, unknown regexes and errors. The regexes it knows are the `.regex` files in `regex-patterns/src/main/regex`, which already holds a few of ours and is where the regex of your team belongs as well, as `Team.regex`. A regex file name becomes a Java class name unchanged, so it has to be a valid one: `Email.regex`, not `email-address.regex`.

That folder arrives with the regexes in it and nothing else, so `regex-patterns` is a subproject you make: it needs a build file and an entry in the settings file, the same way the metamodel did in the first phase. It is the one place where the code generation happens, and both the application and the benchmarks of the third phase depend on it, which is why the regexes live there rather than inside the application. Set it up to run JUnit 5 tests as part of the build, like your other Java subprojects, because we run tests of our own there against your generated matchers.

Example inputs for our regexes are in `inputs/<Name>`, split by whether they are expected to match. They belong to no subproject, and you are free to copy them wherever you find them useful.

The `Matcher` interface, which is how the application reaches your generated code, comes from `libs/regex-api-1.0.0.jar`. The same folder holds the reference matchers you will measure against in the third phase.

### The code generation

The build logic of the code generation is in `buildSrc`, and you do not need to read it. One plugin concerns you. Apply `hu.bme.mit.ftsrg.ase.regex-generator` to `regex-patterns`, and give it two dependencies: `language`, the subproject of your grammar, whose command-line interface parses the regex files, and `generator`, the subproject holding your template.

```kotlin
dependencies {
    language(project(":regex-language"))
    generator(project(":regex-generator"))
}
```

Every `<Name>.regex` file in `src/main/regex` then becomes the class `<Name>` in the `hu.bme.mit.ase.regex.generated` package, written into `src/generated/java` and compiled with the rest of the subproject. Two tasks do the work, and both run as part of the build. `parseModels` runs the command-line interface of your language over the regex files and writes each parsed model as JSON into `build/generated/models`, so a failure there means your grammar rejects a regex file rather than that your template is wrong. `generateCode` then renders `regex.java.j2` once per model. The generated sources are written again by every build, so keep them out of your repository.

### The matching algorithm

Implement the matching with recursive backtracking, which the [Regex Matching](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Matching) page describes construct by construct, together with the way the recursion carries the position and what still has to match.

You cannot implement the matching with `java.util.regex` or any other existing regex engine, but you may use one in your tests to check your own implementation. Other algorithms are welcome, and they give your third phase report more to compare, but they earn no points of their own.

### Generated and handwritten code

The main design decision of this phase is where you cut the algorithm into a generated and a handwritten half. Everything that is the same for every regex, such as reading the input or advancing over a constant string, is better written once by hand, in a new subproject of your own for the handwritten part. Everything that follows from the regex itself is what the generator is for. If you generate everything, you copy the same algorithm into every generated class; if you generate almost nothing, the generated class is only a serialized regex that your handwritten code interprets. The correct solution should strive for a ballance in between.

Write a short document about this decision into `report.md`, about what you decided to generate, what you implemented by hand, why you drew the line there, and what alternatives you considered. The goal is to make the engineering decision explicit, so it does not have to be a user manual of your code.

We suggest getting the pipeline running before you design anything, with a template that generates almost nothing, such as a matcher that always answers `false`. From then on you can develop the generator and the matching against a build that already works. You should first write the Java code of one of the regexes by hand, exactly as you want the generator to produce it, and then incrementally write the generator based on that, similarly to how it was done during practice. Writing a template is much easier when you can see the result you are aiming for.

### Writing the template

Your template sees the parsed regex as `model.root` and the name of the regex file as `model.name`, and the package to generate into as `package`. The parsed regex is the JSON form of the model of your grammar, so read the files in `regex-patterns/build/generated/models` to see what you are working with. A few properties of the template engine are easy to trip over:

- An unknown variable is an error, so optional properties need `{% if x is defined %}` around them.
- Regexes contain characters that cannot be written into Java code as they are, such as the quote or the backslash. The `java_string` and `java_char` filters turn a value into a Java literal.
- A definition may be named `class`, which is a Java keyword, or may collide with something else your template generates, so the names in the generated code have to be collision free. Otherwise a valid regex produces Java code that does not compile.
- A template may be split into several files under `src/main/jinja` and pulled together with `{% include %}` or `{% import %}`.

**Tests:** the inputs in `inputs/<Name>` say by their folder whether they are expected to match, so the `regex` command answers each of them with a known result. The only test we require in this phase is the end-to-end test of the next task, but these inputs are the quickest way to find out whether your generator handles a construct your own regex does not use.

## Task 2: End-to-end testing

The tests above run inside the build, and not the application that a user starts. Your workflow should test that one as well, and from the artifact it builds: the distribution of the application travels from the build to a separate job, which runs the `regex` command on it.

Build the project in a *matrix build* over a few JDK distributions.

The test cases are yours to choose: inputs for the regex of your team that match and that do not, based on `REGEX.md` and your documented decisions. Put them into `inputs/Team/match` and `inputs/Team/no-match`, one `.txt` file per input like ours, with at least one in each, and run the application on all of them. Both the output and the exit code of the application matter for each input, and a usage error, such as an unknown regex name, is worth covering as well.

## Deliverables

The check-in at the end of this phase is worth 10 points:

- `./gradlew build` succeeds with your template in place, so every regex of the application turns into Java code that compiles. (3p)
- The application answers correctly for the regex of your team, `Team`, on your inputs in `inputs/Team/match` and `inputs/Team/no-match`, at least one in each, in the end-to-end test of your workflow, which passes. (4p)
- Your workflow builds the project over several JDK distributions in a matrix build, and runs the packaged application as an end-to-end test, which passes. (2p)
- The document about the generated and handwritten split is in your repository, as `generation.md`. (1p)

We check these on the commit of your pull request at the deadline, by the file names above. The workflow run has to pass on that very commit: a run that was cancelled or never started, for example because your Actions budget ran out, does not count.

## Background materials

- Laboratory material:
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-2-%E2%80%90-GitHub-Actions
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-6-%E2%80%90-Code-Generation
- Jinja template documentation: https://jinja.palletsprojects.com/en/stable/templates/
- Jinjava, the Java implementation of Jinja that we use: https://github.com/HubSpot/jinjava
- Gradle application plugin: https://docs.gradle.org/current/userguide/application_plugin.html
