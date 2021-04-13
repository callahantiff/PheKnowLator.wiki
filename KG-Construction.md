***
## Knowledge Graph Construction 
*** 
#### The primary steps involved in this process include: 

* [Create Knowledge Representation](#create-knowledge-representation)  
* [Build Knowledge Graph](#build-knowledge-graph)   

<br>  

***
### Create Knowledge Representation  
*** 
The first step to building a knowledge graph is to design the blueprint or knowledge representation. For PheKnowLator, we consulted with a PhD-level biologist when developing our knowledge representation of the mechanisms underlying human disease. An example knowledge representation is shown in the figure below.

<br>

<img src="https://user-images.githubusercontent.com/8030363/71141680-32f53180-21d2-11ea-97b7-8131a6fca2e9.png" width="700" height="400">

<br><br>   

***

***
### Build Knowledge Graph  
***  

The knowledge graph build algorithm has been designed to run from three different stages of development: `full` (runs the full knowledge graph build, except graph closure), `partial` (runs the build algorithm up through merging ontologies adding edge data, which excludes closure, the removal of metadata, and the creation of edge lists), and `post-closure` (searches for a closed knowledge graph `.owl` file and then performs the steps to remove owl semantics metadata and create edge lists).

**Select a Build Type:**

Build Type | Description | Use Cases  
:--: | -- | --   
`full` | Runs all build steps in the algorithm | You want to build a knowledge graph and will not use a reasoner.  
`partial` | Runs all of the build steps in the algorithm through adding edges<br><br> Node metadata can always be added to a `partial` built knowledge graph by running the build as `post-closure` | You want to build a knowledge graph and plan to run a reasoner over it.<br><br> You want to build a knowledge graph, but do not want to include node metadata, filter OWL semantics, or generate triple lists.  
`post-closure` | Assumes that a reasoner was run over a knowledge graph and that the remaining build steps should be applied to a closed knowledge graph. The remaining build steps include determining whether OWL semantics should be filtered and creating and writing triple lists | You have run the `partial` build, ran a reasoner over it, and now want to complete the algorithm.<br><br> You want to use the algorithm to process metadata and OWL semantics for an externally built knowledge graph.

<br><br>

***  
#### STEP 1: Prepare Input Dependency Documents  
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)    

The current system uses three documents as instructions for building the knowledge graph. For detailed information on these documents, including examples, please see the **[`Dependencies`](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies)** Wiki page. The primary dependency document is [`resource_info.txt`](https://storage.googleapis.com/pheknowlator/current_build/dependencies/resource_info.txt).  

<br>

***  
#### STEP 2: Download and process Input Data  
_Ontology Data_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#ontology-data)  
**Jupyter Notebook:** [`Ontology_Cleaning.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Ontology_Cleaning.ipynb)     
   
All ontology data sources listed in [`ontology_source_list.txt`](https://storage.googleapis.com/pheknowlator/current_build/dependencies/ontology_source_list.txt) dependency document will be automatically downloaded. The **[`OWLTools`](https://github.com/owlcollab/owltools)** command-line tool is used to download all ontologies. This tool is useful because it ensures that all secondary ontologies imported by the primary ontology are also downloaded and merged.

_Linked Open Data_       
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#edge-data)   
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb)     
 
All non-ontology data sources listed in the [`edge_source_list.txt`](https://storage.googleapis.com/pheknowlator/current_build/dependencies/edge_source_list.txt) file will be automatically downloaded and pre-processed. 

<br>

***  
#### STEP 3: Merge Ontologies   
Merge ontologies using the [OWLTools API](https://github.com/owlcollab/owltools/wiki). Sometimes errors only exist in the presence of other ontologies. The most common error after merging ontology files is punning.

<br>

***  
#### STEP 4: Build Edge Lists from Non-Ontology Data  
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#construction-approach)  
**Data:** [`subclass_construction_map.pkl`](https://storage.googleapis.com/pheknowlator/current_build/dependencies/subclass_construction_map.pkl)  

New edges can be added to the knowledge graph using two different approaches: (1) `Instance-based` - Asserting a new relation between an individual data point and an instance of an ontology class; (2) `Subclass-based` - Asserting a new relation between the subclass of the ontology class and an individual of type `owl:Class`. Please see the README ([`resources/construction_approach/README.md`](https://github.com/callahantiff/PheKnowLator/blob/master/resources/construction_approach/README.md)) for specific details regarding this method.


_Instance-based_  
Data that is not part of an existing ontology is connected to an existing ontology class by creating an instance of an existing ontology class via `rdf:Type` and then connecting the data to that instance of the ontology class. 

EXAMPLE: Adding the edge: Morphine ➞ `isSubstanceThatTreats` ➞ Migraine

Would require adding:
- `isSubstanceThatTreats`(Morphine, `x1`)
- `Type`(`x1`, Migraine)

In this example, `Morphine` is an ontology data node from [ChEBI](https://www.ebi.ac.uk/chebi) and `Migraine` is a [Human Phenotype Ontology](https://hpo.jax.org/) term. This would result in the following triples, assuming that both `Morphine` and `Migraine` are existing ontology concepts:  

```
UUID1 = MD5(Morphine + isSubstanceThatTreats + Migraine + "subject")
UUID2 = MD5(Morphine + isSubstanceThatTreats + Migraine + "object")

UUID1, rdf:type, Morphine
UUID1, rdf:type, owl:NamedIndividual

UUID2, rdf:type, Migraine
UUID2, rdf:type, owl:NamedIndividual

UUID1, isSubstanceThatTreats, UUID2
```  

<br>

_Subclass-based_  
Data that is not part of an existing ontology is connected to an existing ontology class via `rdfs:subClassOf`. This method allows the newly added data to have `rdf:type` `owl:Class`. 

EXAMPLE: Adding the edge: TGFB1 ➞ `participatesIn` ➞ Influenza Virus Induced Apoptosis

Would require adding:
- `participatesIn`(TGFB1, Influenza Virus Induced Apoptosis)
- `subClassOf`(Influenza Virus Induced Apoptosis, Influenza A pathway)   
- `Type`(Influenza Virus Induced Apoptosis, `owl:Class`)  

Where `TGFB1` is a [Protein Ontology](https://proconsortium.org/) term and `Influenza Virus Induced Apoptosis` is a non-ontology data node from [Reactome](https://reactome.org/). In this example, `Influenza A Pathway` is an existing [Pathway Ontology](http://rgd.mcw.edu/rgdweb/ontology/search.html) class. This would result in the following triples, assuming that `TGFB1` is an existing ontology concept:  

```
UUID1 = MD5(TGFB1 + participatesIn + Influenza Virus Induced Apoptosis)
UUID2 = MD5(TGFB1 + participatesIn + Influenza Virus Induced Apoptosis + owl:Restriction)

Influenza Virus Induced Apoptosis, rdfs:subClassOf, Influenza A Pathway
Influenza Virus Induced Apoptosis, rdf:type, owl:Class

UUID1, rdfs:subClassOf, TGFB1
UUID1, rdfs:subClassOf, UUID2
UUID2, rdf:type, owl:Restriction
UUID2, owl:someValuesFrom, Influenza Virus Induced Apoptosis
UUID2, owl:onProperty, participatesIn
```  

A table is provided below showing the different triples that are added as function of edge type (i.e. `class`-`class` vs. `class`-`instance` vs. `instance`-`instance`) and relation strategy (i.e. relations only or relations + inverse relations).    

<br>

***  
#### STEP 5: Handling Knowledge Graph Relations and Entity Metadata   
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb)   

_Relations_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#relations-data) 
  
PheKnowLator can be built using a single set of provided relations with or without the inclusion of each relation's inverse by leveraging the `owl:inverseOf` property. For example:  
- [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) `owl:inverseOf` [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025)  
- [located in](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001025) `owl:inverseOf` [location of](http://www.ontobee.org/ontology/RO?iri=http://purl.obolibrary.org/obo/RO_0001015) 

<br>

_Entity Metadata_   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#mapping-and-filtering-data)    
**Jupyter Notebook:** [`Data_Preparation.ipynb`](https://github.com/callahantiff/PheKnowLator/blob/master/notebooks/Data_Preparation.ipynb)    

Before building a knowledge graph, one may need to prepare files needed to create mappings between identifiers and/or to filter input edge data sources. The Jupyter Notebook referenced above provides several detailed examples of how these data were created for the knowledge graphs available for the **[`v2.0.0`](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)** build. 

The knowledge graph can be built with or without the inclusion of instance entity metadata (i.e. labels, descriptions or definitions, and synonyms).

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
#### STEP 6: Remove OWL Semantics   
**Wiki Page:** [Dependencies](https://github.com/callahantiff/PheKnowLator/wiki/Dependencies#owl-properties)

The knowledge graph can be built with or without the inclusion of edges that contain OWL Semantics. For information on how OWL-encoded classes and triples are filtered, please see the **[`OWL-NETS 2.0`](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)** wiki.

<br>

***  
#### STEP 7: Generate Knowledge Graph Output   
We provide several different types of output, each of which is described briefly below. Please note that in order to create the logic (`XXXX_OWL_LogicOnly.nt`) and annotation (`XXXX_OWL_AnnotationsOnly.nt`) subsets of each graph and be able to combine them (`XXXX_OWL.nt`) we have added a namespace to all `BNode` or anonymous nodes. More specifically, there are two kinds of `pkt` namespaces you will find within these files:  
  1. `https://github.com/callahantiff/PheKnowLator/pkt/`. This namespace is used for all non-ontology data defined `owl:Class` and `owl:NamedIndividual` objects that are added in order to integrate non-ontological entities (see [here](https://github.com/callahantiff/PheKnowLator/tree/master/resources/construction_approach) for more information).     
  2. `https://github.com/callahantiff/PheKnowLator/pkt/bnode/`. This namespace is used for all existing `BNode` or anonymous nodes and is applied to these types of entities prior to subsetting an input graph.  

To remove the second type of namespacing from `BNode` that are part of the original ontologies used in each build, you can run the code shown below:

``` python

from pkt.utils import removes_namespace_from_bnodes

# remove bnode namespaces
updated_graph = removes_namespace_from_bnodes(org_graph) 

```

<table>
<th align="center">File</th>  
<th align="center">File Description</th>
</tr>  
<tr>
  <td> PheKnowLator_MergedOntologies.owl</td>
  <td> This RDF/XML formatted file only contains the baseline set of cleaned merged ontologies.</td>	  
</tr>
<tr>
  <td> XXXX_OWL_LogicOnly.nt</td>
  <td> This N-Triples formatted file contains the logical axioms for the baseline set of cleaned merged ontologies and all non-ontology edges. It does not contains any annotation assertions (i.e. metadata like labels, definitions, and synonyms). This file contains the minimum logical subset needed to run a deductive logic reasoner.</td>	  
</tr>
<tr>
  <td> XXXX_OWL_AnnotationsOnly.nt</td>
  <td> This N-Triples formatted file contains annotation assertions (i.e. metadata like labels, definitions, and synonyms) for the baseline set of cleaned merged ontologies and all non-ontology edges.</td>	  
</tr>
<tr>
  <td> XXXX_OWL.nt</td>
  <td> This N-Triples formatted file contains the baseline set of cleaned merged ontologies and all non-ontology edges. It also contains all annotation assertions (i.e. metadata like labels, definitions, and synonyms). This file contains all OWL semantics needed to run a deductive logic reasoner.</td>	  
</tr>
<tr>
  <td align="center" colspan="2"><b>OWL-NETS Base</b><br>The OWL-NETS files have undergone a transformation decodes all OWL semantics in order to create a graph that only contains biologically relevant nodes and edges and is much more useful for inductive types of machine learning. For more information on this transformation see: <i>https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0</i></td>
</tr>
<tr>
  <td>XXXX_noOWL_OWLNETS.nt</td>
  <td>This N-Triples formatted file contains the OWL-NETS transformed build (the build that's transformed is the build stored in the  XXXX_inverseRelations_OWL.owl file.</td>
</tr>
<tr>
  <td> XXXX_noOWL_OWLNETS_NetworkxMultiDiGraph.gpickle</td>
  <td> This file is a NetworkX MultiDiGraph representation of the same content that is stored in the XXXX_inverseRelations_noOWL_OWLNETS.nt file. Note that this representation includes keys for nodes and edges (node: key = URI; edge: predicate_key = MD5 hash of triple "s_uri" + "p_uri" + "o_uri"). Each edge also has a default weight of 0.0.</td>
</tr>
<tr>
  <td> XXXX_noOWL_OWLNETS_decoding_dict.pkl</td>
  <td> This dictionary stores details about the OWL-NETS transformation. Specifically, it contains metadata that can be used to reverse the transformation.</td>
</tr>
<tr>
  <td> XXXX_noOWL_Triples_Identifiers.txt</td>
  <td> This tab-delimited text file contains the same information as the .nt and .gpickle files, but is organized into a common format used for many graph representational learning algorithms. The file contains three columns, one for each part of a triple (i.e. subject, predicate, object), where each identifier is the full resolvable URI.</td>
</tr>
<tr>
  <td> XXXX_noOWL_Triples_Integers.txt</td>
  <td> This tab-delimited text file contains the same information as the .nt and .gpickle files, but is organized into a common format used for many graph representational learning algorithms. The file contains three columns, one for each part of a triple (i.e. subject, predicate, object), where each identifier is the full resolvable URI. The primary difference between this file and the _idenitfiers file is that the identifier URIs have been mapped to integers.</td>
</tr>
<tr>
  <td> XXXX_noOWL_Triples_Integer_Identifier_Map.json</td>
  <td> This JSON file contains a dictionary where the keys are node identifiers and the values are integers. It stores the conversion from the _indentifiers file to the _integers file.</td>
</tr>
<tr>
  <td> XXXX_noOWL_NodeLabels.txt</td>
  <td> This tab-delimited .txt file contains metadata on all nodes and relations in the N-Triples, gpickle, and _identifiers files. It contains the following columns: (1) entity_type (e.g. "NODES", "RELATIONS", or "NA" if not a owl:Class, owl:NamedIndividual, owl:ObjectProperty, or owl:AnnotationProperty); (2) integer_id (e.g. 1 - the integer used to represent this URI in the Edge List output -- matches the integer assignment from the _integers file); (3) entity_uri (e.g. "GO_0048252"); (4) label (e.g. "lauric acid metabolic process"); (5) description/definition (e.g. "The chemical reactions and pathways involving lauric acid, a fatty acid with the formula CH3(CH2)10COOH. Derived from vegetable sources."); and (6) synonym (e.g. "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic acid metabolism").<br><br>NOTE. For all non-OWL-NETS builds, there will be entries in this file that contain values of NA for the entity_type column. This is expected for these types of builds; a value of NA is used for all nodes and relations that are not an owl:Class, owl:NamedIndividual, owl:ObjectProperty or owl:AnnotationProperty.</td>
</tr>
<tr>
  <td align="center" colspan="2"><b>Purified OWL-NETS</b><br>The purified version of an OWL-NETS build is designed to convert the base OWL-NETS build into a version that is completing consistent with a specific construction approach. For example, if the build is instance-based, then all rdfs:subClassOf relations are converted to rdf:type and for all triples where an rdfs:subClassOf relation occurred we add rdf:type relations between the object of this triple and all of it's ancestors. For a subclass-based build, we implement the same procedure but replace all occurrences of rdf:type with rdfs:subClassOf. Please note that these build types are considered experimental as we are still in the process of fully testing them.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_OWLNETS.nt</td>
  <td> This N-Triples formatted file contains the purified OWL-NETS transformed build (the build that's transformed is the build stored in the XXXX_OWL.owl file.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_OWLNETS_NetworkxMultiDiGraph.gpickle</td>
  <td> This file is a NetworkX MultiDiGraph representation of the same content that is stored in the XXXX_inverseRelations_noOWL_OWLNETS.nt file. Note that this representation includes keys for nodes and edges (node: key = URI; edge: predicate_key = MD5 hash of triple "s_uri" + "p_uri" + "o_uri"). Each edge also has a default weight of 0.0.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_OWLNETS_decoding_dict.pkl</td>
  <td> This dictionary stores details about the purified OWL-NETS transformation. Specifically, it contains metadata that can be used to reverse the transformation.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_Triples_Identifiers.txt</td>
  <td> This tab-delimited text file contains the same information as the .nt and .gpickle files, but is organized into a common format used for many graph representational learning algorithms. The file contains three columns, one for each part of a triple (i.e. subject, predicate, object), where each identifier is the full resolvable URI.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_Triples_Integers.txt</td>
  <td> This tab-delimited text file contains the same information as the .nt and .gpickle files, but is organized into a common format used for many graph representational learning algorithms. The file contains three columns, one for each part of a triple (i.e. subject, predicate, object), where each identifier is the full resolvable URI. The primary difference between this file and the _idenitfiers file is that the identifier URIs have been mapped to integers.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_Triples_Integer_Identifier_Map.json</td>
  <td> This JSON file contains a dictionary where the keys are node identifiers and the values are integers. It stores the conversion from the _indentifiers file to the _integers file.</td>
</tr>
<tr>
  <td> XXXX_noOWL_<<Construction Approach>>_purified_NodeLabels.txt</td>
  <td> This tab-delimited .txt file contains metadata on all nodes and relations in the N-Triples, gpickle, and _identifiers files. It contains the following columns: (1) entity_type (e.g. "NODES", "RELATIONS", or "NA" if not a owl:Class, owl:NamedIndividual, owl:ObjectProperty, or owl:AnnotationProperty); (2) integer_id (e.g. 1 - the integer used to represent this URI in the Edge List output -- matches the integer assignment from the _integers file); (3) entity_uri (e.g. "GO_0048252"); (4) label (e.g. "lauric acid metabolic process"); (5) description/definition (e.g. "The chemical reactions and pathways involving lauric acid, a fatty acid with the formula CH3(CH2)10COOH. Derived from vegetable sources."); and (6) synonym (e.g. "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic acid metabolism").<br><br>NOTE. For all non-OWL-NETS builds, there will be entries in this file that contain values of NA for the entity_type column. This is expected for these types of builds; a value of NA is used for all nodes and relations that are not an owl:Class, owl:NamedIndividual, owl:ObjectProperty or owl:AnnotationProperty.</td>
</tr>	
</table>   

<br>

<!--
_KNOWLEDGE GRAPH DATA_  
- <u>Knowledge Graphs</u>: The knowledge graph can be downloaded in several different formats:    
  - [`RDFLib Graph`](https://rdflib.readthedocs.io/) serialized and saved as `.owl` file
  - [`RDFLib Annotation Graph`](https://rdflib.readthedocs.io/) serialized and saved as `.nt` file that only contains annotation assertions
  - [`Networkx MultiDiGraph`](https://networkx.github.io/documentation/networkx-1.10/reference/classes.multidigraph.html) saved as an `.gpickle` file.  Note that this representation includes keys for nodes and edges (node: `key` = URI; edge: `predicate_key` = MD5 hash of triple `"s_uri" + "p_uri" + "o_uri"`). Each edge also has a default weight of `0.0`.   
- <u> OWL-NETS Results</u>: A pickled (`.pickle`) nested dictionary where each outer key is an `anonymous node` and the two inner keys contain: (1) a dictionary of `owl-encoded` triples and (2) a set of `owl-decoded` triples.   

_EDGE LIST DATA_  
Three different types of files are included in the table below:  
- <u>Integer Labels</u>: a tab-delimited `.txt` file containing three columns, one for each part of a triple (i.e. subject, predicate, object). The subject, predicate, and object identifiers have been mapped to integers.  
- <u>Identifier Labels</u>: a tab-delimited `.txt` file containing three columns, one for each part of a triple (i.e. subject, predicate, object). Both the subject and object identifiers have not been mapped to integers.  
- <u>Identifier-Integer Map</u>: a `.json` file containing a dictionary where the keys are node identifiers and the values are integers.

_ENTITY METADATA_  
Each file is a tab-delimited `.txt` file that contains the following columns:  
- `entity_type` (e.g. "NODES", "RELATIONS", or "NA" if not a `owl:Class`, `owl:NamedIndividual`, `owl:ObjectProperty`, or `owl:AnnotationProperty`)  
- `integer_id` (e.g. 1 - the integer used to represent this URI in the Edge List output)  
- `entity_uri` (e.g. "GO_0048252")  
- `label` (e.g. "lauric acid metabolic process")  
- `description/definition` (e.g. "The chemical reactions and pathways involving lauric acid, a fatty acid with the formula CH3(CH2)10COOH. Derived from vegetable sources.")  
- `synonym` (e.g. "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic acid metabolism")

*NOTE.* For knowledge graphs that do not employ OWL decoding, there will be entries with values of `NA` for `entity_type`. This is expected for these types of builds; a value of `NA` is used for all nodes and relations that are not an `owl:Class`, `owl:NamedIndividual`, or `owl:ObjectProperty`.

!-->

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction)    

***
