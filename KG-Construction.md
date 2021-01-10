***
## Knowledge Graph Construction 
*** 
#### The primary steps involved in this process include: 

* [Create Knowledge Representation](#create-knowledge-representation)  
* [Build Knowledge Graph](#build-knowledge-graph)   

<br>  

***
### Create Knowledge Representation  
*** 
The first step to building a knowledge graph is to design the blueprint or knowledge representation. For PheKnowLator, we consulted with a PhD-level biologist when developing our knowledge representation of the mechanisms underlying human disease. An example knowledge representation is shown in the figure below.

<br>

<img src="https://user-images.githubusercontent.com/8030363/71141680-32f53180-21d2-11ea-97b7-8131a6fca2e9.png" width="700" height="400">

<br><br>   

***

***
### Build Knowledge Graph  
***  

The knowledge graph build algorithm has been designed to run from three different stages of development: `full` (runs the full knowledge graph build, except graph closure), `partial` (runs the build algorithm up through merging ontologies adding edge data, which excludes closure, the removal of metadata, and the creation of edge lists), and `post-closure` (searches for a closed knowledge graph `.owl` file and then performs the steps to remove owl semantics metadata and create edge lists).

**Select a Build Type:**

Build Type | Description | Use Cases  
:--: | -- | --   
`full` | Runs all build steps in the algorithm | You want to build a knowledge graph and will not use a reasoner.  
`partial` | Runs all of the build steps in the algorithm through adding edges<br><br> Node metadata can always be added to a `partial` built knowledge graph by running the build as `post-closure` | You want to build a knowledge graph and plan to run a reasoner over it.<br><br> You want to build a knowledge graph, but do not want to include node metadata, filter OWL semantics, or generate triple lists.  
`post-closure` | Assumes that a reasoner was run over a knowledge graph and that the remaining build steps should be applied to a closed knowledge graph. The remaining build steps include determining whether OWL semantics should be filtered and creating and writing triple lists | You have run the `partial` build, ran a reasoner over it, and now want to complete the algorithm.<br><br> You want to use the algorithm to process metadata and OWL semantics for an externally built knowledge graph.

<br><br>

***  
**STEP 1: Prepare Input Dependency Documents**  
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)    

The current system uses three documents as instructions for building the knowledge graph. For detailed information  on these documents, including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

<br>

***  
**STEP 2: Download and process Input Data**  
_Ontology Data_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#ontology-data)  
**Jupyter Notebook:** [`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Ontology_Cleaning.ipynb)     
   
All ontology data sources listed in [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt) dependency document will be automatically downloaded. The **[`OWLTools`](https://github.com/owlcollab/owltools)** command line tool is used to download all ontologies. This tool is useful because it ensures that all secondary ontologies imported by the primary ontology are also downloaded and merged together.

_Linked Open Data_       
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#edge-data)   
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)     
 
All non-ontology data sources listed in the [`edge_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/edge_source_list.txt) file will be automatically downloaded and pre-processed. 

<br>

***  
**STEP 3: Merge Ontologies**   
Merge ontologies using the [OWLTools API](https://github.com/owlcollab/owltools/wiki). Sometimes errors only exist in the presence of other ontologies. The most common error after merging ontology files is punning.

<br>

***  
**STEP 4: Build Edge Lists from Non-Ontology Data**     
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#construction-approach)  
**Data:** [`subclass_construction_map.pkl`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/construction_approach/README.md)  

New edges can be added to the knowledge graph using two different approaches: (1) `Instance-based` - Asserting a new relation between an individual data point and an instance of an ontology class; (2) `Subclass-based` - Asserting a new relation between the subclass of the ontology class and an individual of type `owl:Class`. 


_Instance-based_  
Data that is not part of an existing ontology is connected to an existing ontology class by creating an instance of an existing ontology class via `rdf:Type` and then connecting the data to that instance of the ontology class. A table is provided below showing the different triples that are added as function of edge type (i.e. `class`-`class` vs. `class`-`instance` vs. `instance`-`instance`) and relation strategy (i.e. relations only or relations + inverse relations). 

Edge Type | Relations | Needed Triples  
:--: | :--: | :--  
Class-Class | Relations Only | **`GO_1234567`, `REL`, `DOID_1234567`**<br><br>`UUID1`, `rdf:type`, `GO_1234567`<br>`UUID1`, `rdf:type`, `owl:NamedIndividual`<br>`UUID2`, `rdf:type`, `DOID_1234567`<br>`UUID2`, `rdf:type`, `owl:NamedIndividual`<br>`UUID1`, `REL`, `UUID2`
Class-Class | Relations + Inverse Relations | **`GO_1234567`, `REL`, `DOID_1234567`<br>`DOID_1234567`, `INV_REL`, `GO_1234567`**<br><br>`UUID1`, `rdf:type`, `GO_1234567`<br>`UUID1`, `rdf:type`, `owl:NamedIndividual`<br>`UUID2`, `rdf:type`, `DOID_1234567`<br>`UUID2`, `rdf:type`, `owl:NamedIndividual`<br>`UUID1`, `REL`, `UUID2`<br>`UUID2`, `INV_REL`, `UUID1`
Class-Instance | Relations Only | **`GO_1234567`, `REL`, `HGNC_1234567`**<br><br>`UUID`, `rdf:type`, `GO_1234567`<br>`UUID`, `rdf:type`, `owl:NamedIndividual`<br>`HGNC_1234567`, `rdf:type`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:NamedIndividual`<br>`UUID`, `REL`, `HGNC_1234567`
Class-Instance | Relations + Inverse Relations | **`GO_1234567`, `REL`, `HGNC_1234567`<br>`HGNC_1234567`, `INV_REL`, `GO_1234567`**<br><br>`UUID`, `rdf:type`, `GO_1234567`<br>`UUID`, `rdf:type`, `owl:NamedIndividual`<br>`HGNC_1234567`, `rdf:type`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:NamedIndividual`<br>`UUID`, `REL`, `HGNC_1234567`<br>`HGNC_1234567`, `INV_REL`, `UUID`
Instance-Instance | Relations Only | **`HGNC_1234567`, `REL`, `HGNC_7654321`**<br><br>`HGNC_1234567`, `rdf:type`,`subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:NamedIndividual`<br>`HGNC_7654321`, `rdf:type`,`subclass_dict[HGNC_7654321]`<br>`HGNC_7654321`, `rdf:type`, `owl:NamedIndividual`<br>`HGNC_1234567`, `REL`, `HGNC_7654321`
Instance-Instance | Relations + Inverse Relations | **`HGNC_1234567`, `REL`, `HGNC_7654321`<br>`HGNC_7654321`, `INV_REL`, `HGNC_1234567`**<br><br>`HGNC_1234567`, `rdf:type`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:NamedIndividual`<br>`HGNC_7654321`, `rdf:type`, `subclass_dict[HGNC_7654321]`<br>`HGNC_7654321`, `rdf:type`, `owl:NamedIndividual`<br>`HGNC_1234567`, `REL`, `HGNC_7654321`<br>`HGNC_7654321`, `INV_REL`, `HGNC_1234567`

*Note.* When a `UUDID` is used in the instance-based builds it is created as a md5 hash of the original `owl:Class` and added to the `pkt` namespace (i.e. `https://github.com/callahantiff/PheKnowLator/pkt/`).


<br>

_Subclass-based_  
Data that is not part of an existing ontology is connected to an existing ontology class via `rdfs:subClassOf`. This method allows the newly added data to have `rdf:type` `owl:Class`. A table is provided below showing the different triples that are added as function of edge type (i.e. `class`-`class` vs. `class`-`instance` vs. `instance`-`instance`) and relation strategy (i.e. relations only or relations + inverse relations).  

Edge Type | Relations | Needed Triples  
:--: | :--: | :--  
Class-Class | Relations Only | **`GO_1234567`, `REL`, `DOID_1234567`**<br><br>`GO_1234567`, `rdfs:subClassOf`, `UUID`<br>`UUID`, `rdf:type`, `owl:Restriction`<br>`UUID`, `owl:someValuesFrom`, `DOID_1234567`<br>`UUID`, `owl:onProperty`, `REL`  
Class-Class | Relations + Inverse Relations | **`GO_1234567`, `REL`, `DOID_1234567`<br>`DOID_1234567`, `INV_REL`, `GO_1234567`**<br><br>`GO_1234567`,`rdfs:subClassOf`,`UUID1`<br>`UUID1`, `rdf:type`, `owl:Restriction`<br>`UUID1`, `owl:someValuesFrom`,`DOID_1234567`<br>`UUID1`, `owl:onProperty`, `REL`<br>`DOID_1234567`, `rdfs:subClassOf`, `UUID2`<br>`UUID2`, `rdf:type`, `owl:Restriction`<br>`UUID2`, `owl:someValuesFrom`, `GO_1234567`<br>`UUID2`, `owl:onProperty`, `INV_REL`
Class-Instance | Relations Only | **`GO_1234567`, `REL`, `HGNC_1234567`**<br><br>`HGNC_1234567`, `rdfs:subClassOf`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:Class`<br>`GO_12334567`, `rdfs:subClassOf`, `UUID`<br>`UUID`, `rdf:type`, `owl:Restriction`<br>`UUID`, `owl:someValuesFrom`, `HGNC_1234567`<br>`UUID`, `owl:onProperty`, `REL`
Class-Instance | Relations + Inverse Relations | **`GO_1234567`, `REL`, `HGNC_1234567`<br>`HGNC_1234567`, `INV_REL`, `GO_1234567`**<br><br>`HGNC_1234567`, `rdfs:subClassOf`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:Class`<br>`GO_12334567`, `rdfs:subClassOf`, `UUID1`<br>`UUID1`, `rdf:type`, `owl:Restriction`<br>`UUID1`, `owl:someValuesFrom`, `HGNC_1234567`<br>`UUID1`, `owl:onProperty`, `REL`<br>`HGNC_1234567`, `rdfs:subClassOf`, `UUID2`<br>`UUID2`, `rdf:type`, `owl:Restriction`<br>`UUID2`, `owl:someValuesFrom`, `GO_12334567`<br>`UUID2`, `owl:onProperty`, `INV_REL`
Instance-Instance | Relations Only | **`HGNC_1234567`, `REL`, `HGNC_7654321`**<br><br>`HGNC_1234567`, `rdfs:subClassOf`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:Class`<br>`HGNC_7654321`, `rdfs:subClassOf`, `subclass_dict[HGNC_7654321]`<br>`HGNC_7654321`, `rdf:type`, `owl:Class`<br>`HGNC_1234567`, `rdfs:subClassOf`, `UUID`<br>`UUID`, `rdf:type`, `owl:Restriction`<br>`UUID`, `owl:someValuesFrom`, `HGNC_7654321`<br>`UUID`, `owl:onProperty`, `REL`
Instance-Instance | Relations + Inverse Relations | **`HGNC_1234567`, `REL`, `HGNC_7654321`<br>`HGNC_7654321`, `INV_REL`, `HGNC_1234567`**<br><br>`HGNC_1234567`, `rdfs:subClassOf`, `subclass_dict[HGNC_1234567]`<br>`HGNC_1234567`, `rdf:type`, `owl:Class`<br>`HGNC_7654321`, `rdfs:subClassOf`, `subclass_dict[HGNC_7654321]`<br>`HGNC_7654321`, `rdf:type`, `owl:Class`<br>`HGNC_1234567`, `rdfs:subClassOf`, `UUID1`<br>`UUID1`, `rdf:type`, `owl:Restriction`<br>`UUID1`, `owl:someValuesFrom`, `HGNC_7654321`<br>`UUID1`, `owl:onProperty`, `REL`<br>`HGNC_7654321`, `rdfs:subClassOf`, `UUID2`<br>`UUID2`, `rdf:type`, `owl:Restriction`<br>`UUID2`, `owl:someValuesFrom`, `HGNC_1234567`<br>`UUID2`, `owl:onProperty`, `INV_REL`

<br>

***  
**STEP 5: Handling Knowledge Graph Relations and Node Metadata**   
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)   

_Relations_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#relations-data) 
  
PheKnowLator can be built using a single set of provided relations with or without the inclusion of each relation's inverse by leveraging the `owl:inverseOf` property. For example:  
- [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) `owl:inverseOf` [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025)  
- [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) `owl:inverseOf` [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) 

<br>

_Node Metadata_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#mapping-and-filtering-data)    
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)    

Prior to building a knowledge graph, one may need to prepare files needed to create mappings between identifiers and/or to filter input edge data sources. The Jupyter Notebook referenced above provides several detailed examples for how these data were created for the knowledge graphs available for the **[`v2.0.0`](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)** build. 

The knowledge graph can be built with or without the inclusion of instance node metadata (i.e. labels, descriptions or definitions, and synonyms).

| **Metadata Type** | **Definition** | **Metadata**  | 
| :---: | :--- | :--- | 
| ID | Node identifiers for instance data sources | `5620` |
| Label | The primary label or name for the node | `LANCL2` |       
| Description | A definition or other useful details about the node | `Lanc Like 2` is a `protein-coding` gene that is located on chromosome `7` (map_location: `7p11.2`) |        
| Synonym | Alternative terms used for a node | `GPR69B`, `TASP`, `lanC-like protein 2`, `G protein-coupled receptor 69B`, `LanC (bacterial lantibiotic synthetase component C)-like 2`, `LanC lantibiotic synthetase component C-like 2`, `testis-specific adriamycin sensitivity protein` |  

<br>

***  
**STEP 6: Remove OWL Semantics**   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#owl-properties)

The knowledge graph can be built with or without the inclusion of edges that contain OWL Semantics. For information on how OWL-encoded classes and triples are filtered, please see the **[`OWL-NETS 2.0`](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)** wiki.

<br>

***  
**STEP 7: Generate Edge Lists and Metadata**   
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

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction)    

***
