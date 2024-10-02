The goal of this laboratory session is to gain practical experience with grammars, parsers, and textual editors. For this practice, we will use the online editors of the [Langium](https://langium.org/) framework.

# Running example
In the lab session, we will use the same running example as in the previous; the example DFD specification of the Document Similarity Estimation algorithm is visible below.

![Data-flow Diagram of the Document Similarity Estimation](https://raw.githubusercontent.com/wiki/FTSRG-CSI/csi-lecture-notes/code-generation/DFD.png)

A DFD consists of the following elements:
* *Workers* transform inputs to output. For example, the Tokenize process transforms Strings to Lists of Strings. It is important to note that a Worker type may have multiple instances in a diagram, for example there are two ```Tokenizer``` node instances in the process.
* Each node may have one or more unique **input pin**s, which consume input values of a specific type. For example, the Scalar Product node has two input pins "1" and "2", each accepting Vectors. 
* The input pins and the outputs are connected by dedicated **channels**, which forward the output of a node to the input of another node. The output of a node can be used by multiple input pins, in this case each input pin gets the output. For example, the shingles of a document are processed by two different Scalar product nodes.

In this lab session, we will design a grammar and a textual editor for this problem.

# Grammars

In the lab session there will be a short grammar introduction.

# Environment

For this lab session, we will use the [Langium](https://langium.org/) framework.

* Open the online editor of Langium Playground at https://langium.org/playground/.
* Start the running example, and change it to a list of workers. One potential solution could look like this:
```java
grammar TextProcessing

entry Process:
        (workers += Worker | channels += Channel)*;

Worker: "worker" name = ID;
Channel: "channel" from=[Worker] "->" to=[Worker];

// do not hurt the terminals

hidden terminal WS: /\s+/;
terminal ID: /[_a-zA-Z][\w_]*/;

hidden terminal ML_COMMENT: /\/\*[\s\S]*?\*\//;
hidden terminal SL_COMMENT: /\/\/[^\n\r]*/;
```
* Then a possible content look like this:
```java
worker t
worker s
worker p

channel t -> s
channel s -> p
```

* Extend the example with the following features, and write the grammar specification in the *Grammar* window:
```java
grammar TextProcessing

entry Process:
    "process" name = ID "{"
        (workers += Worker)*
        (channels += Channel)*
    "}";

Worker: "worker" type =("tokenizer" | "shingler" | "product") name = ID;
Channel: "channel" from=[Worker] "->" to=[Worker];

// do not hurt the terminals

hidden terminal WS: /\s+/;
terminal ID: /[_a-zA-Z][\w_]*/;

hidden terminal ML_COMMENT: /\/\*[\s\S]*?\*\//;
hidden terminal SL_COMMENT: /\/\/[^\n\r]*/;
```
* An example model can be tried in the *Content* window.
```java
process selfSimilarity {
    worker tokenizer t
    worker shingler s
    worker product p

    channel t -> s
    channel s -> p
}
```
* Observe the *Syntax tree* by pushing the tree view button.
* You can try the current stage of the lab via this link: [▷Langium](https://langium.org/playground?grammar=OYJwhgthYgBAKgUwB4BcAKID2BjRBnfASwDtgAocxE1EAT1k1wPwC5zZPYAiAB2zyFusEpESwAvLACSAER4Bvbhy6qAFAHcsIANaIQ%2BWAGopAdW16QASgBUK1ZzU4AFmBIlEAG0MnYAYVd3L1t7HgBfbgBuSnNdfVYeLTiQYVQ6XnEJNW5ULD0SIgAvfWEAHx58Z1JgTxLYcr5sABMAVxxUbisRMUkZWWiAtw9PBO4XIa9hADNsCAkAbVjLAF0eAFoAPlSsBaX9ZejyAHoj2CasESxUWGcWkGvUZ3FUfQhSMG9KKqam6lgXkBvUSeWCmADKCSOAB18EYjtEAUCPn1IfMAPpgNaFACCawAWst5lCNGjljZ4V8iD8-oj3iCALIAGTRfgA8vT6QBRABy8EhUOhNiJ%2BChYLJAH4oTYBRTvr8SP9XnTYGDmWyOTy%2BbBoTr5gA9KEkKEgMnwoA&content=A4Jw9gxgpgzjAEMoBsBmBlAlgW08ghiJgC4Ce8A3gFDy3wDuYIA1lCPMWKwHaYBebDjTqMWgmAAtM3AObJxw2qNbtQYACYBXCMXjAqi%2BBAn5u3FB3gBaAHyJDx0%2BeSJrd-QF8gA)

# Types and type system
* Currently, the types are fixed in the language. Extend the grammar with type declarations (```WorkerTypeDeclaration```):
```java
grammar TextProcessing

entry Processes: (types += WorkerTypeDeclaration | processes += Process)+;

WorkerTypeDeclaration: "type" name = ID ";";

Process:
    "process" name = ID "{"
        (workers += Worker)*
        (channels += Channel)*
    "}";

Worker: "worker" type = [WorkerTypeDeclaration] name = ID;
Channel: "channel" from=[Worker] "->" to=[Worker];

// do not hurt the terminals

hidden terminal WS: /\s+/;
terminal ID: /[_a-zA-Z][\w_]*/;

hidden terminal ML_COMMENT: /\/\*[\s\S]*?\*\//;
hidden terminal SL_COMMENT: /\/\/[^\n\r]*/;
```
* And example code fragment is available here:
```java
type tokenizer;
type shingler;
type product;

process selfSimilarity {
    worker tokenizer t
    worker shingler s
    worker product p

    channel t -> s
    channel s -> p
}
```
* We will explain the differences between the different concepts of types.
* The current stage of the laboratory session is available via this link: [▷Langium](https://langium.org/playground?grammar=OYJwhgthYgBAKgUwB4BcAKID2BjRBnfASwDtgAocxE1EAT1k1wPwIC5YAKVOgBwNgBqALywA6lhABrRCHh9EAEUQ4ANjDCoiWErAA%2BsXtjyEBIxsZYBKQQG5KE6bPn9lajVp0cARD37fYEkhEWFEASUVYb1toyiYTfDZyWBSoo2ZCAKCIEPDI7wBvb2TU0s4Ad0kZEHwhUUdqqwAqEtKUzhwACzASEkRVWvMAYW7e-ubWqIBfWPIG2R9KpxAAv1zYAG15uQU3dXBPEgBdQODQ2Aj7EZ6%2B1R8um-6AgDNsCGEtqtkT7wBaAD5VlgPtsjvZyAB6CGwAAmWECWFQsE6AFcQEjUJ0QqhZBBSGABpROkQYTDqLAcSA8UFVOIAMocCEAHXwggh9kp1IJF0UjI2AH0wL8AF4AQV%2BAC0jhsmeV%2BUcmuyiSSybpOfjaQBZAAy-KGAHlNZqAKIAOXgjKZzKaMvwTLpCoA-EymlalcTSeT1TTYHTdQajWaLbBmaGNgA9JkkJkgBXsoA&content=C4TwDgpgBMD2DWEB2BLAXhATgbgFCkigGcALFJAcwBss8DoxNYATAVwGNg9dHZ2IiRYhCoAzAMooAtiioBDTClBQA3rigaoAd1iZEmGAmTosMdZp17TpctWvmNl-VF5tOL3A6jsScpEhEYKABaAD5iLx8-AKpiEPCwXABfIA).