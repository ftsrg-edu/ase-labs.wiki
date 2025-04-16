## Introduction

You will go back to the microservice implementation generated in [Lab 3](https://github.com/ftsrg-edu/ase-labs/wiki/Lab-3-%E2%80%90-Code-Generation), and practice software testing on various test levels.
First, we will write unit tests against one of the logic classes in the service chain.
Next, we will isolate the dependencies of a unit using so-called _test doubles_ (stubs, mocks, or spies).
Later, we will write end-to-end (E2E) tests to verify the functionality of the whole service chain.

The expected learning outcomes of this session are the following.

 - 🎯 You should have sufficient skill to design test cases based on specification or source code.
 - 🎯 You should have sufficient skill to write tests on various test levels (unit, integration, or E2E).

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
 - [Vitest](https://vitest.dev/) testing framework: one of the numerous Javascript testing frameworks.
    - [Getting Started](https://vitest.dev/guide/) offers a quick overview of its usage.
    - We will use its [mocking](https://vitest.dev/guide/mocking.html) functionality in this lab.
 - [xUnit Patters](http://xunitpatterns.com/) website and book: Lots of information about writing more maintainable and efficient tests.
    - The [Test Doubles](http://xunitpatterns.com/Test%20Double.html) page describes how you can isolate your code from its dependencies and independently verify the unit under test.

## Starter Project

You may find the starter project in the [`lab-5`](https://github.com/ftsrg-edu/ase-labs/tree/lab-5) branch of the lab repository.

## Tasks

### Task 0: Project Onboarding (0 points)

For this session, we will use the generated `dataspace-example` project of lab-3. Change to that directory.

✏️ Install the project's dependencies with `npm install`, and build the project using `npm run build`.

The project's current functionality is as follows: There is a simple service chain with 4 components:
 - a _University_ that supplies student data (name, id...),
 - a _Moodle_ learning management system that supplies grade information for the students,
 - an _AnalyticsCompany_ that can aggregate the grades of the pseudonymized students,
 - a _QSWorldUniversity_ ranking company that receives the aggregated data.

💡 Each component has a simple logic (returning built-in logic in the case of _University_ and _Moodle_ and performing the aggregation in the case of _AnalyticsCompany_). Moreover, each component has a server and runner wrapper that can start the component as a service with a REST API. Finally, the implementation of the service chain orchestrates clients calling their respective service part (by simply passing the data between the nodes of the chain and pseudonymizing student IDs if needed).

```mermaid
architecture-beta
    group UniversityServer(server)[UniversityServer]
    group MoodleServer(server)[MoodleServer]
    group AnalyticsCompanyServer(server)[AnalyticsCompanyServer]
    group QSWorldUniversityServer(server)[QSWorldUniversityServer]    

    service UniversityLogic(database)[UniversityLogic] in UniversityServer
    service MoodleLogic(database)[MoodleLogic] in MoodleServer
    service AnalyticsCompanyLogic(database)[AnalyticsCompanyLogic] in AnalyticsCompanyServer
    service QSWorldUniversityLogic(database)[QSWorldUniversityLogic] in QSWorldUniversityServer

    service UniversityClient(server)[UniversityClient]
    service MoodleClient(server)[MoodleClient]
    service AnalyticsCompanyClient(server)[AnalyticsCompanyClient]
    service QSWorldUniversityClient(server)[QSWorldUniversityClient]
    
    group servicechain(cloud)[servicechain]
    service curd(server)[CollectUniversityRankingData] in servicechain

    junction junction1
    junction junction2
    junction junction3
    junction junction4

    UniversityClient:T -- B:UniversityLogic
    MoodleClient:T -- B:MoodleLogic
    AnalyticsCompanyClient:T -- B:AnalyticsCompanyLogic
    QSWorldUniversityClient:T -- B:QSWorldUniversityLogic

    curd:R -- L:junction1
    junction1:T -- B:UniversityClient
    junction1:R -- L:junction2
    junction2:T -- B:MoodleClient
    junction2:R -- L:junction3
    junction3:T -- B:AnalyticsCompanyClient
    junction3:R -- L:junction4
    junction4:T -- B:QSWorldUniversityClient
```

:question: How can we test that the service chain functions as intended? What parts need to be checked (based on the risks of what can go wrong)?


### Task 1: Unit testing (3 points)

#### Unit test design

Only the _AnalyticsCompany_ has some actual functionality in its logic. Therefore, we will write some unit tests to check its `calculateAggregate` method independently of the other parts of the project. The method has the following signature and specification:

```typescript
/**
 - The number of credits taken by a student is the sum of their courses' credits in a particular semester.
 - The "average" of a student is the credit-weighted average of their passing (2 or better) grades, divided by the number of credits taken.
 - The "correctedAverage" of a student is the credit-weighted average of their passing (2 or better) grades, divided by 30.
 - If a student hasn't earned any passing grades in a semester, both "average" and "correctedAverage" should be 0.
*/
calculateAggregate(input: schemas.PseudonymizedStudentGrade[]): Promise<schemas.StudentAggregate[]>;
```

✏️ Design at most 5 test cases to ensure the implementation conforms to this specification. You can use a spreadsheet or a text file to record your ideas and test cases.

> [!TIP]
> Remember from the Software Engineering course that a test case captures a goal, inputs, execution conditions, and some expected outputs. You can use various test design techniques (equivalence partitioning, boundary values, etc.).

---

#### Unit test implementation using vitest

We will implement these test cases using the [vitest](https://vitest.dev/guide/) test framework. As the method is stateless, the structure of the tests will be quite simple.

```mermaid
classDiagram
    class AnalyticsCompanyLogic {
        calculateAggregate()
    }

namespace analytics-logic.unit.test {
    class testModule["test module"]{
        test(...)
    }
}

AnalyticsCompanyLogic <.. testModule
```

🔍 Take a look at the `test/logic/analytics-company-logic.unit.test.ts` file that already contains two basic test cases. For example, a test verifying that a dataset with 1 student having only 1 passing grade gets correctly aggregated can be described in `vitest` with the following code:

```typescript
    const student1 : PseudonymizedStudentGrade = {id: 'id1', year: 2023, term: 'Fall', courseName: 'Mathematics', credits: 4, signature: true, finalGrade: 3};
    const student1Aggregate : StudentAggregate = {id: 'id1', year: 2023, term: 'Fall', credits: 4, average: 3, correctedAverage: 0.4};    

    test('aggregate 1 student with 1 passing grade', async () => {        
        await expect(logic.calculateAggregate([student1])).resolves.toEqual([student1Aggregate]);
    });
```

A `test` has a name describing its intention and a function implementing the test. As `calculateAggregate` returns a `Promise`, we need the `await` and `async` keywords. The test uses two predefined JSON objects as input and expected output.

✏️ Run the tests using the `npm run test:unit` command. Observe the information about the test results.

> [!TIP]
> vitest offers numerous other assertion methods. Check out the [expect](https://vitest.dev/api/expect.html) page in the documentation.
> Checking full equality on the results is not the only way to write assertions. It is pretty straightforward this time, but this approach may contain redundant checks and constrains the full structure of the output (i.e., if we would refactor the types used by the method, we would need to refactor all the test cases).

✏️ Implement your test cases in this file. Use some helper methods if needed. Pay attention to choosing meaningful names for your test methods.

📋 **CHECK:** Run your tests and check the output. Have you found any issues with the implementation?

---

#### Code coverage

_Code coverage_ helps you to identify parts of the code that have not been tested yet.

✏️ Use `npm run coverage` to collect coverage information for your tests. Check the HTML report inside the `coverage` folder also.

✏️ Extend your tests, if necessary, to reach 100% statement and 100% branch coverage for the `calculateAggregate` method.

📋 **CHECK:** Run your tests and check coverage. Have you found any issues with the implementation?


### Task 2: Integrating components of the AnalyticsCompany (2 points)

Now that we are confident that the aggregate calculation works as expected, we should check that the logic can be integrated into the server and be called by the client. As the project uses many generated and hand-written parts, we should have a basic test to check that all parts related to the _AnalyticsCompany_ fit together and there is no interface mismatch.

```mermaid
sequenceDiagram
    test -) AnalyticsCompanyClient: calculateAggregate
    AnalyticsCompanyClient -) AnalyticsCompanyServer: POST: /calculateAggregate
    AnalyticsCompanyServer -) AnalyticsCompanyLogic: calculateAggregate
```

We would like to integrate the `AnalyticsCompanyClient -> AnalyticsCompanyServer -> AnalyticsCompanyLogic` call chain, and check that the `calculateAggregate` method of the logic is called only once if we make a call through the client.

> [!TIP]
> The logic class logs to the console if called, but asserting the console output would be cumbersome. A more convenient way is to use a [test spy](http://xunitpatterns.com/Test%20Spy.html) to capture the calls made to a function/object, and verify these calls at the end of the test. Vitest offers the [`vi.spyon`](https://vitest.dev/api/vi.html#vi-spyon) method to create spies.

✏️ Implement a test in the the `test/server/analytics-company-server.integration.test.ts` file that
 - (arrange) creates all the necessary instances, creates a spy on the logic, and starts the analytics server, 
 - (act) calls the client to calculate the aggregates,
 - (assert) verifies using the spy that the logic is indeed called only once.

> [!TIP]
> Vitest offers workspaces to separate different types of test cases and test environments. You can use `npm run test:integration` to run only the integration tests. Note that `npm run test` runs all tests.

✏️ Make a deliberate error in the assertion (e.g., expecting the method to be called twice) to see a failed test's output using a spy.

> [!TIP]
> We could also add all the test cases from Task 1 to this testing level. However, it would be quite redundant: if we checked at the unit level that the method could calculate the aggregation of multiple grades, it is usually not necessary to re-check every test case at the integration level. Instead, integration tests should focus on the main scenarios and checking error handling flows.

💡 In Task 1, we verified the state/output of the system-under-test (SUT). In this task, we verified the behavior/interactions of the SUT. Both approaches are useful, and depending on the situation, one or the other could be used. Remember that asserting the return value of the SUT is not the only way to verify the functionality.
See [Result verification](http://xunitpatterns.com/ResultVerification.html) for more details on the topic.

📋 **CHECK:** A test integrating the client-server-logic call chain for the analytics company.


### Task 3: Mocking services in the service chain (2 points)

Now, we move to testing the `CollectUniversityRankingData` service chain implementation. However, before testing the service chain by calling all the real servers, we want to verify its basic functionality:
 - the service chain calls the nodes in the exact order specified in its definition (university -> moodle -> analytics company -> QS ranking),
 - the service chain passes only a pseudonymized id to the analytics company and not the real student id returned by Moodle.

If we create a new service chain instance, we would need to implement the services (the clients making network calls to the servers). We want to avoid making network calls in the current tests. Thus, we would use _mocks_ to replace the dependencies of the service chain.

> [!TIP]
> A [mock object](http://xunitpatterns.com/Mock%20Object.html) is a test double that replaces a dependency of the SUT. The mock can be configured to return specific values, and it would not call the actual implementation it replaces. Moreover, a mock captures calls and arguments it receives, similar to a spy.

> [!TIP]
> You can use the [`vi.fn`](https://vitest.dev/api/vi.html#vi-fn) call to create a mock. If no function is given as a parameter, then the mock will return `undefined`, when invoked.

✏️ Implement two tests to verify the above functionality of the `CollectUniversityRankingData` service chain implementation using mocks. Use the `test/service-chain/collect-university-ranking-data.unit.test.ts` file.

<details>
<summary>Hint 1</summary>

Use the `toHaveBeenCalledAfter` method of `expect` to check the order in which the mocks were called.
</details>

<details>
<summary>Hint 2</summary>

Use the `toHaveBeenCalledWith` method of `expect` to check the arguments the mock received in a call.
</details>

📋 **CHECK:** Two tests verifying the basic functionality of the service chain using mocks.


### Task 4: E2E tests (3 points)

Finally, we will create an end-to-end tests that checks the service chain executing all the real implementations and making network calls.

#### Executing the real service chain

The challenging part of such tests comes from usually:
 - the whole system should be started, monitored, and executed (ideally, we should prepare for network, permission, or resource issues),
 - preparing and verifying test data is more complex than in the unit testing case.

✏️ Implement an E2E test that instantiates all the necessary client, server, and logic classes necessary for the service chain. Use the `collect-university-ranking-data.e2e.test` file, which contains a skeleton for the test. Verify the execution of the chain with the help of a spy on `QSWorldUniversityLogic`.

📋 **CHECK:** Run the tests using `npm run test:e2e`. Based on the logs written to the output, verify that all services were started and executed.

---

#### Matching snapshots

So far we only checked whether `QSWorldUniversityLogic` was called but we have not verified what data it received. As we now execute the service chain with the built-in data, it would be quite tedious to manually create the expected JSON (as `MoodleLogic` returns data for 3 semesters and `UniversityLogic` returns 3 students).

> [!TIP]
> Vitest offers a [snapshot](https://vitest.dev/guide/snapshot.html) mechanism that captures and stores the output of some function as a reference snapshot. Subsequent test executions will compare the actual output to this reference, and fail the test if it does not match.

✏️ Add snapshot matching to the test using the spy on `QSWorldUniversityLogic`. Execute the test and check out the snapshot saved in the `__snapshots__` folder.

✏️ Re-execute the test! Why did it fail? Think about how it can be solved! (After you thought about options, see the Hint for a possible solution!)

<details>
<summary>Hint</summary>

The problem is that the dynamically generated pseudonymized `id` will be different in every execution, and it won't match. There are a couple of options:
 - Mock `nanoid` or `pseudonymize` and have a deterministic `id`.
 - Modify the `toMatchSnapshot` call to ignore the `id` field in matching.
 - Create a [custom serializer](https://vitest.dev/guide/snapshot.html#custom-serializer) and leave out the `id` field or replace its value with a placeholder.

We will use the third option with the help of the [`snapshot-serializers`](https://www.npmjs.com/package/snapshot-serializers) package:
 - Install the package: `npm install snapshot-serializers --save-dev`.
 - Import it in the E2E test file: `import { replaceProperty } from 'snapshot-serializers';`
 - Add a property replacement before the first `test` function: `expect.addSnapshotSerializer(replaceProperty({ property: 'id' }));`
</details>

💡 Unless we manually verify that the resulting snapshot conforms to the specification, we cannot be sure that the reference snapshot is correct. Thus, we can only detect later that the actual execution differs from the reference (and then we need to analyze which one is the correct). Such an approach is a so-called [derived test oracle](https://doi.org/10.1109/TSE.2014.2372785), which is quite useful in practice.

📋 **CHECK:** Run the tests to capture a snapshot. Open the snapshot to see what was captured. Re-execute the tests to match the actual output to the snapshot.

---

#### The need for error handling

Our test code is quite fragile as there is no error detection and handling. Compared to unit test (where you wants your test to fail if there is a non-expected error), in E2E tests you typically need to include some error handling. Otherwise, your tests will fail most of the time for various reasons.

✏️ Without modifying the code, create a situation where your otherwise passing E2E test will fail.

> [!WARNING]
> Due to time limit, we will not refactor our tests to be more stable as it would need considerable effort. Just remember, that writing integration or E2E tests is much more complex because of handling test data, dependencies, or issues in the environment.

📋 **CHECK:** Demonstrate failing E2E due to issues with the test environment.


## Extra Task: Mutation testing (3 IMSc points)

> Let's kill some mutants

In many cases, code coverage alone is not enough to measure the quality and thoroughness of tests. For example, even with a simple test you can cover all statements and branches in the `calculateAggregate` method but you might miss important edge cases. _Mutation testing_ is a technique that can help to assess your existing test suite.

> [!TIP]
> [Mutation testing](https://stryker-mutator.io/docs/) makes small changes in the code resembling typical programming errors (e.g., using `<` instead of `=<`). These changed versions of the code are called _mutants_. Next, all the existing tests are executed for each mutant. If any of the tests fail, then the mutant is killed, and we are happy (i.e., existing tests could catch this potential error as they have some assertions to verify that part of the code). On the other hand, mutants that survive represent parts of the code that might need some more testing. If you are more interested in mutation testing, then [Wikipedia](https://en.wikipedia.org/wiki/Mutation_testing) offers a quick introduction or [this survey paper](https://orbilu.uni.lu/bitstream/10993/31612/1/) a deep dive.

We will use the [Stryker](https://stryker-mutator.io/docs/stryker-js/getting-started/) framework for mutation testing.

✏️ Install and initialize Stryker according to its documentation.

> [!WARNING]
> Use `npm run assemble` when Stryker asks what your build command is instead of `npm run build`.

✏️ Execute Stryker using the `npx stryker run --logLevel trace` command and follow the steps of mutation testing.

🔍 Now inspect the report generated in the `reports` folder. Concentrate on `analytics-company-logic.ts`. Analyze each mutant that survived! Can that part of the code affect some visible external behavior, or is it some internal detail? If it affects external behavior, then what kind of test is needed to verify that behavior?

📋 **CHECK:** Implement new tests to kill all the mutants that should be handled. Re-run Stryker to check the results.