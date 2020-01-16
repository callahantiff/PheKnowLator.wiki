***  

# Building PheKnowLator    
On this page, we will describe why and how we built PheKnowLator (_"Phenotype Knowledge Translator"_). This page will provide an overview of the build process, including a short description of the technical dependencies. 

* [Technical Dependencies](technical-dependencies)  
* [Knowledge Graph Construction](#knowledge-graph-construction)  

 
*** 

## Technical Dependencies  
- **[`Python 3.6`](https://docs.python.org/3/whatsnew/3.6.html)** - the specific libraries are listed in the [`requirements.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/requirements.txt) file  
- **[`OWLTools`](https://github.com/owlcollab/owltools)** - the command line tool used to download ontologies and access reasoners from the [OWLAPI](https://github.com/owlcs/owlapi)  

<br>  

***

## Knowledge Graph Construction  
The [`main.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/main.ipynb) Juptyper notebook provides a user-friendly walk through of the knowledge graph build process. The primary steps involved in this process include: 

* [Create Knowledge Representation](#create-knowledge-representation)  
* [Maps and Filtering Data](#maps-and-filtering-data)  
* [Prepare Input Dependencies](#prepare-input-dependencies)  
* [Download and process Edge Data](#download-and-process-ontology-data)  
* [Prepare Knowledge Graph Relations and Metadata](#prepare-knowledge-graph-relations-and-metadata)  
* [Build Knowledge Graph](#build-knowledge-graph)   
* [Create Mechanism Embeddings](#create-mechanism-embeddings)  

<br>  

***

### Create Knowledge Representation  
The first step to building a knowledge graph is to design the blueprint or knowledge representation. A PhD-level biologist was consulted when developing our knowledge representation of the mechanisms underlying human disease. An example knowledge representation is shown in the figure below.

<br>

<img src="https://user-images.githubusercontent.com/8030363/71141680-32f53180-21d2-11ea-97b7-8131a6fca2e9.png" width="700" height="400">

<br><br>   

In this figure, the color of the square represents the data type: yellow (_class_: ontologies used for `owl:Class`), green (ontologies for `owl:objectProperties`), and purple (_instance_: publicly available and/or Linked Open Data sources). It should be noted that the DOID is an ontology, but in this representation it is treated as instance.

<br> 

The figure above contains the following edge types:  
- Phenotypes ➞ Genes    
- Phenotypes ➞ Diseases  
- Biological processes, Molecular Functions, and Cellular Locations ➞ Genes  
- Biological processes, Molecular Functions, and Cellular Locations ➞ Pathways  
- Chemicals ➞ Genes 
- Chemicals ➞ Genes  
- Chemicals ➞ Diseases   
- Genes ➞ Genes 
- Genes ➞ Disease  
- Genes ➞ Pathways  
- Pathways ➞ Disease  

<br> 

***

###  Maps and Filtering Data  
**Wiki Page:** [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)  
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)    
**Output:** [`Master_Edge_List_Dict.json`](https://www.dropbox.com/s/4j0vrwx26dh8hd1/Master_Edge_List_Dict.json?dl=1)

<br>

Prior to generating the required input dependency documents, the first step is to prepare the files needed to create mappings between identifiers and files that will be used to build the edges in the knowledge graph. The Jupyter Notebook referenced above documents the different files that were created and assists in their creation. 

<br>  

***

### Prepare Input Dependencies
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)   

<br>

The current system uses four documents as instructions for building the knowledge graph. We call these instructions dependencies. We will briefly describe these dependencies here, but for more detailed information including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

Users' who would like assistance with correctly assembling these documents should run the [`CreatesInputDocuments.py`](https://github.com/callahantiff/PheKnowLator/blob/master/scripts/python/CreatesInputDocuments.py) script from the command line by:

```bash
python ./scripts/python/CreatesInputDocuments.py
```

<br>  

***

### Download and process Ontology Data  
**Wiki Page:** [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)      
**Output:**  
- [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt)  
- [`class_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/class_source_list.txt)  
- [`instance_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/instance_source_list.txt)

<br>

**Ontology Data**  
All ontology data sources listed in [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt) and on the [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources) page are downloaded. The **[`OWLTools`](https://github.com/owlcollab/owltoolshttps://github.com/owlcollab/owltools)** command line tool is used to download all ontologies. This tool is useful because it ensures that all ontologies imported by the ontology being downloaded are also downloaded and merged together. The following call is made for each ontology, using the the [`http://purl.obolibrary.org/obo/go.owl`](http://purl.obolibrary.org/obo/go.owl) as an example:  

```bash
./resources/lib/owltools http://purl.obolibrary.org/obo/go.owl --merge-import-closure -o ./resources/processed_data/go_with_imports.owl
```

<br>

**Linked Open Data**    
All non-ontology data sources listed in the [`class_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/class_source_list.txt) and [`instance_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/instance_source_list.txt) files and on the [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources) page are downloaded. For the majority of data sources, the data are downloaded from a url and saved to a directory.  

<br>  

***

### Prepare Knowledge Graph Relations and Metadata  
**Wiki Pages:** [Relations Data](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#relations-data), [Node Metadata](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#node-metadata)      
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb)   
**Output:**  See each release sub-wiki page for details      

<br>

**Relations**   
PheKnowLator can be built using a single set of provided relations (i.e. the owl:ObjectProperty or edge which is used to connect the nodes in the graph) with or without the inclusion of each relation's inverse. The `owl:inverseOf` property is used to identify each relation's inverse. To make it easier to look up the inverse relations when building the knowledge graph, each relation/inverse relation pair is listed twice, for example:  
- [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) `owl:inverseOf` [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025)  
- [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) `owl:inverseOf` [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) 

<br>

**Node Metadata**   
The knowledge graph can be built with or without the inclusion of instance node metadata (i.e. labels, descriptions or definitions, synonyms, and DbXrefs).

| **Metadata Type** | **Definition** | **Metadata**  | 
| :---: | :--- | :--- | 
| ID | Node identifiers for instance data sources | `ENST00000000412` |
| Label | The primary label or name for the node | `M6PR` |       
| Description | A definition or other useful details about the node | This transcript was transcribed from `Mannose-6-Phosphate Receptor, Cation Dependent`, a `protein-coding gene` that is located on chromosome `12` (map_location: `12p13.31`) |        
| Synonym | Alternative terms used for a node | `CD-M6PR, CD-MPR, MPR 46, MPR-46, MPR46, SMPR, cation-dependent mannose-6-phosphate receptor, 46-kDa mannose 6-phosphate receptor, CD Man-6-P receptor, Mr 46,000 Man6PR, small mannose 6-phosphate receptor` |        
| DbXref | Mapped identifiers used when constructing the knowledge graph | `4074` |    


<br>  

***

### Build Knowledge Graph  
All edges in the knowledge graph have been hand-picked from the [Relation Ontology](http://www.obofoundry.org/ontology/ro.html). In this ontology, there are some edges that have an associated inverse edges (e.g. `located in` and `location of`). To best accommodate all potential users, we generate versions of the knowledge graphs with and without inverse edges. The knowledge graph is built using the following steps:  

**1. Merge Ontologies:** Merge ontologies using the [OWLTools API](https://github.com/owlcollab/owltools/wiki)

<br>   

**2. Express New Ontology Concept Annotations:** To add data that is not from an ontology, we need to create new ontology annotations. This is done by asserting a new relation between the instance and an instance of the ontology class the instance is joined with.

For example to assert the following relations:  Morphine ➞ `isSubstanceThatTreats` ➞ Migraine  
  - We would need to create two new axioms: `isSubstanceThatTreats`(Morphine, x<sub>1</sub>) and `instanceOf`(x<sub>1</sub>, Migraine)  
  -  While the instance of the HP class Migraines can be treated as an anonymous node in the knowledge graph, we 
   generate a new international resource identifier for each asserted instance.  

<br>   

**3. Close Knowledge Graph:** The knowledge graph is deductively closed by using the OWL 2 EL reasoner, ELK via Protégé v5.1.1. ELK is able to classify instances and supports inferences over class hierarchies and object properties. inference over disjointness, intersection, and existential quantification (ontology class hierarchies).

We are in the process of determining the best reasoner to use. Please see the [Reasoner Evaluation](https://github.com/callahantiff/PheKnowLator/wiki/Reasoner-Evaluation) Wiki page for more information on this analysis. 

<!--
Remove `owl:disjointWith` Axioms:** The next step is to remove specific properties we know will cause errors when running logical reasoners. All edges containing the following properties need to be removed:  

**`http://www.w3.org/2002/07/owl#disjointWith`**
>The disjointness of a set of classes can be expressed using the `owl:disjointWith` constructor. It guarantees 
that an individual that is a member of one class cannot simultaneously be an instance of a specified other 
class. [W3C Definition](https://www.w3.org/TR/owl-guide/) 
-->

<br>

**4. Generate Edge Lists:** To make the knowledge graph useful for a wide range of use cases, several versions of the knowledge graph will be saved. In addition to making the `.owl` file available, we have also saved two versions of the knowledge graph as edge lists. The versions are:  
1. Edge list with numerical node labels  
2. Edge list with `URI` node labels  

For both edge lists, we there is a `.txt` file that contains the node labels provided by the original data sources.   

<br>  

***

###  Create Mechanism Embeddings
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