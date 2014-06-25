## About
Name: Sergey Skovorodkin

Mentors: Marco Fossati, Michel Dumontier

Github project: [dbpedia/wikidata-mapper](https://github.com/dbpedia/wikidata-mapper)

Proposal: [Automated Wikidata mappings to DBpedia ontology](https://docs.google.com/document/d/16lAqKLAsAGQW0cp9SA0Egb1vlb6mPCcHYezVN-zB870/edit?usp=sharing)

### Project Short Description
DBPedia and Wikidata are Linked Open Data projects, and at first sight it seems that they are very similar, but in fact they have absolutely different approaches to deal with structured data. DBPedia extracts data from Wikipedia, while Wikidata is more like Wikipedia for data—its primary source of information are users. Wikipedia itself replaces old infoboxes by Wikidata, so DBPedia could use Wikidata as a data provider and editing interface. But there is a problem of heterogeneity. Both projects use different tools and knowledge, and it leads to usage of different names for the same concepts (terminological heterogeneity). And it’s important to accurately wire up those concepts in ontologies of projects.

The goal of the project is to create a system that automatically maps items and properties of Wikidata to classes and properties of DBPedia. The output of the system are two datasets: one for equivalent properties and another for equivalent classes.

## Progress
### Week 1 (May 19 - May 26)
* Extract Wikidata properties
* Extract Wikidata classes
* Filter non-relevant Wikidata Items
* Basic term preprocessing
* Exact label matcher

### Week 2 (May 26 - June 2)
* Levenshtein distance matcher
* Minimal English Wikidata class list
* Minimal English Wikidata property list
* Store non-English languages data in a separate file

### Week 3 (June 2 - June 9)
* Minimal dump of DBPedia classes and properties

### Week 4 (June 9 - June 16)
* Manually validate mappings of properties that have exact label matching
* Manually validate mappings of classes that have exact label matching

### Week 5 (June 16 - June 23)
I'm building a little tool that's useful for manual validation. It's quite boring and error-prone (I've already fixed several mapping errors with that tool) to compare labels and descriptions, then open two pages (DBPedia and Wikidata) to get more information, switch between them... It would be nice to show all relevant information for two entities on one page.

### Week 6 (June 23 - June 30)
* Load Wikidata exports to Virtuoso instance - I want to get examples of usages of Wikidata property (many properties don't have enough information on their pages, especially on DBPedia). I use online SPARQL endpoint to get examples for DBPedia.