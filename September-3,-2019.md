<img src="https://user-images.githubusercontent.com/8030363/106307643-d3fb4c00-621c-11eb-9c22-c2b7329db4a8.png" style="vertical-align:middle">

***    

## PKT Human Disease Knowledge Graph Benchmark Builds (`v1.0.0`)    
### Build Date: `September 03, 2019`

>Please note that all resources linked below redirect to a publicly Google Cloud Storage bucket where all data are publicly accessible. Routing users from this wiki page is perfectly safe and allows us to avoid requiring users to have a Google account and login to download data. If you have any questions or concerns, please email the project maintainer at [callahantiff@gmail.com](callahantiff@gmail.com).

📚 For additional information on the builds please see the following [README](https://github.com/callahantiff/PheKnowLator/tree/master/builds#readme)  
🗂 For additional information on the KG file types please see the following [Wiki page](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction#table-knowledge-graph-build-output)

<br>

## Required Input Documents  
- [resource_info.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.0.0/build_10MAY2020/dependencies/resource_info.txt)  
- [edge_source_list.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.0.0/build_10MAY2020/dependencies/edge_source_list.txt)  
- [ontology_source_list.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.0.0/build_10MAY2020/dependencies/ontology_source_list.txt)

<br>

## Data  
---

**Data Download Date:** November 30, 2018 - [Data Source Details](https://github.com/callahantiff/PheKnowLator/wiki/v1-Data-Sources)

_**Ontologies**_
Downloaded Resource Information: [Ontologies](https://www.dropbox.com/s/yjljafrnucwkq14/ontology_source_list.txt?dl=0)
- [Gene Ontology](http://purl.obolibrary.org/obo/go.owl)  
- [Human Phenotype Ontology](http://purl.obolibrary.org/obo/hp.owl)  

_**Classes**_
**Downloaded Resource Information:** [Classes](https://www.dropbox.com/s/escd0j73ofhuf2m/class_source_list.txt?dl=0)
- [Human Disease Ontology](http://purl.obolibrary.org/obo/doid.owl)  
- [Gene Ontology: gene associations](http://geneontology.org/gene-associations/goa_human.gaf.gz)  
- [Reactome: gene associations](https://reactome.org/download/current/gene_association.reactome)  
- [Human Phenotype Ontology: all source annotations - genes to phenotypes](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt)  
- [Human Phenotype Ontology: all source annotations - diseases to genes to phenotypes](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSt)  

_**Instances**_
**Downloaded Resource Information:** [Instances](https://www.dropbox.com/s/5lwovtst3pr0ugb/instance_source_list.txt?dl=0)  
- [CTD: chemicals-genes](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz)  
- [CTD: chemicals-pathways](http://ctdbase.org/reports/CTD_chem_pathways_enriched.tsv.gz)  
- [CTD: chemicals-diseases](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz)  
- [CTD: genes-pathways](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz)  
- [CTD: diseases-pathways](http://ctdbase.org/reports/CTD_diseases_pathways.tsv.gz)  
- [STRING DB: Proteins](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz)  
- [String DB: entrez gene mappings](https://string-db.org/mapping_files/entrez_mappings/entrez_gene_id.vs.string.v10.28042015.tsv)  

<br>

--- 
--- 

## Knowledge Graphs 
---  

**Knowledge Representation**  
We worked with a PhD-level biologist to develop a knowledge representation (see the figure below) that modeled mechanisms underlying human disease. 

![image](https://github.com/callahantiff/PheKnowLator/assets/8030363/fe9f8b96-e2fa-413c-b4db-21fa586c6423)
<br>

To do this, we manually mapped all possible combinations of the following six node types:  
- Humans Diseases
- Human Phenotypes
- Human Genes
- Gene Ontology concepts
- Reactome Pathways
- Chemicals

As shown in the figure above, the [Basic Formal Ontology](http://basic-formal-ontology.org/) and [Relation Ontology](https://github.com/oborel/obo-relations/) ontologies were then used to create edges between the node types. 

<br>

As shown in this figure, the following edge-types were created:
- **Phenotypes-Genes:** The [Human Phenotype Ontology (HP)](http://purl.obolibrary.org/obo/hp.owl) provides [phenotype-Entrez gene annotations](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt) that were used to map 6,651 HP classes to 120,288 Entrez genes.  
- **Phenotypes-Diseases:** The [HP](http://purl.obolibrary.org/obo/hp.owl) provides [HP-DOID-Gene annotations](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastStableBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt) that were used to map 5,438 HP concepts to 43,817 DOID concepts.  
- **Biological processes, Molecular Functions, and Cellular Locations-Genes:** The [Gene Ontology (GO)](http://purl.obolibrary.org/obo/go.owl) provides [GO-Gene annotations](http://geneontology.org/gene-associations/goa_human.gaf.gz) that were used to map 17,505 GO concepts to 265,002 Entrez genes.  
- **Biological processes, Molecular Functions, and Cellular Locations-Pathways-Pathways:** [Reactome](https://reactome.org/) provides [GO-Gene links](https://reactome.org/download/current/gene_association.reactome) that were used to map 17,906 pathways to 1,910 biological processes, molecular functions, and cellular locations.  
- **Chemicals-Pathways:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-pathway links](http://ctdbase.org/reports/CTD_chem_pathways_enriched.tsv.gz) that were used to map 8,886 MESH concepts to 711,043 Reactome pathways.  
- **Chemicals-Genes:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-Gene links](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz) that were used to map 8,881 MESH concepts 410,379 Entrez genes.  
- **Chemicals-Diseases:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Chemical-Disease links](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz) that were used to map 14,238 MESH concepts 1,216,900 DOID concepts.  
- **Genes-Genes:** The[STRING Database](https://string-db.org/) provides [Gene-Gene links](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz) that were used to create 594,100 gene-gene interactions. When generating these mappings, only the inferred protein-protein relationships considered to be high confidence were used (score of 700 or better).  
- **Genes-Disease:** Mappings between genes and diseases were retrieved from [DisGeNet](http://www.disgenet.org/web/DisGeNET/menu) via SPARQL endpoint and used to map 6,051 Entrez genes to 20,452 DOID concepts.  
- **Genes-Pathways:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Gene-Pathway links](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz) that were used to map 110,370 Entrez genes to 107,029 Reactome pathways.  
- **Pathways-Disease:** The [Comparative Toxicogenomics Database (CTD)](http://ctdbase.org/) provides [Pathway-Disease links](http://ctdbase.org/reports/CTD_diseases_pathways.tsv.gz) that were used to map 1,818 Reactome pathways to 106,727 DOID concepts.

**Knowledge Graph**
The knowledge graph represented above was built using the following steps:
Merge Ontologies: Merge ontologies using the [OWL Tools API](https://github.com/owlcollab/owltools/wiki)  
Express New Ontology Concept Annotations: Create new ontology annotations by asserting a relation between the instance and an instance of the ontology class. For example to assert the following relations:   
> [Morphine](https://www.ncbi.nlm.nih.gov/mesh/68009020) --> [is substance that treats](https://www.ebi.ac.uk/ols/ontologies/ro/properties?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FRO_0002606) --> [Migraine](https://hpo.jax.org/app/browse/term/HP:0002076)
>
> We would need to create two axioms:  
> - isSubstanceThatTreats(Morphine, x1)  
> - instanceOf(x1, Migraine)  

While the instance of the HP class hemiplegic migraines can be treated as an anonymous node in the knowledge graph, we generate a new international resource identifier for each newly generated instance.

**Deductively Close Knowledge Graph:** The knowledge graph is deductively closed by using the OWL 2 EL reasoner, ELK via Protégé v5.1.1. ELK is able to classify instances and supports inferences over class hierarchies and object properties. inference over disjointness, intersection, and existential quantification (ontology class hierarchies).

**Generate Edge List:** The final step before exporting the edge list is to remove any nodes that are not biologically meaningful or would otherwise reduce the performance of machine learning algorithms and the algorithm used to generate embeddings.

<br>

#### 🚨 Scroll to the <u>right</u> 👉 to see all of the available data 🚨

<table>
<tr>
  <th colspan="2" align="center">All Builds</th>
</tr>
<tr>
  <td colspan="2" >
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/PheKnowLator_v1_ClassInstancesOnly_KG.owl">PheKnowLator_v1_ClassInstancesOnly_KG.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/PheKnowLator_v1_ClassInstancesOnly_KG_ClassInstanceMap.json">PheKnowLator_v1_ClassInstancesOnly_KG_ClassInstanceMap.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/PheKnowLator_v1_Full_KG.owl">PheKnowLator_v1_Full_KG.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/PheKnowLator_v1_Full_KG_NoDisjointness.owl">PheKnowLator_v1_Full_KG_NoDisjointness.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/PheKnowLator_v1_MergedOntologies_BioKG.owl">PheKnowLator_v1_MergedOntologies_BioKG.owl</a>
  </td>
</tr>
<tr>
  <th colspan="1" align="center">Closed KGs</th>
  <th colspan="1" align="center">Not Closed KGs</th>
</tr>   
<tr>
  <td>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_Closed_Triples_Integer_Labels_Map.json">PheKnowLator_v1_Full_BioKG_Closed_Triples_Integer_Labels_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK.owl">PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Reasoner_RESULTS.txt">PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Reasoner_RESULTS.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Triples_Integers.bcsr">PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Triples_Integers.bcsr</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Triples_Integers.txt">PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Triples_Labels.txt">PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_ELK_Triples_Labels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_NoMetadataNodes.owl">PheKnowLator_v1_Full_BioKG_NoDisjointness_Closed_NoMetadataNodes.owl</a>
  </td>
  <td>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_NoMetadataNodes.owl">knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_NoMetadataNodes.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_Triples_Integers.txt">knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_Triples_Integers_.bcsr">knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_Triples_Integers_.bcsr</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_Triples_Labels.txt">knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NoDisjointness_NotClosed_Triples_Labels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NotClosed_Triples_Integer_Labels_Map.json">knowledge_graphs/not_closed_knowledge_graphs/PheKnowLator_v1_Full_BioKG_NotClosed_Triples_Integer_Labels_Map.json</a>
  </td>
</tr> 
<tr>
  <th colspan="2" align="center">Embeddings</th>
</tr>
<tr>
  <td colspan="2" >
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/embeddings/closed_knowledge_graphs.zip">closed_knowledge_graphs.zip</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v1.0.0/build_03SEP2019/embeddings/not_closed_knowledge_graphs.zip">not_closed_knowledge_graphs.zip</a>
  </td>
</tr>
</table>

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Archived-Builds)    

***