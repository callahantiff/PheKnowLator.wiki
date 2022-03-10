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

Please also note that for all builds prior to `v3.0.2`, there are `2,008` nodes in the `NodeLabels.txt` files that contain foreign characters. While there is now code in place to prevent this error from happening in the future, there is also a solution to account for the prior builds. The ([`bad_node_patch.json`](https://storage.googleapis.com/pheknowlator/archived_builds/bad_node_patch.json)) file contains a dictionary where the outer keys are the `entity_uri` and the puter values are another dictionary where the inner keys are `label` and `description/definition` and the inner values for these inner keys are the updated strings without foreign characters. An example of this dictionary is shown below:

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

##### Table. Knowledge Graph Build Output  

<table>
<tr>
  <th align="center">File</th>
  <th colspan="2" align="center">Details</th>
</tr>  
<tr>
  <td rowspan="2"><code>PheKnowLator_MergedOntologies.owl</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This RDF/XML formatted file only contains the baseline set of cleaned merged ontologies.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
&lt;?xml version="1.0"?&gt;
&lt;rdf:RDF xmlns="http://purl.obolibrary.org/obo/chebi.owl#"
     xml:base="http://purl.obolibrary.org/obo/chebi.owl"
     xmlns:chebi="http://purl.obolibrary.org/obo/chebi/"
     xmlns:refont="http://purl.obolibrary.org/obo/uberon/refont/"
     xmlns:obo2="http://www.geneontology.org/formats/oboInOwl#http://purl.obolibrary.org/obo/"
     xmlns:owl="http://www.w3.org/2002/07/owl#"
     xmlns:cellline1="http://www.ebi.ac.uk/cellline#"
     xmlns:xsd="http://www.w3.org/2001/XMLSchema#"
     xmlns:swrlb="http://www.w3.org/2003/11/swrlb#"
... &gt;
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td colspan="3"><b>OWL Builds</b><br>The OWL builds store the complete expressive graph for either the <code>subclass</code> or <code>instance</code> builds.</td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_LogicOnly.nt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This N-Triples formatted file contains the logical axioms for the baseline set of cleaned merged<br>
	  ontologies and all non-ontology edges. It does not contains any annotation assertions (i.e., metadata<br>
	  like labels, definitions, and synonyms). This file contains the minimum logical subset needed to run<br>
	  a deductive logic reasoner.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N1008c5d52d72c407c8e1fe6960cc079c&gt; &lt;http://purl.obolibrary.org/obo/RO_0002511&gt; &lt;https://github.com/callahantiff/PheKnowLator/pkt/Ndd2e5c34e5200f57748b92ce48e01e97&gt; .
&lt;http://purl.obolibrary.org/obo/HP_0025154&gt; &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#type&gt; &lt;http://www.w3.org/2002/07/owl#Class&gt; .
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N354f816a252cbb880e55791e2f6c6c57&gt; &lt;http://purl.obolibrary.org/obo/RO_0002606&gt; &lt;https://github.com/callahantiff/PheKnowLator/pkt/N3390f9ec251ef7dc03acc8f7131f44dd&gt; .
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N99e5d2b45fed4e35dfeca4adc3efd5f6&gt; &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#type&gt; &lt;http://www.w3.org/2002/07/owl#NamedIndividual&gt; .
&lt;http://purl.obolibrary.org/obo/UBERON_0034871&gt; &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt; &lt;https://github.com/callahantiff/PheKnowLator/pkt/bnode/Naaf1e1ac9eb14bae931889cdfadf1fb2&gt; .
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_AnnotationsOnly.nt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This N-Triples formatted file contains annotation assertions (i.e., metadata like labels,<br>
	  definitions, and synonyms) for the baseline set of cleaned merged ontologies and all<br>
	  non-ontology edges.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000504742&gt; &lt;http://www.w3.org/2000/01/rdf-schema#label&gt; "SLC4A9-202" .
&lt;http://purl.obolibrary.org/obo/CLO_0017167&gt; &lt;http://www.w3.org/2000/01/rdf-schema#seeAlso&gt; "OMIM: 168600"^^&lt;http://www.w3.org/2001/XMLSchema#string&gt; .
&lt;https://github.com/callahantiff/PheKnowLator/pkt/bnode/N3794abf456e345b3bb974563deb1e42d&gt; &lt;http://www.geneontology.org/formats/oboInOwl#hasDbXref&gt; "MESH:D000820"^^&lt;http://www.w3.org/2001/XMLSchema#string&gt; .
&lt;http://purl.obolibrary.org/obo/GO_1990556&gt; &lt;http://www.geneontology.org/formats/oboInOwl#created_by&gt; "vw" .
&lt;http://purl.obolibrary.org/obo/UBERON_0004784&gt; &lt;http://www.geneontology.org/formats/oboInOwl#hasExactSynonym&gt; "lower chamber of heart anatomical wall" .
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL.nt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This N-Triples formatted file contains the baseline set of cleaned merged ontologies and<br>
	  all non-ontology edges. It contains the minimum logical subset (<code>XXXX_OWL_LogicOnly.nt</code>)<br>
	  and all annotation assertions (<code>XXXX_OWL_AnnotationsOnly.nt</code>). This file contains all OWL<br>
	  semantics needed to run a deductive logic reasoner.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000504742&gt; &lt;http://www.w3.org/2000/01/rdf-schema#label&gt; "SLC4A9-202" .
&lt;http://purl.obolibrary.org/obo/CLO_0017167&gt; &lt;http://www.w3.org/2000/01/rdf-schema#seeAlso&gt; "OMIM: 168600"^^&lt;http://www.w3.org/2001/XMLSchema#string&gt; .
&lt;https://github.com/callahantiff/PheKnowLator/pkt/bnode/N3794abf456e345b3bb974563deb1e42d&gt; &lt;http://www.geneontology.org/formats/oboInOwl#hasDbXref&gt; "MESH:D000820"^^&lt;http://www.w3.org/2001/XMLSchema#string&gt; .
&lt;http://purl.obolibrary.org/obo/GO_1990556&gt; &lt;http://www.geneontology.org/formats/oboInOwl#created_by&gt; "vw" .
&lt;http://purl.obolibrary.org/obo/UBERON_0004784&gt; &lt;http://www.geneontology.org/formats/oboInOwl#hasExactSynonym&gt; "lower chamber of heart anatomical wall".
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_NetworkxMultiDiGraph.gpickle</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This file is a NetworkX MultiDiGraph representation of the same content that is stored in<br>
	  the <code>XXXX_OWL.nt</code> file. Note that this representation includes keys for nodes and edges<br>
	  (<code>node: key = URI; edge: predicate_key = MD5hash("s_uri" + "p_uri" + "o_uri")</code>).<br>
	  Each edge also has a default weight of 0.0.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>Encoded File format; No preview. See <a href="https://networkx.org/documentation/stable/reference/readwrite/gpickle.html"> https://networkx.org/documentation/stable/reference/readwrite/gpickle.html</a> for more details.<br>Or see, an example before:<br><br>
<pre><code>import networkx as nx
from rdflib import URIRef
# read in graph
f = 'XXXX_OWL_NetworkxMultiDiGraph.gpickle'
kg = nx.read_gpickle(f)
# look up nodes
kg[URIRef('http://purl.obolibrary.org/obo/CHEBI_73558')]
kg[URIRef('http://purl.obolibrary.org/obo/CHEBI_28940')]
</code></pre></td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_Triples_Identifiers.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited text file contains the same information as the <code>.nt</code> and <code>.gpickle</code> files,<br>
	  but is organized into a common format used by many graph representation learning algorithms.<br>
	  The file contains three columns, one for each part of a triple (i.e., subject, predicate, object),<br>
	  where each identifier is the full resolvable URI.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
subject   predicate   object
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N1f1d61aed39aa7c2fd9ad2b40a23dce0&gt;	&lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#type&gt;	&lt;http://www.w3.org/2002/07/owl#NamedIndividual&gt;
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N4e21b014fe4347facaec2a309eafcf3b&gt;	&lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#type&gt;	&lt;http://purl.obolibrary.org/obo/UBERON_0008952&gt;
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N4e756731643dcfdc7fbb6cc6aa898b59&gt;	&lt;http://purl.obolibrary.org/obo/RO_0002200&gt;	&lt;https://github.com/callahantiff/PheKnowLator/pkt/N855ce51e1cbada67ff58bac057e628cc&gt;
&lt;https://github.com/callahantiff/PheKnowLator/pkt/N016dbc163f9535349d961768267afe35&gt;	&lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#type&gt;	&lt;http://www.w3.org/2002/07/owl#NamedIndividual&gt;
&lt;http://purl.obolibrary.org/obo/CHEBI_154851&gt;	&lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt;	&lt;http://purl.obolibrary.org/obo/CHEBI_50699&gt;
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_Triples_Integers.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited text file contains the same information as the <code>.nt</code> and <code>.gpickle</code> files<br>
	  but is organized into a common format used by many graph representation learning algorithms.<br>
	  The file contains three columns, one for each part of a triple (i.e., subject, predicate, object),<br>
	  where each identifier is the full resolvable URI. The primary difference between this file and the<br>
	  <code>XXXX_OWL_Triples_Identifiers.txt</code> file is that the identifier URIs have been mapped to integers.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
subject   predicate   object
1	2	3
4	2	5
6	7	8
9	2	3
10	11	12
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_Triples_Integer_Identifier_Map.json</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This JSON file contains a dictionary where the keys are node identifiers and the values are integers.<br>
	  It stores the conversion from the <code>XXXX_OWL_Triples_Identifiers.txt</code> file to the<br>
	  <code>XXXX_OWL_Triples_Integers.txt</code> file.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
{"&lt;https://github.com/callahantiff/PheKnowLator/pkt/N55ef15b2f8a12726db7caa5567c2632f&gt;": 398640,
"&lt;https://github.com/callahantiff/PheKnowLator/pkt/Nd3e86eb584157041fa49617139ce5d4c&gt;": 398641,
"&lt;https://github.com/callahantiff/PheKnowLator/pkt/N36f2ad24b20497da3d219f819ee7e37c&gt;": 398642,
"&lt;https://github.com/callahantiff/PheKnowLator/pkt/N13fc5884c3f7e166f5bc2469f79f4b01&gt;": 398643,
"&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000409200&gt;": 398644
...}
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWL_NodeLabels.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td> This tab-delimited <code>.txt</code> file contains metadata on all nodes and relations in the N-Triples, gpickle, and<br>
	  <code>XXXX_OWL_Triples_Identifiers.txt</code> files. It contains the following columns: <br>
<ol>
<li>entity_type (e.g., "NODES", "RELATIONS", or "NA" if not a <code>owl:Class</code>, <code>owl:NamedIndividual</code>,<br>
	<code>owl:ObjectProperty</code>, or <code>owl:AnnotationProperty</code>)</li>
<li>integer_id (e.g., 1 - the integer used to represent this URI in the Edge List output -- matches the<br>
	integer assignment from the <code>XXXX_OWL_Triples_Integers.txt</code> file)</li>
<li>entity_uri (e.g., "GO_0048252")</li>
<li>label (e.g. "lauric acid metabolic process")</li>
<li>description/definition (e.g., "The chemical reactions and pathways involving lauric acid, a fatty<br>
	acid with the formula CH3(CH2)10COOH. Derived from vegetable sources.")</li>
<li>synonym (e.g., "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic<br>
	acid metabolism")</li>
</ol>
<br>
<i>NOTE.</i> There will be entries in this file that contain values of "NA" for the <code>entity_type</code> column. This<br>
is expected for these types of builds; a value of "NA" is used for all nodes and relations that are not<br>
an <code>owl:Class</code>, <code>owl:NamedIndividual</code>, <code>owl:ObjectProperty</code> or <code>owl:AnnotationProperty</code>.</td>
</tr></td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
entity_type   integer_id   entity_uri   label   description/definition   synonym
NODES   375312   &lt;http://www.ncbi.nlm.nih.gov/gene/58155&gt;   PTBP2 (human)   A protein coding gene PTBP2 in human.   None
NODES   6297907   &lt;https://www.ncbi.nlm.nih.gov/snp/rs10902762&gt;   NM_000203.5(IDUA):c.60G&gt;A (p.Ala20=)   This variant is a germline/unknown single nucleotide variant located on chromosome 4 (NC_000004.12, start:987144/stop:987144 positions, cytogenetic location:4p16.3) and has clinical significance 'Benign'. This entry is for the GRCh38 and was last reviewed on Nov 26, 2020 with review status 'criteria provided, multiple submitters, no conflicts'None
NA   7892255   &lt;https://github.com/callahantiff/PheKnowLator/pkt/N707b36b2731f5ca97561eeb17e1fb039&gt;   NA   NA   NA
RELATIONS   2057563   &lt;http://purl.obolibrary.org/obo/RO_0002002&gt;   has boundary   a relation between a material entity and a 2D immaterial entity (the boundary), in which the boundary delimits the material entity   None
RELATIONS   958453   &lt;http://purl.obolibrary.org/obo/RO_0002444&gt;   parasite of   None   direct parasite of
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td colspan="3"><b>OWL-NETS Builds</b><br>
	  The OWL-NETS files have undergone a transformation decodes all OWL semantics in order to create a<br>
	  graph that only contains biologically relevant nodes and edges and is much more useful for inductive<br>
	  types of machine learning. For more information on this transformation see:<br><a href="https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0">https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0</a></i></td>
</tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS.nt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This N-Triples formatted file contains the OWL-NETS transformed build.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
&lt;http://purl.obolibrary.org/obo/MONDO_0014305&gt; &lt;http://purl.obolibrary.org/obo/RO_0002200&gt; &lt;http://purl.obolibrary.org/obo/HP_0001336&gt; .
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000649544&gt; &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt; &lt;http://purl.obolibrary.org/obo/SO_0000673&gt; .
&lt;http://purl.obolibrary.org/obo/CHEBI_154851&gt; &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt; &lt;http://purl.obolibrary.org/obo/CHEBI_50699&gt; .
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000422544&gt; &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt; &lt;http://purl.obolibrary.org/obo/SO_0001217&gt; .
&lt;http://purl.obolibrary.org/obo/CHEBI_50131&gt; &lt;http://purl.obolibrary.org/obo/RO_0002436&gt; &lt;http://purl.obolibrary.org/obo/GO_0010604&gt; .
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_NetworkxMultiDiGraph.gpickle</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This file is a NetworkX MultiDiGraph representation of the same content that is stored in<br>
	  the <code>XXXX_noOWL_OWLNETS.nt</code> file. Note that this representation includes keys for nodes and<br>
	  edges (<code>node: key = URI; edge: predicate_key = MD5hash("s_uri" + "p_uri" + "o_uri")</code>).<br>
	  Each edge also has a default weight of 0.0.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>Encoded File format; No preview. See <a href="https://networkx.org/documentation/stable/reference/readwrite/gpickle.html"> https://networkx.org/documentation/stable/reference/readwrite/gpickle.html</a> for more details.<br>Or see, an example before:<br><br>
<pre><code>import networkx as nx
from rdflib import URIRef
# read in graph
f = 'XXXX_OWLNETS_NetworkxMultiDiGraph.gpickle'
kg = nx.read_gpickle(f)
# look up nodes
kg[URIRef('http://purl.obolibrary.org/obo/CHEBI_73558')]
kg[URIRef('http://purl.obolibrary.org/obo/CHEBI_28940')]
</code></pre></td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_decoding_dict.pkl</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This dictionary stores details about the OWL-NETS transformation. Specifically, it<br>
	  contains metadata that can be used to reverse the transformation.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
{disjointWith:
	(rdflib.term.BNode('N0fb945ed26b14180907e29b5ffa1403e'), rdflib.term.URIRef('http://www.w3.org/2002/07/owl#disjointWith'), rdflib.term.BNode('N4a694a93a05843c3a0492587318538ca')),
	(rdflib.term.URIRef('http://purl.obolibrary.org/obo/MONDO_0033946'), rdflib.term.URIRef('http://www.w3.org/2002/07/owl#disjointWith'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/MONDO_0033947')),
	(rdflib.term.URIRef('http://purl.obolibrary.org/obo/UBERON_0001628'), rdflib.term.URIRef('http://www.w3.org/2002/07/owl#disjointWith'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/UBERON_0006764'))
filtered_triples:
	(rdflib.term.URIRef('https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000641330'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/RO_0001025'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/UBERON_0000178')),
	(rdflib.term.URIRef('http://www.ncbi.nlm.nih.gov/gene/23362'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/RO_0002511'), rdflib.term.URIRef('https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000518315')),
	(rdflib.term.URIRef('http://purl.obolibrary.org/obo/PR_Q6ZVK8'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/RO_0002436'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/CHEBI_63715'))
... }
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_Triples_Identifiers.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited text file contains the same information as the <code>.nt</code> and <code>.gpickle</code> files,<br>
	  but is organized into a common format used by many graph representation learning algorithms.<br>
	  The file contains three columns, one for each part of a triple (i.e., subject, predicate, object),<br>
	  where each identifier is the full resolvable URI.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
subject   predicate   object
&lt;http://purl.obolibrary.org/obo/MONDO_0014305&gt;   &lt;http://purl.obolibrary.org/obo/RO_0002200&gt;   &lt;http://purl.obolibrary.org/obo/HP_0001336&gt;
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000649544&gt;   &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt;   &lt;http://purl.obolibrary.org/obo/SO_0000673&gt;
&lt;http://purl.obolibrary.org/obo/CHEBI_154851&gt;   &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt;   &lt;http://purl.obolibrary.org/obo/CHEBI_50699&gt;
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000422544&gt;   &lt;http://www.w3.org/2000/01/rdf-schema#subClassOf&gt;   &lt;http://purl.obolibrary.org/obo/SO_0001217&gt;
&lt;http://purl.obolibrary.org/obo/CHEBI_50131&gt;   &lt;http://purl.obolibrary.org/obo/RO_0002436&gt;   &lt;http://purl.obolibrary.org/obo/GO_0010604&gt;
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_Triples_Integers.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited text file contains the same information as the <code>.nt</code> and <code>.gpickle</code> files,<br>
	  but is organized into a common format used by many graph representation learning algorithms.<br>
	  The file contains three columns, one for each part of a triple (i.e., subject, predicate, object),<br>
	  where each identifier is the full resolvable URI. The primary difference between this file and the<br> <code>XXXX_noOWL_Triples_Identifiers.txt</code> file is that the identifier URIs have been mapped to integers.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
subject   predicate   object
1   2   3
4   5   6
7   5   8
9   5   10
11   12   13
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_Triples_Integer_Identifier_Map.json</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This JSON file contains a dictionary where the keys are node identifiers and the values are integers.<br>
	  It stores the conversion from the <code>XXXX_noOWL_Triples_Identifiers.txt</code> file to the<br>
	  <code>XXXX_noOWL_Triples_Integers.txt</code> file.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
{"&lt;http://purl.obolibrary.org/obo/CHEBI_59626&gt;": 763807,
"&lt;http://purl.obolibrary.org/obo/CHEBI_138446&gt;": 763808,
"&lt;http://purl.obolibrary.org/obo/GO_0039685&gt;": 763809,
"&lt;http://purl.obolibrary.org/obo/CHEBI_37269&gt;": 763810,
"&lt;http://purl.obolibrary.org/obo/HP_0025531&gt;": 763811
...}
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_NodeLabels.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited <code>.txt</code> file contains metadata on all nodes and relations in the N-Triples, gpickle,<br>
	  and <code>XXXX_OWLNETS_Triples_Identifiers.txt</code> files. It contains the following columns:<br>
<ol>
<li>entity_type (e.g., "NODES", "RELATIONS", or "NA" if not a <code>owl:Class</code>, <code>owl:NamedIndividual</code>,<br>
	<code>owl:ObjectProperty</code>, or <code>owl:AnnotationProperty</code>)</li>
<li>integer_id (e.g., 1 - the integer used to represent this URI in the Edge List output -- matches the<br>
	integer assignment from the <code>XXXX_noOWL_Triples_Integers.txt</code> file)</li>
<li>entity_uri (e.g., "GO_0048252")</li>
<li>label (e.g., "lauric acid metabolic process")</li>
<li>description/definition (e.g., "The chemical reactions and pathways involving lauric acid, a fatty<br>
	acid with the formula CH3(CH2)10COOH. Derived from vegetable sources.")</li>
<li>synonym (e.g., "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic<br>
	acid metabolism")</li>
</ol></td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
entity_type   integer_id   entity_uri   label   description/definition   synonym
NODES   260743   &lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000651614&gt;   IL6ST-216   Transcript IL6ST-216 is classified as type 'nonsense_mediated_decay'.   None
NODES   289592   &lt;https://www.ncbi.nlm.nih.gov/snp/rs116659770&gt;   NM_001440.4(EXTL3):c.1324G&gt;C (p.Val442Leu)   This variant is a germline single nucleotide variant located on chromosome 8 (NC_000008.11, start:28717383/stop:28717383 positions, cytogenetic location:8p21.1) and has clinical significance 'Benign/Likely benign'. This entry is for the GRCh38 and was last reviewed on Nov 20, 2020 with review status 'criteria provided, multiple submitters, no conflicts'.   None
NODES   45199   &lt;https://www.ncbi.nlm.nih.gov/snp/rs375573986&gt;   NM_000098.3(CPT2):c.399A&gt;G (p.Pro133=)   This variant is a germline single nucleotide variant located on chromosome 1 (NC_000001.11, start:53210073/stop:53210073 positions, cytogenetic location:1p32.3) and has clinical significance 'Likely benign'. This entry is for the GRCh38 and was last reviewed on Aug 30, 2020 with review status 'criteria provided, multiple submitters, no conflicts'.   None
RELATIONS   107080   &lt;http://purl.obolibrary.org/obo/RO_0002492&gt;   existence ends during   Relation between continuant c and occurrent s, such that every instance of c ceases to exist during some s, if it does not die prematurely.   ceases_to_exist_during
RELATIONS   189912   &lt;http://purl.obolibrary.org/obo/VO_0000529&gt;   has vaccine adjuvant   a type of 'has vaccine component' relation that is specifically for vaccine adjuvant component   None
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td colspan="3"><b>Purified OWL-NETS Builds</b><br>
	  The purified version of an OWL-NETS build is designed to convert the base OWL-NETS build into a version<br>
	  that is completing consistent with a specific construction approach. For example, if the build is<br>
	  <code>instance</code>-based, then all <code>rdfs:subClassOf</code> relations are converted to <code>rdf:type</code> and for all triples where<br>
	  an <code>rdfs:subClassOf</code> relation occurred we add <code>rdf:type</code> relations between the object of this triple and all<br>
	  of its ancestors. For a <code>subclass</code>-based build, we implement the same procedure but replace all occurrences<br>
	  of <code>rdf:type</code> with <code>rdfs:subClassOf</code>. Please note that these build types are considered experimental as we are<br>
	  still in the process of fully testing them.</td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_OWLNETS.nt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This N-Triples formatted file contains the purified OWL-NETS transformed build.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
&lt;http://purl.obolibrary.org/obo/MONDO_0014305&gt; &lt;http://purl.obolibrary.org/obo/RO_0002200&gt; &lt;http://purl.obolibrary.org/obo/HP_0001336&gt; .
&lt;http://purl.obolibrary.org/obo/CHEBI_50131&gt; &lt;http://purl.obolibrary.org/obo/RO_0002436&gt; &lt;http://purl.obolibrary.org/obo/GO_0010604&gt; .
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000551077&gt; &lt;http://purl.obolibrary.org/obo/RO_0001025&gt; &lt;http://purl.obolibrary.org/obo/CLO_0000652&gt; .
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000672281&gt; &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#type&gt; &lt;http://purl.obolibrary.org/obo/SO_0001503&gt; .
&lt;http://purl.obolibrary.org/obo/MONDO_0011070&gt; &lt;http://purl.obolibrary.org/obo/RO_0002200&gt; &lt;http://purl.obolibrary.org/obo/HP_0002714&gt; .
...
</code></pre>
  </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_NetworkxMultiDiGraph.gpickle</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This file is a NetworkX MultiDiGraph representation of the same content that is stored in the<br>
	  <code>XXXX_OWLNETS_XXXX_purified_OWLNETS.nt</code> file. Note that this representation includes keys for nodes<br>
	  and edges (<code>node: key = URI; edge: predicate_key = MD5hash("s_uri" + "p_uri" + "o_uri")</code>). Each edge<br>
	  also has a default weight of 0.0.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>Encoded File format; No preview. See <a href="https://networkx.org/documentation/stable/reference/readwrite/gpickle.html"> https://networkx.org/documentation/stable/reference/readwrite/gpickle.html</a> for more details.<br>Or see, an example before:<br><br>
<pre><code>import networkx as nx
from rdflib import URIRef
# read in graph
f = 'XXXX_OWLNETS_XXXX_purified_NetworkxMultiDiGraph.gpickle'
kg = nx.read_gpickle(f)
# look up nodes
kg[URIRef('http://purl.obolibrary.org/obo/CHEBI_73558')]
kg[URIRef('http://purl.obolibrary.org/obo/CHEBI_28940')]
</code></pre></td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_decoding_dict.pkl</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This dictionary stores details about the purified OWL-NETS transformation. Specifically, it<br>
	  contains metadata that can be used to reverse the transformation.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
  <td>
 <pre><code>
{disjointWith:
	(rdflib.term.BNode('N0fb945ed26b14180907e29b5ffa1403e'), rdflib.term.URIRef('http://www.w3.org/2002/07/owl#disjointWith'), rdflib.term.BNode('N4a694a93a05843c3a0492587318538ca')),
	(rdflib.term.URIRef('http://purl.obolibrary.org/obo/MONDO_0033946'), rdflib.term.URIRef('http://www.w3.org/2002/07/owl#disjointWith'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/MONDO_0033947')),
	(rdflib.term.URIRef('http://purl.obolibrary.org/obo/UBERON_0001628'), rdflib.term.URIRef('http://www.w3.org/2002/07/owl#disjointWith'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/UBERON_0006764'))
filtered_triples:
	(rdflib.term.URIRef('https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000641330'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/RO_0001025'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/UBERON_0000178')),
	(rdflib.term.URIRef('http://www.ncbi.nlm.nih.gov/gene/23362'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/RO_0002511'), rdflib.term.URIRef('https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000518315')),
	(rdflib.term.URIRef('http://purl.obolibrary.org/obo/PR_Q6ZVK8'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/RO_0002436'), rdflib.term.URIRef('http://purl.obolibrary.org/obo/CHEBI_63715'))
... }
 </code></pre>
 </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_Triples_Identifiers.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited text file contains the same information as the <code>.nt</code> and <code>.gpickle</code> files,<br>
	  but is organized into a common format used by many graph representation learning algorithms.<br>
	  The file contains three columns, one for each part of a triple (i.e., subject, predicate, object),<br>
	  where each identifier is the full resolvable URI.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
 <td>
 <pre><code>
subject   predicate   object
&lt;http://purl.obolibrary.org/obo/MONDO_0014305&gt;   &lt;http://purl.obolibrary.org/obo/RO_0002200&gt;   &lt;http://purl.obolibrary.org/obo/HP_0001336&gt;
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000649544&gt;   &lt;http://www.w3.org/2000/01/rdf#type&gt;   &lt;http://purl.obolibrary.org/obo/SO_0000673&gt;
&lt;http://purl.obolibrary.org/obo/CHEBI_154851&gt;   &lt;http://www.w3.org/2000/01/rdf#type&gt;   &lt;http://purl.obolibrary.org/obo/CHEBI_50699&gt;
&lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000422544&gt;   &lt;http://www.w3.org/2000/01/rdf#type&gt;   &lt;http://purl.obolibrary.org/obo/SO_0001217&gt;
&lt;http://purl.obolibrary.org/obo/CHEBI_50131&gt;   &lt;http://purl.obolibrary.org/obo/RO_0002436&gt;   &lt;http://purl.obolibrary.org/obo/GO_0010604&gt;
...
 </code></pre>
 </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_Triples_Integers.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This tab-delimited text file contains the same information as the <code>.nt</code> and <code>.gpickle</code> files,<br>
	  but is organized into a common format used by many graph representation learning algorithms.<br>
	  The file contains three columns, one for each part of a triple (i.e., subject, predicate, object),<br>
	  where each identifier is the full resolvable URI. The primary difference between this file and the<br>
	  <code>XXXX_OWLNETS_XXXX_purified_Triples_Identifiers.txt</code> file is that the identifier URIs have been<br>
	  mapped to integers.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
 <td>
 <pre><code>
subject   predicate   object
1   2   3
4   5   6
7   5   8
9   5   10
11   12   13
...
 </code></pre>
 </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_Triples_Integer_Identifier_Map.json</code></td>
  <td rowspan="1"><i>Description</i></td>
  <td>This JSON file contains a dictionary where the keys are node identifiers and the values are integers.<br>
	  It stores the conversion from the <code>XXXX_OWLNETS_XXXX_purified_Triples_Identifiers.txt</code> file to the<br>
	  <code>XXXX_OWLNETS_XXXX_purified_Triples_Integers.txt</code> file.</td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
 <td>
 <pre><code>
{"&lt;http://purl.obolibrary.org/obo/CHEBI_59626&gt;": 763807,
"&lt;http://purl.obolibrary.org/obo/CHEBI_138446&gt;": 763808,
"&lt;http://purl.obolibrary.org/obo/GO_0039685&gt;": 763809,
"&lt;http://purl.obolibrary.org/obo/CHEBI_37269&gt;": 763810,
"&lt;http://purl.obolibrary.org/obo/HP_0025531&gt;": 763811
...}
 </code></pre>
 </td>
</tr>
<tr><td colspan="3"></td></tr>
<tr>
  <td rowspan="2"><code>XXXX_OWLNETS_XXXX_purified_NodeLabels.txt</code></td>
  <td rowspan="1"><i>Description</i></td>
    <td>This tab-delimited <code>.txt</code> file contains metadata on all nodes and relations in the N-Triples, gpickle,<br>
		and <code>XXXX_OWLNETS_XXXX_purified_Triples_Identifiers.txt</code> files. It contains the following columns:<br>
  <ol>
  <li>entity_type (e.g., "NODES", "RELATIONS", or "NA" if not a <code>owl:Class</code>, <code>owl:NamedIndividual</code>,<br>
	   <code>owl:ObjectProperty</code>, or <code>owl:AnnotationProperty</code>)</li>
  <li>integer_id (e.g., 1 - the integer used to represent this URI in the Edge List output -- matches the<br>
	  integer assignment from the <code>XXXX_OWLNETS_XXXX_purified_Triples_Integers.txt</code> file)</li>
  <li>entity_uri (e.g., "GO_0048252")</li>
  <li>label (e.g., "lauric acid metabolic process")</li>
  <li>description/definition (e.g., "The chemical reactions and pathways involving lauric acid, a fatty<br>
	  acid with the formula CH3(CH2)10COOH. Derived from vegetable sources.")</li>
  <li>synonym (e.g., "lauric acid metabolism|n-dodecanoic acid metabolic process|n-dodecanoic<br>
	  acid metabolism")</li>
  </ol></td>
</tr>
<tr>
  <td rowspan="1"><i>Example Output</i></td>
 <td>
 <pre><code>
entity_type   integer_id   entity_uri   label   description/definition   synonym
NODES   260743   &lt;https://uswest.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000651614&gt;   IL6ST-216   Transcript IL6ST-216 is classified as type 'nonsense_mediated_decay'.   None
NODES   289592   &lt;https://www.ncbi.nlm.nih.gov/snp/rs116659770&gt;   NM_001440.4(EXTL3):c.1324G&gt;C (p.Val442Leu)   This variant is a germline single nucleotide variant located on chromosome 8 (NC_000008.11, start:28717383/stop:28717383 positions, cytogenetic location:8p21.1) and has clinical significance 'Benign/Likely benign'. This entry is for the GRCh38 and was last reviewed on Nov 20, 2020 with review status 'criteria provided, multiple submitters, no conflicts'.   None
NODES   45199   &lt;https://www.ncbi.nlm.nih.gov/snp/rs375573986&gt;   NM_000098.3(CPT2):c.399A&gt;G (p.Pro133=)   This variant is a germline single nucleotide variant located on chromosome 1 (NC_000001.11, start:53210073/stop:53210073 positions, cytogenetic location:1p32.3) and has clinical significance 'Likely benign'. This entry is for the GRCh38 and was last reviewed on Aug 30, 2020 with review status 'criteria provided, multiple submitters, no conflicts'.   None
RELATIONS   107080   &lt;http://purl.obolibrary.org/obo/RO_0002492&gt;   existence ends during   Relation between continuant c and occurrent s, such that every instance of c ceases to exist during some s, if it does not die prematurely.   ceases_to_exist_during
RELATIONS   189912   &lt;http://purl.obolibrary.org/obo/VO_0000529&gt;   has vaccine adjuvant   a type of 'has vaccine component' relation that is specifically for vaccine adjuvant component   None
...
 </code></pre>
 </td>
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
