The goal of this laboratory session is to gain practical experience with code generators.

# Running example
In the lab session, we will use the same running example as in the previous; the example DFD specification of the Document Similarity Estimation algorithm is visible below.

![Data-flow Diagram of the Document Similarity Estimation](https://raw.githubusercontent.com/wiki/FTSRG-CSI/csi-lecture-notes/code-generation/DFD.png)

A DFD (Workflow) consists of the following elements:
* *Workers* transform inputs to output. For example, the Tokenize process transforms Strings to Lists of Strings. It is important to note that a Worker type may have multiple instances in a diagram, for example there are two ```Tokenizer``` node instances in the process.
* Each node may have one or more unique **input pin**s, which consume input values of a specific type. For example, the Scalar Product node has two input pins "1" and "2", each accepting Vectors. 
* The input pins and the outputs are connected by dedicated **channels**, which forward the output of a node to the input of another node. The output of a node can be used by multiple input pins, in this case each input pin gets the output. For example, the shingles of a document are processed by two different Scalar product nodes.

In this lab session we will create a code generator capable of constructing a DFD Workflow Java implementation from the Workflow model.

# Tasks

#### Task 0 - Preparations

Pull practice 6 materials.

```
git remote add ase-labs https://github.com/ftsrg-edu/ase-labs.git
git fetch ase-labs
git switch practice-6
git push -u origin
```
 

## Task 1 - Why generate code?

The build task fails, since there are failing unit tests in the Similarity module. The problem is somewhere in the `SimilarityWorkflow` class. Find and fix the copy-paste error!

Such mistakes are prevalent in code that is full of important, but repetative patterns. This motivates us to instead of writing such code generate some or all of it.

Code generation also comes with other benefits: the domain model is simpler to create, can be validated and optimized, and multiple generators can be implemented for the same model.

## Task 2 - Simple model generation

The code generation infrastructure has already been prepared for you in the Similarity module.

### Code generation infrastructure

The `build.gradle.kts` file contains a new `generateSimilarityWorkflow` task that executes the `src/main/python/generate.py` Python script. It also depends on another task that prepares the Python environment for execution.

The `generate.py` script uses Jinja2 to generate the files. It first loads the `model.json` file, adds some additional computed values to it, and then forwards it to the Jinja2 template engine. The Python script takes 3 CLI parameters: the model.json file path, the template path, and the output file path.

In this task you only have to write the Jinja2 template file: `src/main/jinja/workflow.java.j2`.

### Domain model

[Langium DSL](https://langium.org/playground?grammar=OYJwhgthYgBAEgUwDbIPYHU0mQEwFD6IB2ALiAJ6xYgDWAZugO4Bc%2BsHsA5E9g811jFIiALwBJACKwAFFzntOSgA4wRpRCADOsANSjYABTUREGuHIA0g1eFPmd%2BoybOaAlACpu1gPyKOXG6BPtwA3lz%2BSrKRUZy8dJqOBjS0mjGxsAA%2BsADGABZgxMQoSbAAwgVFKOmx2QCWxIbYpKXijc01sJ6daACupE0gpLAGAPL9g6SRXAC%2BEQDchMZ2riBsSsKmEtJcLIKkFMpiUviL%2BCma65w8fJqCm8c7e7AHR9uy3HKwnTDAvaZkUoAbWW6k0AF1ZFxrLBfv8SC09AYQS5zODPN4uH4lIFBG4-GcKoVisgrhx6CA0BALiBRECaZCuAA6QRcPqkZT9VkAWgAfPtMLdafShYyWS80JNtqdCG1JmTuA1BPFUsKGdxxcpmtKzuMBs0FWyubAVZo6ermaz2ZzSAtCOYIA0wMhYFIWLAAPRAgD6YG5AC8AILcgBa4KBAB0mN7wR4PWc8nVcLgSC9NI7hC6MABld0eiNaXTx-CJ5Oph1Ol0AWQAMt6yqMq1WAKIAOQAKnmI-mPJGtBHs7GfBGPN3i6WU8Q0yAM87YNm6w2m23O57u92gQA9CPECMgWPFoA&content=O4ewTg1gZgNiwAIDKBLAtimBDMKAuAngBQDmYWAdgK7a6EBcCARiCDAKaUA0CAzigC92jFBTwBKBAG8AsACgEihKIR4QEdhUHswAQQB0ogA5U88%2BUoShIO1es3a9CRgBV7WoWFLlqtfAXELJTUNDx0DEFMTPAQAWgA%2BPgALURIOPUMKaKDFaw0wZNT03WdkFIo0nSJ%2BIUCFJRzlCjtQxwAhTOy5RrzbEIdPNtK3Vs9vShocfzrLfrCwDsi8aLjE3nLKhc7THvB8wor0ocYkDfTq7RmG%2BsV1ovD9JZWEhAA3dgBjNT0DLEa7w4PJ6mVZvT7fXQGJj-M5AqIgl7vL7gXQdP7dG4HTaLeExRHglEdaGYgHYx640FI75tNEw%2B5bYF4xJU8A0-TE3Y2Aosn7DdyOTn7HmovmjHSC2w8mmigbijGWYURCkvD4gfgUdj6LDohUEvQ45YIxKq9WarDE3XIhYG57GtWiTVMDmY3oFE0O0oAYXtGtQGD8hHMmKWCHdGvJhrMcgAvvIgA)

### Workflow template

To write the workflow template, we will use the already existing, fixed SimilarityWorkflow class.
The first step is to identify the repeating patterns. This has already been documented in the SimilarityWorkflow.java file.

 - Write into the template file the common lines
   ```Java
    package hu.bme.mit.ase.shingler.similarity;
    
    import hu.bme.mit.ase.shingler.workflow.impl.*;
    import hu.bme.mit.ase.shingler.workflow.lib.*;
    
    public class NAMEWorkflow extends Workflow<Double> {
    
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
 - Add Workflow name: `public class {{ name }}Workflow extends Workflow<Double>`
 - Add input pin declarations
   ```Jinja2
   // Input pin declarations
   {%- for in_pin in inPins %}
   public final Pin<String> {{ in_pin.name }} = new Pin<>();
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
            {%- if worker.arguments -%}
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
 - Add Worker declarations and additions
    ```Jinja2
    {%- for worker in workers %}
    var {{ worker.name }} = new {{ worker.type }}Worker(
            {%- if worker.arguments -%}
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
 - Add Channel related code
    ```Jinja2
    {% for in_pin in inPins %}
    var input{{ in_pin.name | capitalize }} = new Channel<>({{ in_pin.name }}, {{ in_pin.worker }}.{{ in_pin.pin }}Pin);
    {%- endfor %}
    {% for in_pin in inPins %}
    addChannel(input{{ in_pin.name | capitalize }});
    {%- endfor %}
    {% for channel in channels %}
    var {{ channel.name }} = new Channel<>({{ channel.fromWorker }}.outputPin, {{ channel.toWorker }}.{{ channel.toPin }}Pin);
    {%- endfor %}
    {% for channel in channels %}
    addChannel({{ channel.name }});
    {%- endfor %}
    ```
 - Run Gradle build
 
## Optional Tasks
 - Make the `Workflow<>` type parameter generic
 - Make input `Pin<>` type parameters generic
 - Impelement the `Diversity` workflow using the created code generator