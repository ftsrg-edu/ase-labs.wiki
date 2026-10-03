# ASE Homework Project 2026

The homework is a single coherent project that you develop throughout the semester. The task is to build your own *regular expression* grammar, to create matchers for this using a code generator, and to test and benchmark the produced artifact.

If you have any questions related to the homework at any point feel free to contact us. Prefer sending communications to the Teams *Homework* channel. Please reserve private messages for sensitive issues.

## Regular Expressions

In this project, you build your own regular expression (aka. regex) grammar and matcher infrastructure that can check if an input text is matched by your grammar. Regexes are usually defined in an *inline* manner, that is, a long single-line chain of characters describing the required pattern which is often difficult to read. Therefore, our goal is to define a regex grammar that allows us to break the pattern into several parts by introducing *pattern* and *token* statements. Here is a small example of a regular expression (matching integers) that we aim to define:

```
token digit = [0-9]
token start_digit = [1-9]
pattern positive = start_digit digit*
pattern integer = positive | '-' positive | '0'
main integer
```

On a high-level, there are two kinds of definitions (*token* and *pattern*), and a reference to the *main* pattern that is the top-level pattern to be matched. The syntax of these files is described on the [Regex Language](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Language) page, and what they match on the [Regex Semantics](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Regex-Semantics) page. These two pages are the specification of the domain: your grammar, your metamodel and your matchers all have to follow them.

## What You Will Build

By the end of the semester, your repository will be a single Gradle project that turns a regex file into Java code that matches inputs against it:

```text
regex file -> Langium parser -> model -> Jinja template -> Java code -> regex application
```

The project contains the following main components:

- A **Refinery metamodel** of the same domain, and example models.
- A **Langium grammar** of the regex files.
- A **Jinja template** that turns a parsed regex into a Java file, and some **handwritten code** that this generated code builds on. Where you put the boundary between the two is your decision.
- The **`regex` command-line application**, which contains a compiled matcher for each regex file of the project, and matches its standard input against the regex you name:

  ```shell
  regex Email < input.txt
  ```

  It prints `true` if the regex matches the whole content of the file, and `false` otherwise.
