***
## OWL-NETS 2.0  

**Original Repository:** **[`OWL-NETS`](http://tiffanycallahan.com/owl-nets/)**  

**Purpose:** OWL-NETS (NEtwork Transformation for Statistical learning) is a computational method that reversibly abstracts Web Ontology Language (OWL)-encoded biomedical knowledge into a more biologically meaningful network representation. OWL-NETS generates semantically rich knowledge graphs that contain heterogeneous nodes and edges and can be used for tasks which do not require OWL semantics.

**`OWL-NETS 2.0`:** This wiki discusses an alternative and arguably more generalizable adaption of the original project. This new version was developed as a fundamental component of the [PheKnowLator](https://github.com/callahantiff/PheKnowLator/wiki) project in order to decode owl-encoded classes.

<br>

**Required Input Data:** [`OWL_NETS_Property_Types.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/knowledge_graphs/OWL_NETS_Property_Types.txt)

<br>

***  

## Overview

***
  
### Problem  
A typical knowledge graph is built using OWL and will usually contain classes that look like these:

```owl

# owl unionOf constructor
<!-- http://purl.obolibrary.org/obo/CL_0000995 -->
    <owl:Class rdf:about="http://purl.obolibrary.org/obo/CL_0000995">
        <owl:equivalentClass>		
            <owl:Class>
                <owl:unionOf rdf:parseType="Collection">	
                    <rdf:Description rdf:about="http://purl.obolibrary.org/obo/CL_0001021"/>
                    <rdf:Description rdf:about="http://purl.obolibrary.org/obo/CL_0001026"/>
                </owl:unionOf>				
            </owl:Class>
        </owl:equivalentClass>		
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/CL_0001060"/>
    </owl:Class>

# owl intersectionOf constructor
<!-- http://purl.obolibrary.org/obo/HP_0000340 -->
    <owl:Class rdf:about="http://purl.obolibrary.org/obo/HP_0000340">
        <owl:equivalentClass>		
            <owl:Restriction>			
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/BFO_0000051"/>
                <owl:someValuesFrom>
                    <owl:Class>
                        <owl:intersectionOf rdf:parseType="Collection">	
                            <rdf:Description rdf:about="http://purl.obolibrary.org/obo/PATO_0001481"/>
                            <owl:Restriction>		
                                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/RO_0000052"/>
                                <owl:someValuesFrom rdf:resource="http://purl.obolibrary.org/obo/UBERON_0008200"/>
                            </owl:Restriction>		
                            <owl:Restriction>		
                                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/RO_0002573"/>
                                <owl:someValuesFrom rdf:resource="http://purl.obolibrary.org/obo/PATO_0000460"/>
                            </owl:Restriction>		
                        </owl:intersectionOf>				
                    </owl:Class>
                </owl:someValuesFrom>
            </owl:Restriction>			
        </owl:equivalentClass>					
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/HP_0000290"/>
    </owl:Class>

# owl restriction
<!-- http://purl.obolibrary.org/obo/GO_0000785 -->
    <owl:Class rdf:about="http://purl.obolibrary.org/obo/GO_0000785">
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/GO_0110165"/>
        <rdfs:subClassOf>
            <owl:Restriction>		
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/BFO_0000050"/>
                <owl:someValuesFrom rdf:resource="http://purl.obolibrary.org/obo/GO_0005694"/>
            </owl:Restriction>		
        </rdfs:subClassOf>
    </owl:Class>

```

While each of the components included in the above classes are needed to build a semantically rich knowledge graph. From a clinical or biological perspective, it's clear that the majority of the information included in each class is not biologically or clinically meaningful. Thus, the goal of the current algorithm is to decode all owl-encoded classes (like those show above) into something more clinically or biologically meaningful. Each of these classes is decoded into the following:

<br>

**[`http://purl.obolibrary.org/obo/CL_0000995`](http://purl.obolibrary.org/obo/CL_0000995)**   
From the above snippet we know that the owl class `CL_0000995` (i.e. _CD34-positive, CD38-positive common myeloid progenitor OR CD34-positive, CD38-positive common lymphoid progenitor_) was built by taking the union of two other classes: `CL_0001021` (i.e. _CD10-positive common lymphocyte precursor_) and `CL_0001026` (i.e. _CD71-positive common myeloid precursor_). OWL-NETS would decode this class into: 
```owl
CL_0000995, rdfs:subClassOf, CL_0001021
CL_0000995, rdfs:subClassOf, CL_0001026
```

<br>

**[`http://purl.obolibrary.org/obo/HP_0000340`](http://purl.obolibrary.org/obo/HP_0000340)**  
From the above snippet we know that the owl class `HP_0000340` (i.e. _sloping forehead_) was built by taking the intersection of two other triples: `PATO_0001481, RO_0000052, UBERON_0008200` (i.e. _sloped_, _inheres in_, _forehead_) and `PATO_0001481, RO_0002573, PATO_0000460` (i.e. _sloped_, _has modifier_, _abnorma_). OWL-NETS would decode this class into: 
```owl
HP_0000340, RO_0000086, PATO_0001481
HP_0000340, RO_0000052, UBERON_0008200
HP_0000340, RO_0002573, PATO_0000460
```

<br>

**[`http://purl.obolibrary.org/obo/GO_0000785`](http://purl.obolibrary.org/obo/GO_0000785)**   
From the above snippet we know that the owl class `GO_0000785` (i.e. _chromatin_) is a restricted to `BFO_0000050` (i.e. _part of_) `GO_0005694` (i.e. _chromosome_). OWL-NETS would decode this class into: 
```owl
GO_0000785, BFO_0000050, GO_0005694
```

<br>

***

### Algorithm  
The algorithm has two goals: (1) decode all owl-encoded classes and (2) remove all triples that contain `subjects`, `predicates`, and/or `objects` that are needed to ensure OWL semantics, but are not biologically meaningful. Please note that the steps shown below are run on separate copies of the knowledge graph. This means that the final knowledge graph will include triples with additional `owl:Property` types to those listed in Step 2. 

<br>

**Step 1: Decode OWL-Encoded Classes:**   
A high-level overview of the algorithm is provided in the snippet of pseudocode below. 


<img src="https://user-images.githubusercontent.com/8030363/79798009-89f04c00-8315-11ea-8fd5-9b0d1167d063.png" width="450" height="600" />

<br><br>

**Step 2: Remove Triples Containing OWL Semantics:**  
- Map all instances of `OWL:Class` nodes back to the original `OWL:Class` identifier  
- Remove all triples containing a subject or object that is an `BNode` node (excluding the transformation mentioned in the prior bullet)  
- Remove all triples containing a subject or object that is an `Literal` node  
- Remove all triples that contain OWL-encoded nodes (see _Triple without OWL-Encoding_ example above)
- Keep triples containing the `owl:Property` listed in this ([`OWL_NETS_Property_Types.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/knowledge_graphs/OWL_NETS_Property_Types.txt)) document

<br><br>

**Assumptions:**  
- Decode triples containing [cardinality constraints](https://www.w3.org/TR/owl-ref/#CardinalityRestriction), but ignore cardinality
- Decode the following property types: 
  - `owl:someValuesFrom`  
  - `owl:onClass`  
  - `owl:hasSelf` (_treat as self-loops_)  
  - `owl:hasValue`  
  - `owl:allValuesFrom`
- Decoding `owl:ObjectProperties` in `owl:intersectionOf` or `owl:unionOf` constructors using the following logic:
  - If subject and object are not PATO terms ➞ `rdfs:subClassOf` 
  - If subject and object are PATO terms ➞ `rdfs:subClassOf` 
  - If object is a PATO term ➞ `RO_0000086` (_has quality_)
- Include (but don’t modify) properties signifying negation `owl:ObjectProperty` or `owl:Class` (e.g. `lacks_part`, `owl:disjointWith`)
- Ignore triples that contain `owl:oneOf` (e.g. [`IAO_0000225`](http://purl.obolibrary.org/obo/IAO_0000225))
- Delete classes built using the `owl:complementOf constructors

<br><br>  

*** 
 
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