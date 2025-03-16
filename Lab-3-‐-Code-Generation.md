## Introduction

Continuing on the LSP and IDE developed in the last laboratory session, you will implement the `.dataspace` to `.ts` code generator components in this session to realize the modeled service chains.

The expected learning outcomes of this session are the following.

 - 🎯 You should have sufficient skill to extend partially implemented code generator components.
 - 🎯 You should have sufficient skill to extend the code generator component with new features.

### Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

### Suggested Reading

 - **Related practice material**: [Practice 6 ‐ Code Generation](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-6-%E2%80%90-Code-Generation)

## Starter Project

Since the last session, we have extended the starter project with a slightly modified final version of the LSP server (grammar and validation), as well as a new `generate` command in the Cli application.

We have also added an example project called `dataspace-example` inside the root directory, which serves as an example for using the code generation capabilities.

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

✏️ To start the extension, open a new folder in the extension host and create a new `students.dataspace` file. Paste the running example inside the file.

```
schema StudentData {
    @PII name: string
    @PII studentId: string
    age: number
}
schema StudentGrade {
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
}

stakeholder University {
    owns dataset students: StudentData
}
stakeholder Student {
    subject of University.students {
        gives consent to Moodle
    }
}
stakeholder Moodle {
    provides service calculateGrades: StudentData -> StudentGrade
}
stakeholder AnalyticsCompany {
    provides service calculateAggregate: PseudonymizedStudentGrade -> StudentAggregate
}
stakeholder QSWorldUniversity {
    consumes dataset recordAggregate: StudentAggregate
}

service chain CollectUniversityRankingData {
    first University.students
    then Moodle.calculateGrades
    then AnalyticsCompany.calculateAggregate {
        id <- pseudonymize(studentId)
    }
    then QSWorldUniversity.recordAggregate
}
```

📋 **CHECK:** The file should be syntax highlighted, and the editor should give you content assist.

Notice that the value mapping is slightly modified: in this version, implicit value mappings (same name on the left and right sides) are not needed to be specified.

---

For this session, we added a new launch configuration called `Run Generator`. It builds the project, and then executes the Cli application with the `generator --configuration dataspace-example/data-space-config.json`. By default, if no `--configuration` flag is specified, the generator looks for a `data-space-config.json` file in the directory where it is executed. However, it can be overwritten in the Cli options.

The `data-space-config.json` file configures the input `.dataspace` model, what files the application will generate, and where they will be placed. The initial version specifies `students.dataspace` and `gen` as the model and output directories, both relative from the location of the configuration file.

✏️ Run the generator from your VSCode instance using the `Run Generator` launch configuration!

📋 **CHECK:** Some initial files should be generated into the `dataspace-example/gen` directory.

The generated files should consist of the following.

```plaintext
dataspace-example/gen
├─ base-client.ts           # Contains the BaseClient class, which all *Client implementations will extend.
├─ base-server.ts           # Contains the BaseServer class, which all *Server implementations will extend.
├─ base-service-chain.ts    # Contains the BaseServiceChain class, which all service chain implementations will extend.
├─ clients.ts               # Contains all *Client implementations generated from the model.
├─ schemas.ts               # Contains all Schema definitions generated from the model.
├─ servers.ts               # Contains all *Server implementations generated from the model.
├─ service-chains.ts        # Contains all service chain implementations generated from the model.
└─ stakeholders.ts          # Contains an interface for each *Client implementation.
```

 - The `base-*.ts` files have already been implemented, so you do not need to edit them. However, the generated files will use them, so you should familiarize yourself with them.
 - The `stakeholders.ts` and `schemas.ts` files are fully generated; their generators do not need to be implemented.
 - The `clients.ts` and `servers.ts` files are partially generated; you will need to extend their generators.
 - Finally, `service-chains.ts` is almost empty; you will need to implement the generator mostly yourself.

✏️ To familiarize yourself with the generation process, place a breakpoint at the first line of the `generate.ts#generateAction` function, and step through the generation process.

### Task 1: Client Generator (2 points)

To generate the files, in contrast with the template engines used in the practice sessions, we will use JavaScript's [string interpolation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#string_interpolation), extended with some [Tag functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates) created to simplify the process of well-formatted code.

The two tag functions used are the following. 

```typescript
expandToNode`
    this is some inner string, ${this is typescript code}
    multiline string is also supported.
`
```

The `expandToNode` tag function takes the template literal specified between the '`' (backtick) characters and returns a `GeneratorNode` out of it. This node encodes the internal indentation information, which allows this literal to be indented consistently.

```typescript
joinToNode(stakeholder.dataSets, mapDataSetToMethod, { appendNewLineIfNotEmpty: true })
```

The `joinToNode` function takes a collection, a mapping function, and some options as arguments. For each element in the collection, the mapping function will be called. The options can specify how to `stringify` the resulting `GeneratorNode`, e.g., appending new lines or inserting separators. 

Of course both functions can compose each other as needed.

---

