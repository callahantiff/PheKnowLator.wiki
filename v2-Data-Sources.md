***  

# Release V2.0.0 Knowledge Graph Data Sources  

**Full Documentation:** [Release v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)  
**Rationale:** The goal of this build was to create a knowledge graph that represented human disease mechanisms and included the central dogma. The data sources utilized in this release include many of the sources used in the initial release, as well as some new data made available by the [Comparative Toxicogenomics Database](https://ctdbase.org/) and experimental data from the [Human Protein Atlas](https://www.proteinatlas.org/). 

* [Ontologies](#ontologies)  
* [Data Sources](#data-sources)  
* [Mapping and Filtering Data](#mapping-and-filtering-data)  

***  

## Ontologies  
### Cell Ontology   
**Release:** `2019-08-12` - **[`ontology download`](http://purl.obolibrary.org/obo/cl.owl)**   
**Homepage:** **[`GitHub`](https://github.com/obophenotype/cell-ontology)**   
**Citation:**  
> Bard J, Rhee SY, Ashburner M. [An ontology for cell types](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2005-6-2-r21). Genome Biology. 2005;6(2):R21. 

**Notes:** The Uber-Anatomy Ontology imports the full version of the Cell Ontology. This system utilizes that version of the ontology, but because we choose the version that imports the cell Ontology, we also acknowledge it here. We utilized the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`PRO`](http://www.obofoundry.org/ontology/pr.html)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`GO`](http://geneontology.org/)**.    

<br>  

### ChEBI Ontology - Lite  
**Release:** `2019-11-30` - **[`ontology download`](ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl)**   
**Homepage:** **[`https://www.ebi.ac.uk/chebi/`](https://www.ebi.ac.uk/chebi/)**  
**Citation:**  
> Hastings J, Owen G, Dekker A, Ennis M, Kale N, Muthukrishnan V, Turner S, Swainston N, Mendes P, Steinbeck C. [ChEBI in 2016: Improved services and an expanding collection of metabolites](https://academic.oup.com/nar/article-abstract/44/D1/D1214/2502583). Nucleic Acids Research. 2015;44(D1):D1214-9.

**Usage:**    

Subject | Predicate | Object 
:--:|:--:|:--:   
protein | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | cofactors
cofactors | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | proteins
 | | 
chemical | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | complex
complex | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | chemical
 | | 
chemical | [participates in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000056) | pathway
pathway | [has participant](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000057) | chemical
 | | 
chemical | [interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002434) | gene
gene | [interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002434) | chemical
 | | 
chemical | [substance that treats](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002606) | disease
disease | [is treated by substance](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002302) | chemical

<br>

### Gene Ontology     
**Release:** `2019-09-01` - **[`ontology download`](http://purl.obolibrary.org/obo/go.owl)**   
**Homepage:** **[`http://geneontology.org/`](http://geneontology.org/)**  
**Citations:**   
> Ashburner M, Ball CA, Blake JA, Botstein D, Butler H, Cherry JM, Davis AP, Dolinski K, Dwight SS, Eppig JT, Harris MA. [Gene ontology: tool for the unification of biology](https://www.nature.com/articles/ng0500_25). Nature Genetics. 2000;25(1):25.
> 
> The Gene Ontology Consortium. [The Gene Ontology Resource: 20 years and still GOing strong](https://academic.oup.com/nar/article/47/D1/D330/5160994). Nucleic Acids Research. 2018;47(D1):D330-8.

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`PRO`](http://www.obofoundry.org/ontology/pr.html)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**. Also using this resource to generate the following edge types:     

Subject | Predicate | Object 
:--:|:--:|:--:   
protein | [participates in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000056) | GO biological process  
GO biological process | [has participant](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000057) | protein  
 | | 
protein | [has function](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000085) | GO molecular function   
GO molecular function | [function of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000079) | protein   
 | | 
protein | [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) | GO cellular component  
GO cellular component | [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) | protein  
 | | 
GO biological process | [realized in response to](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0009501) | pathway 
 | |   
pathway | [has function](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000085) | GO molecular function     
GO molecular function | [function of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000079) | pathway  
 | |   
pathway | [has component](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002180) | GO cellular component   

<br>

### Human Disease Ontology    
**Release:** `2019-11-27` - **[`ontology download`](http://purl.obolibrary.org/obo/doid.owl)**   
**Homepage:** **[`http://disease-ontology.org/`](http://disease-ontology.org/)**  
**Citation:**  
> Schriml LM, Mitraka E, Munro J, Tauber B, Schor M, Nickle L, Felix V, Jeng L, Bearer C, Lichenstein R, Bisordi K. [Human Disease Ontology 2018 update: classification, content and workflow expansion](https://academic.oup.com/nar/article-abstract/47/D1/D955/5165342). Nucleic Acids Research. 2018;47(D1):D955-62.   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`GO`](http://geneontology.org/)**, **[`HPO`](https://hpo.jax.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**. Also using this resource to generate the following edge types:    

Subject | Predicate | Object 
:--:|:--:|:--:   
chemical | [substance that treats](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002606) | disease  
disease | [is treated by substance](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002302) | chemical  
 | | 
disease | [has symptom](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002452) | phenotype  
 | | 
pathway | [causes or contributes to condition](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0003302) | disease  

<br>

### Human Phenotype Ontology    
**Release:** `2019-06-16` - **[`ontology download`](http://purl.obolibrary.org/obo/hp.owl)**   
**Homepage:** **[`https://hpo.jax.org/`](https://hpo.jax.org/)**  
**Citation:**  
> Köhler S, Carmody L, Vasilevsky N, Jacobsen JO, Danis D, Gourdine JP, Gargano M, Harris NL, Matentzoglu N, McMurry JA, Osumi-Sutherland D. [Expansion of the Human Phenotype Ontology (HPO) knowledge base and resources](https://academic.oup.com/nar/article-abstract/47/D1/D1018/5198478). Nucleic Acids Research. 2018;47(D1):D1018-27.
   
**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`GO`](http://geneontology.org/)**, **[`PRO`](https://proconsortium.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**. Also using this resource to generate the following edge types:  

Subject | Predicate | Object 
:--:|:--:|:--:  
gene | [has phenotype](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002200) | phenotype  
phenotype | [phenotype of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002201) | gene  
 | | 
disease | [has symptom](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002452) | phenotype 

**Files:**  
- Disease-Phenotype relations: [`ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt)  
- Gene-Phenotype relations: [`ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt)  

<br>

### Protein Ontology    
**Release:** `2019-11-27` - **[`ontology download`](http://purl.obolibrary.org/obo/pro.owl)**   
**Homepage:** **[`https://proconsortium.org/`](https://proconsortium.org/)**  
**Citation:**  
> Natale DA, Arighi CN, Barker WC, Blake JA, Bult CJ, Caudy M, Drabkin HJ, D’Eustachio P, Evsikov AV, Huang H, Nchoutmboube J. [The Protein Ontology: a structured representation of protein forms and complexes](https://academic.oup.com/nar/article-abstract/39/suppl_1/D539/2508558). Nucleic Acids Research. 2010;39(suppl_1):D539-45.   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`GO`](http://geneontology.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`DOID`](http://disease-ontology.org/)**. Also using this resource to generate the following edge types:   

Subject | Predicate | Object 
:--:|:--:|:--:   
RNA | [ribosomally translates to](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002513) | protein  
protein | [ribosomal translation of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002512) | RNA  
 | | 
protein | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | protein  
protein | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | protein  
 | | 
protein | [participates in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000056) | pathway     
pathway | [has participant](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000057) | protein     
 | | 
protein | [participates in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000056) | GO biological process  
GO biological process | [has participant](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000057) | protein  
 | | 
protein | [has function](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000085) | GO molecular function   
GO molecular function | [function of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000079) | protein   
 | | 
protein | [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) | GO cellular component  
GO cellular component | [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) | protein  
 | | 
protein | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | complex  
complex | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | protein  
 | | 
protein | [participates in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000056) | reaction  
reaction | [has participant](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000057) | protein  
 | | 
protein | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | cofactor  
cofactor | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | protein 
 | | 
protein | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | catalyst  
catalyst | [molecularly interacts with](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002436) | protein 
 | | 
gene | [has gene product](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002205) | protein  
protein | [gene product of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0002204) | gene  

**Files:**  
- Protein ID Map: [`promapping.txt`](https://proconsortium.org/download/current/promapping.txt)  

<br>  

### Uber-Anatomy Ontology    
**Release:** `2019-06-27` - **[`ontology download`](http://purl.obolibrary.org/obo/uberon/ext.owl)**   
**Homepage:** **[`GitHub`](https://uberon.github.io/)**  
**Citation:**  
> Mungall CJ, Torniai C, Gkoutos GV, Lewis SE, Haendel MA. [Uberon, an integrative multi-species anatomy ontology](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-1-r5). Genome Biology. 2012;13(1):R5.   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`GO`](http://geneontology.org/)**, **[`PRO`](https://proconsortium.org/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**. Also using this resource to generate the following edge types:   

Subject | Predicate | Object 
:--:|:--:|:--:   
RNA | [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) | anatomical structure 
anatomical structure | [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) | RNA  

**Notes:** To filter this ontology to included human anatomy, we removed all  

<br>   

### Vaccine Ontology    
**Release:** `2019-08-12` - **[`ontology download`](https://github.com/vaccineontology/VO/blob/master/src/VO_merged.owl)**   
**Homepage:** **[`http://www.violinet.org/vaccineontology/`](http://www.violinet.org/vaccineontology/)**   
**Citations:**  
> He Y, Racz R, Sayers S, Lin Y, Todd T, Hur J, Li X, Patel M, Zhao B, Chung M, Ostrow J. [Updates on the web-based VIOLIN vaccine database and analysis system](https://academic.oup.com/nar/article-abstract/42/D1/D1124/1053128). Nucleic Acids Research. 2013;42(D1):D1124-32.  
>
> Xiang Z, Todd T, Ku KP, Kovacic BL, Larson CB, Chen F, Hodges AP, Tian Y, Olenzek EA, Zhao B, Colby LA. [VIOLIN: vaccine investigation and online information network](https://academic.oup.com/nar/article-abstract/36/suppl_1/D923/2505793). Nucleic Acids Research. 2007;36(suppl_1):D923-8.   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`GO`](http://geneontology.org/)**, **[`PRO`](https://proconsortium.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`DOID`](http://disease-ontology.org/)**.    

<br>

***  
***  

## Data Sources  
* [Edge Data Sources](#edge-data-sources)  

<br> 

### Edge Data Sources

### AmiGO2   
**Release:** `2019-07-02`; [`https://doi.org/10.5281/zenodo.3267438`](https://doi.org/10.5281/zenodo.3267438)    
**Homepage:** **[``]()**     
**Citation**   
> AmiGO: Carbon S, Ireland A, Mungall CJ, Shu S, Marshall B, Lewis S, AmiGO Hub, Web Presence Working Group. AmiGO: online access to ontology and annotation data. Bioinformatics. Jan 2009;25(2):288-289.
> (e.g. “2019-07-02” and “[doi:10.5281/zenodo.2529950](https://zenodo.org/record/2529950)”)  

**Files:**  
- GO Type (i.e. biological process, molecular function, or cellular component) relations: [AmiGO2 Gaf Browser](http://geneontology.org/docs/ontology-documentation/)  

<br> 

#### Comparative Toxicogenomics Database  
**Release:** `2019-08-30`   
**Homepage:** **[``]()**     
**Citations:**    
> Curated [chemical–gene interactions|chemical–disease|gene–disease] data were retrieved from the Comparative Toxicogenomics Database (CTD), MDI Biological Laboratory, Salisbury Cove, Maine, and NC State University, Raleigh, North Carolina. World Wide Web (URL: http://ctdbase.org/).  

> Davis AP, Grondin CJ, Johnson RJ, Sciaky D, McMorran R, Wiegers J, Wiegers TC, Mattingly CJ The Comparative Toxicogenomics Database: update 2019. Nucleic Acids Res. 2018 Sep 24.   

**Files:**  
- Chemical-Gene relations: [`CTD_chem_gene_ixns.tsv.gz`](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz)     
- Chemical-GO relations: [`CTD_pheno_term_ixns.csv.gz`](http://ctdbase.org/reports/CTD_pheno_term_ixns.csv.gz)         
- Chemical-Disease relations: [`CTD_chemicals_diseases.tsv.gz`](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz)    
- Disease-GOBP relations: [`CTD_Phenotype-Disease_biological_process_associations.csv.gz`](http://ctdbase.org/reports/CTD_Phenotype-Disease_biological_process_associations.csv.gz)           
- Disease-GOCC relations: [`CTD_Phenotype-Disease_cellular_component_associations.csv.gz`](http://ctdbase.org/reports/CTD_Phenotype-Disease_cellular_component_associations.csv.gz)      
- Disease-GOMF relations: [`CTD_Phenotype-Disease_molecular_function_associations.csv.gz`](http://ctdbase.org/reports/CTD_Phenotype-Disease_molecular_function_associations.csv.gz)      
- Gene-Pathway relations: [`CTD_genes_pathways.tsv.gz`](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz)  

<br>

### Human Protein Atlas  
**Release:** `HPA v19`; `Ensembl v92.38`  
**Homepage:** **[`https://www.proteinatlas.org/`](https://www.proteinatlas.org/)**          
**Citation:**  
> Uhlén M, Fagerberg L, Hallström BM, Lindskog C, Oksvold P, Mardinoglu A, Sivertsson Å, Kampf C, Sjöstedt E, Asplund A, Olsson I. [Tissue-based map of the human proteome](https://science.sciencemag.org/content/347/6220/1260419.short). Science. 2015;347(6220):1260419.

**Files:**  
- Normal tissue data: [`normal_tissue.tsv.zip`](https://www.proteinatlas.org/download/normal_tissue.tsv.zip)  
- RNA Consensus Tissue Gene Data: [`rna_tissue_consensus.tsv.zip`](https://www.proteinatlas.org/download/rna_tissue_consensus.tsv.zip)


<br>

### Reactome Pathway Database     
**Release:** `2019`        
**Homepage:** **[``]()**     
**Citation:**   
> Fabregat A, Jupe S, Matthews L, Sidiropoulos K, Gillespie M, Garapati P, Haw R, Jassal B, Korninger F, May B, Milacic M. The reactome pathway knowledgebase. Nucleic acids research. 2017 Nov 14;46(D1):D649-55.  

**Files:**  
- Chemical-Pathway relations: [`ChEBI2Reactome_All_Levels.txt`](https://reactome.org/download/current/ChEBI2Reactome_All_Levels.txt)   
- Pathway-Disease relations: [`Reactome2OMIM.txt`](https://reactome.org/download/current/Reactome2OMIM.txt)  
- Pathway-GO relations: [`gene_association.reactome`](https://reactome.org/download/current/gene_association.reactome)  

<br>

### STRING Database  
**Release:** `v10.5`  
**Homepage:** **[``]()**      
**Citation:**   
> Szklarczyk D, Franceschini A, Wyder S, Forslund K, Heller D, Huerta-Cepas J, Simonovic M, Roth A, Santos A, Tsafou KP, Kuhn M, Bork P, Jensen LJ, von Mering C.
> STRING v10: protein-protein interaction networks, integrated over the tree of life.
> Nucleic Acids Res. 2015 Jan; 43:D447-52.[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/25352553).   

**Files:**  
- Gene-Gene relations: [`9606.protein.links.v10.5.txt.gz`](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz)  
- String-Entrez relations: [`entrez_gene_id.vs.string.v10.28042015.tsv`](https://string-db.org/mapping_files/entrez_mappings/entrez_gene_id.vs.string.v10.28042015.tsv)  
 
<br>

### Uniprot Knowledgebase  
**Release:** `2019-09-01`  
**Homepage:** **[`https://www.uniprot.org/`](https://www.uniprot.org/)**         
**Citation:**   
> The UniProt Consortium, UniProt: a worldwide hub of protein knowledge, Nucleic Acids Research, Volume 47, Issue D1, 08 January 2019, Pages D506–D515, [https://doi.org/10.1093/nar/gky1049](https://academic.oup.com/nar/article/47/D1/D506/5160987)   

<br> 

***  
***  

## Mapping and Filtering Data  
There were several other files that were needed to map identifier data or to filter the ontologies and data files. Those resources are described below.  

* [Identifier Mapping Data](#identifier-mapping-data)  
* [Filtering Data](#filtering-data)   

***

### Identifier Mapping Data

### Mapping MESH to ChEBI  
**Release:** `2019-08-28` Manually created using the LOOM algorithm via the BioPortal REST API      
**Homepage:** **[`BioPortal`](http://data.bioontology.org/documentation)**     
**Citation:** N/A   
**Usage:**  
- Gene Ensembl IDs ➞ Transcript Ensembl IDs
- Gene Ensembl IDs ➞ Gene IDs  

**File:** [`MESH_CHEBI_MAP.txt`](https://www.dropbox.com/s/5nr87v5h6x8oc1b/MESH_CHEBI_MAP.txt?dl=0)  

<br>

### Mapping Transcript, Protein, and Gene Identifiers  
**Release:** `2019-11-13`  
**Homepage:** **[`https://www.uniprot.org/`](https://www.uniprot.org/)**     
**Citation:** See [Uniprot](#uniprot-knowledgebase) citation above.   
**Usage:**  
- Gene Ensembl IDs ➞ Transcript Ensembl IDs 
- Gene Ensembl IDs ➞ Gene IDs  
- Gene Ensembl IDs ➞ Uniprot Protein Accession   

**Files:** 
- Original data - [`HUMAN_9606_idmapping_selected.tab.gz`](ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/by_organism/HUMAN_9606_idmapping_selected.tab.gz)    
- Generated mapping files:  
  - [`ENSEMBL_GENE_ENSEMBL_TRANSCRIPT_MAP.txt`](https://www.dropbox.com/s/8n1isqytlz2z1g6/ENSEMBL_GENE_ENSEMBL_TRANSCRIPT_MAP.txt?dl=0)  
  - [`ENSEMBL_GENE_ENTREZ_GENE_MAP.txt`](https://www.dropbox.com/s/crghjh2we5v7pws/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt?dl=0)  
  - [`ENSEMBL_GENE_UNIPROT_ACCESSION_MAP.txt`](https://www.dropbox.com/s/cue9xgyaquf7hwk/ENSEMBL_GENE_UNIPROT_ACCESSION_MAP.txt?dl=0)   

<br>

### Mapping Human Protein Atlas Tissues and Cell Types 
**Release:** `2019-12-04` Created using ZOOMA v2.1.11-SNAPSHOT and with manual mapping      
**Homepage:** **[`ZOOMA`](https://www.ebi.ac.uk/spot/zooma/#)**     
**Citation:** N/A   
**Usage:**  
Utilized Zooma to automatically the 208 unique tissues and cell types from Human Protein Atlas to the Cell Ontology and UBERON. To best represent each concept, the automatic mappings from Zooma were extend through manual mapping efforts to ensure each concept cell type was matched to a Cell Ontology and UBERON ontology term. This resulted in a total of 340 mappings (1.63 mappings/concepts).  
- Human tissues ➞ UBERON IDs
- Cell types ➞ Cell Ontology  

**Files:**  
- Mapping results - [`Zooma_Tissue_Cell_Mapping.csv`](https://www.dropbox.com/s/9xjhc7aygecmtnm/zooma_tissue_cell_mapping_04DEC2019.xlsx?dl=0v)    
- Generated mapping file - [`HPA_TISSUE_CELL_MAP.txt`](https://www.dropbox.com/s/dsh1x88u6251w76/HPA_TISSUE_CELL_MAP.txt?dl=0)   

<br>

### Filtering Data

### Filtering the Protein Ontology  
The Protein Ontology was filtered to only include human proteins by removing all classes that were not in a list of human proteins obtained from Uniprot.  

**Download Date:**  
**File:**  

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Data-Sources#releases)    

***

This project is licensed under Apache License 2.0 - see the [LICENSE.md](https://github.com/callahantiff/PheKnowLator/blob/master/LICENSE) file for details. If you intend to use any of the information on this Wiki, please provide the appropriate attribution by citing this repository:  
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