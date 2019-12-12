***  

# Building PheKnowLator -- IN PROGRESS   
On this page, we will describe why and how we built PheKnowLator (_"Phenotype Knowledge Translator"_). This page will include provide some background into the motivation for creating this knowledge graph, including some brief background on similar work. We will also provide an overview of the build process, including a short description of the technical dependencies. 

* [Background + Motivation](#background-and-motivation)  
* [Technical Dependencies](technical-dependencies)  
* [Knowledge Graph Construction](#knowledge-graph-construction)  

 
*** 


## Background and Motivation

<br>  

***


## Technical Dependencies     
- **[`Python 3.6`](https://docs.python.org/3/whatsnew/3.6.html)** - the specific libraries are listed in the [`requirements.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/requirements.txt) file  
- **[`OWLTools`](https://github.com/owlcollab/owltools)** - the command line tool used to access reasoners from the [OWLAPI](https://github.com/owlcs/owlapi)  

<br>  

***

## Knowledge Graph Construction  
This section is crafted to work like a guide and is intended to a more user friendly version of the [`main.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/main.ipynb) Juptyper notebook.

* [Create Knowledge Representation](#create-knowledge-representation)  
* [Maps and Filtering Data](#maps-and-filtering-data)  
* [Prepare Input Dependencies](#prepare-input-dependencies)  
* [Download and process Ontology Data](#download-and-process-ontology-data)  
* [Download Other Data](#download-other-data)  
* [Build Knowledge Graph](#build-knowledge-graph)  
* [Close Knowledge Graph](#close-knowledge-graph)  
* [Create Mechanism Embeddings](#create-mechanism-embeddings)  

<br>  

***

### Create Knowledge Representation  
The first step to building a knowledge graph is to design the blueprint or knowledge representation. One of the most important tasks to creating the knowledge representation is to outline the node and edge data. Not only does this tell you how the knowledge graph is constructed, but it also provides information regarding the 

A PhD-level biologist was consulted when developing our knowledge representation <!-- (see [Figure 1](https://github.com/callahantiff/PheKnowLator/wiki/v1.0.0/figure-1-knowledge-representation) below) --> of the mechanisms underlying human disease. 

The current representation contains the following node types:  
* Diseases   
* Phenotypes  
* Transcripts
* Genes  
* Variants  
* Proteins  
* Anatomy Structures (i.e. blood, serum, tissues, and organs)  
* Cell Types  
* Gene Ontology Concepts  
  - Biological Processes  
  - Molecular Functions 
  - Cellular Components  
* Pathways  
  - Complex  
  - Reaction   
* Chemicals 
  - Cofactors  
  - Catalysts  
* Immunizations/Vaccines  

<!-- As shown in [Figure 1](https://github.com/callahantiff/PheKnowLator/wiki/v1.0.0/figure-1-knowledge-representation), the [Basic Formal Ontology](http://basic-formal-ontology.org/) and [Relation Ontology](https://github.com/oborel/obo-relations/) ontologies were then used to create edges between the node types.

<br>

<img src="https://user-images.githubusercontent.com/8030363/65094681-3383ef00-d97b-11e9-989d-94b1c3ad73b8.png" width="800" height="500">

#### Figure 1. Knowledge Representation -->

<br>  

***

###  Maps and Filtering Data
Prior to generating the required input dependency documents, the first step is to prepare the files needed to create mappings between identifiers and files that will be used to perform filtering. The [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/Data_Preparation.ipynb) file documents the different files that were created. 
- Ensembl IDs
- HPA tissue and cell types to an ontology  


<br>  

***

### Prepare Input Dependencies
The current system uses four documents as instructions for building the knowledge graph. We call these instructions dependencies. We will briefly describe these dependencies here, but for more detailed information including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

- Normal vs. Abnormal KGs

<br>  

***

### Download and process Ontology Data  
For all ontologies, the full file that includes all imported ontologies is utilized.

-Filtering the ontologies

<br>  

***

### Download Other Data  
Linked data resources.  

<br>  

***

### Build Knowledge Graph  
Building a normal and abnormal KG -- describe the process

We built the knowledge graph built using the following steps:
- **Merge Ontologies:** Merge ontologies using the [OWL Tools API](https://github.com/owlcollab/owltools/wiki)
- **Express New Ontology Concept Annotations:** Create new ontology annotations by asserting a relation between the instance and an instance of the ontology class. For example to assert the following relations:  
    > **[Morphine](https://www.ncbi.nlm.nih.gov/mesh/68009020)** -->  _[is substance that treats](https://www.ebi.ac.uk/ols/ontologies/ro/properties?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FRO_0002606)_ --> **[Migraine](https://hpo.jax.org/app/browse/term/HP:0002076)**
    >
    > We would need to create two new axioms:  
    >  - _isSubstanceThatTreats(Morphine, x<sub>1</sub>)_  
    >  - _instanceOf(x<sub>1</sub>, Migraine)_  

    While the instance of the HP class Migraines can be treated as an anonymous node in the knowledge graph, we generate a new international resource identifier for each asserted instance.  


<br>  

***

### Close Knowledge Graph  
Should link to the sub-page on the reasoners. Also point to where the KG can be downloaded from.

- **Deductively Close Knowledge Graph:** The knowledge graph is deductively closed by using the OWL 2 EL reasoner, ELK via Protégé v5.1.1. ELK is able to classify instances and supports inferences over class hierarchies and object properties. inference over disjointness, intersection, and existential quantification (ontology class hierarchies).
- **Generate Edge List:** The final step before exporting the edge list is to remove any nodes that are not biologically meaningful or would otherwise reduce the performance of machine learning algorithms and the algorithm used to generate embeddings.

<br>  

***

###  Create Mechanism Embeddings
Link to the different types of methods explored for embedding the KG. Also point to where the KG embeddings can be downloaded from.

A [modified](https://github.com/bio-ontology-research-group/walking-rdf-and-owl) version of the [DeepWalk algorithm](https://github.com/xgfs/deepwalk-c) implemented in `C++` was implemented to generate molecular mechanism embeddings from the biomedical knowledge graph. Using this approach we generated two types of embeddings:  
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