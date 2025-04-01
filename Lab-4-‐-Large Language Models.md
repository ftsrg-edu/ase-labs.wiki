## Introduction

Continuing on the LSP and IDE developed development, you will implement LLM-based intelligent editing services for the `.dataspace` language.
First, we will create a chat application that can answer questions about dataspce models and help modifying them.
Later, we will create a workflow that leverages multiple LLMs to turn the BME rules for Student Feedback on Teaching (OHV) into a dataspace model.

The expected learning outcomes of this session are the following.

 - 🎯 You should have sufficient skill to implement a chat application that combines LLMs with classical source code intelligence services (validation).
 - 🎯 You should have sufficient skill to build and orchestrate LLM workflows with data extraction and structured output.

### Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

### Suggested Reading

 - **Related practice material**: [Practice 5 ‐ LLMs](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-5-‐-LLMs)

## Starter Project

You may find the started project in the [`lab-4`](https://github.com/ftsrg-edu/ase-labs/tree/lab-4) branch of lab repository.

## Tasks

### Task 0: Project Onboarding (0 points)

For this session, we added 3 new commands to the dataspace CLI application: `chat`, `extract`, and `generate`. You may find the implementation of these commands in the `src/cli/ai` directory.

✏️ Install the dependencies of the project with `npm install`.

💡 Large Language Models (LLMs) provide REST-based APIs to access them programmatically and generate chat responses. In contrast with the browser-based LLM chat interfaces, this lets us integrate them with other tools and build intelligent workflows and agents. However, each API call is usually billed according to the number of input (prompt) and output (response) [tokens](https://tiktokenizer.vercel.app/). As a rule of thumb, a token is about 0.75 English words.

In this lab, we will use [OpenRouter](https://openrouter.ai/) to access LLM APIs. OpenRouter is a proxy service that lets us access LLMs from multiple vendors (e.g., OpenAI, Anthropic, Google, DeepSeek) and apply billing controls.

To access the API (and let OpenRouter bill our usage), you will need an **API key**.

> [!WARNING]
> The API key allows initiating requests that cost actual money. Always handle the API key securely and never expose it (e.g., by commiting it to GitHub). **If your API key gets compromised, revoke it and generate a new one immediately.**

✏️ Open the [course page on Moodle](https://edu.vik.bme.hu/course/section.php?id=206159) and generate a new API key for yourself. Then save the API key into an environmental variable in your terminal.

You can set an environmental variable in Linux-like environments (including MacOS, WSL, and Git Bash) as follows:

```bash
export OPENAI_API_KEY=<your api key here>
```

You can set an environmental variable in PowerShell as follows:

```powershell
$Env:OPENAI_API_KEY=<your api key here>
```

You can set an environmental variable in `cmd.exe` as follows:

```cmd
set OPENAI_API_KEY=<your api key here>
```

> [!WARNING]
> The API key will not be shown again, so make sure that you have set the environmental variable. You will have to run any commands that access LLM API is the same terminal where you have set the variable.

💡 Per-token pricing of most LLM providers is in the $0.2-$20 per 1 million token range. As we will process much less than 1 million tokens, the API key with a $1 limit should be sufficient for completing the exercises in this lab.

✏️ Build the application with `npm run build`, that start the chat application with `node dist/cli/cli.js chat dataspace-example/students.dataspace`.

📋 **CHECK:** The application should display an LLM-generated summary of the `dataspace-example/students.dataspace` model.

Use `/exit` to exit the application.

### Task 1: Chat Application (5 points)

In this task, we will create a chat application that lets you chat with and modify dataspace models. You can find a skeleton implementation of the chat application in the `src/cli/ai/chat.ts` file.

🔍 Open the `src/cli/ai/chat.ts` file and study how it communicates with the LLM using the [`openai`](https://www.npmjs.com/package/openai) client package.

The interaction with the LLM is based on 3 main types of messages:

* `system` messages give general instruction to the LLM about how to behave. They can be simple for general-purpose assistants (e.g., _You are a helpful assistant._), or detailed for specialized agents. Usually, only a single `system` prompt is provided, and it is the first message in the input context.
* `user` messages are inputs from the user. More than one `user` message may appear in the input context to let the LLM access the whole chat history.
* `assistant` messages are the responses from the LLM. You can also add `assistant` messages to the input context as part of the chat history. The output of the LLM is always a single `assistant` message.

Certain LLMs may support other message types, for example, to enable [tool calling](https://platform.openai.com/docs/guides/function-calling?api-mode=chat).

✏️ Complete the system prompt in `src/cli/ai/system-prompt.txt` by describing the rest of the data space language.

> [!TIP]
> To avoid cross-contamination of information between the system prompt and the user input, it is helpful to use a _different_ example than the `dataspace-example/students.dataspace` model. For example, you can use the following example from the medical domain to illustrate dataspace concepts to the LLM:

```
schema MedicalRecord {
    @PII patientId: string
    age: number
    deceased: boolean
}

stakeholder Hospital {
    owns dataset patients: PatientData
}

stakeholder Patient {
    subject of Hospital.patients {
        gives consent to ResearchInstitute
    }
}

stakeholder ResearchInstitute {
    provides service generateStats: PatientData -> MedicalRecord
}

stakeholder PublicHealthAgency {
    consumes dataset healthReports: PublicHealthStats
}

service chain GenerateEpidemiologicalReport {
    first Hospital.patients
    then ResearchInstitute.generateStats
    then PublicHealthAgency.healthReports {
        patientId <- pseudonymize(patientId)
        patientAge <- age
        deceased <- deceased
    }
}
```

✏️ Implement the rest of the conversation loop in `src/cli/ai/chat.ts`. You should pass the user input to the LLM and print its answer.

> [!TIP]
> Do not forget to record the user input and the LLM output in the `messages` array so that new questions have access to previous questions and answers as part of the context.

📋 **CHECK:** Run the chat application on the `dataspace-example/students.dataspace` model. Ask some simple questions (e.g., _Who has access to private student information?_), and save the transcript into your repository.

Now we will integrate the Langium-based validation for the dataspace language with the chat application. This significantly extends the capabilities of the chat application compared to the LLM alone: by running the validator, we can make sure that code generated by the LLM is syntactically and semantically valid.

✏️ Modify the second part of the prompt (beginning with _In the following, the user will ask a series of questions._) so that the LLM repeats the full, modified code between `<code>` and `</code>` tags when the user asks for a code modification.

> [!TIP]
> It is useful to also specify that the LLM should omit any other formatting (such as Markdown tags) inside the generated code.

💡 The two approaches for generating code modification with LLMs are repeating the full, modified code (as in our exercise), or generating patches in the [unified diff](https://en.wikipedia.org/wiki/Diff#Unified_format) format. While repeating the code may introduce unwanted changes in other parts (such as omitting some code), applying and LLM-generated diff is challenging, because most LLM-generated patches are invalid and require a degree of fuzzy parsing and matching.

✏️ Write a helper function (e.g., `getCode(content: string): string | undefined`) to extract the generated code from the LLM response.

✏️ If the LLM response contains generated code, run Langium validator on it. Print the validation errors, if any, to the console.

You can instantiate the Langium services on your `code` as follows:

```typescript
import { LangiumDocument, URI } from 'langium';
import { NodeFileSystem } from 'langium/node';

import { Model } from '../../../gen/language/generated/ast.js';
import { createDataSpaceServices } from '../../language/data-space-module.js';
```

```typescript
// Example code to extract `errorDiagnostics` from `code`.
const services = createDataSpaceServices(NodeFileSystem).DataSpace;
const document = services.shared.workspace.LangiumDocuments.createDocument(
    // We must provide an URI for the Langium document.
    // Since this document is not saved to the file system, we provide a fake URI.
    URI.parse('synthetic://model.dataspace'),
    code,
) as LangiumDocument<Model>;
await services.shared.workspace.DocumentBuilder.build([document], { validation: true });
const errorDiagnostics = document.diagnostics?.filter(e => e.severity === 1) ?? [];
```

✏️ Whenever the users enters `/fix` into the chat, send a prompt instructing the LLM to fix the errors in the model.

> [!TIP]
> Look at how the `/exit` command is implementation. Note that the generated fix also contains code, which should be validated.

📋 **CHECK:** Run the chat application on the `dataspace-example/students.dataspace` model. Ask for a simple modification (e.g., _Create a new schema for student data aggregation that also includes an AI score?_). Ask for fixes with `/fix` until you get a valid model. Save the transcript into your repository.

### Code generation workflow

More complex LLM-based tools can be created by _LLM orchestration,_ where multiple LLMs and multiple LLM calls and combined with other tools (such as validator). There are [two main approaches](https://www.anthropic.com/engineering/building-effective-agents) for orchestration:

* **Workflows** are chains of pre-determined calls to LLMs.
* **Agents** use the LLM itself to drive the execution by prompting it to return the next step to be executed.

Agents can solve more complex tasks, but can be brittle, because they rely on the LLM for step execution order.

In the following we will create a workflow for generating dataspace models from textual specifications. The following diagram illustrates the workflow.


```mermaid
graph TD
    A[PDF Extraction] --> B
    
    subgraph Reasoning_LLM[Reasoning LLM]
        B[Specification Summarization]
    end
    
    subgraph Coding_LLM[Coding LLM]
        C[Schema Generation]
        D[Stakeholder Generation]
        E[Service Chain Generation]
        F[Mapping Generation]
    end
    
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G[Generated Code]
```

We will extract the specification from PDF files.
Then, we will use a reasoning LLM models with a large context window and powerful inference capabilities to summarize the specifaction.
The summary will serve as input for a cheaper and faster coding LLM that generates the different parts of the dataspace model.

We split the reasoning and coding parts of the workflow into two separate commands so that you do not have to wait for the reasoning LLM every time 

### Task 2: Specification summarization (2 points)

### Task 3: Code generation with structured output (3 points)

### Extra task: Agent orchestration (3 IMSc points)