Client implementation classes should implement the relevant `Stakeholder` class by forwarding the call to some server implementation using an HTTP server. Since most of the logic is repeated, a `BaseClient` class has been implemented, which implements the `getMethod` and `postMethod` functions.

✏️ Extend the `generate-client.ts` file at the `// TODO: ` comments according to the following reference `clients.ts` output file.

```typescript
/* eslint-disable */
import { BaseClient } from './base-client.js';

import * as schemas from './schemas.js';
import * as stakeholders from './stakeholders.js';

export class UniversityClient extends BaseClient implements stakeholders.University {
    students(): Promise<schemas.StudentData[]> {
        return this.getMethod('students');
    }
}
export class StudentClient extends BaseClient implements stakeholders.Student {
}
export class MoodleClient extends BaseClient implements stakeholders.Moodle {
    calculateGrades(input: schemas.StudentData[]): Promise<schemas.StudentGrade[]> {
        return this.postMethod('calculateGrades', input);
    }
}
export class AnalyticsCompanyClient extends BaseClient implements stakeholders.AnalyticsCompany {
    calculateAggregate(input: schemas.PseudonymizedStudentGrade[]): Promise<schemas.StudentAggregate[]> {
        return this.postMethod('calculateAggregate', input);
    }
}
export class QSWorldUniversityClient extends BaseClient implements stakeholders.QSWorldUniversity {
    recordAggregate(input: schemas.StudentAggregate[]): Promise<void> {
        return this.postMethod('recordAggregate', input);
    }
}
```

Data sets are implemented using `GET` HTTP method, while services and consumes are implemented using `POST`. Make sure to use the proper input and output types.

📋 **CHECK:** Rerun the generator. The generated `clients.ts` file should be similar to the provided reference.

### Task 2: Server Generator (3 points)

Server implementation classes should implement the routes used by the Client classes. Similarly to the `BaseClient` class, a `BaseServer` class is implemented that abstracts away the configuration of the HTTP server.

The base class has a `registerEndpoints(app: Express): void` function, which should be implemented by child classes to register their own routes.

Since the Server will serve the actual implementation to the Clients, they specify a `logic` field with the associated Stakeholder interface, in order to allow the customization of the actual logic without user modification inside the `generate-servers.ts` file.

✏️ Extend the `generate-server.ts` file at the `// TODO: implement mapStakeholderToClass!` line to generate server implementations compatible with the Client classes. Make sure to forward each call to the `logic` instance's appropriate function!

📋 **CHECK:** Rerun the generator. The generated `server.ts` file should implement all endpoints, and be compatible with the generated client classes!

### Task 3: Service Chain Generator (4 points)

```typescript
/* eslint-disable */
import { BaseServiceChain } from './base-service-chain.js';

import * as schemas from './schemas.js';
import * as stakeholders from './stakeholders.js';

export class CollectUniversityRankingData extends BaseServiceChain {
    constructor(
        private readonly university: stakeholders.University,
        private readonly moodle: stakeholders.Moodle,
        private readonly analyticsCompany: stakeholders.AnalyticsCompany,
        private readonly qSWorldUniversity: stakeholders.QSWorldUniversity
    ) {
        super();
    }

    async execute() {
        const data0 = await this.step0();
        const data1 = await this.step1(data0);
        const data2 = await this.step2(data1);
        await this.step3(data2);
    }

    private async step0(): Promise<schemas.StudentData[]> {
        return await this.university.students();
    }
    private async step1(data: schemas.StudentData[]): Promise<schemas.StudentGrade[]> {
        const mapped = data;

        return await this.moodle.calculateGrades(mapped);
    }
    private async step2(data: schemas.StudentGrade[]): Promise<schemas.StudentAggregate[]> {
        const mapped = data.map(({ 
            studentId, 
            ...rest 
        }) => ({
            ...rest,
            id: this.pseudonymize(studentId)
        }));

        return await this.analyticsCompany.calculateAggregate(mapped);
    }
    private async step3(data: schemas.StudentAggregate[]): Promise<void> {
        const mapped = data;

        return await this.qSWorldUniversity.recordAggregate(mapped);
    }
}
```

### Task 4: Logic Implementation (1 points)

```json
{
    "modelPath": "students.dataspace",
    "genPath": "gen",
    "stubs": {
        "srcPath": "src",
        "serverRunnerStubs": {
            "Moodle": {
                "defaultPort": 3001
            },
            "University": {
                "defaultPort": 3002
            },
            "AnalyticsCompany": {
                "defaultPort": 3003
            },
            "QSWorldUniversity": {
                "defaultPort": 3004
            }
        },
        "serviceChainStubs": {
            "CollectUniversityRankingData": {
                "clients": {
                    "Moodle": {
                        "defaultUrl": "http://localhost:3001"
                    },
                    "University": {
                        "defaultUrl": "http://localhost:3002"
                    },
                    "AnalyticsCompany": {
                        "defaultUrl": "http://localhost:3003"
                    },
                    "QSWorldUniversity": {
                        "defaultUrl": "http://localhost:3004"
                    }
                }
            }
        }
    }
}
```

## Extra Task: OpenAPI Generator (3 IMSc points)
