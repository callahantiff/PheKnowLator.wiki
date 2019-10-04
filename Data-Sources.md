# Knowledge Graph Data Sources  

## Releases   
* [v1.0.0](https://github.com/callahantiff/PheKnowLator/wiki/Data-Sources#release-v100)    
* [v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/Data-Sources#release-v200)  

<br>

***  
## Release v1.0.0  
**Full Documentation:** [Release v1.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v1.0.0)  
**Rationale:** The ontologies and data sources used in this release were initially selected because they were used in a recent [knowledge graph](https://github.com/bio-ontology-research-group/walking-rdf-and-owl) constructed by Robert Hoehndorf's lab. We extended this work to include data from the [Comparative Toxicogenomics Database](https://ctdbase.org/) to allow for the incorporation of additional `chemical-entity` relations.
***  

### Gene Ontology     
**Release:** `2018`; [`https://zenodo.org/record/2529950`](https://zenodo.org/record/2529950) **[`download`](http://purl.obolibrary.org/obo/go.owl)**   
**Citations:**   
> Ashburner et al. Gene ontology: tool for the unification of biology. Nat Genet. May 2000;25(1):25-9. [[abstract](https://www.ncbi.nlm.nih.gov/pubmed/10802651)|[full text](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3037419/)]

> The Gene Ontology Consortium. The Gene Ontology Resource: 20 years and still GOing strong. Nucleic Acids Res. Jan 2019;47(D1):D330-D338. [[abstract](https://www.ncbi.nlm.nih.gov/pubmed/30395331)|[full text](https://academic.oup.com/nar/article/47/D1/D330/5160994)]

<br>

### Human Phenotype Ontology    
**Release:** `2018` **[`download`](http://purl.obolibrary.org/obo/hp.owl)**   
**Citation:**  
> Sebastian Köhler, Leigh Carmody, Nicole Vasilevsky, Julius O B Jacobsen, et al. Expansion of the Human Phenotype Ontology (HPO) knowledge base and resources. Nucleic Acids Research. (2018) doi: 10.1093/nar/gky1105   

**Files:**  
- Disease-Phenotype relations: [`ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt)  
- Gene-Phenotype relations: [`ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt)  

<br> 

### Human Disease Ontology    
**Release:** `2018` **[`download`](http://purl.obolibrary.org/obo/doid.owl)**   
**Citation:**  
> Schriml, L. M., Mitraka, E., Munro, J., Tauber, B., Schor, M., Nickle, L., Felix, V., Jeng, L., Bearer, C., Lichenstein, R., Bisordi, K., Campion, N., Hyman, B., Kurland, D., Oates, C.P., Kibbey, S., Sreekumar, P., Le, C., Giglio, M. Greene, C. (2018). Human Disease Ontology 2018 update: classification, content and workflow expansion. Nucleic acids research, 47(D1), D955–D962. doi:10.1093/nar/gky1032 [PMID:30407550](https://www.ncbi.nlm.nih.gov/pubmed/30407550)  

<br>

### Comparative Toxicogenomics Database  
**Release:** `2018`    
**Citations:**    
> Curated [chemical–gene interactions|chemical–disease|gene–disease] data were retrieved from the Comparative Toxicogenomics Database (CTD), MDI Biological Laboratory, Salisbury Cove, Maine, and NC State University, Raleigh, North Carolina. World Wide Web (URL: http://ctdbase.org/).  

> Davis AP, Grondin CJ, Johnson RJ, Sciaky D, McMorran R, Wiegers J, Wiegers TC, Mattingly CJ The Comparative Toxicogenomics Database: update 2019. Nucleic Acids Res. 2018 Sep 24.   

**Files:**  
- Chemical-Gene relations: [`CTD_chem_gene_ixns.tsv.gz`](http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz)     
- Chemical-Pathway relations: [`CTD_chem_pathways_enriched.tsv.gz`](http://ctdbase.org/reports/CTD_chem_pathways_enriched.tsv.gz)         
- Chemical-Disease relations: [`CTD_chemicals_diseases.tsv.gz`](http://ctdbase.org/reports/CTD_chemicals_diseases.tsv.gz)      
- Gene-Pathway relations: [`CTD_genes_pathways.tsv.gz`](http://ctdbase.org/reports/CTD_genes_pathways.tsv.gz)  

<br>

### Reactome Pathway Database     
**Release:** `2018`        
> Fabregat A, Jupe S, Matthews L, Sidiropoulos K, Gillespie M, Garapati P, Haw R, Jassal B, Korninger F, May B, Milacic M. The reactome pathway knowledgebase. Nucleic acids research. 2017 Nov 14;46(D1):D649-55.  

**Files:**  
- Pathway-GO relations: [`gene_association.reactome`](https://reactome.org/download/current/gene_association.reactome)  

<br>

### Uniprot Knowledgebase  
**Release:** `2018`    
**Citation**   
> The UniProt Consortium, UniProt: a worldwide hub of protein knowledge, Nucleic Acids Research, Volume 47, Issue D1, 08 January 2019, Pages D506–D515, [https://doi.org/10.1093/nar/gky1049](https://academic.oup.com/nar/article/47/D1/D506/5160987)   

<br>

### STRING Database  
**Release:** `2018`       
**Citation:**   
> Szklarczyk D, Franceschini A, Wyder S, Forslund K, Heller D, Huerta-Cepas J, Simonovic M, Roth A, Santos A, Tsafou KP, Kuhn M, Bork P, Jensen LJ, von Mering C.
> STRING v10: protein-protein interaction networks, integrated over the tree of life.
> Nucleic Acids Res. 2015 Jan; 43:D447-52.[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/25352553).   

**Files:**  
- Gene-Gene relations: [`9606.protein.links.v10.5.txt.gz`](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz)  
- String-Entrez relations: [`entrez_mappings/entrez_gene_id.vs.string.v10.28042015.tsv`](https://string-db.org/mapping_files/entrez_mappings/entrez_gene_id.vs.string.v10.28042015.tsv)  
 
<br>
 

***  
***  

<br>  

## Release v2.0.0  
**Full Documentation:** [Release v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)  
**Rationale:** The data sources utilized in this release include many of the sources used in the initial release, as well as some new data made available by the [Comparative Toxicogenomics Database](https://ctdbase.org/). The focus of this knowledge graph was also extended to include additional ontologies for the goal of being able to derive meaningful mappings between clinical codes and biological concepts. 
***  

### Gene Ontology     
**Release:** `2019-09-01`; [`https://zenodo.org/record/2529950`](https://zenodo.org/record/2529950) **[`download`](http://purl.obolibrary.org/obo/go.owl)**   
**Citations:**   
> Ashburner et al. Gene ontology: tool for the unification of biology. Nat Genet. May 2000;25(1):25-9. [[abstract](https://www.ncbi.nlm.nih.gov/pubmed/10802651)|[full text](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3037419/)]

> The Gene Ontology Consortium. The Gene Ontology Resource: 20 years and still GOing strong. Nucleic Acids Res. Jan 2019;47(D1):D330-D338. [[abstract](https://www.ncbi.nlm.nih.gov/pubmed/30395331)|[full text](https://academic.oup.com/nar/article/47/D1/D330/5160994)]

<br>

### Human Phenotype Ontology    
**Release:** `2019-06-16` **[`download`](http://purl.obolibrary.org/obo/hp.owl)**   
**Citation:**  
> Sebastian Köhler, Leigh Carmody, Nicole Vasilevsky, Julius O B Jacobsen, et al. Expansion of the Human Phenotype Ontology (HPO) knowledge base and resources. Nucleic Acids Research. (2018) doi: 10.1093/nar/gky1105   

**Files:**  
- Disease-Phenotype relations: [`ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_diseases_to_genes_to_phenotypes.txt)  
- Gene-Phenotype relations: [`ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt`](http://compbio.charite.de/jenkins/job/hpo.annotations.monthly/lastSuccessfulBuild/artifact/annotation/ALL_SOURCES_ALL_FREQUENCIES_genes_to_phenotype.txt)  

<br>

### Human Disease Ontology    
**Release:** `2019-08-22` **[`download`](http://purl.obolibrary.org/obo/doid.owl)**   
**Citation:**  
> Schriml, L. M., Mitraka, E., Munro, J., Tauber, B., Schor, M., Nickle, L., Felix, V., Jeng, L., Bearer, C., Lichenstein, R., Bisordi, K., Campion, N., Hyman, B., Kurland, D., Oates, C.P., Kibbey, S., Sreekumar, P., Le, C., Giglio, M. Greene, C. (2018). Human Disease Ontology 2018 update: classification, content and workflow expansion. Nucleic acids research, 47(D1), D955–D962. doi:10.1093/nar/gky1032 [PMID:30407550](https://www.ncbi.nlm.nih.gov/pubmed/30407550)  

<br>

### ChEBI Ontology - Lite  
**Release:** `2019-08-31` **[`download`](ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl)**   
**Citations:**  
> Hastings J, Owen G, Dekker A, Ennis M, Kale N, Muthukrishnan V, Turner S, Swainston N, Mendes P, Steinbeck C. (2016). ChEBI in 2016: Improved services and an expanding collection of metabolites. [Nucleic Acids Res](http://europepmc.org/abstract/MED/26467479)    

<br>

### Vaccine Ontology    
**Release:** `2019-08-19` **[`download`](ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl)**   
**Citations:**  
> He Y, Racz R, Sayers S, Lin Y, Todd T, Hur J, Li X, Patel M, Zhao B, Chung M, Ostrow J, Sylora A, Dungarani P, Ulysse G, Kochhar K, Vidri B, Strait K, Jourdian GW, Xiang Z. Updates on the web-based VIOLIN vaccine database and analysis system. Nucleic Acids Research. 2014. 42 (D1): D1124-D1132. doi: 10.1093/nar/gkt1133. [PubMed PMID: 24259431](http://www.ncbi.nlm.nih.gov/pubmed/24259431)  

> Xiang Z, Todd T, Ku KP, Kovacic BL, Larson CB, Chen F, Hodges AP, Tian Y, Olenzek EA, Zhao B, Colby LA, Rush HG, Gilsdorf JR, Jourdian GW, He Y. VIOLIN: Vaccine Investigation and Online Information Network. Nucleic Acids Res. 2008 Jan;36(Database issue):D923-8. [PubMed: PMID: 1802504](http://www.ncbi.nlm.nih.gov/pubmed/18025042)    

<br> 

### Comparative Toxicogenomics Database  
**Release:** `2019-08-30`    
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

### Reactome Pathway Database     
**Release:** `2019`        
> Fabregat A, Jupe S, Matthews L, Sidiropoulos K, Gillespie M, Garapati P, Haw R, Jassal B, Korninger F, May B, Milacic M. The reactome pathway knowledgebase. Nucleic acids research. 2017 Nov 14;46(D1):D649-55.  

**Files:**  
- Chemical-Pathway relations: [`ChEBI2Reactome_All_Levels.txt`](https://reactome.org/download/current/ChEBI2Reactome_All_Levels.txt)   
- Pathway-Disease relations: [`Reactome2OMIM.txt`](https://reactome.org/download/current/Reactome2OMIM.txt)  
- Pathway-GO relations: [`gene_association.reactome`](https://reactome.org/download/current/gene_association.reactome)  

<br>

### Uniprot Knowledgebase  
**Release:** `2019-09-01`    
**Citation**   
> The UniProt Consortium, UniProt: a worldwide hub of protein knowledge, Nucleic Acids Research, Volume 47, Issue D1, 08 January 2019, Pages D506–D515, [https://doi.org/10.1093/nar/gky1049](https://academic.oup.com/nar/article/47/D1/D506/5160987)   

<br>

### AmiGO2   
**Release:** `2019-07-02`; [`https://doi.org/10.5281/zenodo.3267438`](https://doi.org/10.5281/zenodo.3267438)    
**Citation**   
> AmiGO: Carbon S, Ireland A, Mungall CJ, Shu S, Marshall B, Lewis S, AmiGO Hub, Web Presence Working Group. AmiGO: online access to ontology and annotation data. Bioinformatics. Jan 2009;25(2):288-289.
> (e.g. “2019-07-02” and “[doi:10.5281/zenodo.2529950](https://zenodo.org/record/2529950)”)  

**Files:**  
- GO Type relations: [AmiGO2 Gaf Browser](http://geneontology.org/docs/ontology-documentation/)  

<br>

### STRING Database  
**Release:** `v10.5`       
**Citation:**   
> Szklarczyk D, Franceschini A, Wyder S, Forslund K, Heller D, Huerta-Cepas J, Simonovic M, Roth A, Santos A, Tsafou KP, Kuhn M, Bork P, Jensen LJ, von Mering C.
> STRING v10: protein-protein interaction networks, integrated over the tree of life.
> Nucleic Acids Res. 2015 Jan; 43:D447-52.[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/25352553).   

**Files:**  
- Gene-Gene relations: [`9606.protein.links.v10.5.txt.gz`](https://stringdb-static.org/download/protein.links.v10.5/9606.protein.links.v10.5.txt.gz)  
- String-Entrez relations: [`entrez_gene_id.vs.string.v10.28042015.tsv`](https://string-db.org/mapping_files/entrez_mappings/entrez_gene_id.vs.string.v10.28042015.tsv)  
 
<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Data-Sources#releases)    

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