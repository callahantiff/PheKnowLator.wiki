***  

# Release v4.0.0 Knowledge Graph Data Sources  

<br>

**Release:** **[`v4.0.0`](https://github.com/callahantiff/PheKnowLator/wiki/v4.0.0)**    

**Data Access:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v4.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v4.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  

**Dependencies:**  
- [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb) documents the creation of all generated data
- [`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Ontology_Cleaning.ipynb) documents all ontology cleaning and preprocessing 

**Rationale:** The goal of this build was to create a knowledge graph that represented human disease mechanisms and included the central dogma. The data sources utilized in this release include many of the sources used in the initial release, as well as some new data made available by the [Comparative Toxicogenomics Database](https://ctdbase.org/) and experimental data from the [Human Protein Atlas](https://www.proteinatlas.org/). 

* [Ontologies](#ontologies)  
* [Data Sources](#data-sources)  

<br>   

***  

## ONTOLOGIES  
- [Cell Ontology](#cell-ontology)  
- [Cell Line Ontology](#cell-line-ontology)
- [Chemical Entities of Biological Interest Ontology](#chemical-entities-of-biological-interest-ontology)
- [Gene Ontology](#gene-ontology)
- [Human Phenotype Ontology](#human-phenotype-ontology)
- [Mondo Disease Ontology](#mondo-disease-ontology)
- [Pathway Ontology](#pathway-ontology)
- [Protein Ontology](#protein-ontology)
- [Relations Ontology](#relations-ontology)
- [Sequence Ontology](#sequence-ontology)
- [Uber-Anatomy Ontology](#uber-anatomy-ontology)
- [Vaccine Ontology](#vaccine-ontology)   

*** 

<br>  

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70772087-b1645600-1d30-11ea-9a12-f683867d7c40.png">

## Cell Ontology 
  
**Homepage:** **[`GitHub`](https://github.com/obophenotype/cell-ontology)**   
**Citation:**  
> Bard J, Rhee SY, Ashburner M. [An ontology for cell types](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2005-6-2-r21). Genome Biology. 2005;6(2):R21 

**Usage:** The Cell Ontology (`CL`) was utilized to connect `transcripts` and `proteins` to `cells`. Additionally, the edges between this ontology and its dependencies are utilized:
- **[`ChEBI`](https://www.ebi.ac.uk/chebi/)** 
- **[`GO`](http://geneontology.org/)**  
- **[`PATO`](https://github.com/pato-ontology/pato/)** 
- **[`PRO`](https://proconsortium.org/)**  
- **[`RO`](https://github.com/oborel/obo-relations/)** 
- **[`UBERON`](https://uberon.github.io/)** 
 
[**Return to Top**](#release-v200-knowledge-graph-data-sources)   

<br>  

<img align="right" width="120" src="https://user-images.githubusercontent.com/8030363/71773309-75c84080-2f18-11ea-9f86-e8c4cce65311.png">

## Cell Line Ontology 
  
**Homepage:** **[`http://www.clo-ontology.org/`](http://www.clo-ontology.org/)**   
**Citation:**  
> Sarntivijai S, Lin Y, Xiang Z, Meehan TF, Diehl AD, Vempati UD, Schürer SC, Pang C, Malone J, Parkinson H, Liu Y. [CLO: the cell line ontology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4387853/). Journal of Biomedical Semantics. 2014;5(1):37 

**Usage:** The Cell Line Ontology (`CLO`) was utilized this ontology to map `cell lines` to `transcripts` and `proteins`. Additionally, the edges between this ontology and its dependencies are utilized: 
- **[`CL`](http://www.obofoundry.org/ontology/cl.html)**
- **[`DOID`](http://disease-ontology.org/)**
- **[`NCBITaxon`](https://github.com/obophenotype/ncbitaxon)**
- **[`UBERON`](https://uberon.github.io/)**    

[**Return to Top**](#release-v200-knowledge-graph-data-sources)   

<br>  

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770658-7a3f7600-1d2b-11ea-90dc-3967648ac75a.png">

## Chemical Entities of Biological Interest Ontology  
  
**Homepage:** **[`https://www.ebi.ac.uk/chebi/`](https://www.ebi.ac.uk/chebi/)**  
**Citation:**  
> Hastings J, Owen G, Dekker A, Ennis M, Kale N, Muthukrishnan V, Turner S, Swainston N, Mendes P, Steinbeck C. [ChEBI in 2016: Improved services and an expanding collection of metabolites](https://academic.oup.com/nar/article-abstract/44/D1/D1214/2502583). Nucleic Acids Research. 2015;44(D1):D1214-9 

**Usage:** The Chemical Entities of Biological Interest (`ChEBI`) Ontology was utilized to connect `chemicals` to `complexes`, `diseases`, `genes`, `GO biological processes`, `GO cellular components`, `GO molecular functions`, `pathways`, `phenotypes`, `reactions`, and `transcripts`. 

[**Return to Top**](#release-v200-knowledge-graph-data-sources)      

<br>

<img align="right" width="275" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770766-de623a00-1d2b-11ea-86eb-2f31e30f4495.png">
   
## Gene Ontology    

**Homepage:** **[`http://geneontology.org/`](http://geneontology.org/)**  
**Citations:**   
> Ashburner M, Ball CA, Blake JA, Botstein D, Butler H, Cherry JM, Davis AP, Dolinski K, Dwight SS, Eppig JT, Harris MA. [Gene ontology: tool for the unification of biology](https://www.nature.com/articles/ng0500_25). Nature Genetics. 2000;25(1):25
> 
> The Gene Ontology Consortium. [The Gene Ontology Resource: 20 years and still GOing strong](https://academic.oup.com/nar/article/47/D1/D330/5160994). Nucleic Acids Research. 2018;47(D1):D330-8

**Usage:** The Gene Ontology (`GO`) was utilized to connect `biological processes`, `cellular components`, and `molecular functions` to `chemicals`, `pathways`, and `proteins`. Additionally, the edges between this ontology and its dependencies are utilized: 
- **[`CL`](http://www.obofoundry.org/ontology/cl.html)**  
- **[`NCBITaxon`](https://github.com/obophenotype/ncbitaxon)**
- **[`RO`](https://github.com/oborel/obo-relations/)**  
- **[`UBERON`](https://uberon.github.io/)**         

**Other Gene Ontology Data Used:** [`goa_human.gaf.gz`](http://geneontology.org/gene-associations/goa_human.gaf.gz)  

  **Usage:** Utilized to create `protein-gobp`, `protein-gocc`, and `protein-gomf` edges. The original data is filtered such that only records meeting the following criteria were included:  
    - `Protein-GO Biological Process`: `column[3]` not in `["NOT"]` and `column[8]` == `"P"` and `column[11]` == `"protein"` and `column[12]` == `"taxon:9606"`  
    - `Protein-GO Cellular Component`: `column[3]` not in `["NOT"]` and `column[8]` == `"C"` and `column[11]` == `"protein"` and `column[12]` == `"taxon:9606"`  
    - `Protein-GO Molecular Function`: `column[3]` not in `["NOT"]` and `column[8]` == `"F"` and `column[11]` == `"protein"` and `column[12]` == `"taxon:9606"`

  **Metadata:**  
  *GO-BP, GO-CC, and GO-MF Relations*  
  <table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="5" align="center"><i>protein</i></td>
</tr>
<tr>
  <td align="center">DB_Object_Symbol</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">With_Or_From</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">DB_Object_Name</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">DB_Object_Synonym</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>go-bp<br>go-cc<br>go-mf</i></td>
</tr>
<tr>
  <td align="center">Aspect</td>
  <td align="center">GOA_Aspect</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="7" align="center"><i>protein-gobp<br>protein-go-cc<br>protein-go-mf</i></td>
</tr>
<tr>
  <td align="center">Qualifier</td>
  <td align="center">GOA_Qualifier</td>
</tr>
<tr>
  <td align="center">DB_Reference</td>
  <td align="center">GOA_DB_Reference</td>
</tr>
<tr>
  <td align="center">EvidenceCode</td>
  <td align="center">GOA_EvidenceCode</td>
</tr>
<tr>
  <td align="center">Taxon</td>
  <td align="center">GOA_Taxon</td>
</tr>
<tr>
  <td align="center">AssignedBy</td>
  <td align="center">GOA_AssignedBy</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)       

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771045-0736ff00-1d2d-11ea-8bad-79aa2014f077.png">

## Human Phenotype Ontology  
         
**Homepage:** **[`https://hpo.jax.org/`](https://hpo.jax.org/)**  
**Citation:**  
> Köhler S, Carmody L, Vasilevsky N, Jacobsen JO, Danis D, Gourdine JP, Gargano M, Harris NL, Matentzoglu N, McMurry JA, Osumi-Sutherland D. [Expansion of the Human Phenotype Ontology (HPO) knowledge base and resources](https://academic.oup.com/nar/article-abstract/47/D1/D1018/5198478). Nucleic Acids Research. 2018;47(D1):D1018-27
   
**Usage:** The Human Phenotype Ontology (`HP`) was utilized to connect `phenotypes` to `chemicals`, `diseases`, `genes`, and `variants`. Additionally, the edges between this ontology and its dependencies are utilized: 
- **[`CL`](http://www.obofoundry.org/ontology/cl.html)**
- **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**
- **[`GO`](http://geneontology.org/)**  
- **[`UBERON`](https://uberon.github.io/)**

**Files**  
- Other Human Phenotype Ontology Data Used: [`phenotype.hpoa`](http://purl.obolibrary.org/obo/hp/hpoa/phenotype.hpoa)   

  **Usage:** Utilized to create `disease-phenotype` edges. The original data is filtered such that only records meeting the following criteria 
  were included:  
    - `Qualifier` != "NOT" 

  **Metadata:**  
  *Disease-Phenotype Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>disease</i></td>
</tr>
<tr>
  <td align="center">DiseaseName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">DiseaseID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="8" align="center"><i>disease-phenotype</i></td>
</tr>
<tr>
  <td align="center">Reference</td>
  <td align="center">HPO_Reference</td>
</tr>
<tr>
  <td align="center">Evidence</td>
  <td align="center">HPO_Evidence</td>
</tr>
<tr>
  <td align="center">Frequency</td>
  <td align="center">HPO_Frequency</td>
</tr>
<tr>
  <td align="center">Sex</td>
  <td align="center">HPO_Sex</td>
</tr>
<tr>
  <td align="center">Modifier</td>
  <td align="center">HPO_Modifier</td>
</tr>
<tr>
  <td align="center">Aspect</td>
  <td align="center">HPO_Aspect</td>
</tr>
<tr>
  <td align="center">Biocuration</td>
  <td align="center">HPO_Biocuration</td>
</tr>
<table>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)       

<br>

<img align="right" width="270" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/84067699-07832080-a985-11ea-965b-5505c4af82e3.png">

## Mondo Disease Ontology
       
**Homepage:** **[`https://mondo.monarchinitiative.org/`](https://mondo.monarchinitiative.org/)**  
**Citation:**  
> Mungall CJ, McMurry JA, Köhler S, Balhoff JP, Borromeo C, Brush M, Carbon S, Conlin T, Dunn N, Engelstad M, Foster E. [The Monarch Initiative: an integrative data and analytic platform connecting phenotypes to genotypes across species](https://academic.oup.com/nar/article-abstract/45/D1/D712/2605791). Nucleic Acids Research. 2017;45(D1):D712-22  

**Usage:** The Mondo Disease Ontology (`Mondo`) was utilized to connect `diseases` to `chemicals`, `phenotypes`, `genes`, and `variants`. Additionally, the edges between this ontology and its dependencies are utilized:
- **[`CL`](http://www.obofoundry.org/ontology/cl.html)**
- **[`NCBITaxon`](https://www.ncbi.nlm.nih.gov/taxonomy)**
- **[`GO`](http://geneontology.org/)**  
- **[`HPO`](https://hpo.jax.org/)**
- **[`UBERON`](https://uberon.github.io/)**     

[**Return to Top**](#release-v200-knowledge-graph-data-sources)       

<br>

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/76281062-920a9580-6259-11ea-8c53-f6a5fb8f4f95.png">

## Pathway Ontology 

**Homepage:** **[`rgd.mcw.edu`](https://rgd.mcw.edu/wg/home/pathway2/)**  
**Citation:**  
> Petri V, Jayaraman P, Tutaj M, Hayman GT, Smith JR, De Pons J, Laulederkind SJ, Lowry TF, Nigam R, Wang SJ, Shimoyama M. [The pathway ontology–updates and applications](https://www.ncbi.nlm.nih.gov/pubmed/24499703). Journal of Biomedical Semantics. 2014;5(1):7.

**Usage:** The Pathway Ontology (`PW`) was utilized to connect `pathways` to `GO biological processes`, `GO cellular components`, `GO molecular functions`, `Reactome pathways`. Several steps are taken in order to connect `Pathway Ontology` identifiers to `Reactome` pathways and `GO biological processes`. To connect `Pathway Ontology` identifiers to `Reactome` pathways, we use [ComPath Pathway Database Mappings](https://github.com/ComPath/resources/tree/master/mappings) developed by Daniel Domingo-Fernández ([PMID:30564458](https://www.ncbi.nlm.nih.gov/pubmed/30564458)).  

**Files**  
- Downloaded Mapping Data  
  - [`curated_mappings.txt`](http://compath.scai.fraunhofer.de/export_mappings)   
  - [`kegg_reactome.csv`](https://github.com/ComPath/resources/blob/master/mappings/kegg_reactome.csv)   
- Generated Mapping Data 
  - [`REACTOME_PW_GO_MAPPINGS.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/REACTOME_PW_GO_MAPPINGS.txt)

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          

<br>

<img align="right" width="175" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770471-c2aa6400-1d2a-11ea-99d8-36a900be7e42.png">

## Protein Ontology 

**Homepage:** **[`https://proconsortium.org/`](https://proconsortium.org/)**  
**Citation:**  
> Natale DA, Arighi CN, Barker WC, Blake JA, Bult CJ, Caudy M, Drabkin HJ, D’Eustachio P, Evsikov AV, Huang H, Nchoutmboube J. [The Protein Ontology: a structured representation of protein forms and complexes](https://academic.oup.com/nar/article-abstract/39/suppl_1/D539/2508558). Nucleic Acids Research. 2010;39(suppl_1):D539-45   

**Usage:** The Protein Ontology (`PR`) was utilized to connect `proteins` to `chemicals`, `genes`, `anatomy`, `catalysts`, `cell lines`, `cofactors`, `complexes`, `GO biological processes`, `GO cellular components`, `GO molecular functions`, `pathways`, `proteins`, `reactions`, and `transcripts`. Additionally, the edges between this ontology and its dependencies are utilized:
- **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**  
- **[`DOID`](http://disease-ontology.org/)**  
- **[`GO`](http://geneontology.org/)**  

**Notes:** A partial, human-only version of this ontology was used. Details on how this version of the ontology was generated can be found under the Protein Ontology section of the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb) Jupyter Notebook. 


**Files**  
- Generated Human Version Protein Ontology (PRO) 
  - [`human_pro.owl`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/human_pro.owl) (closed with [hermit reasoner](http://www.hermit-reasoner.com/)) 

- Other PRO Data Used: [`promapping.txt`](https://proconsortium.org/download/current/promapping.txt)   

- Generated Mapping Data  
  - Merged Gene, RNA, Protein Map: [`Merged_gene_rna_protein_identifiers.pkl`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/Merged_gene_rna_protein_identifiers.pkl)    
  - Ensembl Transcript-PRO Identifier Mapping: [`ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt)  
  - Entrez Gene-PRO Identifier Mapping: [`ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt)   
  - UniProt Accession-PRO Identifier Mapping: [`UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt)          
  - STRING-PRO Identifier Mapping: [`STRING_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/STRING_PRO_ONTOLOGY_MAP.txt)     

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          

<br>  

<img align="right" width="175" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70915703-90715e80-1fd7-11ea-89ae-b4f85535e198.png">

## Relations Ontology 

**Homepage:** **[`GitHub`](https://github.com/oborel/obo-relations/)**  
**Citation:**  
> Smith B, Ceusters W, Klagges B, Köhler J, Kumar A, Lomax J, Mungall C, Neuhaus F, Rector AL, Rosse C. [Relations in biomedical ontologies](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2005-6-5-r46). Genome Biology. 2005;6(5):R46.   

**Usage:** The Relations Ontology (`RO`) was utilized to connect all data sources in knowledge graph. Additionally, the ontology is queried prior to building the knowledge graph to identify all relations, their inverse properties, and their labels.  

**Files**  
- Generated RO Data  
  - [`INVERSE_RELATIONS.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/INVERSE_RELATIONS.txt) 
  - [`RELATIONS_LABELS.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/RELATIONS_LABELS.txt)  

[**Return to Top**](#release-v200-knowledge-graph-data-sources)         

<br> 

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/76155015-60e86480-60a3-11ea-8dd2-fe50cb931f68.png">

## Sequence Ontology 
  
**Homepage:** **[`GitHub`](https://github.com/The-Sequence-Ontology/SO-Ontologies)**   
**Citation:**  
> Eilbeck K, Lewis SE, Mungall CJ, Yandell M, Stein L, Durbin R, Ashburner M. [The Sequence Ontology: a tool for the unification of genome annotations](https://link.springer.com/article/10.1186/gb-2005-6-5-r44). Genome Biology. 2005;6(5):R44

**Usage:** The Sequence Ontology (`SO`) was utilized to connect `transcripts` and other genomic material like `genes` and `variants`.  

**Files**  
- Generated Mapping Data  
  - [`genomic_sequence_ontology_mappings.xlsx`](https://storage.googleapis.com/pheknowlator/curated_data/genomic_sequence_ontology_mappings.xlsx) 
  - [`SO_GENE_TRANSCRIPT_VARIANT_TYPE_MAPPING.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/SO_GENE_TRANSCRIPT_VARIANT_TYPE_MAPPING.txt) 
 
[**Return to Top**](#release-v200-knowledge-graph-data-sources)   

<br>  

<img align="right" width="120" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770970-c212cd00-1d2c-11ea-891b-eea82b298713.png">

## Uber-Anatomy Ontology 
            
**Homepage:** **[`GitHub`](https://uberon.github.io/)**  
**Citation:**  
> Mungall CJ, Torniai C, Gkoutos GV, Lewis SE, Haendel MA. [Uberon, an integrative multi-species anatomy ontology](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-1-r5). Genome Biology. 2012;13(1):R5   

**Usage:** The Uber-Anatomy Ontology (`UBERON`) was utilized to connect `tissues`, `fluids`, and `cells` to `proteins` and `transcripts`. Additionally, the edges between this ontology and its dependencies are utilized:
- **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**  
- **[`CL`](http://www.obofoundry.org/ontology/cl.html)**  
- **[`GO`](http://geneontology.org/)**  
- **[`PRO`](https://proconsortium.org/)**       

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          

<br>   

<img align="right" width="300" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771101-32215300-1d2d-11ea-9f13-9521db501116.png">

## Vaccine Ontology  
           
**Homepage:** **[`http://www.violinet.org/vaccineontology/`](http://www.violinet.org/vaccineontology/)**   
**Citations:**  
> He Y, Racz R, Sayers S, Lin Y, Todd T, Hur J, Li X, Patel M, Zhao B, Chung M, Ostrow J. [Updates on the web-based VIOLIN vaccine database and analysis system](https://academic.oup.com/nar/article-abstract/42/D1/D1124/1053128). Nucleic Acids Research. 2013;42(D1):D1124-32  
>
> Xiang Z, Todd T, Ku KP, Kovacic BL, Larson CB, Chen F, Hodges AP, Tian Y, Olenzek EA, Zhao B, Colby LA. [VIOLIN: vaccine investigation and online information network](https://academic.oup.com/nar/article-abstract/36/suppl_1/D923/2505793). Nucleic Acids Research. 2007;36(suppl_1):D923-8   

**Usage:** The Vaccine Ontology (`VO`) was utilized for the edges between it and its dependencies:
- **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**  
- **[`DOID`](http://disease-ontology.org/)**    
- **[`GO`](http://geneontology.org/)**  
- **[`PRO`](https://proconsortium.org/)**  
- **[`UBERON`](https://uberon.github.io/)**   

[**Return to Top**](#release-v200-knowledge-graph-data-sources)         

<br>   

***  

## DATA SOURCES  
- [BioPortal](#bioportal)  
- [ClinVar](#clinvar)            
- [Comparative Toxicogenomics Database](#comparative-toxicogenomics-database) 
- [DisGeNET](#disgenet)  
- [Ensembl](#ensembl) 
- [GeneMANIA](#genemania) 
- [Genotype-Tissue Expression Project](#genotype-tissue-expression-project)
- [Human Genome Organisation Gene Nomenclature Committee](#human-genome-organisation-gene-nomenclature-committee)  
- [Human Protein Atlas](#human-protein-atlas)  
- [National Center for Biotechnology Information Gene](#national-center-for-biotechnology-information-gene)  
- [National Center for Biotechnology Information MedGen](#national-center-for-biotechnology-information-medgen)  
- [Reactome Pathway Database](#reactome-pathway-database)  
- [Search Tool for Recurring Instances of Neighbouring Genes Database](#search-tool-for-recurring-instances-of-neighbouring-genes-database)  
- [Universal Protein Resource Knowledgebase](#universal-protein-resource-knowledgebase)  

*** 
<br>   

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771819-c8567880-1d2f-11ea-9668-5b70ef5beff9.png">

## BioPortal  
            
**Homepage:** **[`BioPortal`](https://bioportal.bioontology.org/)**     
**Citation:**  
> BioPortal. [Lexical OWL Ontology Matcher (LOOM)](https://www.bioontology.org/wiki/LOOM)  
>
>Ghazvinian A, Noy NF, Musen MA. [Creating mappings for ontologies in biomedicine: simple methods work](https://www.ncbi.nlm.nih.gov/pmc/articles/pmc2815474/). In AMIA Annual Symposium Proceedings 2009 (Vol. 2009, p. 198). American Medical Informatics Association
    
**Usage:** BioPortal was utilized to obtain mappings between `MeSH identifiers` and `ChEBI identifiers` for `chemicals-diseases`, `chemicals-genes`, `chemical-GO biological processes`, `chemicals-GO cellular components`, `chemicals-GO molecular functions`, `chemicals-phenotypes`, `chemicals-proteins`, and `chemicals-transcripts`. Additional information on how this data was processed can be obtained from the [`NCBO_rest_api.py`](https://gist.github.com/callahantiff/a28fb3160782f42f104e9ec41553af0d) GitHub Gist script. 

⭐ **ALTERNATIVE METHOD**⭐  Since the above approach can take over two days to process, we have developed an alternative solution which downloads the [`mesh2021.nt`](ftp://nlmpubs.nlm.nih.gov/online/mesh/rdf/2021/mesh2021.nt) data file directly from MeSH and the [`Flat_file_tab_delimited/names.tsv.gz`](ftp://ftp.ebi.ac.uk/pub/databases/chebi/Flat_file_tab_delimited/names.tsv.gz) file directly from ChEBI. Using these files, we have recapitulated the [`LOOM`](https://www.bioontology.org/wiki/BioPortal_Mappings) algorithm implemented by BioPortal when creating mappings between these resources. The procedure is relatively straightforward and utilizes the following information from each resource:
- For all MeSH `SCR Chemicals`, obtain the following information:  
  - <u>Identifiers</u>: MeSH identifiers     
  - <u>Labels</u>: string labels using the `RDFS:label` object property  
  - <u>Synonyms</u>: track down all synonyms using the `vocab:concept` and `vocab:preferredConcept` object properties   
- For all ChEBI classes, obtain the following information:  
  - <u>Labels</u>: string labels using the `RDFS:label` object property  
  - <u>Synonyms</u>: track down all synonyms using all `synonym` object properties  

**Files**  
- Generated Data: [`MESH_CHEBI_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/MESH_CHEBI_MAP.txt)  

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          

<br>

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771177-672da580-1d2d-11ea-8451-5f19121ff9e8.jpeg">

## ClinVar  
           
**Homepage:** **[`https://www.ncbi.nlm.nih.gov/clinvar/`](https://www.ncbi.nlm.nih.gov/clinvar/)**     
**Citation:**    
> Landrum MJ, Lee JM, Benson M, Brown GR, Chao C, Chitipiralla S, Gu B, Hart J, Hoffman D, Jang W, Karapetyan K. [ClinVar: improving access to variant interpretations and supporting evidence](https://academic.oup.com/nar/article-abstract/46/D1/D1062/4641904). Nucleic Acids Research. 2017;46(D1):D1062-7

**Usage:** ClinVar was utilized to create `variant-gene`, `variant-disease`, and `variant-phenotype` edges. The original data files (list under the *Downloaded Data* heading below) are combined and filtered to create the most robust file of variants. Detailed explanations of the steps performed can be found in the Clinvar Variant-Diseases and Phenotypes section of the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/19378cb89847880cfbfa5943a77f23ff77a87a36/notebooks/Data_Preparation.ipynb) notebook. The original data are not filtered prior to constructing edges, but it is advised to apply filters from the available metadata prior to performing any downstream analyses.        

**Files**   
- Downloaded Data 
  - [`variant_summary.txt.gz`](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz)  
  - [`var_citations.txt`](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/var_citations.txt)  
  - [`allele_gene.txt.gz`](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/allele_gene.txt.gz)  

- Generated Edge Data: [`CLINVAR_VARIANT_GENE_DISEASE_PHENOTYPE_EDGES.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/CLINVAR_VARIANT_GENE_DISEASE_PHENOTYPE_EDGES.txt)

**Metadata:**  
*Variant-Gene Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="9" align="center"><i>variant</i></td>
</tr>
<tr>
  <td align="center">VariationID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">RS# (dbSNP)</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">AlleleID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">RCVaccession</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">Type</td>
  <td align="center">ClinVar_Type</td>
</tr>
<tr>
  <td align="center">Assembly</td>
  <td align="center">ClinVar_Assembly</td>
</tr>
<tr>
  <td align="center">GenesPerAllelID</td>
  <td align="center">ClinVar_GenesPerAllelID</td>
</tr>
<tr>
  <td align="center">Category</td>
  <td align="center">ClinVar_Category</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="14" align="center"><i>variant-gene</i></td>
</tr>
<tr>
  <td align="center">Origin</td>
  <td align="center">ClinVar_Origin</td>
</tr>
<tr>
  <td align="center">OriginSimple</td>
  <td align="center">ClinVar_OriginSimple</td>
</tr>
<tr>
  <td align="center">SubmitterCategories</td>
  <td align="center">ClinVar_SubmitterCategories</td>
</tr>
<tr>
  <td align="center">NumberSubmissions</td>
  <td align="center">ClinVar_NumberSubmissions</td>
</tr>
<tr>
  <td align="center">ClinSigSimple</td>
  <td align="center">ClinVar_ClinSigSimple</td>
</tr>
<tr>
  <td align="center">ClinicalSignificance</td>
  <td align="center">ClinVar_ClinicalSignificance</td>
</tr>
<tr>
  <td align="center">ReviewStatus</td>
  <td align="center">ClinVar_ReviewStatus</td>
</tr>
<tr>
  <td align="center">LastEvaluated</td>
  <td align="center">ClinVar_LastEvaluated</td>
</tr>
<tr>
  <td align="center">TestedInGTR</td>
  <td align="center">ClinVar_TestedInGTR</td>
</tr>
<tr>
  <td align="center">Guidelines</td>
  <td align="center">ClinVar_Guidelines</td>
</tr>
<tr>
  <td align="center">Type</td>
  <td align="center">ClinVar_Type</td>
</tr>
<tr>
  <td align="center">OtherIDs</td>
  <td align="center">ClinVar_OtherIDs</td>
</tr>
<tr>
  <td align="center">Citation</td>
  <td align="center">ClinVar_Citation</td>
</tr>
<table>

<br>

*Variant-Disease / Variant-Phenotype Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="9" align="center"><i>variant</i></td>
</tr>
<tr>
  <td align="center">VariationID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">RS# (dbSNP)</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">AlleleID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">RCVaccession</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">Type</td>
  <td align="center">ClinVar_Type</td>
</tr>
<tr>
  <td align="center">Assembly</td>
  <td align="center">ClinVar_Assembly</td>
</tr>
<tr>
  <td align="center">GenesPerAllelID</td>
  <td align="center">ClinVar_GenesPerAllelID</td>
</tr>
<tr>
  <td align="center">Category</td>
  <td align="center">ClinVar_Category</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>Disease/Phenotype</i></td>
</tr>
<tr>
  <td align="center">Phenotype</td>
  <td align="center">ClinVar_Phenotype</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="14" align="center"><i>variant-disease/variant-phenotype</i></td>
</tr>
<tr>
  <td align="center">Origin</td>
  <td align="center">ClinVar_Origin</td>
</tr>
<tr>
  <td align="center">OriginSimple</td>
  <td align="center">ClinVar_OriginSimple</td>
</tr>
<tr>
  <td align="center">SubmitterCategories</td>
  <td align="center">ClinVar_SubmitterCategories</td>
</tr>
<tr>
  <td align="center">NumberSubmissions</td>
  <td align="center">ClinVar_NumberSubmissions</td>
</tr>
<tr>
  <td align="center">ClinSigSimple</td>
  <td align="center">ClinVar_ClinSigSimple</td>
</tr>
<tr>
  <td align="center">ClinicalSignificance</td>
  <td align="center">ClinVar_ClinicalSignificance</td>
</tr>
<tr>
  <td align="center">ReviewStatus</td>
  <td align="center">ClinVar_ReviewStatus</td>
</tr>
<tr>
  <td align="center">LastEvaluated</td>
  <td align="center">ClinVar_LastEvaluated</td>
</tr>
<tr>
  <td align="center">TestedInGTR</td>
  <td align="center">ClinVar_TestedInGTR</td>
</tr>
<tr>
  <td align="center">Guidelines</td>
  <td align="center">ClinVar_Guidelines</td>
</tr>
<tr>
  <td align="center">Type</td>
  <td align="center">ClinVar_Type</td>
</tr>
<tr>
  <td align="center">OtherIDs</td>
  <td align="center">ClinVar_OtherIDs</td>
</tr>
<tr>
  <td align="center">Citation</td>
  <td align="center">ClinVar_Citation</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)        

<br> 

<img align="right" width="175" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771224-917f6300-1d2d-11ea-9368-fa226afb18b6.png">

## Comparative Toxicogenomics Database 
            
**Homepage:** **[`http://ctdbase.org/`](http://ctdbase.org/)**     
**Citations:**    
> Curated [chemical–gene interactions|chemical-go interactions|chemical–disease interactions|gene–pathway interactions] data were retrieved from the Comparative Toxicogenomics Database (CTD), MDI Biological Laboratory, Salisbury Cove, Maine, and NC State University, Raleigh, North Carolina. World Wide Web (URL: http://ctdbase.org/)  
>
> Davis AP, Grondin CJ, Johnson RJ, Sciaky D, McMorran R, Wiegers J, Wiegers TC, Mattingly CJ. [The comparative toxicogenomics database: update 2019](https://academic.oup.com/nar/article-abstract/47/D1/D948/5106145). Nucleic Acids Research. 2018;47(D1):D948-54   

**Usage:** The Comparative Toxicogenomics Database (CTD) was utilized to create `chemical-disease`, `chemical-gene`, `chemical-GO biological process`, `chemical-GO cellular components`, `chemical-GO molecular functions`, `chemical-phenotype`, `chemical-protein`, `chemical-rna`, and `gene-pathway` edges. The original data is filtered such that only records meeting the following criteria were included:  
- Chemical-Disease/Phenotype Relations    
  - `chemical-disease`: `PubMedIDs` != "" 
  - `chemical-phenotype`: `PubMedIDs` != ""
- Chemical-Gene Relations  
  - `chemical-gene`: `Organism` == "Homo sapiens", `GeneForms` == "gene", and `PubMedIDs` != "" 
  - `chemical-protein`: `Organism` == "Homo sapiens", `GeneForms` == "protein", and `PubMedIDs` != "" 
  - `chemical-rna`: `Organism` == "Homo sapiens", `GeneForms` == "mRNA", and `affects` and `PubMedIDs` != "" 
- Chemical-GO Relations  
  - `chemical-GO biological process`: `PhenotypeName` == "Biological Process"  
  - `chemical-GO cellular components`: `PhenotypeName` == "Cellular Component"
  - `chemical-GO molecular functions`: `PhenotypeName` == "Molecular Function" 
- Gene-Pathway Relations  
  - `gene-pathway`: `column[5]` == "Homo sapiens"  

**Files**  
- Downloaded Data    
  - Chemical-Gene Relations: [`CTD_chem_gene_ixns.tsv.gz`](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz)     
  - Chemical-Disease/Phenotype Relations: [`CTD_chemicals_diseases.tsv.gz`](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz)      
  - Chemical-GO Relations: [`CTD_chem_go_enriched.tsv.gz`](http://ctdbase.org/reports/CTD_chem_go_enriched.tsv.gz)   
  - Gene-Pathway Relations: [`CTD_genes_pathways.tsv.gz`](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz)  

**Metadata:**  
*Chemical-Gene/Protein/RNA Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="4" align="center"><i>chemical</i></td>
</tr>
<tr>
  <td align="center">ChemicalName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">ChemicalID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">CasRN</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>gene<br>rna<br>protein</i></td>
</tr>
<tr>
  <td align="center">GeneSymbol</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">GeneSymbol</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="4" align="center"><i>chemical-gene<br>chemical-rna<br>chemical-protein</i></td>
</tr>
<tr>
  <td align="center">Interaction</td>
  <td align="center">CTD_Interaction</td>
</tr>
<tr>
  <td align="center">InferenceActions</td>
  <td align="center">CTD_InferenceActions</td>
</tr>
<tr>
  <td align="center">PubMedIDs</td>
  <td align="center">CTD_PubMedIDs</td>
</tr>
<table> 

<br> 
   
*Chemical-Disease/Phenotype Relations*    
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="4" align="center"><i>chemical</i></td>
</tr>
<tr>
  <td align="center">ChemicalName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">ChemicalID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">CasRN</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td rowspan="4" align="center"><i>disease<br>Phenotype</i></td>
</tr>
<tr>
  <td align="center">DiseaseName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">DiseaseID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">OmimIDs</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="5" align="center"><i>chemical-disease<br>chemical-phenotype</i></td>
</tr>
<tr>
  <td align="center">DirectEvidence</td>
  <td align="center">CTD_DirectEvidence</td>
</tr>
<tr>
  <td align="center">InferenceScore</td>
  <td align="center">CTD_InferenceScore</td>
</tr>
<tr>
  <td align="center">PubMedIDs</td>
  <td align="center">CTD_PubMedIDs</td>
</tr>
<tr>
  <td align="center">InferenceGeneSymbol</td>
  <td align="center">CTD_InferenceGeneSymbol</td>
</tr>
<table>

<br> 
   
*Chemical-GO Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>gobp<br>gocc<br>gomf</i></td>
</tr>
<tr>
  <td align="center">GOTermName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">Ontology</td>
  <td align="center">CTD_Ontology</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="8" align="center"><i>chemical-gobp<br>chemical-gocc<br>chemical-gomf</i></td>
</tr>
<tr>
  <td align="center">HighestGOLevel</td>
  <td align="center">CTD_HighestGOLevel</td>
</tr>
<tr>
  <td align="center">Pvalue</td>
  <td align="center">CTD_Pvalue</td>
</tr>
<tr>
  <td align="center">CorrectedPValue</td>
  <td align="center">CTD_CorrectedPValue</td>
</tr>
<tr>
  <td align="center">TargetMatchQty</td>
  <td align="center">CTD_TargetMatchQty</td>
</tr>
<tr>
  <td align="center">TargetTotalQty</td>
  <td align="center">CTD_TargetTotalQty</td>
</tr>
<tr>
  <td align="center">BackgroundMatchQty</td>
  <td align="center">CTD_BackgroundMatchQty</td>
</tr>
<tr>
  <td align="center">BackgroundTotalQty</td>
  <td align="center">CTD_BackgroundTotalQty</td>
</tr>
<table>

<br>

*Gene-Pathway Relations* 
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>pathway</i></td>
</tr>
<tr>
  <td align="center">PathwayName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">PathwayID</td>
  <td align="center">dbxref</td>
</tr>
<table> 

<br> 

[**Return to Top**](#release-v200-knowledge-graph-data-sources)         

<br> 

<img align="right" width="300" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771485-7e20c780-1d2e-11ea-8ae0-e91a405030bd.png">

## DisGeNET  
            
**Homepage:** **[`https://www.disgenet.org/`](https://www.disgenet.org/)**     
**Citation:**    
> Gene-disease association data retrieved from DisGeNET v6.0 ([http://www.disgenet.org/](http://www.disgenet.org/)), Integrative Biomedical Informatics Group GRIB/IMIM/UPF. [December, 2019].
>
> Piñero J, Ramírez-Anguita JM, Saüch-Pitarch J, Ronzano F, Centeno E, Sanz F, Furlong LI. [The DisGeNET knowledge platform for disease genomics: 2019 update](https://academic.oup.com/nar/advance-article-abstract/doi/10.1093/nar/gkz1021/5611674). Nucleic Acids Research. 2019.
  
**Usage:** DisGeNET was utilized to create `gene-disease`, and `gene-phenotype` edges. The original data is filtered such that only records meeting the following criteria were included:  
- `gene-disease`: `diseaseType` == "disease"   
- `gene-phenotype`: `diseaseType` == "phenotype"   

Additionally, data from this source was used to create mappings between different types of disease and phenotype identifiers, including:      
- OMIM, ORPHA, UMLS, ICD ➞ DOID 
- OMIM, ORPHA, UMLS, ICD ➞ HPO  

**Files**  
- Downloaded Data 
  - Disease/Phenotype-Gene Relations: [`curated_gene_disease_associations.tsv.gz`](https://www.disgenet.org/static/disgenet_ap1/files/downloads/curated_gene_disease_associations.tsv.gz)
  - Disease Identifier Mapping: [`disease_mappings.tsv.gz`](https://www.disgenet.org/static/disgenet_ap1/files/downloads/disease_mappings.tsv.gz)    

- Generated Mapping Data   
  - Disease Identifier Mapping: [`PHENOTPYE_HPO_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/PHENOTYPE_HPO_MAP.txt)   
  - Phenotype Identifier Mapping: [`DISEASE_DOID_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/DISEASE_MONDO_MAP.txt)      

**Metadata:**  
*Gene-Disease/Phenotype Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="5" align="center"><i>disease</i></td>
</tr>
<tr>
  <td align="center">diseaseName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">diseaseId</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">diseaseSemanticType</td>
  <td align="center">DisGeNET_diseaseSematnicType</td>
</tr>
<tr>
  <td align="center">diseaseClass</td>
  <td align="center">DisGeNET_diseaseClass</td>
</tr>
<tr>
  <td rowspan="5" align="center"><i>phenotype</i></td>
</tr>
<tr>
  <td align="center">diseaseName</td>
  <td align="center">synonym</td>
</tr>
<tr>
  <td align="center">diseaseId</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">diseaseSemanticType</td>
  <td align="center">DisGeNET_diseaseSematnicType</td>
</tr>
<tr>
  <td align="center">diseaseClass</td>
  <td align="center">DisGeNET_diseaseClass</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>gene</i></td>
</tr>
<tr>
  <td align="center">geneSymbol</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="10" align="center"><i>gene-disease</i></td>
</tr>
<tr>
  <td align="center">DSI</td>
  <td align="center">DisGeNET_DSI</td>
</tr>
<tr>
  <td align="center">DPI</td>
  <td align="center">DisGeNET_DPIe</td>
</tr>
<tr>
  <td align="center">score</td>
  <td align="center">DisGeNET_score</td>
</tr>
<tr>
  <td align="center">EI</td>
  <td align="center">DisGeNET_EI</td>
</tr>
<tr>
  <td align="center">YearInitial</td>
  <td align="center">DisGeNET_YearInitial</td>
</tr>
<tr>
  <td align="center">YearFinal</td>
  <td align="center">DisGeNET_YearFinal</td>
</tr>
<tr>
  <td align="center">NofPmids</td>
  <td align="center">DisGeNET_NofPmids</td>
</tr>
<tr>
  <td align="center">NofSnps</td>
  <td align="center">DisGeNET_NofSnps</td>
</tr>
<tr>
  <td align="center">source</td>
  <td align="center">DisGeNET_source</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          

<br>
<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/71844582-b1cbe480-3083-11ea-971a-e53e597e5be2.png">

## Ensembl 
             
**Homepage:** **[`https://uswest.ensembl.org/index.html`](https://uswest.ensembl.org/index.html)**     
**Citation:**    
> Zerbino DR, Achuthan P, Akanni W, Amode MR, Barrell D, Bhai J, Billis K, Cummins C, Gall A, Girón CG, Gil L. [Ensembl 2018](https://academic.oup.com/nar/article/46/D1/D754/4634002). Nucleic Acids Research. 2017;46(D1):D754-61

**Usage:** Ensembl data was utilized to create mappings between Ensembl genes, transcripts, and proteins with [NCBI Gene identifiers](#national-center-for-biotechnology-information-gene), [HUGO gene symbols](#human-genome-organisation-gene-nomenclature-committee), [UniProt Accession identifiers](#universal-protein-resource-knowledgebase), and [Protein Ontology identifiers](#protein-ontology) in the knowledge graph (for additional details on the processing of these data, see [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb)):    
- Ensembl Transcript IDs ➞ PRO IDs 
- Gene Ensembl IDs ➞ Entrez Gene IDs  
- Gene Ensembl IDs ➞ PRO IDs   
- Gene Symbols ➞ Transcript Ensembl IDs 
- Entrez Gene IDs ➞ Transcript Ensembl IDs  
- Entrez Gene IDs ➞ PRO IDs
- Protein Ensembl IDs ➞ UniProt Protein Accession  
- STRING IDs ➞ PRO IDs 
- UniProt Protein Accession ➞ Entrez Gene IDs    
  
**Files**  
- Downloaded Data 
  - [`Homo_sapiens.GRCh38.102.gtf`](ftp://ftp.ensembl.org/pub/release-102/gtf/homo_sapiens/Homo_sapiens.GRCh38.102.gtf.gz)
  - [`Homo_sapiens.GRCh38.102.uniprot.tsv.gz`](ftp://ftp.ensembl.org/pub/release-102/tsv/homo_sapiens/Homo_sapiens.GRCh38.102.uniprot.tsv.gz)   
  - [`Homo_sapiens.GRCh38.102.entrez.tsv.gz`](ftp://ftp.ensembl.org/pub/release-102/tsv/homo_sapiens/Homo_sapiens.GRCh38.102.entrez.tsv.gz)      

- Generated Mapping Data  
  - Cleaned Ensembl Gene Set: [`ensembl_identifier_data_cleaned.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ensembl_identifier_data_cleaned.txt)   
  - Merged Gene, RNA, Protein Map: [`Merged_gene_rna_protein_identifiers.pkl`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/Merged_gene_rna_protein_identifiers.pkl)   
  - Ensembl Transcript-PRO Identifier Mapping: [`ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt) 
  - Gene Symbol-Ensembl Transcript Identifier Mapping: [`GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt) 
  - Entrez Gene-Ensembl Transcript Identifier Mapping: [`ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt)
  - Entrez Gene-PRO Identifier Mapping: [`ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt)  
  - Ensembl Gene-Entrez Gene Identifier Mapping: [`ENSEMBL_GENE_ENTREZ_GENE_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt)     

[**Return to Top**](#release-v200-knowledge-graph-data-sources)         

<br>

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771518-9d1f5980-1d2e-11ea-9201-d5aade3fe376.png">

## GeneMANIA 
             
**Homepage:** **[`https://genemania.org/`](https://genemania.org/)**     
**Citation:**    
> Warde-Farley D, Donaldson SL, Comes O, Zuberi K, Badrawi R, Chao P, Franz M, Grouios C, Kazi F, Lopes CT, Maitland A. [The GeneMANIA prediction server: biological network integration for gene prioritization and predicting gene function](https://academic.oup.com/nar/article-abstract/38/suppl_2/W214/1126704). Nucleic Acids Research. 2010;38(suppl_2):W214-20

**Usage:** GeneMANIA was utilized to create `gene-gene` edges.

**Files**  
- Downloaded Data: [`COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt`](http://genemania.org/data/current/Homo_sapiens.COMBINED/COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt)      

**Metadata:**  
*Gene-Gene Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>gene-gene</i></td>
</tr>
<tr>
  <td align="center">Weight</td>
  <td align="center">GeneMania_Weight</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)         

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/73308000-8b115180-41dc-11ea-8757-d2e8831b4663.png">

## Genotype-Tissue Expression Project

**Homepage:** **[`https://gtexportal.org/home/`](https://gtexportal.org/home/)**          
**Citation:**  
> Lonsdale J, Thomas J, Salvatore M, Phillips R, Lo E, Shad S, Hasz R, Walters G, Garcia F, Young N, Foster B. [The genotype-tissue expression (GTEx) project](http://www.nature.com/ng/journal/v45/n6/full/ng.2653.html). Nature Genetics. 2013;45(6):580 

**Usage:** The Genotype-Tissue Expression (GTEx) Project was utilized to create edges between `protein-cell`, `protein-anatomy`, `rna-cell` and `rna-anatomy` entities.  
- We chose to use the `RNASeQC` file over the `RSEM` file as advised by the [GTEx website](https://sites.google.com/broadinstitute.org/gtex-faqs/home#h.p_X47Tjz9cZmVE)
>The RSEM estimates are based on combining isoform-level estimates, which adds uncertainty to the resulting gene-level values (the isoform-level estimates are highly inaccurate in some cases). For analyses, we recommend filterng the metadata to only keep `ExpressionValues` >= `1.0`.  
- Zooma was utilized to automatically annotate the `154` unique tissues and cell types. GTEx provides [mappings](https://gtexportal.org/home/samplingSitePage) from tissue types to UBERON and EFO. These provided mappings were verified and extended, such that all samples which referenced a cell type were also mapped to the Cell and the Cell Line ontologies. This resulted in a total of `56` mappings (`1.04` mappings/concepts). 
- The original data is filtered such that only records meeting the following criteria were included:  
  - Protein-Anatomy/Cell Relations      
    - `protein-anatomy`: `column[3]` == `Evidence at protein level` and `column[4]` == `anatomy`
    - `protein-Cell`: `column[3]` == `Evidence at protein level` and `column[4]` == `cell line`
  - RNA-Anatomy/Cell Relations      
    - `rna-anatomy`: `column[3]` == `Evidence at protein level` and `column[4]` == `anatomy`
    - `rna-Cell`: `column[3]` == `Evidence at protein level` and `column[4]` == `cell line`

**Files**  
- Downloaded Data: [`GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct`](https://storage.googleapis.com/gtex_analysis_v8/rna_seq_data/GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct.gz)

- Mapping Results: [`zooma_tissue_cell_mapping_04JAN2020.xlsx`](https://storage.googleapis.com/pheknowlator/curated_data/zooma_tissue_cell_mapping_04JAN2020.xlsx)    

- Generated Data  
The final mapping set was combined with terms from the [Human Protein Atlas](https://www.proteinatlas.org/), see [here](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/t#human-protein-atlas) for more information.
   - All HPA tissue and cell type strings: [`HPA_tissues.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/HPA_tissues.txt) 
   - Final Term Mapping: [`HPA_GTEx_TISSUE_CELL_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/HPA_GTEx_TISSUE_CELL_MAP.txt)   
   - Final RNA, Gene, Protein-Tissues and Cell Types Relations: [`HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt)  

**Metadata:**  
*protein-anatomy/cell and rna-anatomy/cell Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>protein</i></td>
</tr>
<tr>
  <td align="center">UniProtIDs</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>rna</i></td>
</tr>
<tr>
  <td align="center">Ensembl_IDs</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>anatomy/cell</i></td>
</tr>
<tr>
  <td align="center">Anatomy</td>
  <td align="center">GTEx_Anatomy</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>protein-anatomy/cell<br>rna-anatomy/cell</i></td>
</tr>
<tr>
  <td align="center">Expression_Value</td>
  <td align="center">GTEx_Expression_Value</td>
</tr>
<tr>
  <td align="center">Subcellular_Location</td>
  <td align="center">GTEx_Subcellular_Location</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)        

<br>

<img align="right" width="160" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/73328621-b1081780-4217-11ea-9523-77e2770abd62.png">

## Human Genome Organisation Gene Nomenclature Committee    
            
**Homepage:** **[`https://www.genenames.org/`](https://www.genenames.org/)**      
**Citations:** 
>HGNC Database, HUGO Gene Nomenclature Committee (HGNC), European Molecular Biology Laboratory, European Bioinformatics Institute (EMBL-EBI), Wellcome Genome Campus, Hinxton, Cambridge CB10 1SD, United Kingdom [www.genenames.org](https://www.genenames.org/)
> 
>Yates B, Braschi B, Gray K, Seal R, Tweedie S, Bruford E. [Genenames.org: the HGNC and VGNC Resources in 2017](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5210531/). Nucleic Acids Research. 2017;45(D1):D619-625 
   
**Usage:** The Human Genome Organisation (HUGO) data was utilized to obtain mappings between [NCBI Gene identifiers](#national-center-for-biotechnology-information-gene), HUGO gene symbols, [UniProt Accession identifiers](#universal-protein-resource-knowledgebase), and [Protein Ontology identifiers](#protein-ontology). For additional details on the processing of these data, see [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb):     
- Ensembl Transcript IDs ➞ PRO IDs 
- Gene Ensembl IDs ➞ Entrez Gene IDs  
- Gene Ensembl IDs ➞ PRO IDs   
- Gene Symbols ➞ Transcript Ensembl IDs 
- Entrez Gene IDs ➞ Transcript Ensembl IDs  
- Entrez Gene IDs ➞ PRO IDs
- Protein Ensembl IDs ➞ UniProt Protein Accession  
- STRING IDs ➞ PRO IDs 
- UniProt Protein Accession ➞ Entrez Gene IDs    

**Files**  
- Downloaded Data: [`hgnc_complete_set.txt`](http://ftp.ebi.ac.uk/pub/databases/genenames/hgnc/tsv/hgnc_complete_set.txt)     

- Generated Data  
  - Merged Gene, RNA, Protein Map: [`Merged_gene_rna_protein_identifiers.pkl`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/Merged_gene_rna_protein_identifiers.pkl)    
  - Gene Symbol-Ensembl Transcript Identifier Mapping: [`GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt)      

[**Return to Top**](#release-v200-knowledge-graph-data-sources)        

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771565-c344f980-1d2e-11ea-9425-77ffa83486a6.png">

## Human Protein Atlas  
           
**Homepage:** **[`https://www.proteinatlas.org/`](https://www.proteinatlas.org/)**          
**Citation:**  
> Uhlén M, Fagerberg L, Hallström BM, Lindskog C, Oksvold P, Mardinoglu A, Sivertsson Å, Kampf C, Sjöstedt E, Asplund A, Olsson I. [Tissue-based map of the human proteome](https://science.sciencemag.org/content/347/6220/1260419.short). Science. 2015;347(6220):1260419

**Usage:** The Human Protein Atlas (HPA) was utilized to create `rna-cell`, `rna-anatomy`, `protein-cell`, and `protein-anatomy` edges.  
- Evidence between gene and RNA expression in specific tissue types was derived by HPA. For analyses, we recommend filterng the metadata to only keep `ExpressionValues` >= `1.0`. 
- Zooma was utilized to automatically annotate the `153` unique tissues and cell types from Human Protein Atlas for all human protein-coding genes in the [Human Proteome](https://www.proteinatlas.org/humanproteome) to the Cell Ontology, Cell Line Ontology, and the Uber-Anatomy Ontology. To best represent each concept, the automatic mappings from Zooma were extend through manual mapping efforts to ensure each concept cell type was matched to a Cell Ontology, Cell Line Ontology, and UBERON ontology term. This resulted in a total of `281` mappings (`1.84` mappings/concepts).
- The original data is filtered such that only records meeting the following criteria were included:  
  - Protein-Anatomy/Cell Relations      
    - `protein-anatomy`: `column[3]` == `Evidence at protein level` and `column[4]` == `anatomy`
    - `protein-Cell`: `column[3]` == `Evidence at protein level` and `column[4]` == `cell line`
  - RNA-Anatomy/Cell Relations      
    - `rna-anatomy`: `column[3]` == `Evidence at protein level` and `column[4]` == `anatomy`
    - `rna-Cell`: `column[3]` == `Evidence at protein level` and `column[4]` == `cell line`` 

**Files**  
- Downloaded Data: [`proteinatlas_search.tsv`](https://www.proteinatlas.org/api/search_download.php?search=&columns=g,eg,up,pe,rnatsm,rnaclsm,rnacasm,rnabrsm,rnabcsm,rnablsm,scl,t_RNA_adipose_tissue,t_RNA_adrenal_gland,t_RNA_amygdala,t_RNA_appendix,t_RNA_basal_ganglia,t_RNA_bone_marrow,t_RNA_breast,t_RNA_cerebellum,t_RNA_cerebral_cortex,t_RNA_cervix,_uterine,t_RNA_colon,t_RNA_corpus_callosum,t_RNA_ductus_deferens,t_RNA_duodenum,t_RNA_endometrium_1,t_RNA_epididymis,t_RNA_esophagus,t_RNA_fallopian_tube,t_RNA_gallbladder,t_RNA_heart_muscle,t_RNA_hippocampal_formation,t_RNA_hypothalamus,t_RNA_kidney,t_RNA_liver,t_RNA_lung,t_RNA_lymph_node,t_RNA_midbrain,t_RNA_olfactory_region,t_RNA_ovary,t_RNA_pancreas,t_RNA_parathyroid_gland,t_RNA_pituitary_gland,t_RNA_placenta,t_RNA_pons_and_medulla,t_RNA_prostate,t_RNA_rectum,t_RNA_retina,t_RNA_salivary_gland,t_RNA_seminal_vesicle,t_RNA_skeletal_muscle,t_RNA_skin_1,t_RNA_small_intestine,t_RNA_smooth_muscle,t_RNA_spinal_cord,t_RNA_spleen,t_RNA_stomach_1,t_RNA_testis,t_RNA_thalamus,t_RNA_thymus,t_RNA_thyroid_gland,t_RNA_tongue,t_RNA_tonsil,t_RNA_urinary_bladder,t_RNA_vagina,t_RNA_B-cells,t_RNA_dendritic_cells,t_RNA_granulocytes,t_RNA_monocytes,t_RNA_NK-cells,t_RNA_T-cells,t_RNA_total_PBMC,cell_RNA_A-431,cell_RNA_A549,cell_RNA_AF22,cell_RNA_AN3-CA,cell_RNA_ASC_diff,cell_RNA_ASC_TERT1,cell_RNA_BEWO,cell_RNA_BJ,cell_RNA_BJ_hTERT+,cell_RNA_BJ_hTERT+_SV40_Large_T+,cell_RNA_BJ_hTERT+_SV40_Large_T+_RasG12V,cell_RNA_CACO-2,cell_RNA_CAPAN-2,cell_RNA_Daudi,cell_RNA_EFO-21,cell_RNA_fHDF/TERT166,cell_RNA_HaCaT,cell_RNA_HAP1,cell_RNA_HBEC3-KT,cell_RNA_HBF_TERT88,cell_RNA_HDLM-2,cell_RNA_HEK_293,cell_RNA_HEL,cell_RNA_HeLa,cell_RNA_Hep_G2,cell_RNA_HHSteC,cell_RNA_HL-60,cell_RNA_HMC-1,cell_RNA_HSkMC,cell_RNA_hTCEpi,cell_RNA_hTEC/SVTERT24-B,cell_RNA_hTERT-HME1,cell_RNA_HUVEC_TERT2,cell_RNA_K-562,cell_RNA_Karpas-707,cell_RNA_LHCN-M2,cell_RNA_MCF7,cell_RNA_MOLT-4,cell_RNA_NB-4,cell_RNA_NTERA-2,cell_RNA_PC-3,cell_RNA_REH,cell_RNA_RH-30,cell_RNA_RPMI-8226,cell_RNA_RPTEC_TERT1,cell_RNA_RT4,cell_RNA_SCLC-21H,cell_RNA_SH-SY5Y,cell_RNA_SiHa,cell_RNA_SK-BR-3,cell_RNA_SK-MEL-30,cell_RNA_T-47d,cell_RNA_THP-1,cell_RNA_TIME,cell_RNA_U-138_MG,cell_RNA_U-2_OS,cell_RNA_U-2197,cell_RNA_U-251_MG,cell_RNA_U-266/70,cell_RNA_U-266/84,cell_RNA_U-698,cell_RNA_U-87_MG,cell_RNA_U-937,cell_RNA_WM-115,blood_RNA_basophil,blood_RNA_classical_monocyte,blood_RNA_eosinophil,blood_RNA_gdT-cell,blood_RNA_intermediate_monocyte,blood_RNA_MAIT_T-cell,blood_RNA_memory_B-cell,blood_RNA_memory_CD4_T-cell,blood_RNA_memory_CD8_T-cell,blood_RNA_myeloid_DC,blood_RNA_naive_B-cell,blood_RNA_naive_CD4_T-cell,blood_RNA_naive_CD8_T-cell,blood_RNA_neutrophil,blood_RNA_NK-cell,blood_RNA_non-classical_monocyte,blood_RNA_plasmacytoid_DC,blood_RNA_T-reg,blood_RNA_total_PBMC,brain_RNA_amygdala,brain_RNA_basal_ganglia,brain_RNA_cerebellum,brain_RNA_cerebral_cortex,brain_RNA_hippocampal_formation,brain_RNA_hypothalamus,brain_RNA_midbrain,brain_RNA_olfactory_region,brain_RNA_pons_and_medulla,brain_RNA_thalamus&format=tsv)

- Mapping Results: [`zooma_tissue_cell_mapping_04JAN2020.xlsx`](https://storage.googleapis.com/pheknowlator/curated_data/zooma_tissue_cell_mapping_04JAN2020.xlsx)    

- Generated Data  
  - Final Term Mapping: [`HPA_GTEx_TISSUE_CELL_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/HPA_GTEx_TISSUE_CELL_MAP.txt)   
  - Final RNA, Gene, Protein-Tissues and Cell Types Relations: [`HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt)  

**Metadata:**  
*protein-anatomy/cell and rna-anatomy/cell Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>protein</i></td>
</tr>
<tr>
  <td align="center">UniProtIDs</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>rna</i></td>
</tr>
<tr>
  <td align="center">Ensembl_IDs</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>anatomy/cell</i></td>
</tr>
<tr>
  <td align="center">Anatomy</td>
  <td align="center">HPA_Anatomy</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>protein-anatomy/cell<br>rna-anatomy/cell</i></td>
</tr>
<tr>
  <td align="center">Expression_Value</td>
  <td align="center">HPA_Expression_Value</td>
</tr>
<tr>
  <td align="center">Subcellular_Location</td>
  <td align="center">HPA_Subcellular_Location</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)        

<br>

<img align="right" width="100" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/71196432-4db8bc00-224d-11ea-8751-563caaffe8a9.png">

## National Center for Biotechnology Information Gene  
            
**Homepage:** **[`https://www.ncbi.nlm.nih.gov/gene/`](https://www.ncbi.nlm.nih.gov/gene/)**      
**Citation:**  
>Maglott D, Ostell J, Pruitt KD, Tatusova T. [Entrez Gene: gene-centered information at NCBI](https://academic.oup.com/nar/article-abstract/33/suppl_1/D54/2505255). Nucleic Acids Research. 2005;33(suppl_1):D54-8.   
   
**Usage:** The National Center for Biotechnology Information (NCBI) Gene data was utilized to obtain mappings between [NCBI Gene identifiers](#ncbi-gene), [HUGO gene symbols](#hugo-gene-nomenclature-committee), [UniProt Accession identifiers](#uniprot-knowledgebase), and [Protein Ontology identifiers](#protein-ontology). For additional details on the processing of these data, see [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb):   
- Ensembl Transcript IDs ➞ PRO IDs 
- Gene Ensembl IDs ➞ Entrez Gene IDs  
- Gene Ensembl IDs ➞ PRO IDs   
- Gene Symbols ➞ Transcript Ensembl IDs 
- Entrez Gene IDs ➞ Transcript Ensembl IDs  
- Entrez Gene IDs ➞ PRO IDs
- Protein Ensembl IDs ➞ UniProt Protein Accession  
- STRING IDs ➞ PRO IDs  
- UniProt Protein Accession ➞ Entrez Gene IDs    

**Files**  
- Downloaded Data: [`Homo_sapiens.gene_info.gz`](https://ftp.ncbi.nih.gov/gene/DATA/GENE_INFO/Mammalia/Homo_sapiens.gene_info.gz)   

- Generated Data   
  - Merged Gene, RNA, Protein Map: [`Merged_gene_rna_protein_identifiers.pkl`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/Merged_gene_rna_protein_identifiers.pkl)  
  - Entrez Gene-Ensembl Transcript Identifier Mapping: [`ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt)
  - Entrez Gene-PRO Identifier Mapping: [`ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt) 
  - Ensembl Gene-Entrez Gene Identifier Mapping: [`ENSEMBL_GENE_ENTREZ_GENE_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt)  
  - Uniprot Accession-Entrez Gene Identifier Mapping: [`UNIPROT_ACCESSION_ENTREZ_GENE_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/UNIPROT_ACCESSION_ENTREZ_GENE_MAP.txt)              

[**Return to Top**](#release-v200-knowledge-graph-data-sources)        

<br>

<img align="right" width="100" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/148005300-5989f62a-095e-4137-86b1-38ff80b98351.png">

## National Center for Biotechnology Information MedGen 
            
**Homepage:** **[`https://www.ncbi.nlm.nih.gov/medgen/`](https://www.ncbi.nlm.nih.gov/medgen/)**      
**Citation:**  
>Louden DN. [Medgen: NCBI’s Portal to Information on Medical Conditions with a Genetic Component](https://www.tandfonline.com/doi/full/10.1080/02763869.2020.1726152?casa_token=FCd6xXiICg4AAAAA%3A-JKUAwWkKLa_LQ4Rc8PVA-pq17i-WjmNVl6MZepjxafeqmegSdn30jlCuLj6AW_WW4ZPGo2suw6L). Medical Reference Services Quarterly. 2020 Apr 2;39(2):183-91.  
   
**Usage:** The National Center for Biotechnology Information MedGen was utilized to obtain mappings between MedGen identifiers and [Human Protein Ontology identifiers](#human-protein-ontology) and [Mondo Disease Ontology identifiers](#mondo-disease-ontology). This file is combined with data from the [`PHENOTPYE_HPO_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/PHENOTYPE_HPO_MAP.txt) and [`DISEASE_DOID_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/DISEASE_MONDO_MAP.txt) files. For additional details on the processing of these data, see [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb):    
- MedGen IDs ➞ HP/MONDO IDs  
- UMLS CUI IDs ➞ HP/MONDO IDs
- OMIM IDs ➞ HP/MONDO IDs
- Orphanet IDs ➞ HP/MONDO IDs  

**Files**  
- Downloaded Data: [`MGCONSO.RRF.gz`](https://ftp.ncbi.nlm.nih.gov/pub/medgen/MGCONSO.RRF.gz)   

- Generated Data   
  - Disease and Phenotype Identifier Map: [`MedGen_Disease_Phenotype_identifiers.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/MedGen_Disease_Phenotype_identifiers.txt)                

[**Return to Top**](#release-v200-knowledge-graph-data-sources)        

<br>

<img align="right" width="225" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771647-13bc5700-1d2f-11ea-9302-592f00a10605.png">

## Reactome Pathway Database  
              
**Homepage:** **[`https://reactome.org/`](https://reactome.org/)**     
**Citation:**   
> Fabregat A, Jupe S, Matthews L, Sidiropoulos K, Gillespie M, Garapati P, Haw R, Jassal B, Korninger F, May B, Milacic M. [The reactome pathway knowledgebase](https://academic.oup.com/nar/article-abstract/46/D1/D649/4626770). Nucleic Acids Research. 2017;46(D1):D649-55  

**Usage:** The Reactome Pathway Database was utilized to create `chemical-pathway`, `GO Biological process-pathway`, `pathway-GO Cellular component`, `GO Molecular function-pathway`, and `protein-pathway` edges. The original data is filtered such that only records meeting the following criteria were included:  
- `chemical-pathway`: `column[5]` == "Homo sapiens"        
- `GO Biological Process-pathway`: `column[5]` startswith "REACTOME", `column[8]` == "P", `column[12]` == "taxon:9606", and `column[3]` not in `["NOT"]`     
- `pathway-GO Cellular Component`: `column[5]` startswith "REACTOME", `column[8]` == "C", `column[12]` == "taxon:9606", and `column[3]` not in `["NOT"]`   
- `GO Molecular Function-Pathway`: `column[5]` startswith "REACTOME", `column[8]` == "F", `column[12]` == "taxon:9606", and `column[3]` not in `["NOT"]`    
- `protein-pathway`: `column[5]` == "Homo sapiens"  

**Files**  
- Downloaded Data  
  - Chemical-Pathway Relations: [`ChEBI2Reactome_All_Levels.txt`](https://reactome.org/download/current/ChEBI2Reactome_All_Levels.txt)  
  - Pathway-GO Relations: [`gene_association.reactome`](https://reactome.org/download/current/gene_association.reactome)
  - Protein-Pathway Relations: [`UniProt2Reactome_All_Levels.txt`](https://reactome.org/download/current/UniProt2Reactome_All_Levels.txt)    

**Metadata:**  
*Chemical-Pathway Relations*
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>pathway</i></td>
</tr>
<tr>
  <td align="center">ReactomeID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>chemical-pathway</i></td>
</tr>
<tr>
  <td align="center">EvidenceID</td>
  <td align="center">Reactome_EvidenceID</td>
</tr>
<table>

<br> 

*Pathway-GO Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>pathway</i></td>
</tr>
<tr>
  <td align="center">DBReference</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">TaxonID</td>
  <td align="center">Reactome:TaxonID</td>
</tr>
<tr>
  <td rowspan="5" align="center"><i>gobp<br>gocc<br>gomf</i></td>
</tr>
<tr>
  <td align="center">GOID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">Aspect</td>
  <td align="center">Reactome:Aspect</td>
</tr>
<tr>
  <td align="center">TaxonID</td>
  <td align="center">Reactome:TaxonID</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="4" align="center"><i>gobp-pathway<br>pathway-gocc<br>pathway-gomf</i></td>
</tr>
<tr>
  <td align="center">Qualifier</td>
  <td align="center">Reactome_Qualifier</td>
</tr>
<tr>
  <td align="center">EvidenceCode</td>
  <td align="center">Reactome_EvidenceCode</td>
</tr>
<tr>
  <td align="center">TaxonID</td>
  <td align="center">Reactome_TaxonID</td>
</tr>
<tr>
  <td align="center">AssignedBy</td>
  <td align="center">Reactome_AssignedBy</td>
</tr>
<table>

<br>

*Protein-Pathway Relations* 
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>pathway</i></td>
</tr>
<tr>
  <td align="center">ReactomeID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">Species</td>
  <td align="center">Reactome_Species</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>protein-pathway</i></td>
</tr>
<tr>
  <td align="center">EvidenceID</td>
  <td align="center">Reactome_EvidenceID</td>
</tr>
<tr>
  <td align="center">Species</td>
  <td align="center">Reactome_Species</td>
</tr>
<table>

<br>

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771659-220a7300-1d2f-11ea-9fcf-8862b60d22d6.png">

## Search Tool for Recurring Instances of Neighbouring Genes Database  
           
**Homepage:** **[`string-db.org`](https://string-db.org/)**      
**Citation:**   
> Szklarczyk D, Gable AL, Lyon D, Junge A, Wyder S, Huerta-Cepas J, Simonovic M, Doncheva NT, Morris JH, Bork P, Jensen LJ. [STRING v11: protein–protein association networks with increased coverage, supporting functional discovery in genome-wide experimental datasets](https://academic.oup.com/nar/article-abstract/47/D1/D607/5198476). Nucleic Acids Research. 2018;47(D1):D607-13   

**Usage:** The Search Tool for Recurring Instances of Neighbouring Genes (STRING) Database was utilized to create `protein-protein` edges. For analyses, we recommend filtering these edges such that only records with a `combined_score` >= "700" (>90th percentile) are included.        

**Files**  
- Downloaded Data: [`9606.protein.links.v11.0.txt.gz`](https://stringdb-static.org/download/protein.links.v11.0/9606.protein.links.v11.0.txt.gz)  

- Generated Data: STRING-PRO Identifier Mapping: [`STRING_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/STRING_PRO_ONTOLOGY_MAP.txt)    

**Metadata:**  
*Protein-Protein Relations*
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>protein</i></td>
</tr>
<tr>
  <td align="center">protein1</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">protein2</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>protein-protein</i></td>
</tr>
<tr>
  <td align="center">combined_score</td>
  <td align="center">STRING_combined_score</td>
</tr>
<table>

<br>   

[**Return to Top**](#release-v200-knowledge-graph-data-sources)          
 
<br>

<img align="right" width="190" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771698-3ea6ab00-1d2f-11ea-932f-d0ee223388fa.png">

## Universal Protein Resource Knowledgebase   
            
**Homepage:** **[`https://www.uniprot.org/`](https://www.uniprot.org/)**         
**Citation:**   
> UniProt Consortium. [UniProt: a worldwide hub of protein knowledge](https://academic.oup.com/nar/article-abstract/47/D1/D506/5160987). Nucleic acids research. 2018;47(D1):D506-15  

**Usage:** The Universal Protein Resource (UniProt) Knowledgebase was utilized to obtain `cofactor`/`catalyst`-`protein` and `protein-coding gene`-`protein` edges as well as mappings between [NCBI Gene identifiers](#national-center-for-biotechnology-information-gene), [HUGO gene symbols](#human-genome-organisation-gene-nomenclature-committee), [Universal Protein Resource (UniProt) Accession identifiers](#universal-protein-resource-knowledgebase), and [Protein Ontology identifiers](#protein-ontology). For additional details on the processing of these data, see [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb):    
- Ensembl Transcript IDs ➞ PRO IDs 
- Gene Ensembl IDs ➞ Entrez Gene IDs  
- Gene Ensembl IDs ➞ PRO IDs   
- Gene Symbols ➞ Transcript Ensembl IDs 
- Entrez Gene IDs ➞ Transcript Ensembl IDs  
- Entrez Gene IDs ➞ PRO IDs
- Protein Ensembl IDs ➞ UniProt Protein Accession  
- STRING IDs ➞ PRO IDs      
- UniProt Protein Accession ➞ Entrez Gene IDs    

**Files**  
- Downloaded Data  
  - Cofactor and Catalyst relations: [`Cofactor/Catalyst Query Results`](https://www.uniprot.org/uniprot/?query=&fil=organism%3A%22Homo%20sapiens%20(Human)%20%5B9606%5D%22&columns=id%2Centry%20name%2Creviewed%2Cdatabase(PRO)%2Cchebi(Cofactor)%2Cchebi(Catalytic%20activity))    
  - UniProt Identifier Mapping: [`UniProt Identifier Query Results`](https://www.uniprot.org/uniprot/?query=&fil=organism%3A%22Homo%20sapiens%20(Human)%20%5B9606%5D%22&columns=id%2Cdatabase(GeneID)%2Cdatabase(Ensembl)%2Cdatabase(HGNC)%2Cgenes(PREFERRED)%2Cgenes(ALTERNATIVE))

- Generated Data  
  - Merged Gene, RNA, Protein Map: [`Merged_gene_rna_protein_identifiers.pkl`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/Merged_gene_rna_protein_identifiers.pkl)  
  - Protein-Cofactor Relations: [`UNIPROT_PROTEIN_COFACTOR.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/UNIPROT_PROTEIN_COFACTOR.txt) 
  - Protein-Catalyst Relations: [`UNIPROT_PROTEIN_CATALYST.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/UNIPROT_PROTEIN_CATALYST.txt)       
  - UniProt Accession-PRO Identifier Mapping: [`UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt)  
  - UniProt Accession-Entrez Gene Identifier Mapping: [`UNIPROT_ACCESSION_ENTREZ_GENE_MAP.txt`](https://storage.googleapis.com/pheknowlator/current_build/data/processed_data/UNIPROT_ACCESSION_ENTREZ_GENE_MAP.txt)  

**Metadata:**  
*Protein-Catalyst/Cofactor Relations*  
<table>
<tr>
  <th align="center">Type</th>
  <th align="center">Source Column</th>
  <th align="center">Metadata Variable Name</th>
</tr>  
<tr>
  <td colspan="3" align="center"><b><i>Node Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="3" align="center"><i>protein</i></td>
</tr>
<tr>
  <td align="center">UniProt_ID</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td align="center">UniProt_Entry_Name</td>
  <td align="center">dbxref</td>
</tr>
<tr>
  <td colspan="3" align="center"><b><i>Edge Metadata</i></b></td>
</tr>
<tr>
  <td rowspan="2" align="center"><i>protein-catalyst<br>protein-cofactor</i></td>
</tr>
<tr>
  <td align="center">Status</td>
  <td align="center">Uniprot_Status</td>
</tr>
<table>

<br>          

[**Return to Top**](#release-v200-knowledge-graph-data-sources)         

<br>  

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