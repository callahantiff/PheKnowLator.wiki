## Project Description

***

**Collaborators:**   

_Translational Research Informatics Team_  
[Bill Baumgartner](https://github.com/bill-baumgartner), [Ignacio Tripodi](https://github.com/ignaciot), [Adrianne L. Stefanski](https://github.com/stefanskial) 

_Clinical Team_  
- Clinicians  
[Tellen D. Bennett](https://github.com/tdbennett), [Jordan Wyrwa](https://github.com/jwyrwa)

- Pharmacists  
[Katy Trinkley](https://github.com/trinklek), [Jessica Sinclair](https://www.linkedin.com/in/jessica-sinclair-a114985a)  

***

Grounded in the field of graph theory, networks are commonly used in many branches of science to decipher complex processes [PMID:14597658](https://www.ncbi.nlm.nih.gov/pubmed/14597658); a network’s topology provides invaluable insight into the organization of the system [PMID:21917719](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3196357/). Networks have been used extensively in biomedical research to represent everything from metabolomics ([PMID:16524470](https://www.ncbi.nlm.nih.gov/pubmed/16524470)), cell signaling ([PMID:25379139](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4212279/)), and gene regulatory networks ([PMID:25364745](https://www.ncbi.nlm.nih.gov/pubmed/25364745)) to protein-protein interactions ([PMID:22650261](https://www.ncbi.nlm.nih.gov/pubmed/22650261)), and drug interaction networks ([PMID:24555875](https://www.ncbi.nlm.nih.gov/pubmed/24555875)). Within these networks, biological components (i.e., proteins or genes) are represented as nodes and the interactions or connections between nodes (i.e., physical interactions or regulatory manners) are represented as edges. 

**Problem:** A deeper understanding of the molecular drivers of disease, within the context of clinical phenotypes, is currently limited by our ability to integration and analyze clinical and molecular knowledge at scale ([PMID:29904594](https://www.ncbi.nlm.nih.gov/pubmed/29904594); [PMID:28481991](https://www.ncbi.nlm.nih.gov/pubmed/28481991); [PMID:27773806](https://www.ncbi.nlm.nih.gov/pubmed/27773806)). One approach to overcome this limitation is to utilize Semantic Web technology to resolve knowledge integration problems between clinical concepts and biomedical knowledge. The Semantic Web requires compliance to standards set forth by the [World Wide Web Consortium](https://www.w3.org/2001/sw/wiki/Main_Page). The technologies and languages utilized by the Semantic Web facilitate the integration of heterogeneous data using explicit semantics. For example, knowledge graph (KG)s, which are constructed from biological ontologies, allow for the representation of nodes and edges are modeled (e.g. _TBX21--has phenotype--nasal polyps_) ([PMID:25903923](https://www.ncbi.nlm.nih.gov/pubmed/25903923); [PMID:29763706](https://www.ncbi.nlm.nih.gov/pubmed/29763706)), meaningfully integrate heterogeneous biological data to facilitate the understanding of complex biological mechanisms ([PMID:25903923](https://www.ncbi.nlm.nih.gov/pubmed/25903923)).

**Solution:** Semantic Web technology resolves knowledge integration problems between clinical concepts and biomedical knowledge by:  
  - Requiring compliance to standards set forth by the World Wide Web Consortium.  
  - Facilitating the integration of heterogeneous data using explicit semantics.  

**Objective:** Build a biomedical knowledge graph that models molecular mechanisms of human disease.

<br>

Want the deets? See the [KG Construction](https://github.com/callahantiff/PheKnowLator/wiki/KG-Construction) Wiki page for details on how we use Python 🐍 to build our KGs.

***

#### Current Release ⚙   
The resulting knowledge graphs and molecular mechanism embeddings are free to download and included as part of each release. 
- The current release is [v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)  
- Data for this release can be downloaded [here](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0#generated-output)

***  

#### Publications and Presentations 📝📣📊  
- We presented this work ([poster](https://www.dropbox.com/s/qrg7ibzmjtgr6pa/Callahan_Rocky%202017%20Poster.pdf?dl=0)) at the 15th Annual [Rocky Mountain Bioinformatics Conference](https://www.iscb.org/rocky2018) held December 6-8th in Snowmass, Colorado.  
- [Ignacio Tripodi](https://github.com/ignaciot) will present results on [MechSpy](https://www.biorxiv.org/content/10.1101/782011v1), a novel application that uses PheKnowLator to perform toxicological mechanistic inference at the 2019 meeting of [The American Society for Cellular and Computational Toxicology](https://www.ascctox.org/meetings) held September 24th-26th in Gaithersburg, Maryland.  
- PheKnowLator is included in a referenced in a [review article](https://arxiv.org/abs/1910.06710) on Knowledge-based Data Science in the biomedical domain.

<br>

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

