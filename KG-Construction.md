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
* [Download and process Ontology Data](#download-and-process-ontology-data)  
* [Download Other Data](#download-other-data)  
* [Build Knowledge Graph](#build-knowledge-graph)  
* [Close Knowledge Graph](#close-knowledge-graph)  
* [Create Mechanism Embeddings](#create-mechanism-embeddings)  

<br>  

***

### Create Knowledge Representation  
The first step to building a knowledge graph is to design the blueprint or knowledge representation. A PhD-level biologist was consulted when developing our knowledge representation of the mechanisms underlying human disease. An example knowledge representation is shown in the figure below.

<br>

<img src="https://user-images.githubusercontent.com/8030363/71141680-32f53180-21d2-11ea-97b7-8131a6fca2e9.png" width="800" height="500">

<br><br>   

In this figure, the color of the square represents the data type: yellow (_class_: ontologies used for `owl:Class`), green (ontologies for `owl:objectProperties`), and purple (_instance_: publicly available and/or Linked Open Data sources). It should be noted that the DOID is an ontology, but in this representation it is treated as instance.

<br> 

The figure above contains the following edge types:  
- **Phenotypes-Genes:** The [Human Phenotype Ontology (HP)](http://purl.obolibrary.org/obo/hp.owl) provides  [phenotype-Entrez gene annotations](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt) that map 6,651 HP concepts to 120,288 Entrez genes.  
- **Phenotypes-Diseases:** The \[Human Phenotype Ontology (HP)](http://purl.obolibrary.org/obo/hp.owl) provides [HP-DOID-Gene annotations](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt) that map 5,438 HP concepts to 43,817 DOID concepts.  
- **Biological processes, Molecular Functions, and Cellular Locations-Genes:** The [Gene Ontology (GO)](http://purl.obolibrary.org/obo/go.owl) provides [GO-Gene annotations](http://geneontology.org/gene-associations/goa_human.gaf.gz) that map 17,505 GO concepts to 265,002 Entrez genes.  
- **Biological processes, Molecular Functions, and Cellular Locations-Pathways:** The [Reactome](https://reactome.org/) provides [GO-Gene links]((https://reactome.org/download/current/gene_association.reactome) that map 17,906 pathways to 1,910 biological processes, molecular functions, and cellular locations.  
- **Chemicals-Genes:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-pathway links](http://ctdbase.org/reports/CTD_chem_pathways_enriched.tsv.gz) that map 8,886 MESH concepts to 711,043 Reactome pathways.  
- **Chemicals-Genes:** The [CTD](http://ctdbase.org/) provides [Chemical-Gene links]((http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz) that map 8,881 MESH concepts 410,379 Entrez genes.  
- **Chemicals-Diseases:** The [CTD](http://ctdbase.org/) provides [Chemical-Disease links](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz) that map 14,238 MESH concepts 1,216,900 DOID concepts.  
- **Genes-Genes:** The [STRING Database](https://string-db.org/) provides [Gene-Gene links]((https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz) that results in 594,100 mappings. When generating these mappings, only the inferred protein-protein relationships considered to be high confidence were used (score of 700 or better).  
- **Genes-Disease:** Mappings between genes and diseases were retrieved from [DisGeNet](http://www.disgenet.org/web/DisGeNET/menu) via SPARQL endpoint. A total of 6,051 Entrez genes were mapped to 20,452 DOID concepts.  
- **Genes-Pathways:** The [CTD](http://ctdbase.org/) provides [Gene-Pathway links](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz) that mapped 110,370 Entrez genes to 107,029 Reactome pathways.  
- **Pathways-Disease:** The [CTD](http://ctdbase.org/) provides [Pathway-Disease links](http://ctdbase.org/reports/CTD_diseases_pathways.tsv.gz) that mapped 1,818 Reactome pathways to 106,727 DOID concepts.  


The current build ([v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)) contains the following node types:  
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

<br> 

***

###  Maps and Filtering Data
Prior to generating the required input dependency documents, the first step is to prepare the files needed to create mappings between identifiers and files that will be used to perform filtering. The [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/Data_Preparation.ipynb) file documents the different files that were created. 

<br>  

***

### Prepare Input Dependencies
The current system uses four documents as instructions for building the knowledge graph. We call these instructions dependencies. We will briefly describe these dependencies here, but for more detailed information including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page.  

<br>  

***

### Download and process Ontology Data  
All ontology data sources listed in [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt) and on the [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources) page are downloaded. The **[`OWLTools`](https://github.com/owlcollab/owltoolshttps://github.com/owlcollab/owltools)** command line tool is used to download all ontologies. This tool is useful because it ensures that all ontologies imported by the ontology being downloaded are also downloaded and merged together. The following call is made for each ontology, using the the [`http://purl.obolibrary.org/obo/go.owl`](http://purl.obolibrary.org/obo/go.owl) as an example:  

```bash
./resources/lib/owltools http://purl.obolibrary.org/obo/go.owl --merge-import-closure -o ./resources/processed_data/go_with_imports.owl
```

<br>  

***

### Download Other Data  
All non-ontology data sources listed in the [`normal_class_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/normal_class_source_list.txt)/[`abnormal_class_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/abnormal_class_source_list.txt) and [`normal_instance_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/normal_instance_source_list.txt)/[`abnormal_instance_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/abnormal_instance_source_list.txt) and on the [v2 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources) page are downloaded. For the majority of data sources, the data are downloaded from a url and saved to a `temp` directory within a local copy of the repository.   

<br>  

***

### Build Knowledge Graph  
In order to accommodate all potential users, several versions of the knowledge graph are built. Specifically, due to the experimental data sources we use (see [here](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#human-protein-atlas) for more detail), we will build a normal and abnormal version of the knowledge graph. For each of these versions, we will generate knowledge graphs with and without inverse edges (i.e. `owl:objectProperty`). In summary, we will generate the following knowledge graphs:  
- Normal Knowledge Graph  
  - Edges  
  - Edges + Inverse Edges  
- Abnormal Knowledge Graph  
  - Edges  
  - Edges + Inverse Edges

<br>

**The knowledge graph is built using the following steps:**  
**Merge Ontologies:** Merge ontologies using the [OWLTools API](https://github.com/owlcollab/owltools/wiki)
<br>   
**Express New Ontology Concept Annotations:** To add data that is not from an ontology, we need to create new ontology annotations. This is done by asserting a new relation between the instance and an instance of the ontology class the instance is joined with.

  For example to assert the following relations:  
    Morphine ➞ `isSubstanceThatTreats` ➞ Migraine  
   
  We would need to create two new axioms: `isSubstanceThatTreats`(Morphine, x<sub>1</sub>) and `instanceOf`(x<sub>1</sub>, Migraine) 

   While the instance of the HP class Migraines can be treated as an anonymous node in the knowledge graph, we 
   generate a new international resource identifier for each asserted instance.  
<br>   
**Remove `owl:disjointWith` Axioms:** The next step is to remove specific properties we know will cause errors when running logical reasoners. All edges containing the following properties need to be removed:  

**`http://www.w3.org/2002/07/owl#disjointWith`**
>The disjointness of a set of classes can be expressed using the owl:disjointWith constructor. It guarantees that an individual that is a member of one class cannot simultaneously be an instance of a specified other class. [W3C Definition](https://www.w3.org/TR/owl-guide/) 

<br>  

***

### Close Knowledge Graph  
The knowledge graph is deductively closed by using the OWL 2 EL reasoner, ELK via Protégé v5.1.1. ELK is able to classify instances and supports inferences over class hierarchies and object properties. inference over disjointness, intersection, and existential quantification (ontology class hierarchies).

We are in the process of determining the best reasoner to use. Please see the [Reasoner Evaluation](https://github.com/callahantiff/PheKnowLator/wiki/Reasoner-Evaluation) Wiki page for more information on this analysis. 

<br>

***  

### Generate Edge Lists    
To make the knowledge graph useful for a wide range of use cases, several versions of the knowledge graph will be saved. In addition to making the `.owl` file available, we have also saved two versions of the knowledge graph as edge lists. The versions are:  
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