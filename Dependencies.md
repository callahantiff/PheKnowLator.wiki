***
## Project Dependencies 
To successfully run the code included in this repository requires the preparation of three documents:  
1. [Master Resources](#master-resources)  
2. [Ontology Data](#ontology-data)  
3. [Edge Data](#edge-data)  
4. [Construction Approach](#construction-approach)
5. [Mapping and Filtering Data](#mapping-and-filtering-data) 
6. [Relations Data](#relations-data)  
7. [Node Metadata](#node-metadata)  
8. [OWL Properties](#owl-properties)   

<br><br>

**Programmatic Assistance**  
Users' who would like assistance with assembling the required input documents should run the [`generates_dependency_documents.py`](https://github.com/callahantiff/PheKnowLator/blob/master/pkt/generates_dependency_documents.py) script from the command line:

```bash
python3 pkt/generates_dependency_documents.py
```

<br><br>

***
  
### Master Resources  
***  
**GitHub Repository Location:** [`resources/resource_info.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources)  

**Purpose:** This file is used as the master organizer for all project resources.   

**File Format:** The program excepts the information stored as a `"|"` delimited file:   
- `Edge Type:` An edge label (node1-node2) - should match Data Sources in the [ontology](#ontology-data), [class edge](#class-edge-data), and [instance edge](#instance-edge-data) input files.  
- `Source labels`: Three `;` separated items (e.g.`:`;`GO_`;`GO_`): character to split existing labels (e.g. `:` in `GO:1283834`) and label for subject and object nodes. _If the existing label is correct, type `;;`._   
- `Data Type`: A label of `class` or `instance` provided for each node and separated by `-` (e.g. `class-class`).    
- `Edge Relation`: A [Relation Ontology](http://www.obofoundry.org/ontology/ro.html) identifier to be used as an edge between the nodes (e.g. [`RO_0000056`](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0000056)).  
- `Subject URI`: A [Universal Resource Identifier](https://www.w3.org/Addressing/URL/uri-spec.html) that will be connected to the subject node in the <u>Edge Type</u> (e.g. `http://purl.obolibrary.org/obo/` or `http://purl.uniprot.org/geneid/`).  
- `Object URI`: A [Universal Resource Identifier](https://www.w3.org/Addressing/URL/uri-spec.html) that will be connected to the object node in the <u>Edge Type</u> (e.g. `http://purl.obolibrary.org/obo/` or `http://purl.uniprot.org/geneid/`).    
- `Delimiter`: A character used to split input text rows into columns (e.g. `t` or `tab-delimited` data or `,` for `comma-delimited` data).     
- `Column Indices`: two column indices separated by `;` (e.g. `0;4` for the first and third columns in the input data source).     
- `Identifier Maps`: A string which is used to indicate the index of the edge node column in the input data source that needs to be mapped to a different identifier and a file containing a column that contains the data to map to (e.g. `2:mapping_file_1.txt;4:mapping_file_2.txt` - means mapping data from the first node in the edge to the `0th` column in `mapping_file_1.txt` and data from the second node in the edge to the `4th` column in `mapping_file_2.txt`).    
- `Evidence Criteria`: Sets of 3 `::`-separated items, where each set is composed of three pieces of `;`-separated information (e.g. `4;!=;IEA::8;<;0.0001`):  
  1. The index of the column to apply the evidence criteria to   
      - `4` and `8` from the example above    
  2. The operator (i.e. `==`, `!=`, `<`, `>`, `<=`, `>=`, `in`, `.startswith()`, `.endswith()`) to use when filtering  
      - `!=` and `<` from the example above         
  3. The value to filter on  (i.e. `int`, `float`, `str`, `[]`)      
      - `IEA` and `0.0001` from the example above     
- `Filter Criteria`: Sets of 3 `::`-separated items, where each set is composed of three pieces of `;`-separated information (e.g. `5;==;P::7;==;9606`):     
  1. The index of the column to apply the filter criteria to     
      - `5` and `7` from the example above  
  2. The operator to use when filtering (i.e. `==`, `!=`, `<`, `>`, `<=`, `>=`, `in`, `.startswith()`, `.endswith()`) to use when filtering  
    - `==` and `==` from the example above       
  3. The value to filter on (i.e. `int`, `float`, `str`, `[]`)   
      - `P` and `9606` from the example above.    

<br>

_NOTE._ You can also pass `dedup` as a **`Filtering Criteria`** (e.g. `2-0;dedup;desc`):  
  - The column index should be `col1-col2`:  
    - `col1` is the column you want to filter on   
    - `col2` is the primary identifier to deduplicate
  - The <u>value</u> should be `asc` or `desc` to indicate the direction to sort the `pandas.DataFrame` prior to deduplicating  

<br>

**TABLE:** An example `resource_info.txt` file is provided in the table below.

Edge Type | Source labels | Data Type | Edge Relation | Subject URI | Object URI | Delimiter | Column Indicies | Identifier Maps | Evidence Criteria | Filter Criteria
:--: | :--: | :--: | -- | -- | -- | :--: | :--: | -- | -- | --
chemical-gene|;MESH_;|class-instance|RO_0002434|http://purl.obolibrary.org/obo/|http://purl.uniprot.org/geneid/|t|1;4|0:./resources/data_maps/MESH_CHEBI_MAP.txt|None|7;==;9606
gene-gene|.;;|instance-instance|RO_0002434|http://purl.uniprot.org/geneid/|http://purl.uniprot.org/geneid/|' '|0;1|0:./resources/data_maps/STRING_ENTREZ_MAP.txt;1:./resources/data_maps/STRING_ENTREZ_MAP.txt|2;>=;700|None
gene-gobp|;;|instance-class|BFO_0000056|http://purl.uniprot.org/geneid/|http://purl.obolibrary.org/obo/|t|1;4|0:./resources/edge_data/gene-go_goa_class_data.txt|8;==;P|12;==;taxon:9606
pathway-disease|;;|instance-class|RO_0003302|https://reactome.org/content/detail/|http://purl.obolibrary.org/obo/|t|1;0|1:disease-dbxref-map|None|1;.startswith('R-HSA-');

<br><br>  

***  

### Ontology Data
***  
**GitHub Repository Location:** [`resources/ontology_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources)  

**Purpose:** This script is used to identify and download specific ontologies.  

**File Format:** The program excepts this information to be stored as a `","` delimited file.

<br>

**TABLE:** An example `ontology_source_list.txt` file is provided in the table below.

Ontology | URL
:--: | --
disease | http://purl.obolibrary.org/obo/doid.owl
go | http://purl.obolibrary.org/obo/go.owl
chemical | ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi_lite.owl

<br><br>  

***  

### Edge Data
***  
**GitHub Repository Location:** [`resources/edge_source_list.txt`](https://github.com/callahantiff/PheKnowLator/blob/master/resources)  

**Purpose:** This script is used to identify and download specific publicly available data sources that will be used to derive edges between ontology classes and instances of ontology classes.   

**File Format:** The program excepts this information to be stored as a `","` delimited file.

<br>

**TABLE:** An example `edge_source_list.txt` file is provided in the table below.

Data Source | URL
:--: | --
chemical-gene | http://ctdbase.org/reports/CTD_chem_gene_ixns.tsv.gz
gene-gobp | http://geneontology.org/gene-associations/goa_human.gaf.gz
pathway-disease | https://www.dropbox.com/s/0r32bn2ji4m6x6n/pathway-disease_reactome_instance_data.txt?dl=1  
gene-gene | https://stringdb-static.org/download/protein.links.v11.0/9606.protein.links.v11.0.txt.gz   

<br><br>  

### Construction Approach
***  
**Wiki:** [`KG-Construction`](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction)  

**GitHub Repository Location:** [`resources/construction_approach`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/construction_approach/README.md)  

**Purpose:** New data can be added to the knowledge graph using 2 different construction approaches: (1) instance-based or (2) subclass-based. Each of these approaches is described further below. For more details, please see the [`resources/construction_approach/README.md`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/construction_approach/README.md) Jupyter Notebook for additional information.  

<br>

🛑 *<b>CONSTRAINTS</b>* 🛑  
**The algorithm makes the following assumptions:**
- If using the `subclass-based` construction approach, make sure that you have created the non-ontology node data to ontology class mapping dictionary (described in the `Subclass-Based Construction section, below) to the `./resources/construction_approach/subclass/` directory.  

<br>
  
**Construction Approach:** `Instance-Based`    
In this approach, each new edge is added as an `instance` of an existing class (via `rdf:Type`) in the knowledge graph.  
  
EXAMPLE: Adding the edge: Morphine ➞ `isSubstanceThatTreats` ➞ Migraine

Would require adding:
- `isSubstanceThatTreats`(Morphine, `x1`)
- `Type`(`x1`, Migraine)

In this example, Morphine is a non-ontology data node and Migraine is an HPO ontology term.

**Input Requirements:** There are no additional input requirements for this construction approach. 

**Outputs:** As mentioned above, a UUID is created for each anonymous node representing an instance of a class. In order to fully utilize the knowledge graph, a `.json` file containing the mapping from each UUID instance to it's ontology class is output to the `./resources/construction_approach/instance` directory. For example, 

```json
{
"http://purl.obolibrary.org/obo/CHEBI_24505": "https://github.com/callahantiff/PheKnowLator/obo/ext/c2591241-8952-44ea-a313-e4b3c5fb6d35",
"http://purl.obolibrary.org/obo/PR_000013648": "https://github.com/callahantiff/PheKnowLator/obo/ext/0ea74deb-0002-4f48-b7e4-81a8fd947312",
"http://purl.obolibrary.org/obo/GO_0050031": "https://github.com/callahantiff/PheKnowLator/obo/ext/8f5c81d4-92dd-426e-a2d9-2be87edb1520",
}
```

<br>

**Construction Approach:** `Subclass-Based`   
In this approach, each new edge is added as a subclass of aan existing ontology class (via `rdfs:subClassOf`) in the knowledge graph.

EXAMPLE: Adding the edge: TGFB1 ➞ `participatesIn` ➞ Influenza Virus Induced Apoptosis

Would require adding:
- `participatesIn`(TGFB1, Influenza Virus Induced Apoptosis)
- `subClassOf`(Influenza Virus Induced Apoptosis, Influenza A pathway)   
- `Type`(Influenza Virus Induced Apoptosis, `owl:Class`)  

Where TGFB1 is an PR ontology term and Influenza Virus Induced Apoptosis is a non-ontology data node. In this example, Influenza A pathway is an existing ontology class.

**Input Requirements:** A `pickled` dictionary where the keys are node identifiers (ono-ontology node data) and the values are lists of ontology class identifiers to subclass has been added to the `./resources/construction_approach/subclass/` directory. An example of this dictionary is shown below:  

```python
{
  'R-HSA-168277'  : ['http://purl.obolibrary.org/obo/PW_0001054',         'http://purl.obolibrary.org/obo/GO_0046730'],
  'R-HSA-9026286' : ['http://purl.obolibrary.org/obo/PW_000000001',         'http://purl.obolibrary.org/obo/GO_0019372'],
  '100129357'     : ['SO_0000043'],
  '100129358'     : ['SO_0000336'],
}                  

```

Please see the [Reactome Pathways - Pathway Ontology](https://render.githubusercontent.com/view/ipynb?commit=0dd39969d80cf99a634337c24a2f5efd8fd1a49c&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f63616c6c6168616e746966662f5068654b6e6f774c61746f722f306464333939363964383063663939613633343333376332346132663565666438666431613439632f446174615f5072657061726174696f6e2e6970796e62&nwo=callahantiff%2FPheKnowLator&path=Data_Preparation.ipynb&repository_id=149909076&repository_type=Repository#reactome-pw) and [Genomic Identifiers - Sequence Ontology](https://render.githubusercontent.com/view/ipynb?commit=0dd39969d80cf99a634337c24a2f5efd8fd1a49c&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f63616c6c6168616e746966662f5068654b6e6f774c61746f722f306464333939363964383063663939613633343333376332346132663565666438666431613439632f446174615f5072657061726174696f6e2e6970796e62&nwo=callahantiff%2FPheKnowLator&path=Data_Preparation.ipynb&repository_id=149909076&repository_type=Repository#genomic-so) sections of the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb) Jupyter Notebook for examples of how to construct this document. 

**Outputs:** There are no approach-specific output files generated.  

<br><br> 

***

### Mapping and Filtering Data 
***  
**Wiki:** [`v2-Data-Sources`](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)  

**Purpose:** There were several other files that were needed in order to create data used for filtering and mapping data during the creation of knowledge graph edges. For more details on what and how these data sources were created, please see the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb) Jupyter Notebook for additional information.   

<br>

***
### Relations Data 
***
**GitHub Repository Location:** [`resources/relations_data`](https://github.com/callahantiff/PheKnowLator/tree/master/resources/relations_data/README.md)  

**Purpose:** PheKnowLator can be built using a single set of provided relations (i.e. the `owl:ObjectProperty` or edge which is used to connect the nodes in the graph) with or without the inclusion of each relation's inverse.

<br><br>

🛑 *<b>CONSTRAINTS</b>* 🛑   
If you would like the knowledge graph to include relations and their inverse relations, you must add the following to
 the `./resources/relations_data` repository (an example of what should be included in each of these is included  below):    
- A `.txt` file of all relations and their labels     
- A `.txt` file of the relations and their inverse relations    

<br>

**Filename:** `INVERSE_RELATIONS.txt`

The `owl:inverseOf` property is used to identify each relation's inverse. To make it easier to look up the inverse relations when building the knowledge graph, each relation/inverse relation pair is listed twice, for example:  
- [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) `owl:inverseOf` [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025)  
- [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) `owl:inverseOf` [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) 

The data in this file should look like:     
```text
  RO_0003000  RO_0003001
  RO_0003001  RO_0003000
  RO_0002233  RO_0002352
  RO_0002352  RO_0002233
```

<br>
 
**Filename:** `RELATIONS_LABELS.txt`

Not all relations have an inverse (e.g. interactions). Even though there might not be an inverse relations, we still want to ensure that all interactions relations are symmetrically represented in the graph. To aid in this process, we need to be able to quickly look-up an edge and determine if it is an interaction. To help make this process more efficient, the algorithm expects a list of all relations and their labels in as a `.txt` file.  
 
The data in this file should look like:     
```text
  RO_0002285  developmentally replaces
  RO_0002287  part of developmental precursor of
  RO_0002490  existence overlaps
  RO_0002214  has prototype
```

<br>

Please see the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb) Jupyter Notebook for code on how to create these files.

<br><br> 

***
### Node Metadata
***  
**GitHub Repository Location:** [`resources/node_data`](https://github.com/callahantiff/PheKnowLator/tree/master/resources/node_data/README.md)  

**Purpose:** The knowledge graph can be built with or without the inclusion of instance node metadata (i.e. labels, descriptions or definitions, and synonyms). If you'd like to create and use node metadata, please see the [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/Data_Preparation.ipynb) Jupyter Notebook and run the code chunks listed under the **Gather Node Metadata Data** section. These code chunks should only be run once the edge lists have been created, but before the knowledge graph is constructed. For more details on what and how these data sources were created, please see the `node_directory` [`README.md`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/node_data/README.md) for additional information.

<br>

🛑 *<b>CONSTRAINTS</b>* 🛑  
The algorithm makes the following assumptions:
- If metadata is provided, only those edges with nodes that have metadata will be created. All valid edges without metadata will be discarded.  
- All data files with node metadata are in the `./resources/node_data` repository.
- Each metadata file, in addition to the primary node identifier (labeled as `ID`), will contain 1 to 3 columns labeled: `Label`, `Description`, and `Synonym`. An example of these data types is shown below. 

At this time, the knowledge graph will include the following <u>metadata</u> types for a [`gene`](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources#ncbi-gene) identifier `5620`:  

| **Metadata Type** | **Definition** | **Metadata**  | 
| :---: | :--- | :--- | 
| ID | Node identifiers for instance data sources | `5620` |
| Label | The primary label or name for the node | `LANCL2` |       
| Description | A definition or other useful details about the node | `Lanc Like 2` is a `protein-coding` gene that is located on chromosome `7` (map_location: `7p11.2`) |        
| Synonym | Alternative terms used for a node | `GPR69B`, `TASP`, `lanC-like protein 2`, `G protein-coupled receptor 69B`, `LanC (bacterial lantibiotic synthetase component C)-like 2`, `LanC lantibiotic synthetase component C-like 2`, `testis-specific adriamycin sensitivity protein` |          

<br>

The metadata will be used to create the following edges in the knowledge graph:  
- **Label** ➞ node `rdfs:label`  
- **Description** ➞ node `obo:IAO_0000115` description 
- **Synonyms** ➞ node `oboInOwl:hasExactSynonym` synonym 

<br><br>  

***

### OWL Properties 
*** 
**GitHub Repository Location:** [`resources/owl_decoding`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/owl_decoding/README.md)  

**Purpose:** The PheKnowLator program includes functionality to remove OWL semantics from a knowledge graph using an updated implementation of [`OWL-NETS`](http://tiffanycallahan.com/owl-nets/) ([new implementation](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)) if the user chooses to run `OWL-NETS`, then they will need to provide a list of all `owl:ObjectProperty` types they would like to be included. An example list can be found [here](https://github.com/callahantiff/PheKnowLator/blob/master/resources/knowledge_graphs/OWL_NETS_Property_Types.txt).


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