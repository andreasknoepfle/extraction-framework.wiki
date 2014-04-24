##About
Name: Sergey Skovorodkin

Mentors: Marco Fossati, Michel Dumontier

Github project: [dbpedia-wikidata-mappings](https://github.com/skovorodkin/dbpedia-wikidata-mappings)

Proposal: [Automated Wikidata mappings to DBpedia ontology](https://docs.google.com/document/d/16lAqKLAsAGQW0cp9SA0Egb1vlb6mPCcHYezVN-zB870/edit?usp=sharing)

###Project Short Description
DBPedia and Wikidata are Linked Open Data projects, and at first sight it seems that they are very similar, but in fact they have absolutely different approaches to deal with structured data. DBPedia extracts data from Wikipedia, while Wikidata is more like Wikipedia for data—its primary source of information are users. Wikipedia itself replaces old infoboxes by Wikidata, so DBPedia could use Wikidata as a data provider and editing interface. But there is a problem of heterogeneity. Both projects use different tools and knowledge, and it leads to usage of different names for the same concepts (terminological heterogeneity). And it’s important to accurately wire up those concepts in ontologies of projects.

The goal of the project is to create a system that automatically maps items and properties of Wikidata to classes and properties of DBPedia. The output of the system are two datasets: one for equivalent properties and another for equivalent classes.