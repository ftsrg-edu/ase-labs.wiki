# Homework Phase 2: Code Generation and Implementation

*Deadline: 22 Nov 2026 (Sunday)*

In the second phase you will generate Java code for the regex files. A regex file is parsed with the grammar of the first phase, the parsed model is passed to a Jinja template, the template writes a Java class that matches inputs against that regex, and the class is compiled into the command-line application of the project.

```text
regex file -> Langium parser -> model -> Jinja template -> Java code -> regex application
```

The phase consists of two tasks: 1) generating the matchers, and 2) some CI extensions.

## Merging the new skeleton

We updated your main branch with the needed changes. Merge them into your branch:

```shell
git fetch origin
git merge origin/main
```

The skeleton only adds files, so a conflict means you have edited something that also changed on our side. Resolve it the usual way, keeping your work, and commit the merge. Do this before you start on the tasks below.

## Task 1: Matchers from regexes

The application in `regex-cli` matches its standard input against the regex you name:

```shell
./gradlew :regex-cli:installDist
regex-cli/build/install/regex/bin/regex Arithmetic < input.txt
```

It prints `true` and exits with 0 if the regex matches the whole input, prints `false` and exits with 1 if it does not, and exits with 2 on wrong arguments, unknown regexes and errors. The regexes it knows are the `.regex` files in `regex-patterns/src/main/regex`, which already holds a few of ours and is where the regex of your team belongs as well, as `Team.regex`.

Please initialize the `regex-patterns` Gradle subproject. Set it up to run JUnit 5 tests as part of the build, like your other Java subprojects.

Example inputs for our regexes are in `inputs/<Name>`, split by whether they are expected to match. The longest ones, a few thousand characters, overflow the stack of a recursive matcher, so the application exits with 2 on them. This is expected.

### Provided libraries

The skeleton brings two jars in `libs`. Your build uses them as files, for example `implementation(files(rootProject.file("libs/regex-api-1.0.0.jar")))`.

- `regex-api-1.0.0.jar` holds the `Matcher` interface, whose `boolean matches(String input)` says whether the whole input matches the regex. Every generated class implements it, and the application reaches your matchers through it. You should be able to see its JavaDocs and sources if you need to.
- `regex-reference-1.0.0.jar` holds our own matchers of the five regexes in `regex-patterns`. They will be relevant in the final submission.

### The code generation

Apply `hu.bme.mit.ftsrg.ase.regex-generator` to `regex-patterns`, and give it two dependencies: `language`, the subproject of your grammar, whose command-line interface parses the regex files, and `generator`, the `regex-generator` subproject of the skeleton, which holds your Jinja template.

```kotlin
dependencies {
    language(project(":regex-language"))
    generator(project(":regex-generator"))
}
```

Every `<Name>.regex` file in `src/main/regex` then becomes the class `<Name>` in the `hu.bme.mit.ase.regex.generated` package, written into `src/generated/java` and compiled with the rest of the subproject. The class has to implement `Matcher` and have a public constructor without parameters. You should add the generated files to a `.gitignore` file.

### The matching algorithm

Implement the matching with recursive backtracking described in [Regex Matching](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Matching).

You cannot implement the matching with `java.util.regex` or any other existing regex engine, but you may use one in your tests to check your own implementation (even reusing an existing regex engine for the task is non-trivial as we have our own regular expression semantics and syntax that does not exactly follow that of existing regex engines).

### Generated and handwritten code

The main design decision of this phase is where you cut the algorithm into a generated and a handwritten half. Everything that is the same for every regex, such as reading the input or advancing over a constant string, is better written once by hand, in a new subproject of your own for the handwritten part. Everything that follows from the regex itself is what the generator is for. If you generate everything, you copy the same algorithm into every generated class, but if you generate almost nothing, the generated class is only a serialized regex that your handwritten code interprets. The correct solution should strive for a balance in between.

Write a short document about this decision into `report.md`, about what you decided to generate, what you implemented by hand, why you drew the line there, and what alternatives you considered. The goal is to make the engineering decision explicit.

We suggest getting the code generation pipeline running before you design anything, with a template that generates almost nothing, such as a matcher that always answers `false`. From then on you can develop the generator and the matching against a build that already works. You should first write the Java code of one of the regexes by hand, exactly as you want the generator to produce it, and then incrementally write the generator based on that, similarly to how it was done during practice. Writing a template is much easier when you can see the result you are aiming for.

### Writing the template

In the practice, a TypeScript generator turned the parsed workflow into a JSON tailored to the template, with every name and type already computed. The generator of the homework is more generic: it works with any Langium language, so your template receives the parsed model exactly as Langium writes it. Writing a preprocessor for your own grammar is outside the scope of the homework, so the template has to work with this raw form directly.

Your template sees the parsed regex as `model.root`, the name of the regex file as `model.name`, and the package to generate into as `package`. Read the files in `regex-patterns/build/generated/models` to see what you are working with. Next to the properties of your grammar, you will find a few things added by Langium, which you can read like any other property:

- `$type` is the name of the type of an object, which is the rule that parsed it, or the type set in an action of your grammar. This is how you tell apart the alternatives of a rule.
- A cross-reference is not the referenced object itself, but an object with two properties: `$refText`, the name as written in the regex file, and `$ref`, the path of the referenced object within the model.
- A property that the parser did not assign is left out, except lists, which are written empty, and `?=` properties, which are written as `false`.

A few reminders of Jinja:

- An unknown variable is an error, so optional properties need `{% if x is defined %}` around them.
- Regexes contain characters that cannot be written into Java code as they are, such as the quote or the backslash. The `java_string` and `java_char` filters turn a value into a Java literal.
- A definition may be named `class`, which is a Java keyword, or may collide with something else your template generates, so the names in the generated code have to be collision free. Otherwise a valid regex produces Java code that does not compile.

**Tests:** the inputs in `inputs/<Name>` say by their folder whether they are expected to match, so the `regex` command answers each of them with a known result. The only test we require in this phase is the end-to-end test of the next task, but these inputs are the quickest way to find out whether your generator handles a construct your own regex does not use.

## Task 2: CI extensions

The current CI only runs the Gradle build on a single JDK distribution, and also does not exercise the cli application itself. Please add a new job that reads the built artifact from the build job, and runs the cli directly with a few known inputs-outputs.

Please also extend the build job with a matrix strategy, so you test it on various JDK distributions (two different distributions are enough to include in the matrix build). Make sure to only upload artifacts from exactly one run of the matrix.

## Scoring

The check-in at the end of this phase is worth 10 points:

- `./gradlew build` succeeds with your template in place, so every regex of the application turns into Java code that compiles. (4p)
- You have added an end-to-end test in the workflow, which passes. (3p)
- Your workflow builds the project over several JDK distributions in a matrix build. (2p)
- The document about the generated and handwritten split is in `report.md`. (1p)

## Background materials

- Laboratory material:
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-2-%E2%80%90-GitHub-Actions
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-6-%E2%80%90-Code-Generation
- Jinja template documentation: https://jinja.palletsprojects.com/en/stable/templates/
- Jinjava, the Java implementation of Jinja that we use: https://github.com/HubSpot/jinjava
- Gradle application plugin: https://docs.gradle.org/current/userguide/application_plugin.html
