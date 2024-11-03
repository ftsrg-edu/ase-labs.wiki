# Overview

The goal of this homework is to create our first textual modeling framework. In this task we will provide a formal grammar for complex [Cyber–physical systems](https://en.wikipedia.org/wiki/Cyber%E2%80%93physical_system), which enables us to model a smart home (as in the [previous homework](https://github.com/ftsrg-edu/ase-labs/wiki/Homework-part-1-%E2%80%90-Graph-Modeling)).

# Development environment

For the development of the grammar, we will use the [Langium ](https://langium.org/) framework. For the development, we can use the online editor as well ([available here](https://langium.org/playground/)).
The initial project is available here: https://github.com/ftsrg-edu/ase-labs/tree/hw2-starter . To start the homework, copy the branch to your repository.

During this task, we need to do two things:

* We develop a grammar in the **hw-2.langium** file available here: https://github.com/ftsrg-edu/ase-labs/blob/hw2-starter/src/language/hw-2.langium
* We check if we can parse an example document successfully. Tests will execute the parsing, but we can try out our grammar during development in the online editor by copying the example document into the **"Content"** window.

The initial version of the **hw-2.langium** contains a minimal version of the homework, and we can modify this file freely.

# Tasks
During this task, we will create our modeling language for smart home environments.
The initial version of the **hw-2.langium** should be able to parse a simple version of our models, like this:
```java
repository {
   // there will be a section for different softwares
}
market {
   // there will be a section for different computers
}
cps smarthome // This will be a simplified specification for our smart home 
```

# Background materials
* Moodle, Textual Modeling lecture
* Laboratory material: https://github.com/ftsrg-edu/ase-labs/wiki/Practice-4-%E2%80%90-Textual-editors
* Langium framework documentation https://langium.org/docs/introduction/