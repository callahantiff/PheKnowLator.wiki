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

The [`Main.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Main.ipynb) Jupyter notebook provides a user-friendly walk through of the knowledge graph build process.

<br>

#### Technical Dependencies  
- **[`Python 3.6`](https://docs.python.org/3/whatsnew/3.6.html)** - the specific libraries are listed in the [`requirements.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/requirements.txt) file  
- **[`OWLTools`](https://github.com/owlcollab/owltools)** - the command line tool used to download ontologies and access reasoners from the [OWLAPI](https://github.com/owlcs/owlapi)  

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

<br>

The current system uses four documents as instructions for building the knowledge graph. We call these instructions dependencies. We will briefly describe these dependencies here, but for more detailed information including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

Users' who would like assistance with correctly assembling these documents should run the [`generates_dependency_documents.py`](https://github.com/callahantiff/PheKnowLator/blob/master/pkt/generates_dependency_documents.py) script from the command line by:

```bash
python3 pkt/generates_dependency_documents.py
```

<br>  

***

### Maps and Filtering Data  
***  
**Wiki Page:** [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)  
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)    

<br>

Prior to generating the required input dependency documents, the first step is to prepare the files needed to create mappings between identifiers and files that will be used to build the edges in the knowledge graph. The Jupyter Notebook referenced above documents the different files that were created and assists in their creation. 

<br>  

***
### Build Knowledge Graph  
***  
The knowledge graph build algorithm has been designed to run from three different stages of development: `full` (runs the full knowledge graph build, except graph closure), `partial` (runs the build algorithm up through merging ontologies adding edge data, which excludes closure, the removal of metadata, and the creation of edge lists), and `post-closure` (searches for a closed knowledge graph `.owl` file and then performs the steps to remove owl semantics metadata and create edge lists).

**How to Select a Build Type:**

Build Type | Description | Use Cases  
:--: | -- | --   
`full` | Runs all build steps in the algorithm | You want to build a knowledge graph and will not use a reasoner  
`partial` | Runs all of the build steps in the algorithm through edges<br><br> If `node_data` is provided, it will not be added to the knowledge graph, but instead used to filter the edges such that only those edges with valid node metadata are added to the knowledge graph<br><br> Node metadata can always be added to a `partial` built knowledge graph by running the build as `post-closure` | You want to build a knowledge graph and plan to run a reasoner over it<br><br> You want to build a knowledge graph, but do not want to include node metadata, filter OWL semantics, or generate triple lists  
`post-closure` | Assumes that a reasoner was run over a knowledge graph and that the remaining build steps should be applied to a closed knowledge graph. The remaining build steps include determining whether OWL semantics should be filtered and creating and writing triple lists | You have run the `partial` build, ran a reasoner over it, and now want to complete the algorithm<br><br> You want to use the algorithm to process metadata and owl semantics for an externally built knowledge graph

***

#### The Knowledge Graph is Built Using the Following Steps: 

