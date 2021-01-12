***
## OWL-NETS 2.0  

**Original Repository:** **[`OWL-NETS`](http://tiffanycallahan.com/owl-nets/)**  

**Purpose:** OWL-NETS (NEtwork Transformation for Statistical learning) is a computational method that reversibly abstracts Web Ontology Language (OWL)-encoded biomedical knowledge into a more biologically meaningful network representation. OWL-NETS generates semantically rich knowledge graphs that contain heterogeneous nodes and edges and can be used for tasks which do not require OWL semantics.

**`OWL-NETS 2.0`:** This wiki discusses an alternative and arguably more generalizable adaptation of the original project. This new version was developed as a fundamental component of the [PheKnowLator](https://github.com/callahantiff/PheKnowLator/wiki) project in order to decode OWL-encoded classes.

<br>

**Required Input Data:** [`OWL_NETS_Property_Types.txt`](https://www.dropbox.com/s/yttdrr40awixulr/OWL_NETS_Property_Types.txt?dl=1)

#### Table of Contents  
* [Overview](#overview)  
* [Running OWL-NETS](#running-owl-nets-outside-of-pheknowlator)  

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

While each of the above components are needed to build a semantically rich knowledge graph, the majority of this information is not biologically or clinically meaningful. Thus, the goal of the current algorithm is to decode all OWL-encoded classes (like those shown above) into something more clinically or biologically meaningful. Each of these classes is decoded into the following:

<br>

**[`http://purl.obolibrary.org/obo/CL_0000995`](http://purl.obolibrary.org/obo/CL_0000995)**   
The OWL class `CL_0000995` (i.e. _CD34-positive, CD38-positive common myeloid progenitor OR CD34-positive, CD38-positive common lymphoid progenitor_) was built by taking the union:   
- `CL_0001021` (i.e. _CD10-positive common lymphocyte precursor_)    
- `CL_0001026` (i.e. _CD71-positive common myeloid precursor_)   

OWL-NETS would decode this class into: 
```OWL
CL_0000995, rdfs:subClassOf, CL_0001021
CL_0000995, rdfs:subClassOf, CL_0001026
CL_0000995, rdfs:subClassOf, CL_0001060
```

<br>

**[`http://purl.obolibrary.org/obo/HP_0000340`](http://purl.obolibrary.org/obo/HP_0000340)**  
The owl class `HP_0000340` (i.e. _sloping forehead_) was built by taking the intersection of:  
- `PATO_0001481, RO_0000052, UBERON_0008200` (i.e. _sloped_, _inheres in_, _forehead_)  
- `PATO_0001481, RO_0002573, PATO_0000460` (i.e. _sloped_, _has modifier_, _abnormal_)   

OWL-NETS would decode this class into: 
```owl
HP_0000340, RO_0000086, PATO_0001481
HP_0000340, RO_0000052, UBERON_0008200
HP_0000340, RO_0002573, PATO_0000460
HP_0000340, rdfs:subClassOf, HP_0000290
```

<br>

**[`http://purl.obolibrary.org/obo/GO_0000785`](http://purl.obolibrary.org/obo/GO_0000785)**   
The OWL class `GO_0000785` (i.e. _chromatin_) is a restricted to `BFO_0000050` (i.e. _part of_) `GO_0005694` (i.e. _chromosome_)   

OWL-NETS would decode this class into: 
```OWL
GO_0000785, BFO_0000050, GO_0005694
GO_0000785, rdfs:subClassOf, GO_0110165
```

<br>

***

### Algorithm  
The algorithm has two goals: (1) decode all OWL-encoded classes and (2) remove all triples that contain `subjects`, `predicates`, and/or `objects` that are needed to ensure OWL semantics, but are not biologically meaningful. Please note that the steps shown below are run on separate copies of the knowledge graph. The final knowledge graph will include triples with additional `owl:Property` types to those listed in Step 2. 

<br>

**Step 1: Decode OWL-Encoded Classes:**   
A high-level overview of the algorithm is provided in the snippet of pseudocode below. 


<img src="https://user-images.githubusercontent.com/8030363/79798009-89f04c00-8315-11ea-8fd5-9b0d1167d063.png" width="450" height="600" />

<br><br>

**Step 2: Remove Triples Containing OWL Semantics:**  
- Map `OWL:Class` instances back to the original `OWL:Class`    
- Remove all triples containing a subject or object of type `BNode` or `Literal` 
- Keep triples containing any `owl:Property` listed in `resources/owl_decoding/`[`OWL_NETS_Property_Types.txt`](https://www.dropbox.com/s/yttdrr40awixulr/OWL_NETS_Property_Types.txt?dl=1)  

<br><br>

*ASSUMPTIONS:*  
**Don't Decode**  
- Classes built using the `owl:complementOf` constructors  
- Triples containing annotations  
- Triples that contain `oneOf` (e.g. [`IAO_0000225`](http://purl.obolibrary.org/obo/IAO_0000225))
- Triples containing properties signifying negation `ObjectProperty` or `owl:Class` (e.g. `lacks_part`, `disjointWith`)

**Decode**
- The following property types: `someValuesFrom`, `onClass`, `hasSelf`, `hasValue`, `allValuesFrom`  
- Triples containing [cardinality constraints](https://www.w3.org/TR/owl-ref/#CardinalityRestriction), but <u>ignore cardinality</u>  

To determine `owl:ObjectProperties` in decoded `owl:intersectionOf` or `owl:unionOf` constructors:      
- `RO_0000086` (_has quality_): If subject is <u>NOT</u> a PATO term and object <u>IS</u> a PATO term  
- Provided `onProperty`: If both subject and object <u>ARE</u> PATO terms **AND** there is an `onProperty` provided    
- `rdfs:subClassOf` (`subclass` build) / `rdf:type` (`instance` build):
  - If both subject and object <u>ARE</u> PATO terms **AND** there is not an `onProperty`  
  - If both subject and object <u>ARE NOT</u> PATO terms **AND** there is not an `onProperty`    

<br><br>  

*** 
 
**Inputs and Outputs:**  
- _Input Data_:  
  - A [Networkx MultiDigraph](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html)  
  - An [RDFLib Graph](https://rdflib.readthedocs.io/)  
  - A `filepath` and `filename` to write output to  

<br>

- _Output Data_: 
  - A [Networkx MultiDigraph](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html)   
  - An RDF graph containing all of the owl-encoded (Step 1) and triples containing OWL semantics (Step 2) serialized in `nt` format  
  - A Hash Map Storing Transformation:  
    - Deleted Classes: `{negation: {class_uri: {triples}}, complementOf: {class_uri: {triples}}, oneOf: {class_uri: {triples}}}`
    - Converted Constructors: `{original class: decoded triple list}`  

<br>

***

## Running OWL-NETS Outside of PheKnowLator

To run `OWL-NETS` on a graph or ontology without running `pkt_kg` you need to provide: (1) fork or clone the `PheKnowLator` GitHub repository; (2) provide an RDFLib `Graph()` object or filepath to the object you want to transform; (3) provide a path to where the output should be written; and (4) provide a filename (i.e. `owl_nets_output`). From the `PheKnowLator` directory run the following code:

```python
from rdflib import Graph
from pkt_kg.owlnets import OwlNets

# load ontology
hp_graph = Graph().parse('path/to/file/hp.owl')

# instantiate class
owl_nets = OwlNets(graph=hp_graph, write_location='resources/', filename='/hpo_test')

# run the method
owl_nets.run_owl_nets()
```


<br>
