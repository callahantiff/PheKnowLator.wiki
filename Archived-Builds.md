<img src="https://user-images.githubusercontent.com/8030363/106307643-d3fb4c00-621c-11eb-9c22-c2b7329db4a8.png" style="vertical-align:middle">

***    

## PKT Human Disease Knowledge Graph Benchmark Builds

***

>Please note that all resources linked below redirect to a publicly Google Cloud Storage bucket where all data are publicly accessible. Routing users from this wiki page is perfectly safe and allows us to avoid requiring users to have a Google account and login to download data. If you have any questions or concerns, please email the project maintainer at [callahantiff@gmail.com](callahantiff@gmail.com).

If you have a Google account you can access the data directly via 👉 [here](https://console.cloud.google.com/storage/browser/pheknowlator)  
All KG Benchmark Builds are available from Zenodo 👉 https://zenodo.org/record/8173020

***

This page lists all of the PKT Human Disease Knowledge Graph Benchmark Builds by release and build date. All links within each of the referenced wiki pages below point to publicly available resources stored within the PheKnowLator Google Cloud Storage Bucket.

<img width="1294" alt="Screen Shot 2023-07-12 at 20 43 21" src="https://github.com/callahantiff/PheKnowLator/assets/8030363/2ace35f5-b748-4974-a4f3-292e186a436a">

This figure above a high-level overview of the primary node and edge types in the PKT Human Disease Mechanism knowledge graph. (**Left**) illustrates the relationships between the core set of Open Biological and Biomedical Ontology (OBO) Foundry ontologies when including their imported ontologies (as of August 2022). (**Right**) illustrates the edges or triples that are added to the core set of merged ontologies in the figure on the left. Shared colors between the figures represent a single resource. For example, chemicals, cofactors, and catalysts share the same color (maroon) and are part of ChEBI. This is the same for the RO, which is represented in the figure on the right as the black lines between nodes. The green and yellow rectangles indicate data sources that are not from an OBO Foundry ontology and the specific ontology used to integrate them with the core set of ontologies in (A). For example, variant, transcript, and gene data are connected to the core ontology set via the SO. Acronyms: CL (Cell ontology); CLO (Cell Line Ontology); ChEBI (Chemical Entities of Biological Interest); GO (Gene Ontology); HPO (Human Phenotype Ontology); Mondo (Mondo Disease Ontology); PRO (Protein Ontology); PW (Pathway Ontology); SO (Sequence Ontology); VO (Vaccine Ontology); Uberon (Uber-Anatomy Ontology).

For additional details please see: http://arxiv.org/abs/2307.05727.

For additional information on the builds and the file structure shown below, please see the following [README](https://github.com/callahantiff/PheKnowLator/tree/master/builds#readme).

***  
***  


### Current Build
- **`v3.0.2`**  
  - [October 18, 2021](https://github.com/callahantiff/PheKnowLator/wiki/October-18%2C-2021)     
  - [November 01, 2021](https://github.com/callahantiff/PheKnowLator/wiki/November-01%2C-2021)  

### Archive
- **`v1.0.0`**
  - [September 3, 2019](https://github.com/callahantiff/PheKnowLator/wiki/September-3%2C-2019)    
- **`v2.0.0`**
  - [May 10, 2020](https://github.com/callahantiff/PheKnowLator/wiki/May-10%2C-2020)      
  - [January 25, 2021](https://github.com/callahantiff/PheKnowLator/wiki/January-25%2C-2021)    
  - [February 11, 2021](https://github.com/callahantiff/PheKnowLator/wiki/February-11%2C-2021)      
- **`v2.1.0`**
  - [May 01, 2021](https://github.com/callahantiff/PheKnowLator/wiki/May-01%2C-2021)    
  - [June 11, 2021](https://github.com/callahantiff/PheKnowLator/wiki/June-11%2C-2021)    
  - [July 06, 2021](https://github.com/callahantiff/PheKnowLator/wiki/July-06%2C-2021)    
  - [August 01, 2021](https://github.com/callahantiff/PheKnowLator/wiki/August-01%2C-2021)    
  - [September 01, 2021](https://github.com/callahantiff/PheKnowLator/wiki/September-01%2C-2021)     

<br>

***

[**Return to Top**](https://github.com/callahantiff/PheKnowLator/wiki/Archived-Builds)    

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