- A **GitHub Actions workflow** for continuous integration. It has to follow the rules in [Continuous Integration](#continuous-integration), otherwise we cannot run it.
- **Benchmarks and an analysis** that compare your matchers with the reference implementations we provide.
- A **report** where you document the main design decisions and outcomes of the project.

## Organization and Scoring

The project is organized into three phases, and each phase is a continuation of the work of the previous one in the same repository. There is a single submission, the finished project at the end of Phase 3. The first two phases end with an *optional check-in*, where we review what you have so far and give you feedback while there is still time to improve your solution.

You can get a total of 50 points for the homework:

- 10 points for the check-in at the end of Phase 1,
- 10 points for the check-in at the end of Phase 2, and
- 30 points for the submission at the end of Phase 3.

The check-in points are awarded based on the presence of the deliverables of that phase, and whether they are more-or-less suitable for the tasks that follow. Quality is not scored strictly there. The 30 points of the submission are awarded based on the finished project as a whole: its completeness and the quality of your work.

The check-ins are optional: if you skip one, you only lose its points, and you can still earn the 30 points of the submission. You also lose our feedback, so the rest of your work goes on without a review, which makes a good submission considerably harder. This is why we strongly suggest doing both check-ins.

Each deadline has a *late deadline* exactly one week later. However, you will get a 20% reduction of the points of that phase, and you will need to pay the late submission special procedure fee according to university regulations.

You need to obtain at least 40% of points in the final submission (12 out of 30) and in total (20 out of 50) to qualify for the exam. Skipping both check-ins leaves you with the possible maximum of 30 points of the submission alone, so we strongly suggest to proceed with the phases along the regular deadlines.

## Check-ins and the Submission

Please work on a separate branch from main in the repository we prepared for your team, and open a pull request into your main branch before the deadline (we disabled your right to push to the main anyway). We review the state of the pull request at the deadline, and give our feedback in it. Put the screenshots and your documented decisions into the repository as well, and link them in the description of the pull request.

## Testing

The skeleton comes with some tests for the work of each phase, so you can see whether your solution behaves as expected without writing any test code of your own. These tests are minimal, they only check some minor aspects, so do not rely solely on them! You are welcome to extend them yourself.

We also run our own hidden tests. They run once a night against the open pull request of each team, and you get the results as a comment on it, so there has to be a pull request open into your main branch by the night you want feedback from. Because our feedback arrives at most once a day, please do not leave your work to the last days before a deadline if you want to receive it.

The results of the hidden tests are not representative of your final grade, they only serve as a hint: passing all of them does not guarantee full points.

## Continuous Integration

Your workflow runs on a budget shared between every team. A single workflow that asks for expensive hardware eats into what everyone else gets, so please keep to the following:

- **Choose the runner with the organization variable, and nothing else.** Write

  ```yaml
  runs-on: ${{ vars.ASE_RUNNER }}
  ```

  This lets us move every team onto different hardware at once, without you touching your workflow.

- **Do not use Windows or macOS runners.**


Every job is stopped after 45 minutes.


#### Your budget

Each team gets 120 minutes of GitHub Actions a month, which resets on the first of the month. Your workflow runs whenever you push, and every minute comes out of that. When the budget runs out, your next run is cancelled, and Actions is switched off for your repository until the month turns over or we raise your budget.

The comment on your pull request tells you how much is left. If you run out, for example because something genuinely wasted your budget, tell us: we can increase the budget of a team on a case-by-case basis.

We check every run when it starts. If your workflow breaks a rule above, the run is cancelled, Actions is switched off for your repository.

## Check-ins and the Submission

Please work on a separate branch from main in the repository we prepared for your team, and open a pull request into your main branch before the deadline (we disabled your right to push to the main anyway). We review the state of the pull request at the deadline, and give our feedback in it. To ask us for a review of your pull request, comment `/review` on it. Put the screenshots and your documented decisions into the repository as well, and link them in the description of the pull request.

## Testing

The skeleton comes with some tests for the work of each phase, so you can see whether your solution behaves as expected without writing any test code of your own. These tests are minimal, they only check some minor aspects, so do not rely solely on them! You are welcome to extend them yourself.

We also run our own hidden tests. They run every 8 hours, at midnight, 8:00 and 16:00, against the open pull request of each team, and you get the results for each new commit as a new comment on it, so there has to be a pull request open into your main branch by the run you want feedback from. Because our feedback arrives at most every 8 hours, please do not leave your work to the last days before a deadline if you want to receive it.

The results of the hidden tests are not representative of your final grade, they only serve as a hint: passing all of them does not guarantee full points.

## Use of AI Tools

The homework is meant to be your own work, so AI assistants (ChatGPT, Claude, Copilot, Cursor and the like) must not write the solution for you. You may use them to learn: to ask about Langium, Jinja, Refinery or Java, or to understand an error message.

If any code, configuration or text in your repository was produced or substantially changed by an AI tool, you have to disclose it:

- mark every such file with a comment `AI-ASSISTED: <tool>` near its top, and
- add an entry to `AI-USAGE.md` in the root of your repository, describing which tool you used, a short summary of your prompts, what the tool did, and in which files.

The skeleton contains `AGENTS.md` and `CLAUDE.md` files that tell AI coding agents about these rules. Do not remove or modify them.

Disclosed AI use is not penalized automatically, but we score what you did yourself. Undisclosed AI use, or removing these markers or files, counts as a breach of the rules, just like copying another team's solution.

## Oral Defense

We may ask any team for an oral defense of their homework, where you explain and possibly modify parts of your solution in person. We choose the teams at our own discretion. Failing the oral defense means failing the whole homework.

## Homework Phases

Here are the detailed task descriptions:

- [Phase 1](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-Phase-1-%E2%80%90-Modeling)
