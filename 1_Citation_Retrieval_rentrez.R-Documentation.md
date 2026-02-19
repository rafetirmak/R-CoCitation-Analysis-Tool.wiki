# Supplementary_Code_1_Citation_Retrieval_rentrez.R Documentation

## 1. Conceptual Framework and Limitations
This guide aims to transform the PubMed database from a mere literature search engine into a structured network where the organic connections between scientific publications can be analyzed. The core logic of the algorithm is to model each article as a node and each citation as an edge (link) connecting these nodes.

### [!IMPORTANT]
Methodological Limitation: > When fetching citation data, the algorithm utilizes the PubMed Central (PMC) subset (pubmed_pubmed_citedin). Consequently, unlike commercial indexes such as Web of Science (WoS) or Scopus, the resulting network reflects structural relationships within the Open Access PMC universe rather than the entire PubMed archive.
