<img src="https://user-images.githubusercontent.com/8030363/106307643-d3fb4c00-621c-11eb-9c22-c2b7329db4a8.png" style="vertical-align:middle">

***    

## PKT Human Disease Knowledge Graph Benchmark Builds  
### Build Date: `October 18, 2021`

>Please note that all resources linked below redirect to a publicly Google Cloud Storage bucket where all data are publicly accessible. Routing users from this wiki page is perfectly safe and allows us to avoid requiring users to have a Google account and login to download data. If you have any questions or concerns, please email the project maintainer at [callahantiff@gmail.com](callahantiff@gmail.com).

For additional information on the builds and the file structure shown below, please see the following [README](https://github.com/callahantiff/PheKnowLator/tree/master/builds#readme).

<br>

## Required Input Documents  
- [resource_info.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/resource_info.txt)  
- [edge_source_list.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/edge_source_list.txt)  
- [ontology_source_list.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ontology_source_list.txt)

<br>

## Data  
---
**Logs:** [pkt_builder_phases12_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/pkt_builder_phases12_log.log)   

* [Original Data](#original-data)  
* [Processed Data](#processed-data)  
---  

### Original Data  
---  
| Metadata Files |
| -- | 
|[downloaded_build_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/downloaded_build_metadata.txt)|   

| Files |
| -- |
| [9606.protein.links.v11.0.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/9606.protein.links.v11.0.txt) |   
| [COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt) |   
| [CTD_chem_gene_ixns.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/CTD_chem_gene_ixns.tsv) |   
| [CTD_chem_go_enriched.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/CTD_chem_go_enriched.tsv) |   
| [CTD_chemicals_diseases.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/CTD_chemicals_diseases.tsv) |   
| [CTD_genes_pathways.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/CTD_genes_pathways.tsv) |   
| [ChEBI2Reactome_All_Levels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/ChEBI2Reactome_All_Levels.txt) |   
| [GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct) |   
| [Homo_sapiens.GRCh38.102.entrez.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/Homo_sapiens.GRCh38.102.entrez.tsv) |   
| [Homo_sapiens.GRCh38.102.gtf](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/Homo_sapiens.GRCh38.102.gtf) |   
| [Homo_sapiens.GRCh38.102.uniprot.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/Homo_sapiens.GRCh38.102.uniprot.tsv) |   
| [Homo_sapiens.gene_info](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/Homo_sapiens.gene_info) |   
| [ReactomePathways.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/ReactomePathways.txt) |   
| [UniProt2Reactome_All_Levels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/UniProt2Reactome_All_Levels.txt) |   
| [chebi_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/chebi_with_imports.owl) |   
| [clo_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/clo_with_imports.owl) |   
| [compath_canonical_pathway_mappings.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/compath_canonical_pathway_mappings.txt) |   
| [curated_gene_disease_associations.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/curated_gene_disease_associations.tsv) |   
| [disease_mappings.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/disease_mappings.tsv) |      
| [ext_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/ext_with_imports.owl) |   
| [gene_association.reactome](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/gene_association.reactome) |   
| [genomic_sequence_ontology_mappings.xlsx](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/genomic_sequence_ontology_mappings.xlsx) |   
| [genomic_typing_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/genomic_typing_dict.pkl) |   
| [go_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/go_with_imports.owl) |   
| [goa_human.gaf](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/goa_human.gaf) |   
| [hgnc_complete_set.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/hgnc_complete_set.txt) |   
| [hp_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/hp_with_imports.owl) |   
| [human_pro_classes.html](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/human_pro_classes.html) |   
| [kegg_reactome.csv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/kegg_reactome.csv) |   
| [mesh2021.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/mesh2021.nt) |   
| [mondo_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/mondo_with_imports.owl) |   
| [names.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/names.tsv) |   
| [phenotype.hpoa](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/phenotype.hpoa) |   
| [pr_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/pr_with_imports.owl) |   
| [promapping.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/promapping.txt) |   
| [proteinatlas_search.tsv](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/proteinatlas_search.tsv) |   
| [pw_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/pw_with_imports.owl) |   
| [ro_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/ro_with_imports.owl) |   
| [so_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/so_with_imports.owl) |   
| [uniprot-cofactor-catalyst.tab](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/uniprot-cofactor-catalyst.tab) |   
| [uniprot_identifier_mapping.tab](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/uniprot_identifier_mapping.tab) |   
| [variant_summary.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/variant_summary.txt) |   
| [vo_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/vo_with_imports.owl) |   
| [zooma_tissue_cell_mapping_04JAN2020.xlsx](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/original_data/zooma_tissue_cell_mapping_04JAN2020.xlsx) |  
    

<br>

### Processed Data  
--- 
| Metadata Files |
| -- | 
| [ontology_cleaning_report.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ontology_cleaning_report.txt) |  
| [preprocessed_build_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/preprocessed_build_metadata.txt) |  

| Files |
| -- | 
| [CLINVAR_VARIANT_GENE_DISEASE_PHENOTYPE_EDGES.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/CLINVAR_VARIANT_GENE_DISEASE_PHENOTYPE_EDGES.txt) |  
| [DISEASE_MONDO_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/DISEASE_MONDO_MAP.txt) |  
| [ENSEMBL_GENE_ENTREZ_GENE_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt) |  
| [ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt) |  
| [ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt) |  
| [ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt) |  
| [GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt) |  
| [HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/PA_GTEX_RNA_GENE_PROTEIN_EDGES.txt) |  
| [HPA_GTEx_TISSUE_CELL_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/HPA_GTEx_TISSUE_CELL_MAP.txt) |  
| [HPA_tissues.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/processed_data/HPA_tissues.txt) |  
| [INVERSE_RELATIONS.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/INVERSE_RELATIONS.txt) |  
| [MESH_CHEBI_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/MESH_CHEBI_MAP.txt) |  
| [Merged_gene_rna_protein_identifiers.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/Merged_gene_rna_protein_identifiers.pkl) |  
| [PHENOTYPE_HPO_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/processed_data/PHENOTYPE_HPO_MAP.txt) |  
| [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/PheKnowLator_MergedOntologies.owl) |  
| [REACTOME_PW_GO_MAPPINGS.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/REACTOME_PW_GO_MAPPINGS.txt) |  
| [RELATIONS_LABELS.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/RELATIONS_LABELS.txt) |  
| [SO_GENE_TRANSCRIPT_VARIANT_TYPE_MAPPING.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/SO_GENE_TRANSCRIPT_VARIANT_TYPE_MAPPING.txt) |  
| [STRING_PRO_ONTOLOGY_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/STRING_PRO_ONTOLOGY_MAP.txt) |  
| [UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt) |  
| [UNIPROT_PROTEIN_CATALYST.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/UNIPROT_PROTEIN_CATALYST.txt) |  
| [UNIPROT_PROTEIN_COFACTOR.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/UNIPROT_PROTEIN_COFACTOR.txt) |  
| [chebi_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/chebi_with_imports.owl) |  
| [clo_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/clo_with_imports.owl) |  
| [ensembl_identifier_data_cleaned.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ensembl_identifier_data_cleaned.txt) |  
| [ext_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ext_with_imports.owl) |  
| [go_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/go_with_imports.owl) |  
| [hp_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/hp_with_imports.owl) |  
| [human_pro.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/human_pro.owl) |  
| [mondo_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/mondo_with_imports.owl) |  
| [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/node_metadata_dict.pkl) |  
| [pr_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/pr_with_imports.owl) |  
| [pw_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/pw_with_imports.owl) |  
| [ro_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/ro_with_imports.owl) |  
| [so_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/so_with_imports.owl) |  
| [subclass_construction_map.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/subclass_construction_map.pkl) |  
| [vo_with_imports.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/data/processed_data/vo_with_imports.owl) |  

<br>

--- 
--- 

## Knowledge Graphs 
---  
* [Instance Builds](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#instance-builds)  
  - [Standard Relations](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#standard-relations)   
    - [OWL](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl)  
    - [OWL-NETS](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-nets)  
  - [Inverse Relations](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#inverse-relations)   
    - [OWL](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-1)  
    - [OWL-NETS](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-nets-1)  
* [Subclass Builds](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#subclass-builds)  
  - [Standard Relations](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#standard-relations-1)   
    - [OWL](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-2)  
    - [OWL-NETS](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-nets-2)  
  - [Inverse Relations](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#inverse-relations-1)   
    - [OWL](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-3)  
    - [OWL-NETS](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021#owl-nets-3)  
---  

<br>

### Instance Builds  
---  
#### Standard Relations  
#### *OWL*    
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/pkt_build_log.log)     
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/subclass_map_log.json)  

*Metadata:*  
- [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/ontology_source_metadata.txt)  

*Files:*  
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/Master_Edge_List_Dict.json)   
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_MergedOntologies.owl)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL.nt)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_AnnotationsOnly.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_AnnotationsOnly.nt)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_LogicOnly.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_LogicOnly.nt)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_NodeLabels.txt)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Identifiers.txt)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Integer_Identifier_Map.json)   
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Integers.txt)    
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owl/node_metadata_dict.pkl)   

