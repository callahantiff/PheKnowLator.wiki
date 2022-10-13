<p align="center">
  <img width='250' src="https://user-images.githubusercontent.com/8030363/195494428-aef60f6c-5211-43ac-8650-ddaa05bfa34a.png" />
</p>

Knowledge graphs are an important data structure in biomedical informatics providing a means for representing complex relationships between heterogeneous data sources. Within the Semantic Web domain, there are long-standing epistemological debates regarding the ways in which knowledge graphs should be constructed. The two predominant knowledge models used when constructing knowledge graphs include the <u>*instance*</u>-based (i.e. adding new entities as an instance of an existing class or instance. See [GO-CAM](http://geneontology.org/docs/gocam-overview/) - Gene Ontology-Causal Activity Models) and <u>*subclass*</u>-based approaches (i.e. adding new entities as a subclass of an existing class. See [KaBOB](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-015-0559-3) - The Knowledge Base of Biomedicine).

**Problem:** While there are many examples of knowledge graphs constructed using either approach (or a combination of both), there are no empirical evaluations or comparisons of these approaches making it difficult to understand how they differ and when one method should be used over the other. To date, there are no existing libraries that enable the construction of knowledge graphs under alternative knowledge models. 

**Solution:** To address this limitation, we developed PheKnowlator (`pkt-kg`), a Python library designed to facilitate the construction of large-scale biomedical knowledge graphs under different knowledge models. In addition to providing users flexibility in selecting the underlying knowledge model, `pkt-kg` also allows users to specify how relationships between entities are added (i.e. using a single relation or relation and its logical inverse) and provides options for generating alternative knowledge graph "views" or "representations" via lossless transformation into property graphs (e.g. see [OWL-NETS](https://github.com/callahantiff/PheKnowLator/wiki/OWL-NETS-2.0)).

<a target="_blank" href="https://user-images.githubusercontent.com/8030363/195469903-86598760-40b7-4126-857c-3d6368305a86.png"> <img src="https://user-images.githubusercontent.com/8030363/195469903-86598760-40b7-4126-857c-3d6368305a86.png"></a> 

(*Click Figure to Enlarge*)


<br>

***

### 👩🏽‍💻👩‍🔬👨🏽‍⚕️ Project Team   

**Translational Research Informatics Team** 

<img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/86946694-fd7d4a80-c107-11ea-81d0-ba7b8dd5f7cd.png"> | <img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548083-49d01c80-2966-11ea-9659-a8e8e75ff43d.png"> | <img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548070-0ecde900-2966-11ea-8d5d-3ab1ea3539a3.png"> | <img width="185" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548075-26a56d00-2966-11ea-8984-5008b9d69261.png"> | <img width="190" alt="Screen Shot 2019-12-28 at 11 16 56" src="https://user-images.githubusercontent.com/8030363/71548091-76843400-2966-11ea-9c44-5b0787f91c26.png">  
:--: |:--: | :--: | :--: | :--:  
[Tiffany Callahan](https://github.com/callahantiff) 🖥️ <br>**Project Lead**<br> | [Bill Baumgartner](https://github.com/bill-baumgartner) 🖥️ | [Ignacio Tripodi](https://github.com/ignaciot) 🖥️ | [Adrianne L. Stefanski](https://github.com/stefanskial) 🔬 | [Jordan Wyrwa](https://github.com/jwyrwa) ⚕️    

<br>

**Research Mentors**   
- [Larry Hunter](https://medschool.cuanschutz.edu/pharmacology/faculty/primary-faculty/lawrence-hunter-phd)  
- [Robert Hoehndorf](https://www.kaust.edu.sa/en/study/faculty/robert-hoehndorf)  
- [Chris Mungall](http://berkeleybop.org/people/chris-mungall/)  
- [Nico Matentzoglu](https://uk.linkedin.com/in/nmatentzoglu)  

<br>

***
### ⚙ Releases ⚙  
 
The resulting knowledge graphs and molecular mechanism embeddings are free to download and included as part of each release.  

#### Current Release
- **`v2.0.0`**  
  - **Details:** [v2.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v2.0.0)  
  - **Data:** [v2.0.0 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v2-Data-Sources)  

#### Past Releases  
- **`v1.0.0`**  
  - **Details:** [v1.0.0](https://github.com/callahantiff/PheKnowLator/wiki/v1.0.0)  
  - **Data:** [v1.0.0 Data Sources](https://github.com/callahantiff/PheKnowLator/wiki/v1-Data-Sources)  

<br>

***  

### 📝📊 Publications and Presentations  
- We presented this work ([poster](https://www.dropbox.com/s/qrg7ibzmjtgr6pa/Callahan_Rocky%202017%20Poster.pdf?dl=0)) at the 15th Annual [Rocky Mountain Bioinformatics Conference](https://www.iscb.org/rocky2017)
- [Ignacio Tripodi](https://github.com/ignaciot) will present results on [MechSpy](https://www.biorxiv.org/content/10.1101/782011v1), a novel application that uses PheKnowLator to perform toxicological mechanistic inference at the 2019 meeting of [The American Society for Cellular and Computational Toxicology](https://www.ascctox.org/meetings)   
- PheKnowLator is referenced in a [review article](https://www.annualreviews.org/doi/abs/10.1146/annurev-biodatasci-010820-091627) on Knowledge-based Data Science in the biomedical domain  
- PheKnowLator was mentioned in a recent [blog post](https://douroucouli.wordpress.com/2020/04/06/building-a-covid-19-knowledge-graph/)  
- The computational performance of PheKnowLator will be presented at the 2020 annual International Conference on Intelligent Systems for Molecular Biology ([Prerecorded Talk](https://youtu.be/uNAFd6GgwGE); [Submission](https://www.biorxiv.org/content/10.1101/2020.04.30.071407v1))

<br>

___

### 💌 Contact
We'd love to hear from you! To get in touch, please [create an issue](https://github.com/callahantiff/PheKnowLator/issues/new/choose) or [send us an email](https://mail.google.com/mail/u/0/?view=cm&fs=1&tf=1&to=callahantiff@gmail.com).

*** 