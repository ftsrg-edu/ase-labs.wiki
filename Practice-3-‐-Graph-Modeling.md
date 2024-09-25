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

- Then let us define a self-similarity checking framework, that calculates the degree of diversity for a text. Add the following assertions line-by-line, and observe the visualization in the web-based framework:
```java
// Simple instance model
Process(selfSimilarity).
Tokenizer(tokenizer).
workers(selfSimilarity,tokenizer).
shingler(tokenizer,shingler).
workers(selfSimilarity,shingler).
ScalarProduct(selfProduct).
workers(selfSimilarity,selfProduct).
inputs(selfProduct,selfProductInput1).
inputs(selfProduct,selfProductInput2).
scalarProduct(shingler,selfProductInput1).
scalarProduct(shingler,selfProductInput2).
```
- The current state of the project should look like this: [▷Refinery](https://refinery.services/#/1/KLUv_WD9AuUKAILOLCBQadwYM8AnnnFNXHiQT4ElLKQgJBJQ8J1s1ysHM28SargU47gUsyQJLvUHLoXw_LQ54kbR60cua_reOLeliJulkAQ5DPk9qWIhRCzF2HY4HP7OjTVgc_xSNLlrQr3uOiAVBXFxPowvzk9SQzybIPcST1uZ57M4b9ug8UEDtf3G5tsEbrtwAwr5TN97gSIuoDPyQdYCcN4uniNIb6zfHMvMRIV0X-ZeIt21GfZCLtJfgVSURqjBmoiIKElBClvYDBAUR5l5EqCBNFOzGKaZEpSaqCZu-bYBXKfqrAAHySyqup9Crt3u24izgIFNBDsBvykkCQpGj1Jsj-mRyFGKtZdAGf5Fo4tPCITO0SYHWJafFUN5oS7-uyiipm_Aw2QNrn0dNJhFRWloO4nNaolmNOHud8E7wTzIqd8HFaCGkMFZRoLCfRyon847J1YS8xI9LSg_C0oTAqxUAQ==).

- The cosine similarity calculation framework could be added like this:
```java
// Instance model
// Objects with types.
Process(cosineSimilarity).
Tokenizer(tokenizerA).
Tokenizer(tokenizerB).
Shingler(shinglerA).
Shingler(shinglerB).
ScalarProduct(scalarAA).
ScalarProductInput(scalarAAinput1).
ScalarProductInput(scalarAAinput2).
ScalarProduct(scalarAB).
ScalarProductInput(scalarABinput1).
ScalarProductInput(scalarABinput2).
ScalarProduct(scalarBB).
ScalarProductInput(scalarBBinput1).
ScalarProductInput(scalarBBinput2).

// Links
workers(cosineSimilarity,tokenizerA).
workers(cosineSimilarity,tokenizerB).
workers(cosineSimilarity,shinglerA).
workers(cosineSimilarity,shinglerB).
workers(cosineSimilarity,scalarAA).
workers(cosineSimilarity,scalarAB).
workers(cosineSimilarity,scalarBB).

inputs(scalarAA,scalarAAinput1).
inputs(scalarAA,scalarAAinput2).
inputs(scalarAB,scalarABinput1).
inputs(scalarAB,scalarABinput2).
inputs(scalarBB,scalarBBinput1).
inputs(scalarBB,scalarBBinput2).

shingler(tokenizerA,shinglerA).
shingler(tokenizerB,shinglerB).

scalarProduct(shinglerA, scalarAAinput1).
scalarProduct(shinglerA, scalarAAinput2).
scalarProduct(shinglerA, scalarABinput1).

scalarProduct(shinglerB, scalarBBinput1).
scalarProduct(shinglerB, scalarBBinput2).
scalarProduct(shinglerB, scalarABinput2).
```
- With the complete model, the problem will look like this: [▷Refinery](https://refinery.services/#/1/KLUv_WDQB7URAFbTPCNAqbYBGDGnibSJyqBkNE30J6YlCwXuzP399qR6AACZ4cEaEzMAMwA1AAn9OAILFPQbi-8OlrmQPtHGQSkARuRIhAbqr9k_2FRVU0HducGoUHfmWjqOoMSeB9RxAv7eFDbkg_2TJHFnGjl26ALUcTJVa2P5w3jJ9BLfJBGMisgca66NhxHZHbyGLKLHT2GNHAgOAnWcxJKKWU_TpGJ-ScVUviNzLfXi4dgX5fbY-2tlN0m9UMyhOSwGfSdhD45SMRN-CMQSmYpZu_vs0gbaJZ_d9eyuBtpdyCOvBXZ317OroYVSMQvxa4dNOU-VV8j3RP0bB4CYqDHCEZGUpCCFDJsBcCKhK7oNEqChQBBoQQzEEHGMGDIkgZDMBDFIc1TurRPBN3p46U0AwFsKb6QaBQF1IbqzhRxLLo_t6qW_13-IqTi-BccBUW2LEGkg_ciFNW2-qT7rZ0nplqmK5niP9E9_bOOPLa2Kl9SL06PoiiVpLL7JeegYzsXBIk7fFruAmr5qFMR9_oTttSiBwkSSp2NrhLfksC-MHJlGNMXsZTGmWQkpycYwJXP2B0dtVW01-LGmgZXEr0Qau1mfjpoe-GCzyTqBY0o-hEsLwYeYZOMqSUVpYKwwZZhf0Inx0YCQ5cDmC9hZj3YP_Uw0Kn1npQ_3AV5xgmZR9jp4gkuVeqKInhhTSyyPlLmMuzCfNp4R53pzV0GhIdAr_upBUr0ZuL5o2GUiLGZ06E4DK0cR3FME66sC).

# Partial modeling.
In this task, we would like to automate a software allocation problem. We should allocate each worker to different computers.
- First, let us introduce a new class:
```java
class Machine.
```
- Then extend the ```Worker``` class so each worker is allocated to a machine:
```java
abstract class Worker{
    Machine[1] allocatedTo
}
```
- And set the scope for the number of machines:
```java
scope Machine = 1..3.
```

- Observe the partiality expressed in the initial model, and generate different allocations.
- This state of the laboratory can be observed here: [▷Refinery](https://refinery.services/#/1/KLUv_WAQCI0SAOYUQSMgydYBuMKa3H7TRYc-YlrPICQ-JcbjLMV_-7of-e0JJBKweDYAOAA5ABA6fTAHx5Y8p9B_br5DnFILyiv6OKwF4Jg8mdJAPbb7KJ-qqlJQd35yLtTdwacgR1Jyzwp9ngYVZf8kUdydRpBdwgF9HqXWan00Z46nTDHxjxLJuZgOuueT4UFsCSOK_BbWyQkdeSIbshHxuycDCJACfZ4Eo1bTmOOo1TyjVnP5ng621IwIZGeUX3TvsZXhJDVjNQfnwBj0IcVFOFKrqXBEIBh_bwsHK2AtpgLKk2y7y7apAy2j2G5ju82BdhfySWyC3d3GtjW0kFrNQhzb5VvO0-VV8l1R_8cBgJ2oMcIRkaQgJYUMmwFwIqGr4Q0SoKFQkmc5DMQQcYwYMiSBkMwELUhzk5deD9Sjdercxg8ucBMMeAvDm1SjaJkudO6SoMeS6-Moesnd2x5SFZ4OsYPCM27FEQEiK8gFAS3bVDuf50oZgGlE37yPmEinbK9cItGI19aLy6OkiiV9rDA71sAxzov3uk7FCLuAmr5jFIR6_oTzWipBYSrJ6KM3nrT82BdiOfKNaI7sFcGYshLSgo1KymNmJs7a6tBq5GNOPCvPD4Kku73-ORpvAIbPPusOD1dYEAUtAd_Fxs1KmS9KzLGaKaN4oRw7tQEhy9XIAmhZ93aPtZFoqKRAXcSzHzCJM6u4alEXJPnoWNHa9xqhCtW6EOQ6ERnj_iWA64TxupxAAY4KkCZC5_hJv1v1Z8jyzXB1FOBRQcXzEXj48cpvBY8UAfaq)