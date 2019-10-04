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

**File Format:** The program excepts this information to be stored as a `"|"` delimited file:   
  - `Edge Type:` The edge label should match Data Sources in the [ontology](#ontology-data), [class edge](#class-edge-data), and [instance edge](#instance-edge-data) input files.  
  - `Source labels`: Three items separated by a `;`:  
      - Character to split existing source labels (e.g. `:` in `GO:1283834`)  
      - label to use for subject node (e.g. `GO_`). If the existing label is correct, leave this blank   
      - label to use for object node (e.g. `GO_`). If the existing label is correct, leave this blank   
  - `Data Type`: A label of `class` or `instance`, which is used to specify how the resource will be used when building the knowledge graph.    
  - `Edge Relation`: An [Open Biomedical Ontology](http://www.obofoundry.org/) `property_class` to be used as an edge between the nodes.  
  - `Subject URI`: A Universal Resource Identifier that will be connected to the subject node in the Edge Type.  
  - `Object URI`: A Universal Resource Identifier that will be connected to the object node in the Edge Type.    
  - `Row Splitter`: A character used to split input text into rows.     
  - `Column Splitter`: A character used to split input text rows into columns.     
  - `Column Indicies`: two column indicies separated by ';'.   
  - `Identifier Maps`: A string which is used to indicate the type of process to use for mapping between different sources, including merging two sources together. There are three options for doing this:  
      - Ontology dbXRef (e.g. `disease-dbxref-map`: `disease` is used as a key into the [ontology](#ontology-data) sources and `dbXref` is the method)  
      - Pre-loaded Text file (e.g. `[string_entrez_map.txt](https://www.dropbox.com/s/yohnmhqvbtfca41/string_entrez_map.txt?dl=0)`)    
      - Merging for the purpose of filtering where the keyword (e.g. `MERGE:`) is provided and separated from the source to merge by `;`. Algorithm assumes that `column[0]` contains the key to merge on in the merge source file    
  - `Evidence Criteria`: Sets of `::` separated items composed of three items separated by a `;` (e.g. `4;!=;IEA`):  
      - The index of the column to apply the evidence criteria to  
      - The operator to use when filtering  
      - The value (i.e. character or integer) to filter on       
  - `Filter Criteria`: Sets of `::` separated items composed of three items separated by a `;` (e.g. `5;==;P::7;==;9606`):     
      - The index of the column to apply the filter to     
      - The operator to use when filtering  
      - The value (i.e. character or integer) to filter on     

<br>

Edge Type | Source labels | Data Type | Edge Relation | Subject URI | Object URI | Row Splitter | Column Splitter | Column Indicies | Identifier Maps | Evidence Criteria | Filter Criteria
:--: | :--: | :--: | -- | -- | -- | :--: | :--: | :--: | -- | -- | --
chemical-gene|;MESH_;|class-instance|RO_0002434|http://purl.obolibrary.org/obo/|http://purl.uniprot.org/geneid/|#|t|1;4|0:./resources/data_maps/MESH_CHEBI_MAP.txt|None|7;==;9606
chemical-go|;MESH_;|class-class|RO_0003302|http://purl.obolibrary.org/obo/|http://purl.obolibrary.org/obo/|#|,|1;4|0:./resources/data_maps/MESH_CHEBI_MAP.txt|None|7;==;9606
chemical-pathway|-;CHEBI_;R-HSA-|class-instance|RO_0000056|http://purl.obolibrary.org/obo/|https://reactome.org/content/detail/|n|t|0;1|None|None|5;==;Homo sapiens
chemical-disease|;MESH_;|class-class|RO_0002606|http://purl.obolibrary.org/obo/|http://purl.obolibrary.org/obo/|#|t|1;4|0:./resources/data_maps/MESH_CHEBI_MAP.txt;1:disease-dbxref-map|5;!=;' '|None
disease-gobp|;;|class-class|RO_0002200|http://purl.obolibrary.org/obo/|http://purl.obolibrary.org/obo/|#|,|3;1|0:disease-dbxref-map|None|None
disease-gomf|;;|class-class|RO_0002200|http://purl.obolibrary.org/obo/|http://purl.obolibrary.org/obo/|#|,|3;1|0:disease-dbxref-map|None|None
disease-gocc|;;|class-class|RO_0002200|http://purl.obolibrary.org/obo/|http://purl.obolibrary.org/obo/|#|,|3;1|0:disease-dbxref-map|None|None
disease-phenotype|;;|class-class|RO_0002452|http://purl.obolibrary.org/obo/|http://purl.obolibrary.org/obo/|n|t|0;3|0:disease-dbxref-map|None|None
gene-gene|.;;|instance-instance|RO_0002434|http://purl.uniprot.org/geneid/|http://purl.uniprot.org/geneid/|n|' '|0;1|0:./resources/data_maps/STRING_ENTREZ_MAP.txt;1:./resources/data_maps/STRING_ENTREZ_MAP.txt|2;>=;700|None
gene-gobp|;;|instance-class|BFO_0000056|http://purl.uniprot.org/geneid/|http://purl.obolibrary.org/obo/|!|t|1;4|0:./resources/edge_data/gene-go_goa_class_data.txt|8;==;P|12;==;taxon:9606
gene-gomf|;;|instance-class|RO_0000085|http://purl.uniprot.org/geneid/|http://purl.obolibrary.org/obo/|!|t|1;4|0:./resources/edge_data/gene-go_goa_class_data.txt|8;==;F|12;==;taxon:9606
gene-gocc|;;|instance-class|RO_0001025|http://purl.uniprot.org/geneid/|http://purl.obolibrary.org/obo/|!|t|1;4|0:./resources/edge_data/gene-go_goa_class_data.txt|8;==;C|12;==;taxon:9606
gene-phenotype|;;|instance-class|RO_0002200|http://purl.uniprot.org/geneid/|http://purl.obolibrary.org/obo/|n|t|0;3|None|None|None
gene-pathway|-;;R-HSA-|instance-instance|RO_0000056|http://purl.uniprot.org/geneid/|https://reactome.org/content/detail/|n|t|0;1|0:./resources/edge_data/gene-go_goa_class_data.txt|None|5;==;Homo sapiens
pathway-disease|;;|instance-class|RO_0003302|https://reactome.org/content/detail/|http://purl.obolibrary.org/obo/|n|t|1;0|1:disease-dbxref-map|None|1;.startswith('R-HSA-');
pathway-gobp|REACTOME:;;|instance-class|BFO_0000051|https://reactome.org/content/detail/|http://purl.obolibrary.org/obo/|!|t|5;4|None|None|8;==;P::12;==;taxon:9606::5;.startswith('REACTOME');
pathway-gomf|REACTOME:;;|instance-class|BFO_0000025|https://reactome.org/content/detail/|http://purl.obolibrary.org/obo/|!|t|5;4|None|None|8;==;F::12;==;taxon:9606::5;.startswith('REACTOME');
pathway-gocc|REACTOME:;;|instance-class|BFO_0002180|https://reactome.org/content/detail/|http://purl.obolibrary.org/obo/|!|t|5;4|None|None|8;==;C::12;==;taxon:9606::5;.startswith('REACTOME');

<br>  

***  

### Ontology Data
**GitHub Repository Location:** [`ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt)  

**Purpose:** This script is used to identify and download specific ontologies.  

**File Format:** The program excepts this information to be stored as a `","` delimited file.

Ontology | URL
:--: | --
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

**File Format:** The program excepts this information to be stored as a `","` delimited file.

Data Source | URL
:--: | --
chemical-gene | http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz
chemical-go | http://ctdbase.org/reports/CTD_pheno_term_ixns.csv.gz
chemical-pathway | https://reactome.org/download/current/ChEBI2Reactome_All_Levels.txt
chemical-disease | http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz
disease-gobp | http://ctdbase.org/reports/CTD_Phenotype-Disease_biological_process_associations.csv.gz
disease-gocc | http://ctdbase.org/reports/CTD_Phenotype-Disease_cellular_component_associations.csv.gz
disease-gomf | http://ctdbase.org/reports/CTD_Phenotype-Disease_molecular_function_associations.csv.gz
disease-phenotype | http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt
gene-gobp | http://geneontology.org/gene-associations/goa_human.gaf.gz
gene-gomf | http://geneontology.org/gene-associations/goa_human.gaf.gz
gene-gocc | http://geneontology.org/gene-associations/goa_human.gaf.gz
gene-phenotype |  http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt
pathway-disease | https://www.dropbox.com/s/0r32bn2ji4m6x6n/pathway-disease_reactome_instance_data.txt?dl=0
pathway-gobp | https://reactome.org/download/current/gene_association.reactome.gz
pathway-gomf | https://reactome.org/download/current/gene_association.reactome.gz
pathway-gocc | https://reactome.org/download/current/gene_association.reactome.gz

<br>  

***  

### Instance Edge Data
**GitHub Repository Location:** [`instance_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/instance_source_list.txt)  

**Purpose:** This script is used to identify and download specific publicly available data sources that will be used to derive edges between data instances.   

**File Format:** The program excepts this information to be stored as a `","` delimited file.

Data Source | URL
:--: | --
gene-pathway | https://reactome.org/download/current/UniProt2Reactome_All_Levels.txt
gene-gene | https://stringdb-static.org/download/protein.links.v11.0/9606.protein.links.v11.0.txt.gz

<br>  

***  

<br>  

___  
___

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