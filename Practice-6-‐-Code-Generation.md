The goal of this laboratory session is to gain practical experience with code generators.

## 🎯 Learning Outcomes

By the end of this session, you will be able to:

- Understand the differences between generated and infrastructure code
- Understand code generation processes
- Understand the Jinja templating language

## Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

## Supplementary Materials

 - https://jinja.palletsprojects.com/en/stable/templates/
 - https://github.com/HubSpot/jinjava

## Running example

In the lab session, we will use the same running example as in the previous ones; the example DFD specification of the Document Similarity Estimation algorithm is visible below.

![Data-flow Diagram of the Document Similarity Estimation](https://raw.githubusercontent.com/wiki/FTSRG-CSI/csi-lecture-notes/code-generation/DFD.png)

A DFD (Workflow) consists of the following elements:
* *Workers* transform inputs to output. For example, the Tokenize process transforms Strings to Lists of Strings. It is important to note that a Worker type may have multiple instances in a diagram, for example there are two ```Tokenizer``` node instances in the process.
* Each node may have one or more unique **input pin**s, which consume input values of a specific type. For example, the Scalar Product node has two input pins "1" and "2", each accepting Vectors. 
* The input pins and the outputs are connected by dedicated **channels**, which forward the output of a node to the input of another node. The output of a node can be used by multiple input pins, in this case each input pin gets the output. For example, the shingles of a document are processed by two different Scalar product nodes.

In this lab session, we will create a code generator capable of constructing a DFD Workflow Java implementation from the Workflow model.

## Task 0 - Preparations

Pull practice 6 materials. You don't need to push your changes in this lab since we are not focusing on CI/CD.

```bash
git clone https://github.com/ftsrg-edu/ase-labs.git
cd ase-labs
git switch practice-6
```

Open the project in IntelliJ IDEA.

📋 **CHECK:** You should see the opened and initialized Gradle project.

## Task 1 - Why generate code?

The build task fails since unit tests in the Similarity module are failing. The problem is somewhere in the `SimilarityWorkflow` class. Find and fix the copy-paste error!

📋 **CHECK:** Check that the Build task executes correctly. List some reasons to use code generators, problems that they can solve.

Such mistakes are prevalent in code full of important but repetitive patterns. This motivates us to instead of writing such code generate some or all of it. What kinds of code generators do you know? List a few!

Code generation also comes with other benefits: the domain model is simpler to create, it can be validated and optimized, and multiple generators can be implemented for the same model.

## Task 2 - Simple model generation

The code generation infrastructure has already been prepared for you in the `Similarity` module.

### Code generation infrastructure

Code generation usually comes with a lot of infrastructure needed for parsing the domain model, generating code, and integrating the whole process into the build process. In this lab session, we will use Jinja2 (see supplementary materials).

The `build.gradle.kts` file contains a new `generateSimilarityWorkflow` task that executes a JinJava code that uses Jinja2 to generate the files. It first loads the model file, adds some additional computed values to it, and then forwards it to the Jinja2 template engine.

In this task you only have to write the Jinja2 template file: `src/main/jinja/workflow.java.j2`.

### Domain model

The Domain model is defined as a Langium grammar. The grammar and the Similarity workflow model can be found here:
[Langium Workflow DSL](https://langium.org/playground?grammar=OYJwhgthYgBAEgUwDbIPYHU0mQEwFD6IB2ALiAJ6xYgDWAZugO4Bc%2BsHsA5E9g811jFIiALwBJACKwAFFzntOSgA4wRpRCADOsANSjYABTUREGuHIA0g1eFPmd%2BoybOaAlACpu1gPyKOXG6BPtwA3lz%2BSrKRUZy8dJqOBjS0mjGxsAA%2BsADGABZgxMQoSbAAwgVFKOmx2QCWxIbYpKXijc01sJ6daACupE0gpLAGAPL9g6SRXAC%2BEQDchMZ2riBsSsKmEtJcLIKkFMpiUviL%2BCma65w8fJqCm8c7e7AHR9uy3HKwnTDAvaZkUoAbWW6k0AF1ZFxrLBfv8SC09AYQS5zODPN4uH4lIFBG4-GcKoVisgrhx6CA0BALiBRECaZCuAA6QRcPqkZT9VkAWgAfPtMLdafShYyWS80JNtqdCG1JmTuA1BPFUsKGdxxcpmtKzuMBs0FWyubAVZo6ermaz2ZzSAtCOYIA0wMhYFIWLAAPRAgD6YG5AC8AILcgBa4KBAB0mN7wR4PWc8nVcLgSC9NI7hC6MABld0eiNaXTx-CJ5Oph1Ol0AWQAMt6yqMq1WAKIAOQAKnmI-mPJGtBHs7GfBGPN3i6WU8Q0yAM87YNm6w2m23O57u92gQA9CPECMgWPFoA&content=O4ewTg1gZgNiwAIDKBLAtimBDMKAuAngBQDmYWAdgK7a6EBcCARiCDAKaUA0CAzigC92jFBTwBKBAG8AsACgEihKIR4QEdhUHswAQQB0ogA5U88%2BUoShIO1es3a9CRgBV7WoWFLlqtfAXELJTUNDx0DEFMTPAQAWgA%2BPgALURIOPUMKaKDFaw0wZNT03WdkFIo0nSJ%2BIUC5HOUKO1DHACFM7PqFJTzbEIdPVtK3Fs9vShocfzrLfrCwdsi8aLjE3nLKhY7TBt6C9aKdIcYkDfTq7TqGg4ri-SWVhIQAN3YAYzU9Ayxrs-D7qKmVYvd6fXQGJi-Q4ZB5Ap6vD7gXTtH5dSw3TaLQExeGgpHtSHdRQY9JY5ZwxIIz6tFFQ25HAHknGUvELAnmIlWcD5EGIr6lABqrIAsjQ8CgjDAUDpdtzbFT8YKRWKJVKZZy9rzqccEEK%2BaKYOLJdKwBzLAqvozHok3iB%2BBR2PosKjzazkVaKQhbfbHVhCa6%2BTSPcyvXbRI6mITZTYCt7w6UAMJhh2oDB%2BQhmpRLUM%2B4PyAC%2B8iAA)

### Workflow template

We will use the existing SimilarityWorkflow class to write the workflow template.
The first step is to identify the repeating patterns. This has already been documented in the SimilarityWorkflow.java file.

 - Write into the template file the common lines
   ```Java
    package hu.bme.mit.ase.shingler.similarity;
    
    import hu.bme.mit.ase.shingler.workflow.impl.*;
    import hu.bme.mit.ase.shingler.workflow.lib.*;
    
    public class NAMEWorkflow extends Workflow<OUTPINTYPE> {
    
        // Input pin declarations
        // ...
    
        // Parameter declarations
        // ...
    
        @Override
        protected void initialize() {
            // Worker declarations
            // ...
    
            // Adding all workers
            // ...
    
            // Set output pin
            // ...
    
            // Input pin channel declarations
            // ...
    
            // Channel declarations
            // ...
    
            // Add input pin channels
            // ...
    
            // Add channels
            // ...
        }
    
    }
   ```
 - Add Workflow name: `public class {{ name }}Workflow`
 - Add Workflow type: `extends Workflow<{{ outPin.type }}>`
 - Add input pin declarations
   ```Jinja2
   // Input pin declarations
   {%- for in_pin in inPins %}
   public final Pin<{{ in_pin.type }}> {{ in_pin.name }} = new Pin<>();
   {%- endfor %}
   ```
 - Add output pin setting: `setOutputPin({{ outPin.worker }}.outputPin);`
 - Add parameter related code:
    ```Jinja2
    // Parameter declarations
    {%- for param in parameters %}
    private final {{ param.type }} {{ param.name }};
    {%- endfor %}

    public {{ name }}Workflow({% for param in parameters %}{{ param.type }} {{ param.name }}{% if not loop.last %}, {% endif %}{% endfor %}) {
        {%- for param in parameters %}
        this.{{ param.name }} = {{ param.name }};
        {%- endfor %}
    }
    ```
 - Add Worker declarations and additions
    ```Jinja2
    {%- for worker in workers %}
    var {{ worker.name }} = new {{ worker.type }}Worker(
            {%- if worker.arguments is defined -%}
            {%- for argument in worker.arguments -%}
            {{ argument }}
            {%- if not loop.last -%}, {% endif -%}
            {%- endfor -%}
            {%- endif -%}
    );
    {%- endfor %}
    {% for worker in workers %}
    addWorker({{ worker.name }});
    {%- endfor %}
    ```
 - Add macros for the repeating parts. The channels of the input pins and the channels between workers are the same Java statement, and pin references appear several times. Instead of copying them, define each once as a macro at the top of the template, and call it like a function:
    ```Jinja2
    {%- macro pin(worker, name) %}{{ worker }}.{{ name }}Pin{% endmacro %}
    {%- macro inputChannel(in_pin) %}input{{ in_pin.name | capitalize }}{% endmacro %}
    {%- macro declareChannel(name, from, to) %}var {{ name }} = new Channel<>({{ from }}, {{ to }});{% endmacro -%}
    ```
    💡 A macro can also call itself (recurse), which is how you generate code from a model that nests, such as a tree.
 - Add Channel related code
    ```Jinja2
    {% for in_pin in inPins %}
    {{ declareChannel(inputChannel(in_pin), in_pin.name, pin(in_pin.worker, in_pin.pin)) }}
    {%- endfor %}
    {% for in_pin in inPins %}
    addChannel({{ inputChannel(in_pin) }});
    {%- endfor %}
    {% for channel in channels %}
    {{ declareChannel(channel.name, pin(channel.fromWorker, 'output'), pin(channel.toWorker, channel.toPin)) }}
    {%- endfor %}
    {% for channel in channels %}
    addChannel({{ channel.name }});
    {%- endfor %}
    ```
 - Run Gradle build

## Task 3 - Vary the Domain model

## Optional Tasks
 - Implement the `Diversity` workflow using the created code generator