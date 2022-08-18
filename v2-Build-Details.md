***    

## Release: `v2.0.0`

***

<a target="_blank" href="https://user-images.githubusercontent.com/8030363/116839715-98ac4880-ab90-11eb-9e4c-5866a4dcd95c.png"> <img src="https://user-images.githubusercontent.com/8030363/116839715-98ac4880-ab90-11eb-9e4c-5866a4dcd95c.png"></a> 

(*Click Figure to Enlarge*)

***  
***  

## Release Updates  
All statistics featured on this page reflect the initial build for this release. As of `January 2021` builds are generated on a monthly schedule.

**Build Data:** Build Data under this release are publicly available and can be accessed through Google Cloud Storage:  
`v2`
- [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  
- [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.1.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.1.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)   
 
`v3`  
- [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v3.0.2`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v3.0.2?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator) 

_New Data Sources_:  
- The Protein Ontology (created a new [human version of the Protein Ontology](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#protein-ontology))  
- The [Uber-Anatomy Ontology](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#uber-anatomy-ontology)  
- The [Sequence Ontology](http://www.sequenceontology.org/)    
- [Human Protein Atlas](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#human-protein-atlas) data including transcript expression in cell and tissue types  
- Variant data from [ClinVar](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#clinvar)  
- Gene-gene interactions from [GeneMania](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#genemania)  
- Included additional data from Reactome and UniProt      

_New Functionality_:  
- Added build options (see [here](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction#build-knowledge-graph) for more details): `full`, `partial`, and `post-closure`  
- Added options to construct the knowledge graph using a `subclass-based` or `instance-based` approach (see [here](https://github.com/callahantiff/PheKnowLator/blob/master/resources/construction_approach/README.md) for more information)  
- Added [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb) Jupyter Notebook to aid in the creation of mapping, filtering, and labeling datasets  
- Added [`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Ontology_Cleaning.ipynb) Jupyter Notebook to aid in cleaning and preprocessing ontology data  
- Added [`generates_dependency_documents.py`](https://github.com/callahantiff/PheKnowLator/blob/master/pkt_kg/generates_dependency_documents.py) to assist users with the creation of required input documents
- Knowledge graph can be constructed using primary edges or primary and inverse edges
- Added metadata for instance data nodes to knowledge graph (see [here](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies/#creation-of-mapping-filtering-and-labeling-data) for details)   
- Improved reproducibility by providing detailed metadata on all downloaded data sources
- Removed redundant resource download  
- Added explicit typing to all functions and class attributes  
- Modified **[`OWL-NETS`](http://tiffanycallahan.com/owl-nets/)** to decode OWL-encoded classes and triples (see [here](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0) for more information)  
  - Added [`OWLNETS_Example_Application.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/OWLNETS_Example_Application.ipynb) Jupyter Notebook to provide an example of how to use `OWL-NETS` independent of building a knowledge graph  
- Provide a [Networkx MultiDiGraph](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html?highlight=multidigraph#networkx.MultiDiGraph) graph for each `full` build ([`.gpickle`](https://networkx.github.io/documentation/networkx-1.10/reference/generated/networkx.readwrite.gpickle.write_gpickle.html#networkx.readwrite.gpickle.write_gpickle)). Note that this representation includes keys for nodes and edges (node: `key` = URI; edge: `predicate_key` = MD5 hash of triple `"s_uri" + "p_uri" + "o_uri"`). Each edge also has a default weight of `0.0`.    
- Added [DockerHub](https://hub.docker.com/repository/docker/callahantiff/pheknowlator) containers to build `pkt_kg`    
- Added Blazegraph SPARQL Endpoint: [http://sparql.pheknowlator.com/blazegraph/#query](http://sparql.pheknowlator.com/blazegraph/#query)  

***  
***   

### Jupyter Notebooks  
- **[`Main.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/main.ipynb)**  
- **[`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb)**  
- **[`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Ontology_Cleaning.ipynb)**  
- **[`OWLNETS_Example_Application.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/OWLNETS_Example_Application.ipynb)**  
- **[`RDF_Graph_Processing_Example.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/RDF_Graph_Processing_Example.ipynb)**  

***  

### Ontologies <a class="anchor" id="ontologies-subclass"></a>  
**Data:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  

Downloaded Resource Information:  
* **[`ontology source list`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontology_source_list.txt)**
* **[`ontology source metadata`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/ontologies/ontology_source_metadata.txt)**  

<br>

**Ontologies:** The specific ontologies used in the knowledge graph, including class and axiom counts, are shown in the table below. The counts below are from the `May 2021` build.     

Ontology | Class Count<br>(un-cleaned) | Triple Count<br>(un-cleaned) | Class Count<br>(cleaned) | Triple Count<br>(cleaned)  
:-- | :--: | :--: | :--: | :--:     
Cell Line Ontology (_cell_) | `111,712` | `1,387,096` | `11,696` | `1,422,153`  
Chemical Entities of Biological Interest (_chemical_) | `156,098` | `5,264,571` | `137,592` | `5,190,485`  
Gene Ontology (_gobp_, _gomf_, _gocc_) | `62,237` | `1,425,434` | `55,807` | `1,343,218`  
MonDO Disease Ontology (_disease_) | `55,478` | `2,313,343` | `52,937` | `2,277,245`   
Human Phenotype Ontology (_phenotype_) | `38,843` | `884,999` | `38,530` | `885,379`     
Human Protein Ontology (_protein_) | `148,243` | `2,079,356` | `148,243` | `2079277`  
Pathway Ontology (_pathway_) | `2,642` | `35,291` | `2600` | `34,901`    
Relation Ontology (_relations_) | `116` | `7,970` | `115` | `7,873`    
Sequence Ontology (_genes_, _variants_) | `2,910` | `44,655` | `2,569` | `41,980`  
Uber-Anatomy Ontology (_anatomy_) | `28,738` | `752,291` | `27,170` | `734,768`  
The Vaccine Ontology (_vaccine_) | `7,089` | `86,454` | `7,085` | `89,764`  

_NOTE._ Please see the [`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Ontology_Cleaning.ipynb)  Jupyter Notebook for details on how the ontologies were preprocessed before being added to the knowledge graph.

<br>

***

### Creation of Mapping, Filtering, and Labeling Data   <a class="anchor" id="creation-of-mapping-filtering-and-labeling-data-subclass"></a>  
**Data:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  

To create the edge types listed in the tables above, several additional files were needed. For more details on these data sources, please see the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb) Jupyter Notebook.  

**Ontology Class-Instance/Subclass Node Mapping:** `subclass_construction_map.pkl`  

<br>

**Relations Data:**  
See the `relations_directory` [`README.md`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/relations_data/README.md) for more information.  
- Relations and Inverse Relations ➞ `INVERSE_RELATIONS.txt`
- Relations and Labels ➞ `RELATIONS_LABELS.txt`

<br>

**Node Metadata:**  
See the `node_directory` [`README.md`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/node_data/README.md) for more information.   
- Node Metadata Dictionary ➞ `node_metadata_dict.pkl`   

```python
{
'nodes': {
    'http://www.ncbi.nlm.nih.gov/gene/1': {
        'Label': 'A1BG',
        'Description': "A1BG has locus group protein-coding' and is located on chromosome 19 (19q13.43).",
        'Synonym': 'HYST2477alpha-1B-glycoprotein|HEL-S-163pA|ABG|A1B|GAB'} ... },
'relations': {
    'http://purl.obolibrary.org/obo/RO_0002533': {
        'Label': 'sequence atomic unit',
        'Description': 'Any individual unit of a collection of like units arranged in a linear order',
        'Synonym': 'None'} ... }
}
```

<br>

***

### Edge Data  
**Data:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)      

**Data Download and Creation Dates:** `May 2021`     
- **[`Data Source Details`](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)**  
- **[`edge source list`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/edge_source_list.txt)**    
- **[`edge source metadata`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/edge_data/edge_source_metadata.txt)**  

**Master Edge Lists:** `Master_Edge_List_Dict.json`  

<br>

**Edge List:** Whenever possible, we limit edges to `homo Sapiens` concepts that are supported by some type of evidence. For the exact specifications, please see the [`resource_info.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/resource_info.txt). The counts shown in the table below reflect all edges, including those containing nodes without metadata, that were added to the base ontologies (counts shown above). The counts below do not include the merged ontologies. The counts below are from the `May 2021` build.   

Edge | Edge Relation<br>(Inverse relation) | Subject Count | Edge Count<br>(Rels / Rels+InvRels) | Object Count
:--: | :--:                             | :--:          | :--:         | :--:
chemical-disease | substance that treats<br>(_is treated by substance_) | `4,290` | `170,675` / `341,350` | `4,574`
chemical-gene | interacts with | `462` | `16,699` / `33,398` | `11,981`
chemical-gobp | molecularly interacts with | `1,338` | `288,921` / `557,842` | `1,584`
chemical-gocc | molecularly interacts with | `1,086` | `44,553` / `89,106` | `250`
chemical-gomf | molecularly interacts with | `1,105` | `26,165` / `52,330` | `208`  
chemical-pathway | participates in<br>(_has participant_) | `2,105` | `28,691` / `57,382` | `2,213`
chemical-phenotype | substance that treats<br>(_is treated by substance_) | `4,055` | `108,452` / `216,904` | `1,721`
chemical-protein | interacts with | `4,179` | `65,124` / `130,248` | `6,389`
🔧 <s>chemical-rna</s> | <s>interacts with</s> | <s>`2,403`</s> | <s>`3,860,355` / `7,720,710`</s> | <s>`179,380`</s>
disease-phenotype | has phenotype (_phenotype of_) | `11,746` | `414,193` / `828,386` | `9,717`
gene-disease | causes or contributes to | `5,035` | `12,735` / `12,735` | `4,429`
gene-gene | genetically interacts with | `247` | `1,668` / `3,336` | `263`
gene-pathway | participates in<br>(_has participant_) | `10,371` | `107,025` / `214,050` | `1,860`
gene-phenotype | causes or contributes to | `6,785` | `23,516` / `23,516` | `1,530`
gene-protein | has gene product<br>(_gene product of_) | `19,327` | `19,534` / `39,068` | `19,143`
gene-rna | transcribed to<br>(_transcribed from_ | `25,529` | `182,736` / `365,472` | `179,870`
gobp-pathway | realized in response to | `471` | `665` / `665` |`665`
pathway-gocc | has component | `11,134` | `15,846` / `15,846` | `99`
pathway-gomf | has function (_function of_) | `2,412` | `2,416` / `4,832` | `726`
protein-anatomy | located in (_location of_) | `10,747` | `30,682` / `61,364` | `68`
protein-catalyst | molecularly interacts with | `3,025` | `24,967` / `49,934` | `3,734`
protein-cell | located in (_location of_) | `10,045` | `75,318` / `150,636` | `128`
protein-cofactor | molecularly interacts with | `1,585` | `1,999` / `3,998` | `44`
protein-gobp | participates in<br>(_has participant_) | `17,527` | `137,812` / `275,624` | `12,246`
protein-gocc | located in (_location of_) | `18,427` | `81,602` / `163,204` | `1,757`
protein-gomf | has function (_function of_) | `17,779` | `68,633` / `137,266` | `4,324`
protein-pathway | participates in<br>(_has participant_) | `10,886` | `117,585` / `235,170` | `2,480`
protein-protein | molecularly interacts with | `14,230` | `618,069` / `618,069` | `14,230`
rna-anatomy | located in (_location of_) | `29,115` | `444,668` / `889,336` | `103`
rna-cell | located in (_location of_) | `14,038` | `65,156` / `130,312` | `130`
rna-protein | ribosomally translates to<br>(_ribosomal translation of_) | `44,144` | `44,147` / `88,294` | `19,200`
variant-disease | causes or contributes to | `13,297` | `38,129` / `38,129` |`3,621`
variant-gene | causally influences<br>(_causally influenced by_) | `121,790` | `121,790` / `243,580` | `3,236`
variant-phenotype | causes or contributes to | `1,824` | `2,526` / `2,526` | `373`

_<u>Rels:</u> Relations Only; <u>Rels+InvRels:</u> Relations and Inverse Relations._  
🔧 Edge removed from workflow on April 10, 2021. 

<br>

***
***  

## Knowledge Graph Output  
**Data:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  

There are several options for generating knowledge graphs, which is indicated by the file name for each type of generated output:  
#### CONSTRUCTION APPROACH  
**Resource:** **[`resources/construction_approach/README.md`](https://github.com/callahantiff/PheKnowLator/tree/master/resources/construction_approach)**  
- <u>subclass</u>: Non-ontology data are added to existing ontology data using `rdfs:subClassOf`  
- <u>instance</u>: Non-ontology data are added to existing ontology data using `rdf:type`. Please see [here](https://github.com/callahantiff/PheKnowLator/tree/master/resources/construction_approach) for additional information. 

#### RELATIONS    
**Resource:** **[`resources/relations_data/README.md`](https://github.com/callahantiff/PheKnowLator/tree/master/resources/relations_data)**
- <u>RelationsOnly</u>: The knowledge graph has been built with a single set of edge relations.  
- <u>InverseRelations</u>: The knowledge graph has been built with the standard set of relations, and if available, the `InverseObjectProperties` of the standard relations. With one caveat - if the original standard relation is a type of interaction (e.g. `interacts_with`, `molecularly interacts with`) and the provided edge list is not symmetric (meaning both sides of the interaction are not included in the provided edge list), then the interaction-related relation will be reused to represent the missing interactions.   

#### OWL SEMANTICS  
**Resource:** **[`OWL-NETS 2.0`](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)**   
- <u>OWL</u>: The knowledge graph has not been filtered.  
- <u>OWLNETS</u>: The knowledge graph has been filtered to decode OWL-encoded classes and triples.  

#### SEMANTIC CONSISTENCY  
**Resource:** **[`OWL-NETS 2.0`](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)**   
Currently, the program is configured to output the results from `OWL-NETS` in two ways: (1) run the program as-is or (2) run the program as-is with an additional step to "purify" the output by ensuring that the resulting `OWL-NETS` graph is completely consistent with the specified [knowledge graph construction approach](https://github.com/callahantiff/PheKnowLator/blob/master/resources/construction_approach/README.md) (i.e. subclass or instance-based). The "purified" output will include `_SUBCLASS_purified_` or `_INSTANCE_purified_` in the file names.  

<br>

### Knowledge Graph Data <a class="anchor" id="knowledge-graphs-subclass"></a>     
***  
        
Three different types of files are included in the table below:  
- <u>Knowledge Graphs</u>: The knowledge graph can be downloaded in two different formats (note that all `BNode`s or anonymous nodes have been converted to `URIRef`s under the `pkt_bnode` namespace (https://github.com/callahantiff/PheKnowLator/pkt/bnode/)):    
  - [`RDFLib Graph`](https://rdflib.readthedocs.io/) serialized and saved in several formats:  
    - Logic Only Subset (`.nt`; N-Triples) - contains all axioms not used to create annotations or annotation assertions     
    - Annotations Only Subset (`.nt`; N-Triples) - only annotations or annotation assertions  
    - Full Knowledge Graph (`.nt`; N-Triples) - Contains logic subset and annotations. 
  - [`Networkx MultiDiGraph`](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html) saved as an `.gpickle` file.  Note that this representation includes keys for nodes and edges (node: `key` = URI; edge: `predicate_key` = MD5 hash of triple `"s_uri" + "p_uri" + "o_uri"`). Each edge also has a default weight of `0.0`.   
- <u> OWL-NETS Results</u>: A pickled (`.pickle`) nested dictionary where each outer key is an `anonymous node` and the two inner keys contain: (1) a dictionary of `owl-encoded` triples and (2) a set of `owl-decoded` triples.   

<table>
<tr>
  <th colspan="2" align="center">Details</th>
  <th align="center">Files</th>
  <th align="center">Triples</th>
  <th align="center">Nodes</th>
  <th align="center">Relations</th>
</tr>  
<tr>
 <td colspan="2" align="center"> Merged Ontology Data </td>
 <td> PheKnowLator_MergedOntologies.owl
 </td>
  <td align="center">13,740,214</td>
  <td align="center">5,460,874</td>
  <td align="center">349</td>
</tr>
<tr>
  <td colspan="6"></td>
</tr>
<tr>
  <td colspan="6">RELATIONS</td>
</tr>
<tr>
  <td rowspan="2"><i>Subclass Construction</i></td>
  <td rowspan="1"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL.nt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_AnnotationsOnly.nt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_LogicOnly.nt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle</td>
  <td align="center"> 69,722,287 </td>
  <td align="center"> 20,727,369 </td>
  <td align="center"> 347 </td>
</tr>
<tr>
<td rowspan="1"><i>OWL Decoded</i></td> <td>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_OWLNETS_decoding_dict.pkl<br><br><i>Semantic Consistency</i><br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_SUBCLASS_purified_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_SUBCLASS_purified_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_SUBCLASS_purified_OWLNETS_decoding_dict.pkl</td>
  <td align="center"> 14,978,059 <br><br><br><br><br> 14,979,239 </td>
  <td align="center"> 1,169,694 <br><br><br><br><br> 1,169,694 </td>
  <td align="center"> 326 <br><br><br><br><br> 325 </td>
</tr>
<tr>
  <td colspan="6"></td>
</tr>
<tr>
  <td rowspan="2"><i>Instance Construction</i></td>
  <td rowspan="1"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL.nt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_AnnotationsOnly.nt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_LogicOnly.nt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_NetworkxMultiDiGraph.gpickle</td>
  <td align="center"> 31,023,015 </td>
  <td align="center"> 7,861,294 </td>
  <td align="center"> 362 </td>
</tr>
<tr>
  <td rowspan="1"><i>OWL Decoded</i> <td>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_OWLNETS_decoding_dict.pkl<br><br><i>Semantic Consistency</i><br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_OWLNETS_decoding_dict.pkl</td>
  <td align="center"> 13,438,644 <br><br><br><br><br> 16,431,676 </td>
  <td align="center"> 1,169,694 <br><br><br><br><br> 1,169,694 </td>
  <td align="center"> 325 <br><br><br><br><br> 324 </td>
</tr>
<tr>
  <td colspan="6">INVERSE RELATIONS</td>
</tr>
<tr>
  <td rowspan="2"><i>Subclass Construction</i></td>
  <td rowspan="1"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL.nt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_AnnotationsOnly.nt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_LogicOnly.nt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle</td>
  <td align="center"> 80,083,419 </td>
  <td align="center"> 23,317,651 </td>
  <td align="center"> 347 </td>
</tr>
<tr>
<td rowspan="1"><i>OWL Decoded</i></td> <td>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_OWLNETS_decoding_dict.pkl<br><br><i>Semantic Consistency</i><br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_OWLNETS_decoding_dict.pkl</td>
  <td align="center"> 17,554,862 <br><br><br><br><br> 17,556,042 </td>
  <td align="center"> 1,169,694 <br><br><br><br><br> 1,169,694 </td>
  <td align="center"> 333 <br><br><br><br><br> 332 </td>
</tr>
<tr>
  <td colspan="6"></td>
</tr>
<tr>
  <td rowspan="2"><i>Instance Construction</i></td>
  <td rowspan="1"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL.nt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_AnnotationsOnly.nt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_LogicOnly.nt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_NetworkxMultiDiGraph.gpickle</td>
  <td align="center"> 33,610,732 </td>
  <td align="center"> 7,861,294 </td>
  <td align="center"> 371 </td>
</tr>
<tr>
  <td rowspan="1"><i>OWL Decoded</i> <td>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_OWLNETS_decoding_dict.pkl<br><br><i>Semantic Consistency</i><br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_OWLNETS.nt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_OWLNETS_NetworkxMultiDiGraph.gpickle<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_OWLNETS_decoding_dict.pkl</td>
  <td align="center"> 15,649,013 <br><br><br><br><br> 19,154,150 </td>
  <td align="center"> 1,169,694 <br><br><br><br><br> 1,169,694 </td>
  <td align="center"> 331 <br><br><br><br><br> 330 </td>
</tr>
</table>
 
<br>

### Edge List Output <a class="anchor" id="edge-lists-subclass"></a>      
***  

**Data:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  
    
Three different types of files are included in the table below:  
- <u>Integer Labels</u>: a tab-delimited `.txt` file containing three columns, one for each part of a triple (i.e. subject, predicate, object). The subject, predicate, and object identifiers have been mapped to integers.  
- <u>Identifier Labels</u>: a tab-delimited `.txt` file containing three columns, one for each part of a triple (i.e. subject, predicate, object). Both the subject and object identifiers have not been mapped to integers.  
- <u>Identifier-Integer Map</u>: a `.json` file containing a dictionary where the keys are node identifiers and the values are integers.

<table>
<tr>
  <th align="center">Details</th>
  <th align="center">Subclass Construction</th>
  <th align="center">Instance Construction</th>
</tr>  
<tr>
  <td colspan="3">RELATIONS</td>
</tr>
<tr>
  <td rowspan="3"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_SUBCLASS_purified_Triples_Integers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_Triples_Integers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_Triples_Identifiers.txt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_SUBCLASS_purified_Triples_Identifiers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_Triples_Identifiers.txt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_INSTANCE_purified_Triples_Identifiers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_SUBCLASS_purified_Triples_Integer_Identifier_Map.json</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_INSTANCE_purified_Triples_Integer_Identifier_Map.json</td>
</tr>
<tr>
  <td colspan="3"></td>
</tr>
<tr>
  <td rowspan="3"><i>OWL Decoded</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_SUBCLASS_purified_Triples_Integers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_Triples_Integers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_Triples_Identifiers.txt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWLSUBCLASS_purified__Triples_Identifiers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_Triples_Identifiers.txt<br> PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_Triples_Identifiers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_SUBCLASS_purified_Triples_Integer_Identifier_Map.json</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_Triples_Integer_Identifier_Map.json</td>
</tr>
<tr>
  <td colspan="5">INVERSE RELATIONS</td>
</tr>
<tr>
  <td rowspan="3"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_SUBCLASS_purified_Triples_Integers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_INSTANCE_purified_Triples_Integers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_Triples_Identifiers.txt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_SUBCLASS_purified_Triples_Identifiers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_Triples_Identifiers.txt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_INSTANCE_purified_Triples_Identifiers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_SUBCLASS_purified_Triples_Integer_Identifier_Map.json</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_INSTANCE_purified_Triples_Integer_Identifier_Map.json</td>
</tr>
<tr>
  <td colspan="3"></td>
</tr>
<tr>
  <td rowspan="3"><i>OWL Decoded</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_Triples_Integers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_Triples_Integers.txt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_Triples_Integers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_Triples_Identifiers.txt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_Triples_Identifiers.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_Triples_Identifiers.txt<br> PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_Triples_Identifiers.txt</td>
</tr>
<tr>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_Triples_Integer_Identifier_Map.json</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_Triples_Integer_Identifier_Map.json<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_Triples_Integer_Identifier_Map.json</td>
</tr>
</table>
   
<br>

### Metadata Output <a class="anchor" id="node-metadata-subclass"></a> 
***  

**Data:** [`https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0`](https://console.cloud.google.com/storage/browser/pheknowlator/archived_builds/release_v2.0.0?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&project=pheknowlator)  
   
Each file is a tab-delimited `.txt` file that contains the following columns:  
- `entity_type` (e.g. "NODES", "RELATIONS", or "NA" if not a `owl:Class`. `owl:NamedIndividual`, `owl:ObjectProperty`, or `owl:AnnotationProperty`)  
- `integer_id` (e.g. 1 - the integer used to represent this URI in the Edge List output)  
- `entity_uri` (e.g. "GO_0048252")  
- `label` (e.g. "lauric acid metabolic process")  
- `description/definition` (e.g. "The chemical reactions and pathways involving lauric acid, a fatty acid with the formula CH3(CH2)10COOH. Derived from vegetable sources.")  
- `synonym` (e.g. "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic acid metabolism")

*NOTE.* For knowledge graphs that do not employ OWL decoding, there will be entries with values of `NA` for `entity_type`. This is expected for these types of builds; a value of `NA` is used for all nodes and relations that are not an `owl:Class`, `owl:NamedIndividual`, or `owl:ObjectProperty`.

*Example Metadata:* 
entity_type | integer_id | entity_uri | label | description/definition | synonym
:--: | :--: | :--: | :--: | -- | --
NODES | 0 | http://www.ncbi.nlm.nih.gov/gene/388324 | INCA1 | INCA1 has locus group 'protein-coding' and is located on chromosome 17 (map_location: 17p13.2) | HSD45protein INCA1
NODES | 1 | http://www.ncbi.nlm.nih.gov/gene/92106 | OXNAD1 | OXNAD1 has locus group 'protein-coding' and is located on chromosome 3 (map_location: 3p25.1-p24.3) | oxidoreductase NAD-binding domain-containing protein 1
RELATIONS | 2 | http://purl.obolibrary.org/obo/RO_0002533 | sequence atomic unit | Any individual unit of a collection of like units arranged in a linear order | NA

<br>

*Available Output Files:*
<table>
<th align="center">Detail</th>  
<th align="center">Subclass Construction</th>
  <th align="center">Instance Construction</th>
</tr>  
<tr>
  <td colspan="3">RELATIONS</td>
</tr>
<tr>
  <td rowspan="1"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_OWL_SUBCLASS_purified_NodeLabels.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_OWL_INSTANCE_purified_NodeLabels.txt</td>
</tr>
<tr>
  <td rowspan="1"><i>OWL Decoded</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_subclass_relationsOnly_noOWL_SUBCLASS_purified_NodeLabels.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_instance_relationsOnly_noOWL_INSTANCE_purified_NodeLabels.txt</td>
</tr>
<tr>
  <td colspan="3">INVERSE RELATIONS</td>
</tr>
<tr>
  <td rowspan="1"><i>OWL</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_OWL_SUBCLASS_purified_NodeLabels.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_OWL_INSTANCE_purified_NodeLabels.txt</td>
</tr>
<tr>
  <td rowspan="3"><i>OWL Decoded</i></td>
  <td> PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_subclass_inverseRelations_noOWL_SUBCLASS_purified_NodeLabels.txt</td>
  <td> PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_NodeLabels.txt<br>PheKnowLator_v2.0.0_full_instance_inverseRelations_noOWL_INSTANCE_purified_NodeLabels.txt</td>
</tr>
</table>    

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0/#release-v200-first-official-release)    

***

<br>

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
