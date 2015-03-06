

<a name="h19-1"></a>

# Use Cases

<a name="p17219-1"></a>

This page lists use cases for the DBpedia knowledge base together with references to ongoing work into these directions.

<a name="p17219-2"></a>

## Contents

1. [Revolutionize Wikipedia Search](#h19-2)
2. [Include DBpedia Data in Your Web Page](#h19-3)
3. [Mobile and Geographic Applications](#h19-4)
4. [Document Classification, Annotation and Social Bookmarking](#h19-5)
5. [Multi-Domain Ontology](#h19-6)
6. [Nucleus for the Web of Data](#h19-7)
7. [Support Wikipedia Authors with Editing Suggestions](#h19-8)

<a name="h19-2"></a>

## 1. Revolutionize Wikipedia Search

<a name="p17219-3"></a>

Wikipedia currently only supports keyword-based search and does not allow more expressive queries like &#147;Give me all cities in New Jersey with more than 10,000 inhabitants&#148; or &#147;Give me all Italian musicians from the 18th century.&#148; This lowers the overall utility of Wikipedia.

<a name="p17219-4"></a>

One major application domain for the DBpedia data set is to enable sophisticated queries against Wikipedia, which could revolutionize the access to this valuable knowledge source.

<a name="p17219-5"></a>

Here are three prototypical search interfaces using different approaches to improve Wikipedia search:

* [DBpedia Faceted Search](http://wiki.dbpedia.org/FacetedSearch) - allows you to explore Wikipedia via a faceted browsing interface.
* The [DBpedia Query Builder](http://querybuilder.dbpedia.org/ "Outgoing link (in new window)") provides an easy-to-use interface for formulating queries against DBpedia as a set of matching patterns.
* The [OpenLink iSPARQL visual query builder](http://dbpedia.org/isparql/ "Outgoing link (in new window)")
provides a graphical interface for formulating SPARQL queries against DBpedia.

<a name="p17219-6"></a>

Examples of different queries that can be asked against DBpedia are found on the [OnlineAccess](OnlineAccess.md?v=whw "Online Access") and [Datasets](Datasets.md?v=zf "Datasets") pages.

<a name="h19-3"></a>

## 2. Include DBpedia Data in Your Web Page

<a name="p17219-7"></a>

One nice thing about Wikipedia is that is kept up-to-date by a large community. Therefore, if you need a table on your Web page with, say, German cities, African musicians, Amiga computer games from the 90s, or whatever, you could generate this table with a SPARQL query against the DBpedia endpoint, and your table will stay up-to-date as Wikipedia changes.

<a name="p17219-8"></a>

Such tables can be implemented either by using Java Script on the client, or with a scripting language like PHP on the server. The second option also allows you to cache query results.

<a name="p17219-9"></a>

Besides tables, you can also use the **text** in your page to bring more data from DBpedia to your website. You can use a tool like [DBpedia Spotlight](http://dbpedia.org/spotlight "Outgoing link (in new window)") to automatically create links to corresponding DBpedia resources.

<a name="h19-4"></a>

## 3. Mobile and Geographic Applications

<a name="p17219-10"></a>

DBpedia contains information about geographic locations and is interlinked with other geo-related data sources such as Geonames, the US Census, Euro Stat, and the CIA world fact book. The data set contains geo-coordinates for many geographic locations which enable location-based SPARQL searches.

<a name="p17219-11"></a>

This makes DBpedia a valuable data source for location-based applications. DBpedia contains short abstracts about places which display nicely on mobile phones and PDAs.

<a name="p17219-12"></a>

As current generation mobiles and PDAs start having GPS receivers, it is possible to implement nice location-based information services for them based on DBpedia data and the DBpedia SPARQL endpoint.

<a name="p17219-13"></a>

One example of such an application is [DBpedia Mobile](http://wiki.dbpedia.org/DBpediaMobile) which demonstrates how DBpedia can be used as entry point into the geo-spacial Semantic Web.

<a name="h19-5"></a>

## 4. Document Classification, Annotation and Social Bookmarking

<a name="p17219-14"></a>

Terms from DBpedia can be used to annotate Web content. Compared to other subject hierarchies, like the classic ones used within libraries, DBpedia has the advantage that each subject is backed by a rich description including abstracts in 14 languages. Another advantage compared to static hierarchies is that DBpedia evolves as Wikipedia changes.

<a name="p17219-15"></a>

One application that uses DBpedia terms for the annotation of Web content is [DBpedia Spotlight](http://dbpedia.org/spotlight "Outgoing link (in new window)"). DBpedia Spotlight automatically detects mentions of DBpedia terms in textual documents, allowing you to create links from those documents to DBpedia. Another example is [Faviki](http://faviki.com/ "Outgoing link (in new window)"), a social bookmarking tool which allows you to tag Web pages you want to remember with Wikipedia terms. This means that everybody uses the same names for tags from the world's largest collection of knowledge.

<a name="h19-6"></a>

## 5. Multi-Domain Ontology

<a name="p17219-16"></a>

DBpedia is one of the largest multi-domain ontologies that currently exist. Compared to other ontologies which usually only cover specific domains, are created by relatively small groups of knowledge engineers, and are very cost intensive to keep up-to-date as domains change, DBpedia has several advantages:

* DBpedia covers many domains and contains lots of instances.
* DBpedia represents real community agreement.
* DBpedia (automatically) evolves as Wikipedia changes.

<a name="p17219-17"></a>

Disadvantages of DBpedia, compared to hand-crafted ontologies like SUMO, [Open Cyc](http://wiki.dbpedia.org/OpenCyc?v=qau), or Wordnet, include:

* DBpedia is less formally structured.
* DBpedia data quality is lower and includes inconsistencies.

<a name="p17219-18"></a>

One approach to combine the advantages of both worlds is to interlink DBpedia with hand-crafted ontologies such as [Open Cyc](http://wiki.dbpedia.org/OpenCyc?v=qau), SUMO, or Word Net, which enables applications to use the formal knowledge from these ontologies together with the instance data from DBpedia.

<a name="p17219-19"></a>

DBpedia already contains

* 42.000 RDF links into [OpenCyc](http://www.cycfoundation.org/ "Outgoing link (in new window)")
* 318,000 RDF links into [WordNet](http://wordnet.princeton.edu/ "Outgoing link (in new window)")
* 3,36 million RDF links to [Freebase](http://www.freebase.com/ "Outgoing link (in new window)")
* RDF links to [UMBEL](http://www.umbel.org/ "Outgoing link (in new window)")

<a name="p17219-20"></a>

Interlinking DBpedia with these ontologies could further extend query capabilities. For instance, knowing that &#147;cities are geographic places&#148; and &#147;mountains are geographic places&#148;, a query engine could return cities as well as mountains for a query about geographic places.

<a name="h19-7"></a>

## 6. Nucleus for the Web of Data

<a name="p17219-21"></a>

The Web is currently changing from a medium to publish and share text documents into a medium to publish and share data.

This transition is facilitated by ideas from the [Semantic Web](http://www.w3.org/2001/sw/ "Outgoing link (in new window)") community and initiatives like the [W3C Linking Open Data](http://esw.w3.org/topic/SweoIG/TaskForces/CommunityProjects/LinkingOpenData "Outgoing link (in new window)") project.

<a name="p17219-22"></a>

The DBpedia data set is served as Linked Data ([[1](http://www.w3.org/DesignIssues/LinkedData.html "Outgoing link (in new window)")], [[2](http://sites.wiwiss.fu-berlin.de/suhl/bizer/pub/LinkedDataTutorial/ "Outgoing link (in new window)")]) which allows the data set to be interlinked with other data sets and ontologies.

<a name="p17219-23"></a>

As DBpedia covers many domains and provides data-backed identifiers for 3.64 million concepts, it is developing into an interlinking-hub for other data sets.

<a name="p17219-24"></a>

Please see [Interlinking](Interlinking.md?v=18v8 "Interlinking") for an overview about the data sets that are currently interlinked with DBpedia and [W3C Linking Open Data](http://esw.w3.org/topic/SweoIG/TaskForces/CommunityProjects/LinkingOpenData "Outgoing link (in new window)") for a list of other data sets and ontologies that are published on the Web as Linked Data.

<a name="h19-8"></a>

## 7. Support Wikipedia Authors with Editing Suggestions

<a name="p17219-25"></a>

One strength of Wikipedia, and a central factor for its growth, is that it does not restrict contributors. On the other hand, this leads to many inconsistencies within Wikipedia, especially between the 251 different language versions.

<a name="p17219-26"></a>

Extracting structured data from all 251 versions of DBpedia and interlinking this data with background knowledge from ontologies like [Open Cyc](http://wiki.dbpedia.org/OpenCyc?v=qau), SUMO, or Word Net, allows different types of consistency checks. For instance:

* Comparing populations of a city from infoboxes in different languages.
* Discovery of a person categorized as a city.

<a name="p17219-27"></a>

One promising direction for future work is to use DBpedia knowledge for consistency checks and to develop tools that support Wikipedia authors by offering editing/correction suggestions.