#### *OWL-NETS*  
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/pkt_build_log.log)  
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/subclass_map_log.json)  

*Metadata:*  
- [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/ontology_source_metadata.txt)  

*Files:*     
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS.nt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_decoding_dict.pkl)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified.nt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_decoding_dict.pkl)  
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/relations_only/owlnets/node_metadata_dict.pkl)  


#### Inverse Relations   
#### *OWL*   
*Logs:*  
- [pkt_build_log.log](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/pkt_build_log.log)  

*Metadata:*  
- [edge_source_metadata.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/ontology_source_metadata.txt)  

*Files:*   
- [Master_Edge_List_Dict.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL.nt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL.nt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_AnnotationsOnly.nt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_AnnotationsOnly.nt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_LogicOnly.nt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_LogicOnly.nt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_NodeLabels.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Identifiers.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Integer_Identifier_Map.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Integers.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Integers.txt)  
- [node_metadata_dict.pkl](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/node_metadata_dict.pkl)  
- [subclass_map_log.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owl/subclass_map_log.json)  

#### *OWL-NETS*  
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/pkt_build_log.log)  

*Metadata:*  
- [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/ontology_source_metadata.txt)  

*Files:*  
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS.nt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_decoding_dict.pkl)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified.nt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_decoding_dict.pkl)  
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/node_metadata_dict.pkl)  
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/subclass_map_log.json)  
 
