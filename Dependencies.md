## Project Dependencies 
***
To successfully run the code included in this repository requires the preparation of four documents:  
1. [Master Resources](#master-resources)  
2. [Ontology Data](#ontology-data)  
3. [Class Edge Data](#class-edge-data)  
4. [Instance Edge Data](#instance-edge-data)   

***  

### Master Resources  
**GitHub Repository Location:** [`resource_info.txt`](https://github.com/callahantiff/PheKnowLator/blob/development/resources/resource_info.txt)  

**Purpose:** This script is used as the master organizer for all project resources. The program has been designed specifically around each of the cells within this file, thus it is imperative that all information shown below be provided. 

**File Format:** The program excepts this information to be stored as a `|` delimited file.

**Example Content:**  

Edge   Type | Source labels | Data Type | Relation | Subject URI | Object URI | File Splitter | Line Splitter | Columns | Identifier Maps | Evidence | Filter
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
chemical-gene | ;MESH;ENTREZ | class | RO_0002434 | http://purl.obolibrary.org/obo/ | http://purl.uniprot.org/geneid/ | # | t | 1;4 | ./resources/edge_data/chebi-mesh-map_MESH_CHEBI_MAP.txt | None | 7;==;9606
chemical-go | :;MESH;GO: | class | RO_0003302 | http://purl.obolibrary.org/obo/ | http://purl.obolibrary.org/obo/ | # | , | 1;4 | ./resources/edge_data/chebi-mesh-map_MESH_CHEBI_MAP.txt | None | 7;==;9606
chemical-pathway | -;CHEBI;R-HSA | class | RO_0000056 | http://purl.obolibrary.org/obo/ | https://reactome.org/content/detail/ | n | t | 0;1 | None | 4;!=;IEA | 5;==;Homo sapiens
chemical-disease | :;MESH;MESH: | class | RO_0002606 | http://purl.obolibrary.org/obo/ | http://purl.obolibrary.org/obo/ | # | t | 1;4 | ./resources/edge_data/./resources/edge_data/chebi-mesh-map_MESH_CHEBI_MAP.txt;disease-dbxref-map | 5;!=;' ' | None
disease-gobp | :;MESH:;GO | class | RO_0002200 | http://purl.obolibrary.org/obo/ | http://purl.obolibrary.org/obo/ | # | , | 3;1 | disease-dbxref-map | None | None
disease-gomf | :;MESH:;GO | class | RO_0002200 | http://purl.obolibrary.org/obo/ | http://purl.obolibrary.org/obo/ | # | , | 3;1 | disease-dbxref-mapf | None | None
disease-gocc | :;MESH:;GO | class | RO_0002200 | http://purl.obolibrary.org/obo/ | http://purl.obolibrary.org/obo/ | # | , | 3;1 | disease-dbxref-map | None | None
disease-phenotype | :; ;HP | class | RO_0002452 | http://purl.obolibrary.org/obo/ | http://purl.obolibrary.org/obo/ | n | t | 0;3 | disease-dbxref-map | None | None
gene-gene | .;ENTREZ;ENTREZ | instance | RO_0002434 | http://purl.uniprot.org/geneid/ | http://purl.uniprot.org/geneid/ | n | ' ' | 0;1 | ./resources/edge_data/protein-gene-map_string_instance_data.txt | 2;>=;700 | None
gene-gobp | :;ENTREZ;GO | class | BFO_0000056 | http://purl.uniprot.org/geneid/ | http://purl.obolibrary.org/obo/ | ! | t | 1;4 | ACC+ID-P_ENTREZGENEID | None | 12;==;taxon:9606
gene-gomf | :;ENTREZ;GO | class | RO_0000085 | http://purl.uniprot.org/geneid/ | http://purl.obolibrary.org/obo/ | ! | t | 1;4 | ACC+ID-P_ENTREZGENEID | None | 12;==;taxon:9606
gene-gocc | :;ENTREZ;GO | class | RO_0001025 | http://purl.uniprot.org/geneid/ | http://purl.obolibrary.org/obo/ | ! | t | 1;4 | ACC+ID-P_ENTREZGENEID | None | 12;==;taxon:9606
gene-phenotype | :;ENTREZ;HP | class | RO_0002200 | http://purl.uniprot.org/geneid/ | http://purl.obolibrary.org/obo/ | n | t | 0;3 | None | None | None
gene-pathway | -;ENTREZ;R-HSA | instance | RO_0000056 | http://purl.uniprot.org/geneid/ | https://reactome.org/content/detail/ | n | t | 0;1 | ACC+ID-P_ENTREZGENEID | None | 5;==;Homo sapiens
pathway-disease | -;R-HSA;OMIM | instance | RO_0003302 | https://reactome.org/content/detail/ | http://purl.obolibrary.org/obo/ | n | t | 1;0 | disease-dbxref-map | None | None
pathway-gobp | :;R-HSA;GO | class | BFO_0000051 | https://reactome.org/content/detail/ | http://purl.obolibrary.org/obo/ | ! | t | 5;4 | None | None | 12;==;taxon:9606
pathway-gomf | :;R-HSA;GO | class | BFO_0000025 | https://reactome.org/content/detail/ | http://purl.obolibrary.org/obo/ | ! | t | 5;4 | None | None | 12;==;taxon:9606
pathway-gocc | :;R-HSA;GO | class | BFO_0002180 | https://reactome.org/content/detail/ | http://purl.obolibrary.org/obo/ | ! | t | 5;4 | None | None | 12;==;taxon:9606

<br>  

***  

### Ontology Data
**GitHub Repository Location:** [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt)  

**Purpose:** This script is used to identify and download specific ontologies.  

**File Format:** The program excepts this information to be stored as a `,` delimited file.

**Example Content:**  

Ontology | URL
-- | --
phenotype | http://purl.obolibrary.org/obo/hp.owl
go | http://purl.obolibrary.org/obo/go.owl
disease | http://purl.obolibrary.org/obo/doid.owl
vaccine | http://purl.obolibrary.org/obo/vo.owl
chemical | ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl

<br>  

***  

### Class Edge Data
**GitHub Repository Location:** [`class_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/class_source_list.txt)  

**Purpose:** This script is used to identify and download specific publicly available data sources that will be used to derive edges between ontology classes and instances of ontology classes.   

**File Format:** The program excepts this information to be stored as a `,` delimited file.

**Example Content:**  

Data Source | URL
-- | --
disease-phenotype | http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt
gene-phenotype | http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt
chemical-gene | http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz
gene-gobp | http://geneontology.org/gene-associations/goa_human.gaf.gz
gene-gomf | http://geneontology.org/gene-associations/goa_human.gaf.gz
gene-gocc | http://geneontology.org/gene-associations/goa_human.gaf.gz
pathway-gobp | https://reactome.org/download/current/gene_association.reactome.gz
pathway-gomf | https://reactome.org/download/current/gene_association.reactome.gz
pathway-gocc | https://reactome.org/download/current/gene_association.reactome.gz
chemical-pathway | https://reactome.org/download/current/ChEBI2Reactome_All_Levels.txt
chemical-disease | http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz
disease-gobp | http://ctdbase.org/reports/CTD_Phenotype-Disease_biological_process_associations.csv.gz
disease-gocc | http://ctdbase.org/reports/CTD_Phenotype-Disease_cellular_component_associations.csv.gz
disease-gomf | http://ctdbase.org/reports/CTD_Phenotype-Disease_molecular_function_associations.csv.gz
chemical-go | http://ctdbase.org/reports/CTD_pheno_term_ixns.csv.gz
chebi-mesh-map | https://www.dropbox.com/GraduateSchool/PhD/LabWork/PheKnowLator/resources/data_map/MESH_CHEBI_MAP.txt  

<br>  

***  

### Instance Edge Data
**GitHub Repository Location:** [`instance_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/instance_source_list.txt)  

**Purpose:** This script is used to identify and download specific publicly available data sources that will be used to derive edges between data instances.   

**File Format:** The program excepts this information to be stored as a `,` delimited file.

**Example Content:**  

Data Source | URL
-- | --
gene-pathway | https://reactome.org/download/current/UniProt2Reactome_All_Levels.txt
pathway-disease | https://reactome.org/download/current/Reactome2OMIM.txt
gene-gene | https://stringdb-static.org/download/protein.links.v11.0/9606.protein.links.v11.0.txt.gz
protein-gene-map | https://string-db.org/mapping_files/entrez/human.entrez_2_string.2018.tsv.gz


<br>  

***  