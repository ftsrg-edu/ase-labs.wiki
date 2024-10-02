The goal of this laboratory session is to gain practical experience with grammars, parsers, and textual editors. For this practice, we will use the online editors of the [Langium](https://langium.org/) framework.

# Running example
In the lab session, we will use the same running example as in the previous; the example DFD specification of the Document Similarity Estimation algorithm is visible below.

![Data-flow Diagram of the Document Similarity Estimation](https://raw.githubusercontent.com/wiki/FTSRG-CSI/csi-lecture-notes/code-generation/DFD.png)

A DFD consists of the following elements:
* *Workers* transform inputs to output. For example, the Tokenize process transforms Strings to Lists of Strings. It is important to note that a Worker type may have multiple instances in a diagram, for example there are two ```Tokenizer``` node instances in the process.
* Each node may have one or more unique **input pin**s, which consume input values of a specific type. For example, the Scalar Product node has two input pins "1" and "2", each accepting Vectors. 
* The input pins and the outputs are connected by dedicated **channels**, which forward the output of a node to the input of another node. The output of a node can be used by multiple input pins, in this case each input pin gets the output. For example, the shingles of a document are processed by two different Scalar product nodes.

In this lab session, we will design a grammar and a textual editor for this problem.

# Environment

For this lab session, we will use the [Langium](https://langium.org/) framework.

* Open the online editor of Langium Playground at https://langium.org/playground/.