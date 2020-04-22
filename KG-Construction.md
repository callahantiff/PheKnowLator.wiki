***
## Knowledge Graph Construction 
*** 
#### The primary steps involved in this process include: 

* [Create Knowledge Representation](#create-knowledge-representation)  
* [Prepare Input Dependencies](#prepare-input-dependencies) 
* [Maps and Filtering Data](#maps-and-filtering-data)    
* [Build Knowledge Graph](#build-knowledge-graph)   
* [Close Knowledge Graph](#close-knowledge-graph)  
* [Create Mechanism Embeddings](#create-mechanism-embeddings)  

<br>  

***
### Create Knowledge Representation  
*** 
The first step to building a knowledge graph is to design the blueprint or knowledge representation. For PheKnowLator, we consulted with a PhD-level biologist when developing our knowledge representation of the mechanisms underlying human disease. An example knowledge representation is shown in the figure below.

<br>

<img src="https://user-images.githubusercontent.com/8030363/71141680-32f53180-21d2-11ea-97b7-8131a6fca2e9.png" width="700" height="400">

<br><br>   

***
### Prepare Input Dependencies  
***
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)    

The current system uses three documents as instructions for building the knowledge graph. For detailed information  on these documents, including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

<br>  

***

### Maps and Filtering Data  
***  
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#mapping-and-filtering-data)    
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)    

Prior to building a knowledge graph, one may need to prepare files needed to create mappings between identifiers and/or to filter input edge data sources. The Jupyter Notebook referenced above provides several detailed examples for how these data were created for the knowledge graphs available for the **[`v2.0.0`](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)** build. 

<br>  

***
### Build Knowledge Graph  
***  

The knowledge graph build algorithm has been designed to run from three different stages of development: `full` (runs the full knowledge graph build, except graph closure), `partial` (runs the build algorithm up through merging ontologies adding edge data, which excludes closure, the removal of metadata, and the creation of edge lists), and `post-closure` (searches for a closed knowledge graph `.owl` file and then performs the steps to remove owl semantics metadata and create edge lists).

**How to Select a Build Type:**

Build Type | Description | Use Cases  
:--: | -- | --   
`full` | Runs all build steps in the algorithm | You want to build a knowledge graph and will not use a reasoner.  
`partial` | Runs all of the build steps in the algorithm through adding edges<br><br> Node metadata can always be added to a `partial` built knowledge graph by running the build as `post-closure` | You want to build a knowledge graph and plan to run a reasoner over it.<br><br> You want to build a knowledge graph, but do not want to include node metadata, filter OWL semantics, or generate triple lists.  
`post-closure` | Assumes that a reasoner was run over a knowledge graph and that the remaining build steps should be applied to a closed knowledge graph. The remaining build steps include determining whether OWL semantics should be filtered and creating and writing triple lists | You have run the `partial` build, ran a reasoner over it, and now want to complete the algorithm.<br><br> You want to use the algorithm to process metadata and OWL semantics for an externally built knowledge graph.

<br>

***
***

#### The Knowledge Graph is Built Using the Following 6 Steps: 

**STEP 1: Download and process Ontology Data**  

_Ontology Data_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#ontology-data)    
   
All ontology data sources listed in [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt) dependency document will be automatically downloaded. The **[`OWLTools`](https://github.com/owlcollab/owltoolshttps://github.com/owlcollab/owltools)** command line tool is used to download all ontologies. This tool is useful because it ensures that all ontologies imported by the ontology being downloaded are also downloaded and merged together.

<br>

_Linked Open Data_       
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#edge-data)    
 
All non-ontology data sources listed in the [`edge_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/edge_source_list.txt) file will be automatically downloaded. 

<br>

**STEP 2: Merge Ontologies** 
**Jupyter Notebook:** [`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Ontology_Cleaning.ipynb) 

_Ontology Cleaning_    
While most ontologies are released with none or minor errors, it is still good practice to verify that the ontology is error free.  
- WHAT: Specific things you might look for include:  
  - Invalid typing for literals  
  - Punning (i.e. illegal redeclaration of entity types)  
  - Errors or inconsistencies in ontology identifiers  
  - Remove obsolete ontology classes  
- HOW: To do this, we recommend opening the downloaded ontology file using an application like [Protége](https://protege.stanford.edu/) and running the ontology debugger. If you prefer to use Python, we recommend using the [`owlready2`](https://pypi.org/project/Owlready2/) library. 

_Merge Ontologies_     
Merge ontologies using the [OWLTools API](https://github.com/owlcollab/owltools/wiki). Often times there are errors that only exist in the presence or other ontologies. The most common error which occurs as a result of merging ontology files is punning.

_Normalize Classes_  
It is important to verify that there is consistency between the ontology classes once the ontology files have been merged together. We recommend verifying two types of class-class consistency:  
- _Connectivity Between Existing Classes_: Make sure that all classes that represent the same entity are connected to each other.   
  - EXAMPLE: The [Sequence Ontology](http://www.sequenceontology.org/), [Chemical Entities of Biological Interest (ChEBI)](https://www.ebi.ac.uk/chebi), and [PRotein Ontology](https://proconsortium.org/) all include terms for protein, but none of these classes are connected to each other.  
- _Consistency Between Ontology Classes and New Edge Data Nodes_: Make sure that any of the existing ontology classes can be aligned with any of the new data entities that you want to add to the knowledge graph.   
  - EXAMPLE: There are several gene classes in the [Human Phenotype Ontology](https://hpo.jax.org/) and [PRotein Ontology](https://proconsortium.org/) that use [HGNC](https://www.genenames.org/) identifiers. If you don't want to use HGNC identifiers, then all of these classes will have to be updated.  

_NOTE._ These steps are important and may require consulting with an expert. Thus, PheKnowLator does not provide code to accommodate the first two bullet points. Please make sure that the merged ontology file used when building PheKnowLator points to a cleaned ontology. See the Juptyer Notebook referenced in this section for detailed examples of how to preprocess, clean, and merge ontologies.

<br>

**STEP 3: Build Edge Lists from Non-Ontology Data**   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#construction-approach)  

New edges can be added to the knowledge graph using two different approaches: (1) `Instance-based` - Asserting a new relation between an individual data point and an instance of an ontology class; (2) `Subclass-based` - Asserting a new relation between the subclass of the ontology class and an individual of type `owl:Class`. 


_Instance-based_  
Data that is not part of an existing ontology is connected to an existing ontology class by creating an instance of an existing ontology class via `rdf:Type` and then connecting the data to that instance of the ontology class.

<u>Example</u>: Morphine ➞ `isSubstanceThatTreats` ➞ Migraine  
  - We would need to create two new axioms:  
    - `isSubstanceThatTreats`(Morphine, x<sub>1</sub>)  
    - `instanceOf`(x<sub>1</sub>, Migraine)  
  -  While the instance of the HP class Migraines can be treated as an anonymous node in the knowledge graph, we 
   generate a new international resource identifier for each asserted instance.  

<br>

_Subclass-based_  
Data that is not part of an existing ontology is connected to an existing ontology class via `rdfs:subClassOf`. This method allows the newly added data to have `rdf:Type` `owl:Class`.  

<u>Example</u>: ATP(4-) ➞ `participatesIn` ➞ Regulation of TP53 Degradation  
  - We would need to create three new axioms:  
    - `subClassOf`(Regulation of TP53 Degradation, Pathway)    
    - `rdfType`(Regulation of TP53 Degradation, `owl:Class`)  
    - `participatesIn`(ATP(4-), Regulation of TP53 Degradation)

<br>

**STEP 4: Handling Knowledge Graph Relations and Node Metadata**  
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)   

_Relations_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#relations-data) 
  
PheKnowLator can be built using a single set of provided relations with or without the inclusion of each relation's inverse by leveraging the `owl:inverseOf` property. For example:  
- [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) `owl:inverseOf` [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025)  
- [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) `owl:inverseOf` [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) 

<br>

_Node Metadata_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#node-metadata) 

The knowledge graph can be built with or without the inclusion of instance node metadata (i.e. labels, descriptions or definitions, and synonyms).

| **Metadata Type** | **Definition** | **Metadata**  | 
| :---: | :--- | :--- | 
| ID | Node identifiers for instance data sources | `5620` |
| Label | The primary label or name for the node | `LANCL2` |       
| Description | A definition or other useful details about the node | `Lanc Like 2` is a `protein-coding` gene that is located on chromosome `7` (map_location: `7p11.2`) |        
| Synonym | Alternative terms used for a node | `GPR69B`, `TASP`, `lanC-like protein 2`, `G protein-coupled receptor 69B`, `LanC (bacterial lantibiotic synthetase component C)-like 2`, `LanC lantibiotic synthetase component C-like 2`, `testis-specific adriamycin sensitivity protein` |  

<br>

**STEP 5: Remove OWL Semantics**   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#owl-properties)

The knowledge graph can be built with or without the inclusion of edges that contain OWL Semantics. For information on how OWL-encoded classes and triples are filtered, please see the **[`OWL-NETS 2.0`](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)** wiki.

<br>

**STEP 6: Generate Edge Lists and Metadata**  

_Knowledge Graphs_  
Three different types of files are included in the table below:  
- <u>Knowledge Graphs</u>: The knowledge graph can be downloaded in two different formats:    
  - [`RDFLib Graph`](https://rdflib.readthedocs.io/) serialized and saved as `.owl` file
  - [`Networkx MultiDiGraph`](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html) saved as an `.gpickle` file

_Edge Lists_  
Three different types of files are included for each knowledge graph:
-  <u>Integer Labels</u>: a tab-delimited .txt file containing three columns, one for each part of a triple (i.e. subject, predicate, object). The subject, predicate, and object identifiers have been mapped to integers.
-  <u>Identifier Labels</u>: a tab-delimited .txt file containing three columns, one for each part of a triple (i.e. subject, predicate, object). Both the subject and object identifiers have not been mapped to integers.
-  <u>Identifier-Integer Map</u>: a .json file containing a dictionary where the keys are node identifiers and the values are integers.  

_Metadata_  
A tab-delimited .txt file that contains the following columns:
- node_id (e.g. "GO_0048252")
- label (e.g. "lauric acid metabolic process")
- description/definition (e.g. "The chemical reactions and pathways involving lauric acid, a fatty acid with the formula CH3(CH2)10COOH. Derived from vegetable sources.")
- synonym (e.g. "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic acid metabolism")

<br>  

***
### Close Knowledge Graph  
***   
Semantic reasoners work by inferring logical consequences from a set of asserted axioms, which makes them useful for classification, debugging, and querying. 

We are in the process of determining the best reasoner to use. Please see the [Reasoner Evaluation](https://github.com/callahantiff/PheKnowLator/wiki/Reasoner-Evaluation) Wiki page for more information on this analysis. If you'd like to close the graph, you can use the reasoners that are available in [OWLTools API](https://github.com/owlcollab/owltools/wiki). 

Once you have closed the knowledge graph, make sure that you include the file in the `.resources/knowledge_graphs/relations_only` or `.resources/knowledge_graphs/inverse_relations` directory.

<!--
This is performed as means to both extend and check the consistency of the knowledge graph. It should be noted that depending on the system that this software is installed on will impact whether or not the algorithm can be used to close the knowledge graph. If the knowledge graph is large, the closure code will need to be run externally and the resulting `.owl` file added back to the `knowledge_graphs` directory. If available, running the **[`Main.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Main.ipynb)** Juptyer Notebook in a cloud environment. Please note that for the current build, all closed
-->

<br>

***
### Create Mechanism Embeddings   
***  
There are several ways to generate embeddings from a knowledge graph. In this repository, we provide embeddings for a version of the [DeepWalk algorithm](https://github.com/xgfs/deepwalk-c) implemented in `C++`. Using this algorithm, we have generated two types of embeddings:  
1. **Knowledge Graph - Not Closed:** The merged and cleaned knowledge graph with no additional inference.   
2. **Knowledge Graph - Closed:** The merged and cleaned knowledge graph with deductive closure (as described above).  

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction#building-pheknowlator)    

***

This project is licensed under Apache License 2.0 - see the **[`LICENSE.md`](https://github.com/callahantiff/PheKnowLator/blob/master/LICENSE)** file for details. If you intend to use any of the information on this Wiki, please provide the appropriate attribution by citing this repository:  
```
@misc{callahan_tj_2019_3401437,
  author       = {Callahan, TJ},
  title        = {PheKnowLator},
  month        = mar,
  year         = 2019,
  doi          = {10.5281/zenodo.3401437},
  url          = {https://doi.org/10.5281/zenodo.3401437}
}
```