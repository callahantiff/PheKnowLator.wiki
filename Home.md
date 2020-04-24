***
## Project Description
***

**Background:** Knowledge graphs (KGs) facilitate the representation of complex relationships among heterogeneous data types and have been used extensively in biomedical research to model biological phenomena. While many data-driven KG construction methods have been developed, they remain largely unable to:  
- Construct KGs from multiple disparate data sources  
- Combine KGs created by different systems  
- Collaborate or share KGs across institutions due to their inability to account for the use of different schemas, standards, and vocabularies.  

Used extensively in life sciences research, the Semantic Web was created to resolve these types of knowledge integration problems. The Web Ontology Language (OWL) is a Semantic Web standard for a graph-based knowledge representation and reasoning framework. OWL is highly expressive, enabling the integration of heterogeneous data using explicit semantics, and allows for the generation of new knowledge using deductive logic. Unfortunately, <u>existing OWL-based KG construction methods are often built using complicated programs or toolsets, in arcane or difficult to use programming languages and require extensive computational resources</u>.   

**Solution:** PheKnowLator (Phenotype Knowledge Translator), a fully automated Python 3 library explicitly designed for optimized construction of semantically-rich, large-scale biomedical KGs from complex heterogeneous data. The PheKnowLator framework provides detailed Jupyter Notebooks and scripts which greatly simplify KG construction, assisting even non-technical users through all steps of the build process. To accommodate a wide range of users and use cases, PheKnowLator has: 
- Three build types (partial, full, and post-reasoner)  
- Can include inverse edges to link nodes  
- Outputs KGs with and without OWL semantics (e.g. [OWL-NETS](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0))    
- Generates KGs in several formats (e.g. triple edge lists `.txt`, OWL API-formatted `RDFXML`, graph-pickled Networkx `MultiDiGraph`) 

<br>

***
### Collaborators   

**Translational Research Informatics Team** 

<img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548083-49d01c80-2966-11ea-9659-a8e8e75ff43d.png"> | <img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548070-0ecde900-2966-11ea-8d5d-3ab1ea3539a3.png"> | <img width="185" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548075-26a56d00-2966-11ea-8984-5008b9d69261.png"> | <img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548091-76843400-2966-11ea-9c44-5b0787f91c26.png">  
:--: | :--: | :--: | :--:  
[Bill Baumgartner](https://github.com/bill-baumgartner) | [Ignacio Tripodi](https://github.com/ignaciot) |   [Adrianne L. Stefanski](https://github.com/stefanskial) | [Jordan Wyrwa](https://github.com/jwyrwa)    

<!--
**Research Mentors**   

<img width="150" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548092-856ae680-2966-11ea-9176-42256afbad51.png"> | <img width="160" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548103-a59aa580-2966-11ea-815b-c87dd6f28924.png"> | <img width="160" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548105-b0553a80-2966-11ea-95c5-b062588af06a.png"> 
:--: | :--: | :--:  
[Larry Hunter](https://github.com/LEHunter) | [Michael Kahn](https://github.com/mgkahn) | [Tell Bennett](https://github.com/tdbennett)  

-->   

<br>

***
### Current Release ⚙  
 
The resulting knowledge graphs and molecular mechanism embeddings are free to download and included as part of each release. 
- The current release is [v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)  
- Data for this release can be downloaded [here](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0#knowledge-graph-construction-approach)

<br>

***  
### Publications and Presentations 📝📣📊  
- We presented this work ([poster](https://www.dropbox.com/s/qrg7ibzmjtgr6pa/Callahan_Rocky%202017%20Poster.pdf?dl=0)) at the 15th Annual [Rocky Mountain Bioinformatics Conference](https://www.iscb.org/rocky2017) held December 6-8th in Snowmass, Colorado.  
- [Ignacio Tripodi](https://github.com/ignaciot) will present results on [MechSpy](https://www.biorxiv.org/content/10.1101/782011v1), a novel application that uses PheKnowLator to perform toxicological mechanistic inference at the 2019 meeting of [The American Society for Cellular and Computational Toxicology](https://www.ascctox.org/meetings) held September 24th-26th in Gaithersburg, Maryland.  
- PheKnowLator is referenced in a [review article](https://www.annualreviews.org/doi/abs/10.1146/annurev-biodatasci-010820-091627) on Knowledge-based Data Science in the biomedical domain.  
- PheKnowLator was mentioned in a recent [blog post](https://douroucouli.wordpress.com/2020/04/06/building-a-covid-19-knowledge-graph/)

<br>

___

### Contact
We'd love to hear from you! To get in touch, please [create an issue](https://github.com/callahantiff/PheKnowLator/issues/new/choose) or [send us an email](https://mail.google.com/mail/u/0/?view=cm&fs=1&tf=1&to=callahantiff@gmail.com) 💌

#### License
This project is licensed under Apache License 2.0 - see the [LICENSE.md](https://github.com/callahantiff/PheKnowLator/blob/master/LICENSE) file for details. If you intend to use any of the information on this Wiki, please provide the appropriate attribution by citing this repository:  
```
@misc{callahan_tj_2019_3401436,
  author       = {Callahan, TJ},
  title        = {PheKnowLator},
  month        = mar,
  year         = 2019,
  doi          = {10.5281/zenodo.3401436},
  url          = {https://doi.org/10.5281/zenodo.3401436}
}
```

