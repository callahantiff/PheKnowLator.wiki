## Project Description

***

**Collaborators:**  
Adrianne L. Stefanski, [Lawrence E. Hunter](https://github.com/LEHunter), [Tellen D. Bennett](https://github.com/tdbennett)

***

### Background
**Problem:** A deeper understanding of the molecular drivers of disease, within the context of clinical phenotypes, is currently limited by our ability to integration and analyze clinical and molecular knowledge at scale.  

**Solution:** Semantic Web technology resolves knowledge integration problems between clinical concepts and biomedical knowledge by:  
  - Requiring compliance to standards set forth by the World Wide Web Consortium.  
  - Facilitating the integration of heterogeneous data using explicit semantics.  

**Objective:** Build a biomedical knowledge graph of human disease mechanisms. We worked with a PhD-level biologist to develop a knowledge representation that modeled molecular mechanisms underlying human disease.

<img src="https://github.com/callahantiff/PheKnowLator/blob/development/docs/kr_model/v1.0.0/KG_knowledgeRep.png" width="800" height="500">

As shown above, the [Basic Formal Ontology](http://basic-formal-ontology.org/) and [Relation Ontology](https://github.com/oborel/obo-relations/) ontologies were used when creating these edges. The resulting knowledge representation was then used to generate a knowledge graph using the following steps:
- **Merge Ontologies:** Merge ontologies using the [OWL Tools API](https://github.com/owlcollab/owltools/wiki)
- **Express New Ontology Concept Annotations:** Create new ontology annotations by asserting a relation between the instance and an instance of the ontology class. For example, to assert that instance morphine (MESH:D009020) _is substance that treats_ (RO:0002606) the HP class hemiplegic migraines (HP:0002076), we would need to create two axioms: _isSubstanceThatTreats(morphine, x1)_ and _instanceOf(x1, hemiplegic migraine). While the instance of the HP class hemiplegic migraines can be treated as an anonymous node in the knowledge graph, we generate a new international resource identifier for each newly generated instance.
- **Deductively Close Knowledge Graph:** The knowledge graph is deductively closed by using the OWL 2 EL reasoner, ELK via Protégé v5.1.1). ELK is able to classify instances and supports inferences over class hierarchies and object properties. inference over disjointness, intersection, and existential quantification (ontology class hierarchies).
- **Generate Edge List:** The final step before exporting the edge list is to remove any nodes that are not biologically meaningful or would otherwise reduce the performance of machine learning algorithms and the algorithm used to generate embeddings.

<br>

***

#### Publications  
- We presented this work ([poster](https://www.dropbox.com/s/qrg7ibzmjtgr6pa/Callahan_Rocky%202017%20Poster.pdf?dl=0)) at the 15th Annual [Rocky Mountain Bioinformatics Conference](https://www.iscb.org/rocky2018) held December 6-8th in Snowmass, Colorado.
