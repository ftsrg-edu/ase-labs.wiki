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
cps smarthome {
    // This will be a simplified specification for our smart home 
}
```

## Task 1. Simple grammar: Computer specification.

In this task, we will create a grammar for specifying different kind of computers in our network.
Each computer is specified in the following way:

* First, we start with the keyword **computer**.
* Then we will continue with a name (like ```RaspBerr5M2G```).
* Then we need to specify the performance of the processor with the ```processor``` keyword and the frequency in GHz (e.g., ```2.6 GHz```).
* Optionally, we can specify the number of cores (like ```4 cores```).
* Then we need to specify the memory of the computers with the ```memory``` keyword followed by the memory capacity defined in integer GB (e.g., ```2 GB```).
* Each computer specification is closed by a semicolon (```;```).

Each specification can contain an arbitrary number of computer specifications. Therefore, we should be able to parse the following document:

```java
repository {

}
market {
    computer RaspBerr5M2G processor 2.4 GHz 4 cores memory 2 GB;
    computer RaspBerr5M4G processor 2.4 GHz 4 cores memory 4 GB;
    computer RaspBerr5M8G processor 2.4 GHz 4 cores memory 8 GB;
    computer PersonalComputer processor 3.6 GHz memory 32 GB;
}
cps SmartHome {

}
```


# Background materials
* Moodle, Textual Modeling lecture
* Laboratory material: https://github.com/ftsrg-edu/ase-labs/wiki/Practice-4-%E2%80%90-Textual-editors
* Langium framework documentation https://langium.org/docs/introduction/