**STEP 1: Download and process Ontology Data**  
**Wiki Page:** [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)      
**Output:**  
- [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt)  
- [`edge_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/edge_source_list.txt)  

<br>

_Ontology Data_    
All ontology data sources listed in [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt) and on the [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources) page are downloaded. The **[`OWLTools`](https://github.com/owlcollab/owltoolshttps://github.com/owlcollab/owltools)** command line tool is used to download all ontologies. This tool is useful because it ensures that all ontologies imported by the ontology being downloaded are also downloaded and merged together. The following call is made for each ontology, using the the [`http://purl.obolibrary.org/obo/go.owl`](http://purl.obolibrary.org/obo/go.owl) as an example:  

```bash
./resources/lib/owltools http://purl.obolibrary.org/obo/go.owl --merge-import-closure -o ./resources/processed_data/go_with_imports.owl
```

<br>

_Linked Open Data_      
All non-ontology data sources listed in the [`edge_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/edge_source_list.txt) file and on the [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources) page are downloaded. For the majority of data sources, the data are downloaded from a url and saved to a directory.  

<br>

***
**STEP 2: Merge Ontologies**    
Merge ontologies using the [OWLTools API](https://github.com/owlcollab/owltools/wiki).

After the ontologies have been merged, there are several steps taken that must be performed before the edge data can be added:  
- <u>Handling Merge Errors</u>: One of the many benefits of using `OWL Tools` is that it will print any errors that occur when merging the ontologies. Most often, it identifies [`punning`]() errors, which result from the redeclaration of the following `ObjectProperties` to `AnnotationProperties`. In these situations, the redeclared `AnnotationProperties` are removed from the merged ontologies.  
- <u>Class Alignment</u>: As much as we would like alignment between ontologies, often times we have several classes, which are the same, but are not connected (e.g. Protein, which occurs in the [Sequence Ontology](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#sequence-ontology), [Protein Ontology](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#protein-ontology), and [CheBI](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#chebi-ontology---lite)). While there are many ways one can handle repairing this, we handle it by making all classes a subclass of the primary ontology for that domain. In the protein example, we make the protein classes in the [Sequence Ontology](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#sequence-ontology) and [CheBI](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#chebi-ontology---lite) a subclass of the [Protein Ontology](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#protein-ontology) protein class.      
- <u>Non-Ontology Class Normalization</u>:  

_NOTE._ These steps are important and may require consulting with an expert. Thus, PheKnowLator does not provide code to accommodate the first two bullet points. Please make sure that the merged ontology file used when building PheKnowLator points to a cleaned ontology.

<br>

***
**STEP 3: Build Edge Lists from Non-Ontology Data**   
**Output:** [`Master_Edge_List_Dict.json`](https://www.dropbox.com/s/4j0vrwx26dh8hd1/Master_Edge_List_Dict.json?dl=1)

To add data that is not from an ontology, we need to create new ontology annotations. This is done in two ways depending on how the user wants to build the knowledge graph: (1) Instances - Asserting a new relation between the instance and an instance of the ontology class the instance is joined with; (2) Subclasses - Asserting a new relation between the subclass of the ontology class. 


**Instances**  
Data that is not part of an existing ontology is connected to an existing ontology class by creating an instance of an existing ontology class via `rdf:Type` and then connecting the data to that instance of the ontology class.

<u>Example</u>: Morphine ➞ `isSubstanceThatTreats` ➞ Migraine  
  - We would need to create two new axioms:  
    - `isSubstanceThatTreats`(Morphine, x<sub>1</sub>)  
    - `instanceOf`(x<sub>1</sub>, Migraine)  
  -  While the instance of the HP class Migraines can be treated as an anonymous node in the knowledge graph, we 
   generate a new international resource identifier for each asserted instance.  

<br>

**Subclasses**  
Data that is not part of an existing ontology is connected to an existing ontology class via `rdfs:subClassOf`. This method allows the newly added data to have `rdf:Type` `owl:Class`.  

<u>Example</u>: ATP(4-) ➞ `participatesIn` ➞ Regulation of TP53 Degradation  
  - We would need to create three new axioms:  
    - `subClassOf`(Regulation of TP53 Degradation, Pathway)    
    - `rdfType`(Regulation of TP53 Degradation, `owl:Class`)  
    - `participatesIn`(ATP(4-), Regulation of TP53 Degradation)

<br>

***
**STEP 4: Handle Knowledge Graph Relations and Node Metadata**  
**Wiki Pages:** [Relations Data](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#relations-data), [Node Metadata](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#node-metadata)      
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)   
**Output:**  See each release sub-wiki page for details      

<br>

_Relations_     
PheKnowLator can be built using a single set of provided relations (i.e. the `owl:ObjectProperty` or edge which is used to connect the nodes in the graph) with or without the inclusion of each relation's inverse. The `owl:inverseOf` property is used to identify each relation's inverse. To make it easier to look up the inverse relations when building the knowledge graph, each relation/inverse relation pair is listed twice, for example:  
- [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) `owl:inverseOf` [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025)  
- [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) `owl:inverseOf` [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) 

<br>

_Node Metadata_   
The knowledge graph can be built with or without the inclusion of instance node metadata (i.e. labels, descriptions or definitions, and synonyms).

| **Metadata Type** | **Definition** | **Metadata**  | 
| :---: | :--- | :--- | 
| ID | Node identifiers for instance data sources | `5620` |
| Label | The primary label or name for the node | `LANCL2` |       
| Description | A definition or other useful details about the node | `Lanc Like 2` is a `protein-coding` gene that is located on chromosome `7` (map_location: `7p11.2`) |        
| Synonym | Alternative terms used for a node | `GPR69B`, `TASP`, `lanC-like protein 2`, `G protein-coupled receptor 69B`, `LanC (bacterial lantibiotic synthetase component C)-like 2`, `LanC lantibiotic synthetase component C-like 2`, `testis-specific adriamycin sensitivity protein` |  

<br>

***
**STEP 5: Remove OWL Semantics**. 
The knowledge graph can be built with or without the inclusion of edges that contain OWL Semantics.
  - <u>No OWL Semantics</u>: The knowledge graph has been filtered such that all edges which are not `RDFResources` are removed in addition to removing all `instance-rdf:Type-owl:NamedIndividual` or `instance-rdf:Type-owl:Class` triples.  
  - <u>OWL Semantics</u>: The knowledge graph has not been filtered.  

More more information on how OWL-encoded classes and triples are filtered, please see the **[`OWL-NETS 2.0`](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)** wiki.

<br>

***
**STEP 6: Generate Edge Lists**  
To make the knowledge graph useful for a wide range of use cases, several versions of the knowledge graph will be saved. In addition to making the `.owl` file available, we have also saved two versions of the knowledge graph as edge lists. The versions are:  
1. Edge list with numerical node labels  
2. Edge list with `URI` node labels  

For both edge lists, we there is a `.txt` file that contains the node labels provided by the original data sources.   

<br>  

***
### Close Knowledge Graph  
***   
Semantic reasoners work by inferring logical consequences from a set of asserted axioms, which makes them useful for classification, debugging, and querying. 

We are in the process of determining the best reasoner to use. Please see the [Reasoner Evaluation](https://github.com/callahantiff/PheKnowLator/wiki/Reasoner-Evaluation) Wiki page for more information on this analysis. If you'd like to close the graph, you can use the reasoners that are available in [OWLTools API](https://github.com/owlcollab/owltools/wiki). If you have installed it, then run this from the command line from project directory root:   

  ```bash
./resources/lib/owltools ./resources/knowledge_graphs/[input_graph_filename.owl] --reasoner elk --run-reasoner --assert-implied -o resources/knowledge_graphs/[output_graph_name]_Closed_ELK.owl
```

Once you have closed the knowledge graph, make sure that you include `_Closed<<reasoner_name>>` in the filename and put it in the `.resources/knowledge_graphs/relations_only` or `.resources/knowledge_graphs/inverse_relations` directory.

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