<br>

### Subclass Builds  
---   
#### Standard Relations  
#### *OWL*   
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/pkt_build_log.log) 

*Metadata:*  
- [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/ontology_source_metadata.txt)  

*Files:*  
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL.nt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_AnnotationsOnly.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_AnnotationsOnly.nt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_LogicOnly.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_LogicOnly.nt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Integers.txt)  
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/node_metadata_dict.pkl)  
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owl/subclass_map_log.json)  

#### *OWL-NETS*  
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/pkt_build_log.log) 

*Metadata:*  
- [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/edge_source_metadata.txt) 
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/ontology_source_metadata.txt)  

*Files:*  
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS.nt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_decoding_dict.pkl)
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified.nt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_decoding_dict.pkl)  
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/node_metadata_dict.pkl)  
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/relations_only/owlnets/subclass_map_log.json)  

#### Inverse Relations  
#### *OWL*  
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/pkt_build_log.log)  

*Metadata:*  
- [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/ontology_source_metadata.txt)  

*Files:*  
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL.nt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_AnnotationsOnly.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_AnnotationsOnly.nt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_LogicOnly.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_LogicOnly.nt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Integers.txt)  
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/node_metadata_dict.pkl)  
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owl/subclass_map_log.json)  

#### *OWL-NETS*  
*Logs:*  
- [pkt_build_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/pkt_build_log.log)  

*Metadata:*  
 - [edge_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/edge_source_metadata.txt)  
- [ontology_source_metadata.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/ontology_source_metadata.txt)  

*Files:*  
- [Master_Edge_List_Dict.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/Master_Edge_List_Dict.json)  
- [PheKnowLator_MergedOntologies.owl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_MergedOntologies.owl)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS.nt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt)  
- [PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl)  
- [node_metadata_dict.pkl](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/node_metadata_dict.pkl)  
- [subclass_map_log.json](https://storage.googleapis.com/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/subclass_map_log.json)  

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Archived-Builds)    

***




Master_Edge_List_Dict.json |   |  
-- | -- | --
  | PheKnowLator_MergedOntologies.owl |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS.nt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt |   |  
  | PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl |   |  
  | edge_source_metadata.txt |   |  
  | node_metadata_dict.pkl |   |  
  | ontology_source_metadata.txt |   |  
  | pkt_build_log.log |   |  
  | pkt_builder_phases12_log.log |   |  
  | subclass_map_log.json

[Master_Edge_List_Dict.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/Master_Edge_List_Dict.json?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_MergedOntologies.owl](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_MergedOntologies.owl?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS.nt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS.nt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[edge_source_metadata.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/edge_source_metadata.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[node_metadata_dict.pkl](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/node_metadata_dict.pkl?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[ontology_source_metadata.txt](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/ontology_source_metadata.txt?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[pkt_build_log.log](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/pkt_build_log.log?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[pkt_builder_phases12_log.log](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/pkt_builder_phases12_log.log?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)
[subclass_map_log.json](https://console.cloud.google.com/storage/browser/_details/pheknowlator/archived_builds/release_v3.0.2/build_18OCT2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/subclass_map_log.json?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)