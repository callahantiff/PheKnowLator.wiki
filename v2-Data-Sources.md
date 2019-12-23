***  

# Release V2.0.0 Knowledge Graph Data Sources  

**Release:** **[`v2.0.0`](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)**    

**Dependencies:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb) documents the creation of all generated data.

**Rationale:** The goal of this build was to create a knowledge graph that represented human disease mechanisms and included the central dogma. The data sources utilized in this release include many of the sources used in the initial release, as well as some new data made available by the [Comparative Toxicogenomics Database](https://ctdbase.org/) and experimental data from the [Human Protein Atlas](https://www.proteinatlas.org/). 

* [Ontologies](#ontologies)  
* [Data Sources](#data-sources)  

<br>   

***  

## ONTOLOGIES  

*** 
<br>  

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70772087-b1645600-1d30-11ea-9a12-f683867d7c40.png">

## Cell Ontology 
  
**Release:** `2019-08-12` - **[`ontology download`](http://purl.obolibrary.org/obo/cl.owl)**   
**Homepage:** **[`GitHub`](https://github.com/obophenotype/cell-ontology)**   
**Citation:**  
> Bard J, Rhee SY, Ashburner M. [An ontology for cell types](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2005-6-2-r21). Genome Biology. 2005;6(2):R21 

**Usage:** The Uber-Anatomy Ontology imports the full version of the Cell Ontology. This system utilizes that version of the ontology, but because we choose the version that imports the Cell Ontology, we also acknowledge it here. We utilized the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`PRO`](https://proconsortium.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`GO`](http://geneontology.org/)**    

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)   

<br>  

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770658-7a3f7600-1d2b-11ea-90dc-3967648ac75a.png">

## ChEBI Ontology - Lite  
  
**Release:** `2019-11-30` - **[`ontology download`](ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl)**   
**Homepage:** **[`https://www.ebi.ac.uk/chebi/`](https://www.ebi.ac.uk/chebi/)**  
**Citation:**  
> Hastings J, Owen G, Dekker A, Ennis M, Kale N, Muthukrishnan V, Turner S, Swainston N, Mendes P, Steinbeck C. [ChEBI in 2016: Improved services and an expanding collection of metabolites](https://academic.oup.com/nar/article-abstract/44/D1/D1214/2502583). Nucleic Acids Research. 2015;44(D1):D1214-9 

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="275" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770766-de623a00-1d2b-11ea-86eb-2f31e30f4495.png">
   
## Gene Ontology    

**Release:** `2019-09-01` - **[`ontology download`](http://purl.obolibrary.org/obo/go.owl)**   
**Homepage:** **[`http://geneontology.org/`](http://geneontology.org/)**  
**Citations:**   
> Ashburner M, Ball CA, Blake JA, Botstein D, Butler H, Cherry JM, Davis AP, Dolinski K, Dwight SS, Eppig JT, Harris MA. [Gene ontology: tool for the unification of biology](https://www.nature.com/articles/ng0500_25). Nature Genetics. 2000;25(1):25
> 
> The Gene Ontology Consortium. [The Gene Ontology Resource: 20 years and still GOing strong](https://academic.oup.com/nar/article/47/D1/D330/5160994). Nucleic Acids Research. 2018;47(D1):D330-8

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`PRO`](https://proconsortium.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**        

**Other Gene Ontology Data Used:** [`goa_human.gaf.gz`](http://geneontology.org/gene-associations/goa_human.gaf.gz) 

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)   

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770872-67797100-1d2c-11ea-9b78-88bd46fd6cae.png">

## Human Disease Ontology
       
**Release:** `2019-11-27` - **[`ontology download`](http://purl.obolibrary.org/obo/doid.owl)**   
**Homepage:** **[`http://disease-ontology.org/`](http://disease-ontology.org/)**  
**Citation:**  
> Schriml LM, Mitraka E, Munro J, Tauber B, Schor M, Nickle L, Felix V, Jeng L, Bearer C, Lichenstein R, Bisordi K. [Human Disease Ontology 2018 update: classification, content and workflow expansion](https://academic.oup.com/nar/article-abstract/47/D1/D955/5165342). Nucleic Acids Research. 2018;47(D1):D955-62   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`GO`](http://geneontology.org/)**, **[`HPO`](https://hpo.jax.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**    

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)  

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771045-0736ff00-1d2d-11ea-8bad-79aa2014f077.png">

## Human Phenotype Ontology  
         
**Release:** `2019-06-16` - **[`ontology download`](http://purl.obolibrary.org/obo/hp.owl)**   
**Homepage:** **[`https://hpo.jax.org/`](https://hpo.jax.org/)**  
**Citation:**  
> Köhler S, Carmody L, Vasilevsky N, Jacobsen JO, Danis D, Gourdine JP, Gargano M, Harris NL, Matentzoglu N, McMurry JA, Osumi-Sutherland D. [Expansion of the Human Phenotype Ontology (HPO) knowledge base and resources](https://academic.oup.com/nar/article-abstract/47/D1/D1018/5198478). Nucleic Acids Research. 2018;47(D1):D1018-27
   
**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`GO`](http://geneontology.org/)**, **[`PRO`](https://proconsortium.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**  

**Other Human Phenotype Ontology Data Used:** [`ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources) 

<br>

<img align="right" width="175" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770471-c2aa6400-1d2a-11ea-99d8-36a900be7e42.png">

## Protein Ontology 

**Release:** `2019-11-27` - **[`ontology download`](http://purl.obolibrary.org/obo/pr.owl)**   
**Homepage:** **[`https://proconsortium.org/`](https://proconsortium.org/)**  
**Citation:**  
> Natale DA, Arighi CN, Barker WC, Blake JA, Bult CJ, Caudy M, Drabkin HJ, D’Eustachio P, Evsikov AV, Huang H, Nchoutmboube J. [The Protein Ontology: a structured representation of protein forms and complexes](https://academic.oup.com/nar/article-abstract/39/suppl_1/D539/2508558). Nucleic Acids Research. 2010;39(suppl_1):D539-45   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`GO`](http://geneontology.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`DOID`](http://disease-ontology.org/)**    

**Notes:** The ontology was filtered to only include human proteins using a list of of human proteins by generating a new human-only version of the ontology. Details on how this version of the ontology was generated can be found [here](https://render.githubusercontent.com/view/ipynb?commit=80d578582532310d386dda291c1274b6a1dc6431&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f63616c6c6168616e746966662f5068654b6e6f774c61746f722f383064353738353832353332333130643338366464613239316331323734623661316463363433312f736372697074732f707974686f6e2f446174615f5072657061726174696f6e2e6970796e62&nwo=callahantiff%2FPheKnowLator&path=scripts%2Fpython%2FData_Preparation.ipynb&repository_id=149909076&repository_type=Repository#protein-ontology), under the `Protein Ontology` section. 

**Generated Human Versions of Protein Ontology:** [`human_pro.owl`](https://www.dropbox.com/s/jw8jksgnqbcz9sm/human_pro.owl?dl=0); [`human_pro_closed.owl`](https://www.dropbox.com/s/6ux85agl95ja3wx/human_pro_closed.owl?dl=0) (closed with [hermit reasoner](http://www.hermit-reasoner.com/))    
**Other Human Phenotype Ontology Data Used:** [`promapping.txt`](https://proconsortium.org/download/current/promapping.txt)    

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>  

<img align="right" width="175" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70915703-90715e80-1fd7-11ea-89ae-b4f85535e198.png">

## Relation Ontology 

**Release:** `2019-11-27` - **[`ontology download`](http://purl.obolibrary.org/obo/ro.owl)**   
**Homepage:** **[`GitHub`](https://github.com/oborel/obo-relations/)**  
**Citation:**  
> Smith B, Ceusters W, Klagges B, Köhler J, Kumar A, Lomax J, Mungall C, Neuhaus F, Rector AL, Rosse C. [Relations in biomedical ontologies](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2005-6-5-r46). Genome Biology. 2005;6(5):R46.   

**Usage:** Utilizing this ontology to connect all data sources in knowledge graph.   

**Notes:** The ontology was queried prior to building the knowledge graph to identify all relations and their inverse properties.  

**Generated RO Data:** [`RO_INVERSE_RELATIONS.txt`](https://www.dropbox.com/s/osqk3c5cazncmni/RO_INVERSE_RELATIONS.txt?dl=0)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="125" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70770970-c212cd00-1d2c-11ea-891b-eea82b298713.png">

## Uber-Anatomy Ontology 
            
**Release:** `2019-06-27` - **[`ontology download`](http://purl.obolibrary.org/obo/uberon/ext.owl)**   
**Homepage:** **[`GitHub`](https://uberon.github.io/)**  
**Citation:**  
> Mungall CJ, Torniai C, Gkoutos GV, Lewis SE, Haendel MA. [Uberon, an integrative multi-species anatomy ontology](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-1-r5). Genome Biology. 2012;13(1):R5   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`GO`](http://geneontology.org/)**, **[`PRO`](https://proconsortium.org/)**, **[`CL`](http://www.obofoundry.org/ontology/cl.html)**    

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>   

<img align="right" width="300" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771101-32215300-1d2d-11ea-9f13-9521db501116.png">

## Vaccine Ontology  
           
**Release:** `2019-08-12` - **[`ontology download`](https://github.com/vaccineontology/VO/blob/master/src/VO_merged.owl)**   
**Homepage:** **[`http://www.violinet.org/vaccineontology/`](http://www.violinet.org/vaccineontology/)**   
**Citations:**  
> He Y, Racz R, Sayers S, Lin Y, Todd T, Hur J, Li X, Patel M, Zhao B, Chung M, Ostrow J. [Updates on the web-based VIOLIN vaccine database and analysis system](https://academic.oup.com/nar/article-abstract/42/D1/D1124/1053128). Nucleic Acids Research. 2013;42(D1):D1124-32  
>
> Xiang Z, Todd T, Ku KP, Kovacic BL, Larson CB, Chen F, Hodges AP, Tian Y, Olenzek EA, Zhao B, Colby LA. [VIOLIN: vaccine investigation and online information network](https://academic.oup.com/nar/article-abstract/36/suppl_1/D923/2505793). Nucleic Acids Research. 2007;36(suppl_1):D923-8   

**Usage:** Utilizing the edges between this ontology and the other ontologies it imports: **[`UBERON`](https://uberon.github.io/)**, **[`GO`](http://geneontology.org/)**, **[`PRO`](https://proconsortium.org/)**, **[`ChEBI`](https://www.ebi.ac.uk/chebi/)**, **[`DOID`](http://disease-ontology.org/)**    

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)   

<br>   

***  

## DATA SOURCES 

*** 
<br>   

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771819-c8567880-1d2f-11ea-9668-5b70ef5beff9.png">

## BioPortal: Mapping MESH Identifiers to ChEBI Identifiers  
            
**Release:** `2019-08-28` Manually created using the LOOM algorithm via the BioPortal REST API      
**Homepage:** **[`BioPortal`](http://data.bioontology.org/documentation)**     
**Citation:**  
> BioPortal. [Lexical OWL Ontology Matcher (LOOM)](https://www.bioontology.org/wiki/LOOM)  
>
>Ghazvinian A, Noy NF, Musen MA. [Creating mappings for ontologies in biomedicine: simple methods work](https://www.ncbi.nlm.nih.gov/pmc/articles/pmc2815474/). In AMIA Annual Symposium Proceedings 2009 (Vol. 2009, p. 198). American Medical Informatics Association
    
**Usage:** To obtain mappings between MeSH identifiers and ChEBI identifiers. Additional information on how this data was processed can be obtained from the [`NCBO_rest_api.py`](https://github.com/callahantiff/PheKnowLator/blob/master/scripts/python/NCBO_rest_api.py) script.    

**Downloaded Data:** [`MESH_CHEBI_MAP.txt`](https://www.dropbox.com/s/5nr87v5h6x8oc1b/MESH_CHEBI_MAP.txt?dl=0)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771177-672da580-1d2d-11ea-8451-5f19121ff9e8.jpeg">

## ClinVar  
           
**Release:** `2019-12-20`   
**Homepage:** **[`https://www.ncbi.nlm.nih.gov/clinvar/`](https://www.ncbi.nlm.nih.gov/clinvar/)**     
**Citations:**    
> Landrum MJ, Lee JM, Benson M, Brown GR, Chao C, Chitipiralla S, Gu B, Hart J, Hoffman D, Jang W, Karapetyan K. [ClinVar: improving access to variant interpretations and supporting evidence](https://academic.oup.com/nar/article-abstract/46/D1/D1062/4641904). Nucleic Acids Research. 2017;46(D1):D1062-7

**Usage:** This data was used to create variant-gene relations in the knowledge graph.     

**Downloaded Data:** [`variant_summary.txt.gz`](ftp://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz)     

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br> 

<img align="right" width="175" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771224-917f6300-1d2d-11ea-9368-fa226afb18b6.png">

## Comparative Toxicogenomics Database 
            
**Release:** `2019-12-04`   
**Homepage:** **[`http://ctdbase.org/`](http://ctdbase.org/)**     
**Citations:**    
> Curated [chemical–gene interactions|chemical-go interactions|chemical–disease interactions|gene–pathway interactions] data were retrieved from the Comparative Toxicogenomics Database (CTD), MDI Biological Laboratory, Salisbury Cove, Maine, and NC State University, Raleigh, North Carolina. World Wide Web (URL: http://ctdbase.org/)  
>
> Davis AP, Grondin CJ, Johnson RJ, Sciaky D, McMorran R, Wiegers J, Wiegers TC, Mattingly CJ. [The comparative toxicogenomics database: update 2019](https://academic.oup.com/nar/article-abstract/47/D1/D948/5106145). Nucleic Acids Research. 2018;47(D1):D948-54   

**Usage:** These data were obtained in order to build specific relationships in the knowledge graph, including: chemical-gene, chemical-Gene Ontology, chemical-disease, and gene-pathway.  

**Downloaded Data:**  
- Chemical-Gene Relations: [`CTD_chem_gene_ixns.tsv.gz`](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz)     
- Chemical-GO Relations: [`CTD_pheno_term_ixns.csv.gz`](http://ctdbase.org/reports/CTD_pheno_term_ixns.csv.gz)         
- Chemical-Disease Relations: [`CTD_chemicals_diseases.tsv.gz`](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz)      
- Gene-Pathway relations: [`CTD_genes_pathways.tsv.gz`](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br> 

<img align="right" width="300" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771485-7e20c780-1d2e-11ea-8ae0-e91a405030bd.png">

## DisGeNET  
            
**Release:** `v6.0`   
**Homepage:** **[`https://www.disgenet.org/`](https://www.disgenet.org/)**     
**Citations:**    
> Gene-disease association data retrieved from DisGeNET v6.0 ([http://www.disgenet.org/](http://www.disgenet.org/)), Integrative Biomedical Informatics Group GRIB/IMIM/UPF. [December, 2019].
>
> Piñero J, Ramírez-Anguita JM, Saüch-Pitarch J, Ronzano F, Centeno E, Sanz F, Furlong LI. [The DisGeNET knowledge platform for disease genomics: 2019 update](https://academic.oup.com/nar/advance-article-abstract/doi/10.1093/nar/gkz1021/5611674). Nucleic Acids Research. 2019.
  
**Data Usage:** Data from this source was used to create mappings between diseases and phenotypes as well as between different types of disease and phenotype identifiers, specifically:      
- OMIM, ORPHA, UMLS ➞ DOID 
- OMIM, ORPHA, UMLS ➞ HPO  

**Files:**  
- Downloaded Data: 
  - Disease/Phenotype-Gene Relations: [`curated_gene_disease_associations.tsv.gz`](https://www.disgenet.org/static/disgenet_ap1/files/downloads/curated_gene_disease_associations.tsv.gz)
  - Disease Identifier Mapping: [`disease_mappings.tsv.gz`](https://www.disgenet.org/static/disgenet_ap1/files/downloads/disease_mappings.tsv.gz)    

- Generated Mapping Data:   
  - Disease Identifier Mapping: [`PHENOTPYE_HPO_MAP.txt`](https://www.dropbox.com/s/5ayl0c5qm7r4tdm/PHENOTYPE_HPO_MAP.txt?dl=0)    
  - Phenotype Identifier Mapping: [`DISEASE_DOID_MAP.txt`](https://www.dropbox.com/s/q30ferujl7k574j/DISEASE_DOID_MAP.txt?dl=0)      

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="250" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771518-9d1f5980-1d2e-11ea-9201-d5aade3fe376.png">

## GeneMANIA 
             
**Release:** `2017-03-14`   
**Homepage:** **[`https://genemania.org/`](https://genemania.org/)**     
**Citations:**    
> Warde-Farley D, Donaldson SL, Comes O, Zuberi K, Badrawi R, Chao P, Franz M, Grouios C, Kazi F, Lopes CT, Maitland A. [The GeneMANIA prediction server: biological network integration for gene prioritization and predicting gene function](https://academic.oup.com/nar/article-abstract/38/suppl_2/W214/1126704). Nucleic Acids Research. 2010;38(suppl_2):W214-20

**Usage:** This data was used to create human gene-gene interactions in the knowledge graph.   
  
**Downloaded Data:** [`COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt`](http://genemania.org/data/current/Homo_sapiens.COMBINED/COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt)      

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771565-c344f980-1d2e-11ea-9425-77ffa83486a6.png">

## Human Protein Atlas  
           
**Release:** `HPA v19`; `Ensembl v92.38`  
**Homepage:** **[`https://www.proteinatlas.org/`](https://www.proteinatlas.org/)**          
**Citation:**  
> Uhlén M, Fagerberg L, Hallström BM, Lindskog C, Oksvold P, Mardinoglu A, Sivertsson Å, Kampf C, Sjöstedt E, Asplund A, Olsson I. [Tissue-based map of the human proteome](https://science.sciencemag.org/content/347/6220/1260419.short). Science. 2015;347(6220):1260419

**Usage:** Utilized Zooma to automatically the 208 unique tissues and cell types from Human Protein Atlas to the Cell Ontology and the Uber-Anatomy Ontology. To best represent each concept, the automatic mappings from Zooma were extend through manual mapping efforts to ensure each concept cell type was matched to a Cell Ontology and UBERON ontology term. This resulted in a total of 340 mappings (1.63 mappings/concepts).   

**Files:**  
- Downloaded Data:  
  - Normal Human Tissue Transcription Profiles: [`normal_tissue.tsv`](https://www.proteinatlas.org/download/normal_tissue.tsv.zip)  
  - Consensus Transcription Profiles: [`rna_tissue_consensus.tsv`](https://www.proteinatlas.org/download/rna_tissue_consensus.tsv.zip)  

- Mapping Results: [`Zooma_Tissue_Cell_Mapping.csv`](https://www.dropbox.com/s/9xjhc7aygecmtnm/zooma_tissue_cell_mapping_04DEC2019.xlsx?dl=0v)    

- Generated Mapping Data: [`HPA_TISSUE_CELL_MAP.txt`](https://www.dropbox.com/s/dsh1x88u6251w76/HPA_TISSUE_CELL_MAP.txt?dl=0)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)   

<br>

<img align="right" width="100" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/71196432-4db8bc00-224d-11ea-8751-563caaffe8a9.png">

## NCBI Gene  
            
**Release:** `2019-12-23`       
**Homepage:** **[`https://www.ncbi.nlm.nih.gov/gene/`](https://www.ncbi.nlm.nih.gov/gene/)**      
**Citation:**  
>Maglott D, Ostell J, Pruitt KD, Tatusova T. [Entrez Gene: gene-centered information at NCBI](https://academic.oup.com/nar/article-abstract/33/suppl_1/D54/2505255). Nucleic Acids Research. 2005;33(suppl_1):D54-8.   
   
**Usage:** Parsing NCBI Gene data to obtain labels and descriptions for Ensembl transcript IDs and Entrez gene IDs. Labels extracted from this file are added into other data files in this list including:  
  - [`ENSEMBL_GENE_ENSEMBL_TRANSCRIPT_MAP.txt`](https://www.dropbox.com/s/8n1isqytlz2z1g6/ENSEMBL_GENE_ENSEMBL_TRANSCRIPT_MAP.txt?dl=0)  
  - [`ENSEMBL_GENE_ENTREZ_GENE_MAP.txt`](https://www.dropbox.com/s/crghjh2we5v7pws/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt?dl=0)  

**Files:**  
- Downloaded Data: Human Gene Information: [`Homo_sapiens.gene_info.gz`](ftp://ftp.ncbi.nih.gov/gene/DATA/GENE_INFO/Mammalia/Homo_sapiens.gene_info.gz)           

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="225" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771647-13bc5700-1d2f-11ea-9302-592f00a10605.png">

## Reactome Pathway Database  
              
**Release:** `2019`        
**Homepage:** **[`https://reactome.org/`](https://reactome.org/)**     
**Citation:**   
> Fabregat A, Jupe S, Matthews L, Sidiropoulos K, Gillespie M, Garapati P, Haw R, Jassal B, Korninger F, May B, Milacic M. [The reactome pathway knowledgebase](https://academic.oup.com/nar/article-abstract/46/D1/D649/4626770). Nucleic Acids Research. 2017;46(D1):D649-55  

**Usage:** These data were obtained in order to build specific relationships in the knowledge graph, including: protein-complex, protein-reaction, complex-complex, chemical-complex, and pathway-Gene Ontology.

**Files:**  
- Downloaded Data:  
  - Complex Data: [`ComplexParticipantsPubMedIdentifiers_human.txt`](https://reactome.org/download/current/ComplexParticipantsPubMedIdentifiers_human.txt)
  - Protein-Reaction Relations: [`UniProt2ReactomeReactions.txt`](https://reactome.org/download/current/UniProt2ReactomeReactions.txt)
  - Protein-Pathway Relations: [`UniProt2Reactome_All_Levels.txt`](https://reactome.org/download/current/UniProt2Reactome_All_Levels.txt)  
  - Pathway-GO Relations: [`gene_association.reactome`](https://reactome.org/download/current/gene_association.reactome)  
  - Chemical-Pathway relations: [`ChEBI2Reactome_All_Levels.txt`](https://reactome.org/download/current/ChEBI2Reactome_All_Levels.txt)   

- Generated Data:  
  - Protein-Complex Relations: [`REACTOME_PROTEIN_COMPLEX.txt`](https://www.dropbox.com/s/7meu0cdz1mrnsz7/REACTOME_PROTEIN_COMPLEX.txt?dl=0)  
  - Complex-Complex Relations: [`REACTOME_COMPLEX_COMPLEX.txt`](https://www.dropbox.com/s/sojaq8u3hwfw4jz/REACTOME_COMPLEX_COMPLEX.txt?dl=0)  
  - Chemical-Complex Relations: [`REACTOME_CHEMICAL_COMPLEX.txt`](https://www.dropbox.com/s/qoetjt0vfy6qb3y/REACTOME_CHEMICAL_COMPLEX.txt?dl=0)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

<br>

<img align="right" width="200" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771659-220a7300-1d2f-11ea-9fcf-8862b60d22d6.png">

## STRING Database  
           
**Release:** `v11.0`  
**Homepage:** **[`string-db.org`](https://string-db.org/)**      
**Citation:**   
> Szklarczyk D, Gable AL, Lyon D, Junge A, Wyder S, Huerta-Cepas J, Simonovic M, Doncheva NT, Morris JH, Bork P, Jensen LJ. [STRING v11: protein–protein association networks with increased coverage, supporting functional discovery in genome-wide experimental datasets](https://academic.oup.com/nar/article-abstract/47/D1/D607/5198476). Nucleic Acids Research. 2018;47(D1):D607-13   

**Usage:** This data was used to create human protein-protein interactions in the knowledge graph.    

**Downloaded Data:** [`9606.protein.links.v10.5.txt.gz`](https://stringdb-static.org/download/protein.links.v11.0/9606.protein.links.v11.0.txt.gz)  

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    
 
<br>

<img align="right" width="190" alt="Screen Shot 2019-12-12 at 21 59 22" src="https://user-images.githubusercontent.com/8030363/70771698-3ea6ab00-1d2f-11ea-932f-d0ee223388fa.png">

## Uniprot Knowledgebase 
            
**Release:** `2019-09-01`  
**Homepage:** **[`https://www.uniprot.org/`](https://www.uniprot.org/)**         
**Citation:**   
> UniProt Consortium. [UniProt: a worldwide hub of protein knowledge](https://academic.oup.com/nar/article-abstract/47/D1/D506/5160987). Nucleic acids research. 2018;47(D1):D506-15  

**Usage:** To obtain relationships between the following identifier types:    
- Gene Ensembl IDs ➞ Transcript Ensembl IDs 
- Gene Ensembl IDs ➞ Gene IDs  
- Gene Ensembl IDs ➞ Uniprot Protein Accession   
- Protein Ensembl IDs ➞ Uniprot Protein Accession  

**Files:**  
- Downloaded Data: 
  - ChEBI Cofactor/Catalyst-Protein Relations: [`Cofactor/Catalyst Query Results`](https://www.uniprot.org/uniprot/?query=&fil=organism%3A%22Homo%20sapiens%20(Human)%20%5B9606%5D%22&columns=id%2Centry%20name%2Creviewed%2Cdatabase(PRO)%2Cchebi(Cofactor)%2Cchebi(Catalytic%20activity))   
  - Swiss-Prot Reviewed Uniprot Human Proteome: [`Human Proteome Query Results`](https://www.uniprot.org/uniprot/?query=reviewed%3Ayes%20AND%20proteome%3Aup000005640&columns=id%2Centry%20name%2Creviewed%2Cdatabase(GeneID)%2Cdatabase(PRO)%2Cgenes(PREFERRED)%2Cgenes(ALTERNATIVE)) 
  - Human Protein Identifier Mappings: [`HUMAN_9606_idmapping_selected.tab.gz`](ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/by_organism/HUMAN_9606_idmapping_selected.tab.gz)

- Generated Data:  
  - Protein-Cofactor Relations: [`UNIPROT_PROTEIN_COFACTOR.txt`](https://www.dropbox.com/s/ij9t89botd8nmmj/UNIPROT_PROTEIN_COFACTOR.txt?dl=0) 
  - Protein-Catalyst Relations: [`UNIPROT_PROTEIN_CATALYST.txt`](https://www.dropbox.com/s/pvopvs0iq8x3oq2/UNIPROT_PROTEIN_CATALYST.txt?dl=0)   
  - Protein-Coding Gene-Protein Relations: [`UNIPROT_HUMAN_PROTEOME.txt`](https://www.dropbox.com/s/uafh1gorquczvp9/UNIPROT_HUMAN_PROTEOME.txt?dl=0) 
  - Ensembl Gene-Ensembl Transcript Identifier Mapping: [`ENSEMBL_GENE_ENSEMBL_TRANSCRIPT_MAP.txt`](https://www.dropbox.com/s/8n1isqytlz2z1g6/ENSEMBL_GENE_ENSEMBL_TRANSCRIPT_MAP.txt?dl=0)  
  - Ensembl Gene-Entrez Gene Identifier Mapping: [`ENSEMBL_GENE_ENTREZ_GENE_MAP.txt`](https://www.dropbox.com/s/crghjh2we5v7pws/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt?dl=0)  
  - Ensembl Gene-Uniprot Accession Identifier Mapping: [`ENSEMBL_GENE_UNIPROT_ACCESSION_MAP.txt`](https://www.dropbox.com/s/cue9xgyaquf7hwk/ENSEMBL_GENE_UNIPROT_ACCESSION_MAP.txt?dl=0)   
  - Ensembl Protein-Uniprot Accession Identifier Mapping: [`ENSEMBL_PROTEIN_UNIPROT_ACCESSION_MAP.txt`](https://www.dropbox.com/s/tqmd254jodmonpp/ENSEMBL_PROTEIN_UNIPROT_ACCESSION_MAP.txt?dl=0)            

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources/#release-v200-knowledge-graph-data-sources)    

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