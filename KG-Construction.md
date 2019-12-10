***  

# Building PheKnowLator   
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

A PhD-level biologist was consulted when developing our knowledge representation of the mechanisms underlying human disease.

<br>  

***

###  Maps and Filtering Data
Prior to generating the required input dependency documents, the first step is to prepare the files needed to create mappings between identifiers and files that will be used to perform filtering. The [`Creating_Mapping_Datas.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/Creating_Mapping_Datas.ipynb) file documents the different files that were created. 
- Ensembl IDs
- HPA tissue and cell types to an ontology  


<br>  

***

### Prepare Input Dependencies
The current system uses four documents as instructions for building the knowledge graph. We call these instructions dependencies. We will briefly describe these dependencies here, but for more detailed information including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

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

<br>  

***

### Close Knowledge Graph  
Should link to the sub-page on the reasoners. Also point to where the KG can be downloaded from.

<br>  

***

###  Create Mechanism Embeddings
Link to the different types of methods explored for embedding the KG. Also point to where the KG embeddings can be downloaded from.
