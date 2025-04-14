## Introduction

You will go back to the microservice implementation generated in Lab 3, and practice software testing on various test levels.
First, we will write unit tests to one of the components in the service chain.
Next, we will isolate the dependencies of a unit using so called _test doubles_ (stubs, mocks or spies).
Later, we will write end-to-end (E22) tests to verify the functionality of the whole service chain.

The expected learning outcomes of this session are the following.

 - 🎯 You should have sufficient skill to design test cases based on specification or source code.
 - 🎯 You should have sufficient skill to write tests on various test levels (unit, integration or E22).

### Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

### Suggested Reading

 - **Related practice material**: [Practice 11 ‐ Code Coverage](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-11-%E2%80%90-Code-Coverage)
 - Vitest testing framework: [vitest](https://vitest.dev/)
    - [Mocking](https://vitest.dev/guide/mocking.html)
 - xUnit Patterns: [Test Doubles](http://xunitpatterns.com/Test%20Double.html)

## Starter Project

You may find the started project in the [`lab-5`](https://github.com/ftsrg-edu/ase-labs/tree/lab-5) branch of lab repository.

## Tasks

### Task 0: Project Onboarding (0 points)

For this session, we will use the generated `dataspace-example` project of lab-3.

✏️ Install the dependencies of the project with `npm install`.

