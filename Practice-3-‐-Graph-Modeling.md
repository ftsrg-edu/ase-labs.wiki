# Introduction

The goal of this laboratory session is to gain practical experience with domain-specific modeling and the Refinery generator technology. In this syllabus the demonstrating scenario is simple dataflow (activity) modeling, from which workflow implementation code is generated.

The notation of *Data-flow diagrams* (DFDs, basically the same as activity diagrams) are widely used for designing parallel, concurrent or asynchronous systems. It served as the inspiration for more advanced modeling notions such as UML Activity Diagrams.
An example DFD specification of the Document Similarity Estimation algorithm is visible below.

![Data-flow Diagram of the Document Similarity Estimation](https://raw.githubusercontent.com/wiki/FTSRG-CSI/csi-lecture-notes/code-generation/DFD.png)

A DFD consists of the following elements:
* **Data transformation nodes** (Workers), which transform inputs to output. For example, the Tokenize process transforms Strings to Lists of Strings. It is important to note that a Worker type may have multiple instances in a diagram, for example there are two ```Tokenizer``` node instances in the process.
* Each node may have one or more unique **input pin**s, which consume input values of a specific type. For example, the Scalar Product node has two input pins "1" and "2", each accepting Vectors. 
* The input pins and the outputs are connected by dedicated **channels**, which forward the output of a node to the input of another node. The output of a node can be used by multiple input pins, in this case each input pin gets the output. For example, the shingles of a document are processed by two different Scalar product nodes.

# Metamodeling
For the whole task, we will use the online version of the Refinery framework, which can be accessed here: [Refinery.services](https://refinery.services/).

- Open the online editors.
- Create a metamodel for the task. An example implementation can be the following:
```java
// Metamodel
class Process {
    contains Worker[0..*] workers
}

abstract class Worker{
}

class Tokenizer extends Worker{
    Shingler[1] shingler
}

class Shingler extends Worker{
    ScalarProductInput[1..*] scalarProduct
}

class ScalarProduct extends Worker{
    contains ScalarProductInput[2] inputs
}
class ScalarProductInput.
```
- This state of the task can be accessed in [▷Refinery](https://refinery.services/#/1/KLUv_WBOAD0FANJHGhxwa9pAvpicvrZaEqp0Vx0QVcj6_2nN9pT-eqgBiboj4KXpiJGDvujRZdaWHd9ZmsWVSKUoPIntwC8-VCKkBsj7bJsRllIkceMOIEkCzSK0ejinsk69_0-QM-PpMme2dWnhowtrJFxRAhcASD1wbeBuAc4I5IUBnB54WwFV-ECHA4QN4OEb9NrwSllQJL7awCu_GCNoAlmaAz3DKR1BEEYhXBMK) via this link.
- By setting the scope of the problem to a limited size (by adding setting ```scope node = 10.```), example instance models can be generated.

# Instance models.
- Developers would like to use this metamodel to develop different text processing frameworks. To start with that, let set in refinery that we use close world semantics. Close wolrd semantics can be achieved by stating no additional ```new``` objects ```exists```, and by ```default```, everything is ```false```.
- For that purpose, add the following lines to the problem:
```java
// Close world assumption
!exists(Process::new).
!exists(Tokenizer::new).
!exists(Shingler::new).
!exists(Shingler::new).
!exists(ScalarProduct::new).
!exists(ScalarProductInput::new).

default !workers(*,*).
default !shingler(*,*).
default !scalarProduct(*,*).
default !inputs(*,*).
```
- As a result, the problem should look like this [▷Refinery](https://refinery.services/#/1/KLUv_WBrARUIALKLJiJAibYNwAj4XdCuxpJc0q7aCVidHJjgHRaxdBsAIEZx0-sCaUEGpKQFGZCSvNuTB7pQkZaHbiKhcDODaILrWDsaD3N-NWXXAs4wiIndAWBE049jFa2e5d7iZUvFdxDN04awLGFgrTZE_1SBrTIcQeSt8jUbJOIC8uMOSunQPGU8V3Belr1O_T9GzqzKvcWZsylsulwjWwXOMAEqIBAUKZkdNgwARMCSg-WE0B5Qw_KNw-LD9PVAXODOoJEDewgHEcBCoEIBWjHElq0ky9F9cDFwR4DzQF4DOB54p4DqDzQOkAYw-QbZhkdZgMSnGzj5YjYw7KUH-nCKIwgehXAVKA==), and the model visualization should show and empty model.

- Then let us define a self-similarity checking framework.