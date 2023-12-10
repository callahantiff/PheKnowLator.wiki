<img src="https://user-images.githubusercontent.com/8030363/106307643-d3fb4c00-621c-11eb-9c22-c2b7329db4a8.png" style="vertical-align:middle">

***    

## PKT Human Disease Knowledge Graph Benchmark Builds (`v3.0.2`)    
### Build Date: `November 01, 2021`

###  

The Human Disease Mechanism KG benchmarks were originally built and stored using Google Cloud Platform (GCP) resources (for details and a complete description of this process, see [here](https://github.com/callahantiff/PheKnowLator/tree/master/builds#readme)). As of late 2023, we have moved the KG builds to Zenodo. While the original GCP resources contained all associated files (i.e., all data used and processed to create the KGs), due to the file size upload limits associated with each archive, we have limited the archived data to KGs output, associated metadata, and log files. The list of resources used to build each KG, including their URLs, and date of download, can all be found in the associated logs. Details on how to access these files are provided below.

<br>

**Resources**    
* Software Release: [GitHub](https://github.com/callahantiff/PheKnowLator/releases/tag/v3.0.2), [PyPI](https://pypi.org/manage/project/pkt-kg/release/3.0.2/), [Zenodo](https://doi.org/10.5281/zenodo.5568827)  
* DockerHub Build: https://hub.docker.com/repository/docker/callahantiff/pheknowlator  
* Build Data Sources: https://github.com/callahantiff/PheKnowLator/wiki/v3-Data-Sources   

<br>

**KG Benchmark Builds can also be obtained from Zenodo** 
- Class Builds  
  - Standard Relations  
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184205    
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184208      
  - Inverse Relations  
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184210      
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184212      
- Instance  
  - Standard Relations   
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184216      
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184218      
  - Inverse Relations  
    - OWL: https://zenodo.org/doi/10.5281/zenodo.8184220      
    - OWLNETS: https://zenodo.org/doi/10.5281/zenodo.8184222     

<br>

## Build Data 
---

🗂 For additional information on the KG file types please see the following [Wiki page](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction#table-knowledge-graph-build-output), which is also available as a download ([here](https://zenodo.org/records/10065431/files/PheKnowLator_HumanDiseaseKG_Output_FileInformation.xlsx?download=1)). See [`data_to_download.txt`](https://github.com/callahantiff/PheKnowLator/files/13626307/data_to_download.txt) for a complete list of all downloaded build data.   

<br>  

**Required Input Documents**   
See [here](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies) for a detailed descriptions of these resources.  
- `resource_info.txt`  
- `edge_source_list.txt`  
- `ontology_source_list.txt`

<br>

**Required Curated Data**  
Curated data sources are manually created and were designed to support the build. See the [Data_Preparation.ipynb](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb) for a detailed descriptions of these resources.  
- `genomic_sequence_ontology_mappings.xlsx`  
- `genomic_typing_dict.pkl`  
- `zooma_tissue_cell_mapping_04JAN2020.xlsx`  

<br>

**Build Metadata**  
The metadata documentation provides details on each downloaded resource including the URL, date of download, and file size. The resources listed in these documents should align to the similarly names files listed in the **Required Input Documents** section.
* `downloaded_build_metadata.txt`
* `edge_source_metadata.txt`
* `preprocessed_build_metadata.txt`
* `ontology_source_metadata.txt`
* `ontology_cleaning_report.txt`


<br>

**Build Logs**  
The build logs provide detailed information on each step of the build process as well as statistics on the resulting KG builds.
- `pkt_builder_phases12_log.log`  
- `pkt_build_log.log`

<br>

**Knowledge Graph Output**

🚨 *Scroll to the <u>right</u> 👉 to see all of the available data* 🚨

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
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL.nt<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_AnnotationsOnly.nt<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_LogicOnly.nt<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_NodeLabels.txt<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Identifiers.txt<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Integer_Identifier_Map.json<br>   
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWL_Triples_Integers.txt<br>    
  </td>
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS.nt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_NodeLabels.txt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Identifiers.txt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_Triples_Integers.txt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_decoding_dict.pkl<br><br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified.nt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_NodeLabels.txt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_Triples_Integers.txt<br>  
PheKnowLator_v3.0.2_full_instance_relationsOnly_OWLNETS_INSTANCE_purified_decoding_dict.pkl<br><br>  
  </td>
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL.nt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_AnnotationsOnly.nt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_LogicOnly.nt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_NodeLabels.txt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Identifiers.txt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Integer_Identifier_Map.json<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWL_Triples_Integers.txt<br>  
  </td>
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>   
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS.nt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_NodeLabels.txt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Identifiers.txt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_Triples_Integers.txt<br>  
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_decoding_dict.pkl<br><br> 
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified.nt<br> 
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_Triples_Integers.txt<br>
PheKnowLator_v3.0.2_full_instance_inverseRelations_OWLNETS_INSTANCE_purified_decoding_dict.pkl<br><br>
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
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>  
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL.nt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_AnnotationsOnly.nt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_LogicOnly.nt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWL_Triples_Integers.txt<br>
  </td>
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>  
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS.nt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_Triples_Integers.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_decoding_dict.pkl<br><br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified.nt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_Triples_Integers.txt<br>
PheKnowLator_v3.0.2_full_subclass_relationsOnly_OWLNETS_SUBCLASS_purified_decoding_dict.pkl<br><br>
  </td>
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>  
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL.nt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_AnnotationsOnly.nt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_LogicOnly.nt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWL_Triples_Integers.txt<br>
  </td>
  <td>
Master_Edge_List_Dict.json<br>
node_metadata_dict.pkl<br>
subclass_map_log.json<br><br>  
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS.nt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_Triples_Integers.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_decoding_dict.pkl<br><br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified.nt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NetworkxMultiDiGraph.gpickle<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_NodeLabels.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Identifiers.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integer_Identifier_Map.json<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_Triples_Integers.txt<br>
PheKnowLator_v3.0.2_full_subclass_inverseRelations_OWLNETS_SUBCLASS_purified_decoding_dict.pkl<br><br>
  </td>
</tr> 
</table>

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Archived-Builds)    

***