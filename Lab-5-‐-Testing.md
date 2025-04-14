## Introduction

You will go back to the microservice implementation generated in Lab 3, and practice software testing on various test levels.
First, we will write unit tests against one of the logic class in the service chain.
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

You may find the starter project in the [`lab-5`](https://github.com/ftsrg-edu/ase-labs/tree/lab-5) branch of lab repository.

## Tasks

### Task 0: Project Onboarding (0 points)

For this session, we will use the generated `dataspace-example` project of lab-3. Change to that directory.

✏️ Install the dependencies of the project with `npm install`, and build the project using `npm run build`.

The project's current functionality is the following. There is a simple service chain with 4 components:
 - a _University_ that supplies student data (name, id...),
 - a _Moodle_ learning management system that supplies grade information for the students,
 - an _AnalyticsCompany_ that can aggregate the grades of the pseudonymized students,
 - and _QSWorldUniversity_ ranking company that receives the aggregated data.

💡 Each component has a simple logic (returning built-in logic in case of _University_ and _Moodle_ and performing the aggregation in case of _AnalyticsCompany_). Moreover, each component has a server and runner wrapper that can start the component as a service with a REST API. Finally, the implementation of the service chain orchestrates clients calling their respective service part (by simply passing the data between the nodes of the chain and pseudonymizing student ids if needed).

TODO component diagram

🔍 How can we test that the service chain functions as intended? What parts need to checked (based on the risks of what can go wrong)?


### Task 1: Unit testing (TODO points)

Only the _AnalyticsCompany_ has some actual functionality in its logic. Therefore, we will write some unit tests to check its `calculateAggregate` method independently of the other parts of the project. The method has the following signature and specification:

```typescript
/**
 - The number of credits taken by a student is the sum of their courses' credits in a particular semester.
 - The "average" of a student is the credit weighted average of their passing (2 or better) grades, divided by the number of credits taken.
 - The "correctedAverage" of a student is the credit weighted average of their passing (2 or better) grades, divided by 30.
 - If a student hasn't earned any passing grades in a semester, both "average" and "correctedAverage" should be 0.
*/
calculateAggregate(input: schemas.PseudonymizedStudentGrade[]): Promise<schemas.StudentAggregate[]>;
```

✏️ Design at most 5 test cases to check that the implementation conforms to this specification. You can use a spreadsheet or a text file to record your test cases.

> [!TIP]
> Remember from the Software Engineering course that a test case captures a goal, inputs, execution conditions and some expected outputs. You can use various test design techniques (equivalence partitioning, boundary values etc.).

💡 We will implement these test cases using the [vitest](https://vitest.dev/guide/) test framework. As the method is stateless, the structure of the tests will be quite simple.

🔍 Take a look at the `test/logic/analytics-company-logic.test.ts` file that contains some basic test cases already.

You can run the tests using the `npm run test` command. Observe the information about the test results.

✏️ Implement your test cases in this file. Use some helper methods if needed. Pay attention to choosing meaningful names for your test methods.

> [!TIP]
> vitest offers numerous other assertion methods. Check out the [expect](https://vitest.dev/api/expect.html) page in the documentation.
> Checking full equality on the results is not the only way to write assertions. It is quite straightforward this time, but this approach may contain redundant checks and constrains the full structure of the output (i.e., if we would refactor the types used by the method, we would need to refactor all the tests cases).

💡 Code coverage helps you to identify parts of the code that have not been tested yet. Use `npm run coverage` to collect coverage information for your tests. Check out the HTML report inside the `coverage` folder also.

✏️ Extend your tests, if necessary, to reach 100% statement and 100% branch coverage.

📋 **CHECK:** Run your tests and check coverage. Have you found any issues with the implementation?


### Task 2: Mocking dependencies (TODO points)

