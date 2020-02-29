***
## OWL-NETS 2.0  

**Original Repository:** **[`OWL-NETS`](http://tiffanycallahan.com/owl-nets/)**  

**Purpose:** OWL-NETS (NEtwork Transformation for Statistical learning) is a novel computational method that reversibly abstracts Web Ontology Language (OWL)-encoded biomedical knowledge into a more biologically meaningful network representation. OWL-NETS generates semantically rich knowledge graphs that contain heterogeneous nodes and edges and can be used for tasks which do not require OWL semantics.

**`OWL-NETS 2.0`:** This wiki discusses an alternative and arguably more generalizable adaption of the original project. This new version was developed as a fundamental component of the [PheKnowLator](https://github.com/callahantiff/PheKnowLator/wiki) project in order to decode owl-encoded classes.

***  

## Overview  

### Algorithm  
The algorithm has two goals: (1) decode all owl-encoded classes and (2) remove all triples that contain `subjects`, `predicates`, and/or `objects` that are needed to ensure OWL semantics, but are not biologically meaningful. See examples below:  
- <u>Triple with OWL-Encoded Classes</u>: `CLO_0037294, owl:AnnotationProperty, CLO_0037294`  
- <u>Triple without OWL-Encoding</u>: `CHEBI_16130, RO_0002606, HP_0000832`

<br>

**Assumptions:**  
- Decode triples containing [cardinality constraints](https://www.w3.org/TR/owl-ref/#CardinalityRestriction), but ignore cardinality
- Decode the following property types: 
  - `owl:someValuesFrom`  
  - `owl:onClass`  
  - `owl:hasSelf` (_treat as self-loops_)  
  - `owl:hasValue`  
  - `owl:allValuesFrom`
- Ignore triples that contain `owl:oneOf` (e.g. [`IAO_0000225`](http://purl.obolibrary.org/obo/IAO_0000225))
- Delete classes built using the `owl:complementOf constructors
- Include, but don’t modify negative `owl:ObjectProperty` or `owl:Class` (e.g. `lacks_part`, `owl:disjointWith`)
- Decoding `owl:ObjectProperties` in `owl:intersectionOf` or `owl:unionOf` constructors using the following logic:
  - If subject and object are not PATO terms ➞ `rdfs:subClassOf` 
  - If subject and object are PATO terms ➞ `rdfs:subClassOf` 
  - If object is a PATO term ➞ `RO_0000086` (_has quality_)

<br>  

**Inputs and Outputs:**  
- _Input Data_:  
  - A [Networkx MultiDigraph](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html)  
  - An [RDFLib Graph](https://rdflib.readthedocs.io/)  
  - A `filepath` and `filename` to write output to  
  - A `json` file or `dict()` mapping an `owl:Class` to an instance of the `owl:class` (primarily used for [PheKnowLator](https://github.com/callahantiff/PheKnowLator/wiki), for example:  
    ```python
    {'http://purl.obolibrary.org/obo/CHEBI_24505': 'd1552fc9-a91b-414a-86cb-885f8c4822e7'}
    ```  
<br>

- _Output Data_: 
  - A decoded [RDFLib Graph](https://rdflib.readthedocs.io/)  
  - A dictionary storing each owl-encoded class with the original owl edges and the decoded edges is `pickled` locally, for example:  
    ```python 
    {'N540b2c09a8084031aa33129e7b0296f6':
          'owl-encoded' {'onProperty': 'http://purl.obolibrary.org/obo/pato#increased_in_magnitude_relative_to', 
                         'someValuesFrom': 'http://purl.obolibrary.org/obo/PATO_0000461',
                         'type': 'http://www.w3.org/2002/07/owl#Restriction')}, 
          'owl-decoded': {'http://purl.obolibrary.org/obo/PATO_0000380', 
                          'http://purl.obolibrary.org/obo/pato#increased_in_magnitude_relative_to',
                          'http://purl.obolibrary.org/obo/PATO_0000461'}
     }

    ```

<br>

***

### How it Works

**Step 1: Decode OWL-Encoded Classes:**   
A high-level overview of the algorithm is provided in the snippet of pseudocode below. 

![Screen Shot 2020-02-28 at 22 06 28](https://user-images.githubusercontent.com/8030363/75601242-a0e19300-5a76-11ea-8cfd-fa61293fe349.png)

<br>

**Step 2: Remove Triples Containing OWL Semantics:**  
- Map all instances of `OWL:Class` nodes back to the original `OWL:Class` identifier  
- Remove all triples that contain OWL-encoded nodes (see _Triple without OWL-Encoding_ example above)

<br>

***