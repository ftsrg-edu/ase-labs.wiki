## Introduction

In the last laboratory session, we developed a rudimentary TypeScript application for the processing of students' grade data with Personally Identifying Information (PII) in a consent-aware data integration environment: namely, the average and pass-rate calculator components are given a data-set without PII data, because the students did not give them consent to use their personal information.

In this laboratory session, we will create a domain-specific language to 1) describe the data, stakeholders, and service chains **without implementation detail**; and 2) implement **automated compliance checks** to ensure the stakeholders' **consents are respected**.

The expected learning outcomes of this session are the following.

 - 🎯 You should have sufficient skill to define grammar with custom scoping logic.
 - 🎯 You should be able to create compliance validation checks.
 - 🎯 You should have a grasp on how to create basic language support using web technologies.

### Notation

We try to annotate parts of the guide using the following notation:

ℹ️ Needed information about the exercise.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 You should check something and write down your experience.

🔍 You shoud do some research to continue.

⚠️ Alert, you should be careful!

🆘 What to do if something goes wrong.

### Suggested Reading

 - **Related practice materials**: [Practice 4 - Textual editors](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-4-%E2%80%90-Textual-editors)
 - **Langium docs**: https://langium.org/docs/
   - [Grammar specification](https://langium.org/docs/learn/workflow/write_grammar/)
   - [Resolve cross-references](https://langium.org/docs/learn/workflow/resolve_cross_references/)
   - [Create validations](https://langium.org/docs/learn/workflow/create_validations/)
   - [General Reference](https://langium.org/docs/reference/)
   - [Recipes](https://langium.org/docs/recipes/)
 - **VSCode Documentation:** https://code.visualstudio.com/docs
   - [Debugging](https://code.visualstudio.com/docs/editor/debugging)

## Starter Project

ℹ️ Langium provides a project generator using the [Yeoman generator](https://www.npmjs.com/package/yeoman-generator), however, it uses outdated and vulnerable packages, which are not recommended to use today. To save time, we have put together a starter project with all the required scaffolding already in place and up-to-date, so you don't have to. **You can find the starter project at the [`lab-2`](https://github.com/ftsrg-edu/ase-labs/tree/lab-2) branch of this repository.**

ℹ️ We are using Langium to define the grammar and generate the necessary infrastructure to run our language server. We have defined three entrypoints for specific platforms: 1) a CLI application that validates the `.dataspace` files and writes out the result; 2) a VS Code extension to develop `.dataspace` models; and 3) a web application showcasing the browser support.

### Project Structure

ℹ️ The structure of the project is outlined in the following. Relevant files, which you will need to edit, are marked with `*`.

```plaintext
data-space-editor/
├─ .vscode/                               # VSCode configuration files
├─ dist/                                  # JS code compiled by esbuild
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

ℹ️ **data-space.langium (*)**: The grammar of the data-space language lives here. It contains an initial grammar for the definition of basic, flat schemas.

ℹ️ **data-space-validator.ts (*)**: All of the validation checks are implemented here. There are some predefined validation checks to start from.

ℹ️ **data-space-scope-provider.ts (*)**: By default references are resolved using the FQN of the elements. However, there are some cases, when we want to resolve to specific parts of the model based on semantic data. The skeleton of the scope providing logic is prepared for you here.

💡 If you are interested, feel free to look around in the code-base, and figure out how the LSP is set up to run accross the 3 platforms.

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

ℹ️ We are running the same *Type Checker* and *Linter* steps as before, but now our bundling is performed for the *cli* and *VSCode* environments by *esbuild* and for the *web* by *vite*. All of the build scripts are defined inside the *package.json* file, e.g., `build` or `check`.

## Task 1: Familiarizing Yourself (2 points)

ℹ️ As first task, let's familiarize yourself with the build and development environment! The starter project contains some *launch* configurations that can be used to run and debug the VSCode extension.

✏️ First, let's initialize the project by executing `npm install` then `npm run build`. Next, open the `Run and Debug` view (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>), and choose the `Run Extension (without LSP debug)` launch configuration!

ℹ️ This launch configuration starts a new VSCode instance, called the **extension host**, with our `data-space-editor` extension installed.

⚠️ Your host VSCode may complain that the launch takes longer than usual. Be patient, the build should complete, and the extension host will eventually start.

ℹ️ The first time your extension host is started it will show an empty workspace. Due to the way how VSCode extensions are created, the extension itself is not started until a `.dataspace` file is found. 

✏️ To start our extension, open a new folder in the extension host, and then create a new `students.dataspace` file inside. Paste the following code inside your newly created file:

```
schema dataType
schema StudentData {
    age: number
    age: number
    @PPI Id: string
}
schema StudentData
```

📋 Check: the file should be syntax hightlighted, and the editor should give you content assist. Do you notice anything strange? What are the yellow/red markers? What section of the code causes them?

---

✏️ Now, that we have a working extension host, we can try to debug our code! To do so, open the `Run and Debug` view (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>), and choose the `Run Extension (LSP debug) + Attach to Language Server` launch configuration!

ℹ️ This launch configuration starts an extension host with our `data-space-editor` extension installed, and attaches a debugger to it. It also configures the LSP server to run in debug mode, and starts a second **attach** task, which connects to the LSP server itself. 

⚠️ Please, make sure to have a `.dataspace` file in the workspace before running the debugger launch configurations! Some synchronization is needed between the extension, lsp, and the two debuggers. Since the LSP server will wait for a debugger, it will only start after someone attaches to it (even though the extension is already running). However, the extension only activates if there is a `.dataspace` file present in the workspace, otherwise the LSP server is not started. Altough the LSP debugger is configured with a 2 minute timeout window, there is a possibility it timeouts before the LSP server is started, deadlocking the language service. 

🆘 To fix, stop the started processes, create a `.dataspace` file using the previous launch configuration, and retry this one.

📋 If everything worked correctly, VSCode should break at the first character of the `is.js` file. Resume execution to start the language services.

✏️ Next, place a break point in the `data-space-validator.ts#validateCapitalizedSchemas()` function, and edit your `.dataspace` file.

📋 If done correctly, VSCode should break at the set breakpoint. Try out the debugger, write down your experiences!

⚠️ Due to a limitation in VSCode, compound launch configurations do not stop as one. As a result, if you stop the extension host, the remote debugger will still run, and this prevents you from starting a new extension host with <kbd>F5</kbd>. To fix it, make sure to always stop it manually.

---

ℹ️ The CLI and Web components serve as examples of how to use the technology in different contexts. In the next laboratory sessions, the CLI component will be used to generate code, however, in the current one we will use it to validate `.dataspace` files.

✏️ To do so, run it using the familiar `node dist/cli/main.cjs validate path/to/your/file.dataspace` command. Try it with some deliberately incorrect files (syntacically, semantically).

📋 Document your results! Try it with syntacical and semantical errors. Make sure to store your example models as well!

💡 Optionally, you can also try out the web editor, by starting a development server using the `npm run web:dev` command, and navigating to the specified url. Make sure to stop the server once done, as it consumes a lot of resources!

## Task 2: Stakeholder Specification (3 points)

ℹ️ The Schema language allows you to define data in a *flat record* form: instead of hierarchical data with composite schema definitions, each datapoint can be considered a record of that data, containing all the necessary information to peace it back together. This way, the data can be streamed in real time through the service chain, but it also simplifies the language for the purposes of this laboratory session.

ℹ️ Here is the StudentData in record form, introduced in the previous laboratory session. You can use basic built-in types, and can annotate *PPI* fields with `@PPI`.

```
schema StudentData {
    @PPI name: string
    @PPI id: string
    age: number
}
```

ℹ️ Stakeholders are people or agancies, that can *own*, be a *subject of*, *provide services* to process, or *consume* data sets. If a stakeholder is a *subject of* another stakeholder's data, it may give *constent to* specific stakeholders to access their personal information. Consent is explicit: not giving consent means the given stakeholder **MUST NOT** gain access PPI data!

```
stakeholder University {
    owns dataset studentData : StudentData
}
stakeholder Student {
    subject of University.studentData {
        gives consent to Moodle
    }
}
stakeholder Moodle // can receive University.studentData with PPI data
stakeholder AnalyticsCompany // must not receive UniversityDataBank.studentData with PPI data
stakeholder QSWorldUniversity // must not receive UniversityDataBank.studentData with PPI data
```

ℹ️ In Langium, references are resolved by the **Scope Provider**. The default scope provider implementation resolves to the *fully qualified names* available in the model. This works well enough by default, however, there are cases when we want to calculate the scope based on language *semantics*. For example, `BME.studentData` does not resolve by default, because there is no element with that FQN, but we know, that after the dot we have access to the properties of `BME`. To fix this, we can extend `data-space-scope-provider.ts` to return the the data sets contained in the references stakeholder in the scope, so Langium can find and link the elements.

✏️ Extend `data-space.langium` with Stakeholders using the example provided. For now, just implement the `owns dataset ...` and `subject of ...` parts.

🔍 If stuck, you should consult the Langium reference and examples documentation.

📋 You should be able to parse the example model. Try to play with the editor. Does it function like you expected?

<details>
<summary>Hint for the Grammar</summary>

```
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
</details>

<details>
<summary>Hint for the Scope Provider</summary>

```typescript
// if the reference's name is 'dataSet', and the container is a 'SubjectOfRelation'
if (context.property === 'dataSet' && isSubjectOfRelation(context.container)) {
    const subjectOfRelation = context.container;
    // 'stakeholder' is a reference, thus '.ref' holds the actual value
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
</details>

---

ℹ️ Stakeholders may also *provide services* and *consume datasets*. Services take incoming *records* and return other *records*, both specified in terms of Schema definitions.

```
schema StudentGrade {
    @PPI name: string
    @PPI id: string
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
    // can receive University.studentData with PPI data
    provides service grade: StudentData -> StudentGrade
}
stakeholder AnalyticsCompany {
    // must not receive University.studentData with PPI data
    provides service aggregate: PseudonymizedStudentGrade -> StudentAggregate
}
stakeholder QSWorldUniversity {
    // must not receive University.studentData with PPI data
    consumes dataset record: StudentAggregate
}
```

✏️ Extend the language with `provies service` and `consumes dataset` elements.

📋 You should be able to parse the extended example model.

---

ℹ️ Validation rules provide a mechanism to automatically evaluate the compliance of the model to certain well-formedness rules. There are some example validation checks in `data-space-validator.ts`.

✏️ Extend `data-space-validator.ts` with checks that give `error` markers when defining duplicate services and consumes, and define checks that give *warning* markers if services' or consumes' name starts with a capitalized letter.

📋 Create models that trigger specific validation checks. Try them with the extension and the CLI validator components. Document your models and your findings.

## Task 3: Service Chain Specification (5 points)

✏️ Extend with service chain definition (language + grammar)

✏️ Implement validation rules checking the compliant passing of PPI data.

📋 Check your implementation. Create models

## Extra Task: VSCode Extension Package (3 IMSc points)

✏️ Bundle the VSCode extension in a `.vsix` file, and install it directly to your VSCode. Try it out.
