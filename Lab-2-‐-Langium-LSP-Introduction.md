
## Introduction

In the last laboratory session, you developed a rudimentary TypeScript application for processing students' grade data with Personally Identifying Information (PII) in a consent-aware data integration environment. Namely, the average and pass-rate calculator components are given a data set without PII data because the students did not give them consent to use their personal information.

In this laboratory session, you will create a domain-specific language to 1) describe the data, stakeholders, and service chains **without implementation detail**; and 2) implement **automated compliance checks** to ensure the stakeholders' **consents are respected**.

The expected learning outcomes of this session are the following.

- 🎯 You should have sufficient skill to define grammar with custom scoping logic.
- 🎯 You should be able to create compliance validation checks.
- 🎯 You should grasp how to create basic language support using web technologies.

### Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

### Suggested Reading

- **Related practice material**: [Practice 4 - Textual editors](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-4-%E2%80%90-Textual-editors)
- **LSP Overview**: <https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/>
- **Langium docs**: <https://langium.org/docs/>
  - [Grammar specification](https://langium.org/docs/learn/workflow/write_grammar/)
  - [Resolve cross-references](https://langium.org/docs/learn/workflow/resolve_cross_references/)
  - [Create validations](https://langium.org/docs/learn/workflow/create_validations/)
  - [General Reference](https://langium.org/docs/reference/)
  - [Recipes](https://langium.org/docs/recipes/)
- **VSCode Documentation:** <https://code.visualstudio.com/docs>
  - [Debugging](https://code.visualstudio.com/docs/editor/debugging)

## Starter Project

Developing domain-specific languages is a difficult process, which is made even more complex if you want to support multiple frontend applications. The [Language Server Protocol](https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/) has been created as an abstraction between the language processing logic (tokenizing, lexing, linking, validating, content assist, etc.) and the presentation logic. Using it allows the reuse of the same LSP server between multiple presentation technologies.

Langium is a modern language engineering tool with first-class support for LSP, written for the web. Langium provides a project generator using the [Yeoman generator](https://www.npmjs.com/package/yeoman-generator). However, it uses outdated and vulnerable packages, which are not recommended today. To save time, we have assembled a starter project with all the required scaffolding already in place and up-to-date, so you don't have to. **You can find the starter project at the [`lab-2`](https://github.com/ftsrg-edu/ase-labs/tree/lab-2) branch of this repository.**

We use Langium to define the grammar and generate the necessary infrastructure to run our language server. We have defined three applications: 1) a CLI application that validates the `.dataspace` files and writes out the result; 2) a VS Code extension to develop `.dataspace` models; and 3) a web application showcasing the browser support.

### Project Structure

The structure of the project is outlined below. Relevant files, which you must edit, are marked with `*`.

```plaintext
data-space-editor/
├─ .vscode/                               # VSCode configuration files
├─ dist/                                  # JS code compiled by esbuild for Node
├─ web-dist/                              # JS code compiled by vite for the Web
├─ gen/                                   # Auto-generated Langium files
├─ node_modules/                          # Downloaded NPM dependencies
├─ src/
│  ├─ language/                           # Langium-specific code (modules, grammar)
│  │  ├─ runner/                          # LSP entrypoints
│  │  ├─ data-space-module.ts             # The language module
│  │  ├─ data-space-validator.ts (*)      # The model validator component
│  │  ├─ data-space-scope-provider.ts (*) # The scope provider component
│  │  └─ data-space.langium (*)           # The grammar definitions of the language
│  ├─ extension/                          # The VSCode extension entrypoint
│  ├─ cli/                                # The Cli entrypoint
│  └─ web/                                # The Web entrypoint
├─ package.json
├─ ...
└─ .gitignore
```

**data-space.langium (*)**: The grammar of the data-space language lives here. It contains an initial grammar for the definition of basic, flat schemas.

**data-space-validator.ts (*)**: All validation checks are implemented here. There are some predefined validation checks to start from.

**data-space-scope-provider.ts (*)**: By default, references are resolved using the FQN of the elements. However, there are some cases when we want to resolve specific parts of the model based on semantic data. We have prepared the skeleton of the scope providing logic for you here.

💡 If you are interested, look around the code base and figure out how the LSP is set up to run across the 3 platforms.

### Build Workflow

```mermaid  
graph LR  
  A[TypeScript Code] --> B[Type Checker]  
  A --> C[Linter]  
  B --> D[Checked TS Code]  
  C --> D  
  D --> E[ESBuild]  
  E --> F[Node.js Runtime]
  E --> G[VSCode Runtime]  
  D --> H[Vite]
  H --> I[Browser Runtime]  
```  

We are running the same *Type Checker* and *Linter* steps as before, but now our bundling is performed for the *cli* and *VSCode* environments by *esbuild* and for the *web* by *vite*. All build scripts are defined inside the *package.json* file, e.g., `build` or `check`.

To decrease compilation time and compute cost, the `assemble` script skips the linting and typecheck steps. You can use this script to assemble a working version of the project, you should execute `check` from time to time, to make sure the project does not contain ill-formed code!

#### Watching

As with most web-based toolchains, this build workflow also supports the watch-based building of the project. Watch means the files are continuously scanned for changes, and the project is (incrementally) rebuilt if a change is detected. You can run the `watch:all` script in the background to use this functionality. Make sure to remove the `Build` dependency from the launch configuration!

Although it is supported, we only recommend this build mode if you have experience with the technology - there are peculiar ways it can break if you are not careful.

## Tasks

### Running Example

The QS World University ranking is a well-known ranking of universities worldwide. This running example describes a service chain that connects an imagined University to this ranking service while respecting the Students' PII consent.

The system has multiple stakeholders. The **University** has a list of their **Students** and their personal information, but their grades are stored in the **Moodle** system. Moodle can map each student's grades. Since **QSWorldUniversity** does not (and should not) trust the University to calculate the aggregate data, we offload the task to a mutually agreed upon **AnalyticsCompany**. Finally, the aggregate results are sent to the QSWorldUniversity database.

```mermaid  
flowchart TB
  A[University] -->|students| B(Moodle)
  B -->|student grades| C(AnalyticsCompany)
  C -->|aggregate| D[QSWorldUniversity]
```

PII concerns arise from the fact that Students are *subject of* the University's student data, and they can decide who they consent to process their personal data. In this example, the Students gave explicit permission to Moodle (and University, since they hold the data). Now, your job will be to create a domain-specific language that allows the specification of models such as this example while providing compliance validation checks to ensure PII consents are respected.

### Task 0: Project Onboarding (0 points)

As the first task, let's familiarize yourself with the build and development environment! The starter project contains some *launch* configurations that can be used to run and debug the VSCode extension.

✏️ First, let's initialize the project by executing `npm install` and then `npm run build`. Next, open the `Run and Debug` view (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>), and choose the `Run Extension (without LSP debug)` launch configuration!

This launch configuration builds the project and starts a new VSCode instance called the **extension host** with the `data-space-editor` extension installed.

> [!WARNING]
> Your host VSCode may complain that the launch takes longer than usual. Be patient; the build should complete, and the extension host will eventually start.

The first time your extension host is started, it will show an empty workspace. Due to how VSCode extensions are loaded, the extension is not started until a `.dataspace` file is found. 

✏️ To start the extension, open the `example` directory from the extension host. Now, create a new file called `students.dataspace` file. Paste the following code inside your newly created file.

```
schema dataType
schema StudentData {
    age: number
    age: number
    @PII Id: string
}
schema StudentData
```

📋 **CHECK:** The file should be syntax highlighted, and the editor should give you content assist. Do you notice anything strange? What are the yellow/red markers?

---

✏️ Now that you have a working extension host, you can use the debugger! To do so, open the `Run and Debug` view (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>), and choose the `Run Extension (LSP debug) + Attach to Language Server` launch configuration!

This launch configuration builds the project, starts an extension host with the `data-space-editor` extension installed, and attaches a debugger. It also configures the LSP server to run in debug mode and starts a second **attach** task, which connects to the LSP server. 

> [!CAUTION]
> Please make sure to have a `.dataspace` file in the workspace before running the debugger launch configurations, and open asap after the extension host starts! Synchronization is needed between the extension, LSP server, and the two debuggers. Since the LSP server will wait for a debugger, it will only start after someone attaches to it (even though the extension is already running). However, the extension only activates if a `.dataspace` file is opened in extension host. Although the LSP debugger is configured with a 2-minute timeout window, there is a possibility it timeouts before the LSP server is started, deadlocking the language service. 
> 
> To fix, stop the started processes, create a `.dataspace` file using the previous launch configuration, and retry.

If everything works correctly, VSCode should pause execution at the first character of the `is.js` file. Resume execution to start the language services. You can start the last launched configuration using <kbd>F5</kbd> whenever you need to restart the extension.

✏️ Next, place a breakpoint at the first line of the `data-space-validator.ts#validateCapitalizedSchemas()` function, and edit your `.dataspace` file.

📋 **CHECK:** If done correctly, VSCode debugger should stop at the set breakpoint.

> [!WARNING]
> Due to a limitation in VSCode, compound launch configurations do not stop as one. As a result, if you stop the extension host, the remote debugger will still run, preventing you from starting a new extension host with <kbd>F5</kbd>. To fix it, make sure to always stop it manually.

---

Whenever you change your code and rebuild the project, you can skip restarting the extension host by instead reloading it (<kbd>Ctrl</kbd> + <kbd>R</kbd>).

✏️ Change some code in the extension (e.g,. the validation function), rebuild the project by running `npm run assemble`, and reload the extension.

📋 **CHECK:** The extension host should restart, and your changes should take effect almost instantly.

💡 You can use the `npm run watch:all` command to build the whole project continuously, meaning you only need to reload the extension host when you make changes.

---

The Cli and Web components are examples of how to use the technology in different contexts. In the next laboratory sessions, the CLI component will be used to generate code, however, in the current one we will use it to validate `.dataspace` files.

✏️ To do so, run it using the familiar `node dist/cli/main.cjs validate example/students.dataspace` command.

📋 **CHECK:** The application should list all syntactical and semantic issues in the model.

💡 Optionally, you can try out the web editor by starting a development server using the `npm run web:dev` command and navigating to the specified URL. You should see a Monaco editor loaded with the final version of our running example, and your current Data Space extension. Stop the server once you are finished.

💡 There are additional scripts inside the `package.json` file providing various useful configurations.

### Task 1: Stakeholder Specification (1 point)

The starting project contains a schema language for specifying the structure of the used data in a *flat record* form. Instead of hierarchical data with composite schema definitions, each data point can be considered a record of that data, containing all the necessary information to piece it back together. This way, the data can be streamed in real time through the service chain, and it also simplifies the language for the purposes of this laboratory session.

Here is the StudentData in record form, similar to how it was introduced in the last laboratory session. `name` and `studentId` are annotated with `@PII`, as they are identifying information of the students. 

```
schema StudentData {
    @PII name: string
    @PII studentId: string
    age: number
}
```

Stakeholders are people or agencies that can *own*, be a *subject of*, *provide services* to process, or *consume* data sets. If a stakeholder is a *subject of* another stakeholder's data, it may give *consent to* specific stakeholders to access their personal information **in the specified data set**. Consent is explicit: not giving consent means the given stakeholder **MUST NOT** gain access to their PII data in the specified data set! The only exception is the owner of the data set, as they are implicitly given consent (otherwise, they could not own it).

```
stakeholder University {
    owns dataset students: StudentData
}
stakeholder Student {
    subject of University.students {
        gives consent to Moodle
    }
}
stakeholder Moodle // can receive University.students with PII data
stakeholder AnalyticsCompany // must not receive University.students with PII data
stakeholder QSWorldUniversity // must not receive University.students with PII data
```

✏️ The grammar definition of the language is contained in the `data-space.langium` file. First, let's add the new Stakeholder definitions to the grammar by inserting the following code into the file.

```langium
entry Model:
    (
        schemas += Schema
        | stakeholders += Stakeholder // add this line to the entry definition
    )*
;

DataSet:
    'owns' 'dataset' name=ID ':' schema=[Schema]
;

SubjectOfRelation:
    'subject' 'of' stakeholder=[Stakeholder] '.' dataSet=[DataSet] ('{'
        ('gives' 'consent' 'to' consents += [Stakeholder])*
    '}')?
;

Stakeholder:
    'stakeholder' name=ID ('{'
        (
            dataSets += DataSet
            | subjectOfRelations += SubjectOfRelation
        )*
    '}')?
;
```

✏️ For the changes in the Grammar definition to take effect in the implementation, you must regenerate the TS code using the `npm run langium` script. 

> [!TIP]
> VSCode may get out of sync with the generated Langium files, and the integrated ESLint extension may find problems that are not real anymore. You can restart the ESLint extension by opening the Command Palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>) and running the `ESLint: Restart ESLint Server` command.

In Langium, references are resolved by the **Scope Provider**. The default scope provider implementation resolves to the *names* available in the model (~almost). This works well enough by default, however, there are cases when we want to calculate the scope based on language *semantics*. For example, `University.students` is not resolved because there is no element with that name. Still, we know that after the dot, we want to have access to the properties of `University`. To fix this, extend `data-space-scope-provider.ts` to return the data sets contained in the referenced stakeholder so Langium can find and link the elements.

✏️ To resolve the `datasets` defined in the referenced `stakeholder`, extend the `data-space-scope-provider.ts#getScope` function with the following code.

```typescript
// if the reference's name is 'dataSet', and the container is a 'SubjectOfRelation'
if (context.property === 'dataSet' && isSubjectOfRelation(context.container)) {
    const subjectOfRelation = context.container;
    // 'stakeholder' is a reference, thus '.ref' calculates the actual value lazily
    const stakeholder = subjectOfRelation.stakeholder.ref;
    if (stakeholder) {
        // return the referenced stakeholder's dataSets as scope if not undefined
        return this.createScopeForNodes(stakeholder.dataSets);
    } else {
        // or empty scope, otherwise.
        return EMPTY_SCOPE;
    }
}
```

The code first checks if the to-be-resolved property is called `dataSet`, and ensures the context's container is a `SubjectOfRelation` element. The latter is done by calling the `isSubjectOfRelation` function, which is generated by the Langium generator. Next, the used stakeholder is resolved using the `subjectOfRelation.stakeholder.ref` property, which returns a `Stakeholder | undefined` type. If the stakeholder is defined, we create a scope containing the elements in the `stakeholder.dataSets` list. Otherwise, we return an `EMPTY_SCOPE`.

📋 **CHECK:** You should be able to parse the example model defined above.

---

Validation checks provide a mechanism to evaluate the model's compliance with certain well-formedness rules automatically. There are some example validation checks in `data-space-validator.ts`.

Langium validation is done as a core service in the Langium architecture. After parsing and linking the model, Langium goes through each registered type in the model (registered in the `data-space-validator.ts#registerValidationChecks` function), calls the associated validation functions, and presents the results on the client via the appropriate LSP calls.

✏️ Extend the `data-space-validator.ts#validateUniqueElementsInModel` with checks that give `error` markers when defining duplicate stakeholder elements.

```typescript
validateUniqueElementsInModel(this: void, model: Model, accept: ValidationAcceptor): void {
    const names = new Set();
    // ...
    model.stakeholders.forEach(s => {
        if (s.name) {
            if (names.has(s.name)) {
                accept('error',  `Stakeholder has non-unique name '${s.name}'.`,  {node: s, property: 'name'});
            }
            names.add(s.name);
        }
    });
}
```

This validation check is registered to the `Model` type, which is the root element in our model. It goes through each directly contained element in the model, and adds its name to a set. If the set already contains the given name, the `accept` function is called with the severity (error), a message, and the associated AST specifications.

✏️ Next, add checks that give `warning` markers when defining stakeholders with uncapitalized names.

```typescript
export function registerValidationChecks(services: DataSpaceServices) {
    const checks: ValidationChecks<DataSpaceAstType> = {
        // extend with Stakeholder validation registration
        Stakeholder: [
            validator.validateCapitalizedStakeholders,
        ]
    }
}
export class DataSpaceValidator {

    // add the validation function
    validateCapitalizedStakeholders(this: void, stakeholder: Stakeholder, accept: ValidationAcceptor): void {
        const firstChar = stakeholder.name?.charAt(0);
        if (firstChar?.toUpperCase() !== firstChar) {
            accept('warning', 'Stakeholder name should start with a capital.', { node: stakeholder, property: 'name' });
        }
    }

}
```

First, we define a new `validateCapitalizedStakeholders` function in the `DataSpaceValidator` class. The function will be called for each defined Stakeholder. All it does is calculate the first character of the stakeholder's name and check whether it is upper case or not. If not, then a warning marker is set at the stakeholder node.

💡 Note the use of `this: void` in the function parameters list. It ensures the function will not use the implicit this pointer, thus it can be used in lambda contexts.

📋 **CHECK:** Try to set off the validation rule by adding stakeholders with lowercase names.

### Task 2: Service Chain Specification (3 points)

By now you should be familiar with the basic linking and validating techniques. Now, let's test your skills!

Stakeholders can *provide services* and *consume datasets*. With Services, stakeholders can provide additional functionality. Services take input and provide some output, both in the specified Schema. Data set consumption works similarly, except they do not return any data.

```
schema StudentGrade {
    @PII name: string
    @PII studentId: string
    year: number
    term: string
    courseName: string
    credits: number
    signature: boolean
    finalGrade: number
}
schema PseudonymizedStudentGrade {
    id: string
    year: number
    term: string
    courseName: string
    credits: number
    signature: boolean
    finalGrade: number
}
schema StudentAggregate {
    id: string
    year: number
    term: string
    credits: number
    average: number
    correctedAverage: number
}
stakeholder Moodle {
    // can receive 'University.students' with PII data
    provides service calculateGrades: StudentData -> StudentGrade
}
stakeholder AnalyticsCompany {
    // must not receive 'University.students' with PII data
    provides service calculateAggregate: PseudonymizedStudentGrade -> StudentAggregate
}
stakeholder QSWorldUniversity {
    // must not receive 'University.students' with PII data
    consumes dataset recordAggregate: StudentAggregate
}
```

✏️ Extend the language with `provides service` and `consumes dataset` elements.

📋 **CHECK:** You should be able to parse the extended example model defined above.

---

✏️ Extend `data-space-validator.ts` with checks that give `error` markers when defining duplicate elements (datasets, services, consumes) in stakeholders.

✏️ Extend `data-space-validator.ts` with checks that give `warning` markers when defining capitalized internal elements (datasets, services, consumes) in stakeholders.

📋 **CHECK:** You should be able to parse the example model defined above. Construct 1 deliberately incorrect model to showcase the validation checks. Document your results!

---

The data flow inside the system can be modeled using **service chain**s. Service chains start at some owned data set, go through steps of services, map outputs to inputs, and end when some stakeholder consumes it.

```
service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    then AnalyticsCompany.calculateAggregate
    then QSWorldUniversity.recordAggregate
}
```

This service chain models the data flow of the running example system.

✏️ Extend the language with service chain definitions. Ensure (with either the grammar or by specifying validation checks) that the chain must start with a dataset, go through services, and end with a consumer.

✏️ Implement the necessary scoping rules to allow e.g., `University.students` to resolve correctly.

> [!TIP]
> The steps (first, intermediate, last) should all be collected in the same list to simplify future tasks.

📋 **CHECK:** You should be able to parse the model extended with the provided service chain.

### Task 3: Basic Service Chain Data-flow Validation (3 points)

The system can automatically forward information between services with the same schemas (output schema = input schema). However, it can not perform implicit conversion between types. The example `AnalyticsCompany.calculateAggregate` requires a different type of input than what `Moodle.calculateGrades` returns. An explicit conversion can be specified using a `value mapping` as part of the step.

```
// Without mapping
service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    // Error: incompatible data types: 
    //  'Moodle.calculateGrades' returns 'StudentGrade' while 
    //  'AnalyticsCompany.calculateAggregate' requires 'PseudonymizedStudentGrade'!
    then AnalyticsCompany.calculateAggregate
    then QSWorldUniversity.recordAggregate
}
// With mapping
service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    then AnalyticsCompany.calculateAggregate {
        id <- studentId
        year <- year
        term <- term
        courseName <- courseName
        credits <- credits
        signature <- signature
        finalGrade <- finalGrade
    }
    then QSWorldUniversity.recordAggregate
}
```

Value mappings can be placed in intermediate and final steps. They specify how the previous step's output is mapped to the current step's input. E.g., in the above example, the `AnalyticsCompany.calculateAggregate` service will receive the output of the `Moodle.calculateGrades` service after a mapping: `id` (PseudonymizedStudentGrade) will take the `studentId` (StudentGrade) value, `year` (PseudonymizedStudentGrade) will take the `year` (StudentGrade) value, and so on.

✏️ Create a new file (e.g., `step-utils.ts`) and implement helper functions for calculating the input/output schemas of the three kinds of steps.

Headers for the functions:

```typescript
export function stepInputSchema(step: Step | FinalStep): Schema | undefined
export function stepOutputSchema(step: FirstStep | Step): Schema | undefined
```

✏️ Extend the steps with value mappings.

✏️ Implement the scoping between the arrows' left and right sides: the left should scope the input schema of the current step, while the right should scope the output schema of the previous step.

📋 **CHECK:** You should be able to parse the provided example without errors.

---

✏️ Write a validation check that returns `error` markers at steps where implicit conversion is not allowed (i.e., the input schema != output schema), but no explicit mapping is defined! The message does not have to be as detailed as the example above.

✏️ Write a validation check to check if the mapping is incomplete, i.e., there are fields in the input schema that do not have an associated value mapping!

✏️ Write a validation check to check if there are multiple mappings for the same field!

```
service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    then AnalyticsCompany.calculateAggregate {
        // Error: no value mapping for 'id'!
        // id <- studentId
        year <- year
        term <- term
        courseName <- courseName
        credits <- credits
        signature <- signature
        finalGrade <- finalGrade
        // Error: a mapping for 'finalGrade' already exists!
        finalGrade <- finalGrade
    }
    then QSWorldUniversity.recordAggregate
}
```

✏️ Create examples where your validation checks find warnings/errors!

📋 **CHECK:** You should be able to parse the provided example without errors. Demonstrate the validation using your examples.

### Task 4: Advanced Service Chain Data-flow Validation (3 points)

With the type-compatibility issue handled, the consent violation problem remains. In the below example, we can see that although Student did not give consent to AnalyticsCompany to handle their data, they have indirectly received it. Notice that even though `PseudonymizedStudentGrade.id` is not annotated as PII, its value is derived from one (studentId), which is a consent violation!

```
service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    then AnalyticsCompany.calculateAggregate {
        // Error: 'AnalyticsCompany.calculateAggregate' receives unconsented PII data through 'studentId'!
        id <- studentId
        year <- year
        term <- term
        courseName <- courseName
        credits <- credits
        signature <- signature
        finalGrade <- finalGrade
    }
    then QSWorldUniversity.recordAggregate
}
```

PII violations can be handled by pseudonymizing data inside a mapping using the `pseudonymize(identifier)` keyword.

```
service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    then AnalyticsCompany.calculateAggregate {
        id <- pseudonymize(studentId)
        year <- year
        term <- term
        courseName <- courseName
        credits <- credits
        signature <- signature
        finalGrade <- finalGrade
    }
    then QSWorldUniversity.recordAggregate
}
```

PII data is propagated through the system one by one through the steps. The propagation starts at the first step, initiated from the owned data set. If no mapping is specified (so the types are equivalent) between steps, the tracked PII fields stay the same. Otherwise, PII-ness is propagated to the fields specified on the left-hand side of the mappings. For example, 'id' becomes a PII data holder since it is on the left-hand side of 'studentId' in the mapping. If the right-hand side is surrounded by a `pseudonymize` keyword, the PII-ness is not propagated to the left-hand side.

When a Service receives any PII data, we must assume it returns it in its output as well. As an over-approximation, each of the PII fields of the output schema will be tracked as PII since we know nothing about the internal logic of the services.

A validation error should arise whenever a PII value reaches a Stakeholder (through a Service or Consume) that is not explicitly on the `gives consent to` list of the described Stakeholder.

✏️ Implement a validation check returning `error` markers at PII consent violations and extend the language with the `pseudonymize` keyword, which solves the error.

<details>
<summary>Hint 1</summary>
First step: calculate the stakeholders whose PII data the service chain can leak and those allowed to use it. Track the PII fields in a `Set`, whose initial values are the `PII` fields of the first step's output schema.
</details>

<details>
<summary>Hint 2</summary>
Second step: propagate the fields' PII-ness through the steps (and mappings). The use of `pseudonymize()` keyword or omitting the field on the right-hand sides of mappings stops the propagation.

You should create a dedicated function that calculates the PII fields based on the last PII fields and the current step.
</details>

<details>
<summary>Hint 3</summary>
Last step: if the PII fields set is not empty, and the current step uses an unconsented stakeholder, then create a validation error and return.
</details>

📋 **CHECK:** You should be able to parse the full model without errors.

📋 **CHECK:** Create 3 models showcasing the final suite of consent violation checks, and document your findings.

### Extra Task: VSCode Extension Package (3 IMSc points)

In this session, you used development-grade bundles of your application to run and debug them; however, this is not optimal in production. Additionally, users of the extension may not want to compile the extension themselves but install it from the [VSCode extension marketplace](https://code.visualstudio.com/docs/editor/extension-marketplace). [Publishing an extension](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) makes it available to any user with a compatible VSCode installation.

✏️ Bundle the VSCode extension into a `.vsix` file using the `vsce` tool created by Microsoft. Make sure to configure the tool correctly (e.g., which files to include?), and do not bundle development-grade artifacts!

> [!TIP]
> Look around in the `package.json` file for predefined scripts. You can also define your own bundling scripts as needed!

> [!CAUTION]
> Do not try to run the `web:build` script to build a production-grade bundle of the web application! Unfortunately, the current version does not work correctly due to a library loading error.

📋 **CHECK:** Install the resulting `.vsix` file into your host VSCode application, and try your models created before! Does it function as the development version?
