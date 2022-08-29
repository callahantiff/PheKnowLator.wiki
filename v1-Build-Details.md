## Release: v1.0.0 (pre-release)

All data for this release are available through the following links:  
- [Google Cloud Storage](https://console.cloud.google.com/storage/browser/pheknowlator/release_v1.0.0?project=pheknowlator)  
- [Zenodo](https://zenodo.org/record/3830982#.X-6JqOlKgo8)  

## Data Sources
**Data Download Date:** November 30, 2018 - **[`Data Source Details`](https://github.com/callahantiff/PheKnowLator/wiki/v1-Data-Sources)**     

***

### Ontologies  
Downloaded Resource Information: [Ontologies](https://www.dropbox.com/s/yjljafrnucwkq14/ontology_source_list.txt?dl=0)
- [Gene Ontology](http://purl.obolibrary.org/obo/go.owl)
- [Human Phenotype Ontology](http://purl.obolibrary.org/obo/hp.owl)

### Classes  
Downloaded Resource Information: [Classes](https://www.dropbox.com/s/escd0j73ofhuf2m/class_source_list.txt?dl=0)
- [Human Disease Ontology](http://purl.obolibrary.org/obo/doid.owl)
- [Gene Ontology: gene associations](http://geneontology.org/gene-associations/goa_human.gaf.gz)
- [Reactome: gene associations](https://reactome.org/download/current/gene_association.reactome)
- [Human Phenotype Ontology: all source annotations - genes to phenotypes](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt)
- [Human Phenotype Ontology: all source annotations - diseases to genes to phenotypes](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSt)

### Instances  
Downloaded Resource Information: [Instances](https://www.dropbox.com/s/5lwovtst3pr0ugb/instance_source_list.txt?dl=0)
- [CTD: chemicals-genes](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz)
- [CTD: chemicals-pathways](http://ctdbase.org/reports/CTD_chem_pathways_enriched.tsv.gz)
- [CTD: chemicals-diseases](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz)
- [CTD: genes-pathways](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz)
- [CTD: diseases-pathways](http://ctdbase.org/reports/CTD_diseases_pathways.tsv.gz)
- [STRING DB: Proteins](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz)
- [String DB: entrez gene mappings](https://string-db.org/mapping_files/entrez_mappings/entrez_gene_id.vs.string.v10.28042015.tsv)

<br> 

***

## Knowledge Representation
We worked with a PhD-level biologist to develop a knowledge representation (see Figure 1 below) that modeled mechanisms underlying human disease. To do this, we manually mapped all possible combinations of the following six node types:  
1. Humans Diseases   
2. Human Phenotypes  
3. Human Genes  
4. Gene Ontology concepts  
5. Reactome Pathways  
6. Chemicals 

As shown in [Figure 1](https://github.com/callahantiff/PheKnowLator/wiki/v1.0.0/figure-1-knowledge-representation), the [Basic Formal Ontology](http://basic-formal-ontology.org/) and [Relation Ontology](https://github.com/oborel/obo-relations/) ontologies were then used to create edges between the node types. The downloaded resource information for generating this information can be accessed [here](https://www.dropbox.com/s/lyegt57269mvey3/resource_info.txt?dl=0).

#### Figure 1. Knowledge Representation
<img src="https://user-images.githubusercontent.com/8030363/63867692-88cb7280-c972-11e9-9963-a437c4b63d9f.png" width="800" height="500">


As shown in this figure, the following edge-types were created:
- **Phenotypes-Genes:** The [Human Phenotype Ontology (HP)](http://purl.obolibrary.org/obo/hp.owl) provides [phenotype-Entrez gene annotations](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt) that were used to map 6,651 HP classes to 120,288 Entrez genes.
- **Phenotypes-Diseases:** The [HP](http://purl.obolibrary.org/obo/hp.owl) provides [HP-DOID-Gene annotations](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt) that were used to map 5,438 HP concepts to 43,817 DOID concepts.
- **Biological processes, Molecular Functions, and Cellular Locations-Genes:** The [Gene Ontology (GO)](http://purl.obolibrary.org/obo/go.owl) provides [GO-Gene annotations](http://geneontology.org/gene-associations/goa_human.gaf.gz) that were used to map 17,505 GO concepts to 265,002 Entrez genes.
- **Biological processes, Molecular Functions, and Cellular Locations-Pathways-Pathways:** [Reactome](https://reactome.org/) provides [GO-Gene links](https://reactome.org/download/current/gene_association.reactome) that were used to map 17,906 pathways to 1,910 biological processes, molecular functions, and cellular locations.
- **Chemicals-Pathways:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-pathway links](http://ctdbase.org/reports/CTD_chem_pathways_enriched.tsv.gz) that were used to map 8,886 MESH concepts to 711,043 Reactome pathways.
- **Chemicals-Genes:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-Gene links](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz) that were used to map 8,881 MESH concepts 410,379 Entrez genes.
- **Chemicals-Diseases:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-Disease links](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz) that were used to map 14,238 MESH concepts 1,216,900 DOID concepts.
- **Genes-Genes:** The[STRING Database](https://string-db.org/) provides [Gene-Gene links](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz) that were used to create 594,100 gene-gene interactions. When generating these mappings, only the inferred protein-protein relationships considered to be high confidence were used (score of 700 or better).
- **Genes-Disease:** Mappings between genes and diseases were retrieved from [DisGeNet](http://www.disgenet.org/web/DisGeNET/menu) via SPARQL endpoint and used to map 6,051 Entrez genes to 20,452 DOID concepts.
- **Genes-Pathways:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Gene-Pathway links](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz) that were used to map 110,370 Entrez genes to 107,029 Reactome pathways.
- **Pathways-Disease:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Pathway-Disease links](http://ctdbase.org/reports/CTD_diseases_pathways.tsv.gz) that were used to map 1,818 Reactome pathways to 106,727 DOID concepts.

<br> 

***

##  Knowledge Graph 
The knowledge graph represented above was built using the following steps:
- **Merge Ontologies:** Merge ontologies using the [OWL Tools API](https://github.com/owlcollab/owltools/wiki)
- **Express New Ontology Concept Annotations:** Create new ontology annotations by asserting a relation between the instance and an instance of the ontology class. For example to assert the following relations:  

    > **[Morphine](https://www.ncbi.nlm.nih.gov/mesh/68009020)** -->  _[is substance that treats](https://www.ebi.ac.uk/ols/ontologies/ro/properties?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FRO_0002606)_ --> **[Migraine](https://hpo.jax.org/app/browse/term/HP:0002076)**
    >
    > We would need to create two axioms:  
    >  - _isSubstanceThatTreats(Morphine, x<sub>1</sub>)_  
    >  - _instanceOf(x<sub>1</sub>, Migraine)_  

  While the instance of the HP class hemiplegic migraines can be treated as an anonymous node in the knowledge graph, we generate a new international resource identifier for each newly generated instance.  
- **Deductively Close Knowledge Graph:** The knowledge graph is deductively closed by using the OWL 2 EL reasoner, ELK via Protégé v5.1.1. ELK is able to classify instances and supports inferences over class hierarchies and object properties. inference over disjointness, intersection, and existential quantification (ontology class hierarchies).
- **Generate Edge List:** The final step before exporting the edge list is to remove any nodes that are not biologically meaningful or would otherwise reduce the performance of machine learning algorithms and the algorithm used to generate embeddings.

<br>

*** 

## Molecular Mechanism Embeddings  
A [modified](https://github.com/bio-ontology-research-group/walking-rdf-and-owl) version of the [DeepWalk algorithm](https://github.com/phanein/deepwalk) was implemented to generate molecular mechanism embeddings from the biomedical knowledge graph. A t-SNE plot of the dimensionality reduced mechanism embeddings is shown in [Figure 2](https://github.com/callahantiff/PheKnowLator/wiki/v1.0.0/figure-2-t-sne-plot-of-molecular-mechanisms) below. For this release, the hyperparameters were set to 512 dimensions, 100 walks, walk length of 20, and a window of 10.    


#### Figure 2. t-SNE Plot of Molecular Mechanisms
<img src="https://user-images.githubusercontent.com/8030363/63780530-818a6300-c8a5-11e9-8905-5bce531092bb.png" width="700" height="500">

<br>

*** 

## Generated Output  
- Knowledge Graph Output  
  - [`PheKnowLator_v1_MergedOntologies_KG.owl`](https://zenodo.org/record/3830982/files/PheKnowLator_v1_MergedOntologies_BioKG.owl?download=1)  
  - [`PheKnowLator_v1_Full_KG.owl`](https://zenodo.org/record/3830982/files/PheKnowLator_v1_Full_KG.owl?download=1)  
  - [`PheKnowLator_v1_Full_KG_NoDisjointness.owl`](https://zenodo.org/record/3830982/files/PheKnowLator_v1_Full_KG_NoDisjointness.owl?download=1)    
  - [`PheKnowLator_v1_ClassInstancesOnly_KG.owl`](https://zenodo.org/record/3830982/files/PheKnowLator_v1_ClassInstancesOnly_KG.owl?download=1)  
  - *Zipped Knowledge Graph Files*  
    - [`not_closed_knowledge_graphs`](https://zenodo.org/record/3830982/files/not_closed_knowledge_graphs.zip?download=1)     
    - [`closed_knowledge_graphs`](https://zenodo.org/record/3830982/files/closed_knowledge_graphs.zip?download=1)    

<br>   

- Embedding Output: [`embeddings.zip`](https://zenodo.org/record/3830982/files/embeddings.zip?download=1)


<br>  

___  
___

![](https://zenodo.org/badge/DOI/10.5281/zenodo.3830982.svg)

This project is licensed under Apache License 2.0 - see the [LICENSE.md](https://github.com/callahantiff/PheKnowLator/blob/master/LICENSE) file for details. If you intend to use any of the information on this Wiki, please provide the appropriate attribution by citing this repository:  

```
@software{callahan_tj_2019_3830982,
  author       = {Callahan, TJ and
                  William A. Baumgartner Jr and
                  Ignacio J. Tripodi and
                  Adrianne L. Stefanski and
                  Jordan M. Wyrwa and
                  Lawrence Hunter},
  title        = {PheKnowLator},
  month        = mar,
  year         = 2019,
  note         = {{Newer version of the v1.0.0 release that includes output data generated by this code.}},
  publisher    = {Zenodo},
  version      = {v.1.0.0},
  doi          = {10.5281/zenodo.3830982},
  url          = {https://doi.org/10.5281/zenodo.3830982}
}
```