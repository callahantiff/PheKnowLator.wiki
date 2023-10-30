<img src="https://user-images.githubusercontent.com/8030363/106307643-d3fb4c00-621c-11eb-9c22-c2b7329db4a8.png" style="vertical-align:middle">

***    

## PKT Human Disease Knowledge Graph Benchmark Builds (`v2.1.0`)    
### Build Date: `September 01, 2021`

**Resources:**  
* Associated GitHub Release: https://github.com/callahantiff/PheKnowLator/releases/tag/v2.1.1    
* PyPI Release: https://pypi.org/manage/project/pkt-kg/release/2.1.0/
* DockerHub Build: https://hub.docker.com/repository/docker/callahantiff/pheknowlator

<br>

**KG Benchmark Builds can also be obtained from Zenodo:**  
- Class Builds  
  - Standard Relations  
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184090    
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184088      
  - Inverse Relations  
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184086      
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184084      
- Instance  
  - Standard Relations   
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184082      
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184080      
  - Inverse Relations  
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184078      
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184076     

<br>


📚 For additional information on the builds please see the following [README](https://github.com/callahantiff/PheKnowLator/tree/master/builds#readme)  
🗂 For additional information on the KG file types please see the following [Wiki page](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction#table-knowledge-graph-build-output)

<br>

## Required Input Documents  
- [resource_info.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/resource_info.txt)  
- [edge_source_list.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/edge_source_list.txt)  
- [ontology_source_list.txt](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ontology_source_list.txt)

<br>

## Data  
---
**Logs:** [pkt_builder_phases12_log.log](https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/pkt_builder_phases12_log.log)   

<table>
<tr>
  <th colspan="1" align="center">Original Data</th>
  <th colspan="1" align="center">Processed Data</th>
</tr> 
<tr>
  <td colspan="2" align="center"><i>Metadata</i></td> 
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/downloaded_build_metadata.txt">downloaded_build_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/preprocessed_build_metadata.txt">preprocessed_build_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ontology_cleaning_report.txt">ontology_cleaning_report.txt</a>
  </td>
</tr> 
<tr>
  <td colspan="2" align="center"><i>Files</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/9606.protein.links.v11.0.txt">9606.protein.links.v11.0.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt">COMBINED.DEFAULT_NETWORKS.BP_COMBINING.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/CTD_chem_gene_ixns.tsv">CTD_chem_gene_ixns.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/CTD_chem_go_enriched.tsv">CTD_chem_go_enriched.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/CTD_chemicals_diseases.tsv">CTD_chemicals_diseases.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/CTD_genes_pathways.tsv">CTD_genes_pathways.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/ChEBI2Reactome_All_Levels.txt">ChEBI2Reactome_All_Levels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct">GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/Homo_sapiens.GRCh38.102.entrez.tsv">Homo_sapiens.GRCh38.102.entrez.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/Homo_sapiens.GRCh38.102.gtf">Homo_sapiens.GRCh38.102.gtf</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/Homo_sapiens.GRCh38.102.uniprot.tsv">Homo_sapiens.GRCh38.102.uniprot.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/Homo_sapiens.gene_info">Homo_sapiens.gene_info</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/ReactomePathways.txt">ReactomePathways.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/UniProt2Reactome_All_Levels.txt">UniProt2Reactome_All_Levels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/chebi_with_imports.owl">chebi_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/clo_with_imports.owl">clo_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/compath_canonical_pathway_mappings.txt">compath_canonical_pathway_mappings.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/curated_gene_disease_associations.tsv">curated_gene_disease_associations.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/disease_mappings.tsv">disease_mappings.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/ext_with_imports.owl">ext_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/gene_association.reactome">gene_association.reactome</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/genomic_sequence_ontology_mappings.xlsx">genomic_sequence_ontology_mappings.xlsx</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/genomic_typing_dict.pkl">genomic_typing_dict.pkl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/go_with_imports.owl">go_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/goa_human.gaf">goa_human.gaf</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/hgnc_complete_set.txt">hgnc_complete_set.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/hp_with_imports.owl">hp_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/human_pro_classes.html">human_pro_classes.html</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/kegg_reactome.csv">kegg_reactome.csv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/mesh2021.nt">mesh2021.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/mondo_with_imports.owl">mondo_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/names.tsv">names.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/phenotype.hpoa">phenotype.hpoa</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/pr_with_imports.owl">pr_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/promapping.txt">promapping.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/proteinatlas_search.tsv">proteinatlas_search.tsv</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/pw_with_imports.owl">pw_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/ro_with_imports.owl">ro_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/so_with_imports.owl">so_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/uniprot-cofactor-catalyst.tab">uniprot-cofactor-catalyst.tab</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/uniprot_identifier_mapping.tab">uniprot_identifier_mapping.tab</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/variant_summary.txt">variant_summary.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/vo_with_imports.owl">vo_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/original_data/zooma_tissue_cell_mapping_04JAN2020.xlsx">zooma_tissue_cell_mapping_04JAN2020.xlsx</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/CLINVAR_VARIANT_GENE_DISEASE_PHENOTYPE_EDGES.txt">CLINVAR_VARIANT_GENE_DISEASE_PHENOTYPE_EDGES.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/DISEASE_MONDO_MAP.txt">DISEASE_MONDO_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ENSEMBL_GENE_ENTREZ_GENE_MAP.txt">ENSEMBL_GENE_ENTREZ_GENE_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt">ENSEMBL_TRANSCRIPT_PROTEIN_ONTOLOGY_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt">ENTREZ_GENE_ENSEMBL_TRANSCRIPT_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt">ENTREZ_GENE_PRO_ONTOLOGY_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt">GENE_SYMBOL_ENSEMBL_TRANSCRIPT_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt">HPA_GTEX_RNA_GENE_PROTEIN_EDGES.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/HPA_GTEx_TISSUE_CELL_MAP.txt">HPA_GTEx_TISSUE_CELL_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/HPA_tissues.txt">HPA_tissues.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/INVERSE_RELATIONS.txt">INVERSE_RELATIONS.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/MESH_CHEBI_MAP.txt">MESH_CHEBI_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/Merged_gene_rna_protein_identifiers.pkl">Merged_gene_rna_protein_identifiers.pkl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/PHENOTYPE_HPO_MAP.txt">PHENOTYPE_HPO_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/REACTOME_PW_GO_MAPPINGS.txt">REACTOME_PW_GO_MAPPINGS.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/RELATIONS_LABELS.txt">RELATIONS_LABELS.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/SO_GENE_TRANSCRIPT_VARIANT_TYPE_MAPPING.txt">SO_GENE_TRANSCRIPT_VARIANT_TYPE_MAPPING.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/STRING_PRO_ONTOLOGY_MAP.txt">STRING_PRO_ONTOLOGY_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt">UNIPROT_ACCESSION_PRO_ONTOLOGY_MAP.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/UNIPROT_PROTEIN_CATALYST.txt">UNIPROT_PROTEIN_CATALYST.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/UNIPROT_PROTEIN_COFACTOR.txt">UNIPROT_PROTEIN_COFACTOR.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/chebi_with_imports.owl">chebi_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/clo_with_imports.owl">clo_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ensembl_identifier_data_cleaned.txt">ensembl_identifier_data_cleaned.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ext_with_imports.owl">ext_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/go_with_imports.owl">go_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/hp_with_imports.owl">hp_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/human_pro.owl">human_pro.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/mondo_with_imports.owl">mondo_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/node_metadata_dict.pkl">node_metadata_dict.pkl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/pr_with_imports.owl">pr_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/pw_with_imports.owl">pw_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/ro_with_imports.owl">ro_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/so_with_imports.owl">so_with_imports.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/subclass_construction_map.pkl">subclass_construction_map.pkl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/data/processed_data/vo_with_imports.owl">vo_with_imports.owl</a>
  </td>
</tr> 
</table>

<br>

--- 
--- 

## Knowledge Graphs 
---  

#### 🚨 Scroll to the <u>right</u> 👉 to see all of the available data 🚨

<table>
<tr>
  <th colspan="4" align="center">Instance-based Build</th>
</tr>
<tr>
  <th colspan="2" align="center">Standard Relations</th>
  <th colspan="2" align="center">Inverse Relations</th>
</tr>  
<tr>
  <th colspan="1" align="center">OWL</th>
  <th colspan="1" align="center">OWL-NETS</th>
  <th colspan="1" align="center">OWL</th>
  <th colspan="1" align="center">OWL-NETS</th>
</tr>  
<tr>
  <td colspan="4" align="center"><i>Logs</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/subclass_map_log.json"> subclass_map_log.json</a>
  </td>
  <td>
        <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/subclass_map_log.json"> subclass_map_log.json</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/subclass_map_log.json">subclass_map_log.json</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/subclass_map_log.json">subclass_map_log.json</a>
  </td>
</tr> 
<tr>
  <td colspan="4" align="center"><i>Metadata</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
</tr> 
<tr>
  <td colspan="4" align="center"><i>Data Files</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL.nt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL.nt</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_AnnotationsOnly.nt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_AnnotationsOnly.nt</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_LogicOnly.nt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_LogicOnly.nt</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_NodeLabels.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_NodeLabels.txt</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_Triples_Identifiers.txt</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_Triples_Integer_Identifier_Map.json</a><br>   
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_Triples_Integers.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWL_Triples_Integers.txt</a><br>    
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owl/node_metadata_dict.pkl">node_metadata_dict.pkl</a>   
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS.nt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS.nt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_NodeLabels.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_NodeLabels.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_Triples_Identifiers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_Triples_Integers.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_Triples_Integers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_decoding_dict.pkl">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_decoding_dict.pkl</a><br><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified.nt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified.nt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NodeLabels.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NodeLabels.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integers.txt">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_decoding_dict.pkl">PheKnowLator_v2.1.0_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_decoding_dict.pkl</a><br><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/relations_only/owlnets/node_metadata_dict.pkl">node_metadata_dict.pkl</a> 
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL.nt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL.nt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_AnnotationsOnly.nt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_AnnotationsOnly.nt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_LogicOnly.nt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_LogicOnly.nt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_NodeLabels.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_NodeLabels.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_Triples_Identifiers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_Triples_Integer_Identifier_Map.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_Triples_Integers.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWL_Triples_Integers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owl/node_metadata_dict.pkl">node_metadata_dict.pkl</a><br>  
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS.nt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS.nt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_NodeLabels.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_NodeLabels.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_Triples_Identifiers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_Triples_Integers.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_Triples_Integers.txt</a><br>  
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_decoding_dict.pkl">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_decoding_dict.pkl</a><br><br> 
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified.nt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified.nt</a><br> 
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NodeLabels.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integers.txt">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_decoding_dict.pkl">PheKnowLator_v2.1.0_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_decoding_dict.pkl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/instance_builds/inverse_relations/owlnets/node_metadata_dict.pkl">node_metadata_dict.pkl</a><br>
</td>
</tr> 
<tr>
  <th colspan="4" align="center">Class-based Build</th>
</tr>
<tr>
  <th colspan="2" align="center">Standard Relations</th>
  <th colspan="2" align="center">Inverse Relations</th>
</tr>  
<tr>
  <th colspan="1" align="center">OWL</th>
  <th colspan="1" align="center">OWL-NETS</th>
  <th colspan="1" align="center">OWL</th>
  <th colspan="1" align="center">OWL-NETS</th>
</tr>  
<tr>
  <td colspan="4" align="center"><i>Logs</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/subclass_map_log.json"> subclass_map_log.json</a>
  </td>
  <td>
        <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/subclass_map_log.json"> subclass_map_log.json</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/subclass_map_log.json">subclass_map_log.json</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/pkt_build_log.log">pkt_build_log.log</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/subclass_map_log.json">subclass_map_log.json</a>
  </td>
</tr> 
<tr>
  <td colspan="4" align="center"><i>Metadata</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/edge_source_metadata.txt">edge_source_metadata.txt</a><br>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/ontology_source_metadata.txt">ontology_source_metadata.txt</a>
  </td>
</tr> 
<tr>
  <td colspan="4" align="center"><i>Data Files</i></td> 
</tr>  
<tr>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL.nt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_AnnotationsOnly.nt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_AnnotationsOnly.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_LogicOnly.nt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_LogicOnly.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_NodeLabels.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_Triples_Integers.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWL_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owl/node_metadata_dict.pkl">node_metadata_dict.pkl</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS.nt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_NodeLabels.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_Triples_Integers.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_decoding_dict.pkl">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_decoding_dict.pkl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified.nt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NodeLabels.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integers.txt">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_decoding_dict.pkl">PheKnowLator_v2.1.0_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_decoding_dict.pkl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/relations_only/owlnets/node_metadata_dict.pkl">node_metadata_dict.pkl</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL.nt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_AnnotationsOnly.nt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_AnnotationsOnly.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_LogicOnly.nt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_LogicOnly.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_NodeLabels.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_Triples_Integers.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWL_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owl/node_metadata_dict.pkl">node_metadata_dict.pkl</a>
  </td>
  <td>
    <a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/Master_Edge_List_Dict.json">Master_Edge_List_Dict.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_MergedOntologies.owl">PheKnowLator_MergedOntologies.owl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS.nt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt</a><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl">PheKnowLator_v2.1.0_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl</a><br><br>
<a href="https://storage.googleapis.com/pheknowlator/archived_builds/release_v2.1.0/build_01SEP2021/knowledge_graphs/subclass_builds/inverse_relations/owlnets/node_metadata_dict.pkl">node_metadata_dict.pkl</a>
  </td>
</tr> 
</table>


<br>

## Important Build Updates  
We provide several different types of output, each of which is described briefly below. Please note that in order to create the logic (`XXXX_OWL_LogicOnly.nt`) and annotation (`XXXX_OWL_AnnotationsOnly.nt`) subsets of each graph and be able to combine them (`XXXX_OWL.nt`) we have added a namespace to all `BNode` or anonymous nodes. More specifically, there are two kinds of `pkt` namespaces you will find within these files:  
  1. `https://github.com/callahantiff/PheKnowLator/pkt/`. This namespace is used for all non-ontology data defined `owl:Class` and `owl:NamedIndividual` objects that are added in order to integrate non-ontological entities (see [here](https://github.com/callahantiff/PheKnowLator/tree/master/resources/construction_approach) for more information).     
  2. `https://github.com/callahantiff/PheKnowLator/pkt/bnode/`. This namespace is used for all existing `BNode` or anonymous nodes and is applied to these types of entities prior to subsetting an input graph.  

To remove the second type of namespacing from `BNode` that are part of the original ontologies used in each build, you can run the code shown below:

``` python

from pkt.utils import removes_namespace_from_bnodes

# remove bnode namespaces
updated_graph = removes_namespace_from_bnodes(org_graph) 

```

Please also note that for all builds prior to `v3.0.2`, there are `2,008` nodes in the `NodeLabels.txt` files that contain foreign characters. While there is now code in place to prevent this error from happening in the future, there is also a solution to account for the prior builds. The (`bad_node_patch.json`) file contains a dictionary where the outer keys are the `entity_uri` and the outer values are another dictionary where the inner keys are `label` and `description/definition` and the inner values for these inner keys are the updated strings without foreign characters. An example of this dictionary is shown below:

```python
key = '<http://purl.obolibrary.org/obo/UBERON_0000468>'

print(bad_node_patch[key])
>>> {'label': 'multicellular organism', 'description/definition': 'Anatomical structure that is an individual member of a species and consists of more than one cell.'}
```

The code to identify the nodes with erroneous foreign characters is shown below:

```python
import re
import pandas as pd

# link to downloaded `NodeLabels.txt` file
input_file = `'NodeLabels.txt'`

# load data as Pandas DataFrame
nodedf = pd.read_csv(input_file, sep='\t', header=0)

# identify bad nodes and filter DataFrame so it only contains these rows
nodedf['bad'] = nodedf['label'].apply(lambda x: re.search("[\u4e00-\u9FFF]", x) if not pd.isna(x) else None)
nodedf_bad_nodes = nodedf[~pd.isna(nodedf['bad'])].drop_duplicates()
```  

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Archived-Builds)    

***