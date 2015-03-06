**DBpedia** is a crowd-sourced community effort to extract structured information from [Wikipedia](http://wikipedia.org/ "Outgoing link (in new window)") and make this information available on the Web. DBpedia allows you to ask sophisticated queries against Wikipedia, and to link the different data sets on the Web to Wikipedia data. We hope that this work will make it easier for the huge amount of information in Wikipedia to be used in some new interesting ways. Furthermore, it might inspire new mechanisms for navigating, linking, and improving the encyclopedia itself.

<a name="p25125-2"></a>

## News

[DBpedia Version 2014 released](http://blog.dbpedia.org/2014/09/09/dbpedia-version-2014-released/ "Outgoing link (in new window)")


Hi all,
we are happy to announce the release of DBpedia 2014.
The most important improvements of the new release compared to DBpedia 3.9 are:
1. the new release is based on updated Wikipedia dumps dating from April / May 2014 (the 3.9 release was based on dumps from March / April 2013), leading to an overall increase [...]


[DBpedia Spotlight V0.7 released](http://blog.dbpedia.org/2014/07/21/dbpedia-spotlight-v07-released/ "Outgoing link (in new window)")

DBpedia Spotlight is an entity linking tool for connecting free text to DBpedia through the recognition and disambiguation of entities and concepts from the DBpedia KB.
We are happy to announce Version 0.7 of DBpedia Spotlight, which is also the first official release of the probabilistic/statistical implementation.
More information about as well as updated evaluation results for [...]

[Call for Ideas and Mentors for GSoC 2014 DBpedia + Spotlight joint proposal (please contribute within the next days)](http://blog.dbpedia.org/2014/02/12/call-for-ideas-and-mentors-for-gsoc-2014-dbpedia-spotlight-joint-proposal-please-contribute-within-the-next-days/ "Outgoing link (in new window)")

We started to draft a document for submission at Google Summer of Code 2014: http://dbpedia.org/gsoc2014 We are still in need of ideas and mentors. If you have any improvements on DBpedia or DBpedia Spotlight that you would like to have done, please submit it in the ideas section now. Note that accepted GSoC students will receive about [...]

<a name="h431-1"></a>

## The DBpedia Knowledge Base

<a name="p25125-3"></a>

Knowledge bases are playing an increasingly important role in enhancing the intelligence of Web and enterprise search and in supporting information integration. Today, most knowledge bases cover only specific domains, are created by relatively small groups of knowledge engineers, and are very cost intensive to keep up-to-date as domains change. At the same time, Wikipedia has grown into one of the central knowledge sources of mankind, maintained by thousands of contributors.

<a name="p25125-4"></a>

The DBpedia project leverages this gigantic source of knowledge by extracting structured information from Wikipedia and by making this information accessible on the Web under the terms of the [Creative Commons Attribution-ShareAlike 3.0 License](http://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License "Outgoing link (in new window)") and the
[GNU Free Documentation License](http://en.wikipedia.org/wiki/Wikipedia:Text_of_the_GNU_Free_Documentation_License "Outgoing link (in new window)").

<a name="p25125-5"></a>

The English version of the DBpedia knowledge base describes 4.58 million things, out of which 4.22 million are classified in a consistent [ontology](http://wiki.dbpedia.org/Ontology2014?v=l4h "Ontology 2014"), including 1,445,000 persons, 735,000 places (including 478,000 populated places), 411,000 creative works (including 123,000 music albums, 87,000 films and 19,000 video games), 241,000 organizations (including 58,000 companies and 49,000 educational institutions), 251,000 species and 6,000 diseases.

<a name="p25125-6"></a>

In addition, we provide localized versions of DBpedia in 125 languages. All these versions together describe [38.3 million things](http://wiki.dbpedia.org/Datasets/DatasetStatistics), out of which 23.8 million are localized descriptions of things that also exist in the English version of DBpedia. The full DBpedia data set features 38 million labels and abstracts in 125 different languages, 25.2 million links to images and 29.8 million links to external web pages; 80.9 million links to Wikipedia categories, and 41.2 million links to YAGO categories. DBpedia is connected with other [Linked Datasets](http://en.wikipedia.org/wiki/Linked_data "Outgoing link (in new window)") by around 50 million RDF links. Altogether the DBpedia 2014 release consists of 3 billion pieces of information (RDF triples) out of which 580 million were extracted from the English edition of Wikipedia, 2.46 billion were extracted from other language editions. Detailed statistics about the DBpedia datasets in 24 popular languages are provided at [Dataset Statistics](http://wiki.dbpedia.org/Datasets2014/DatasetStatistics?v=ow "Datasets 2014 / Dataset Statistics").

<a name="p25125-7"></a>

The DBpedia knowledge base has several advantages over existing knowledge bases: it covers many domains; it represents real community agreement; it automatically evolves as Wikipedia changes, and it is truly multilingual. The DBpedia knowledge base allows you to ask quite surprising queries against Wikipedia, for instance &#147;Give me all cities in New Jersey with more than 10,000 inhabitants&#148; or &#147;Give me all Italian musicians from the 18th century&#148;. Altogether, the [use cases](UseCases?v=275 "Use Cases") of the DBpedia knowledge base are widespread and range from enterprise knowledge management, over Web search to revolutionizing Wikipedia search.

<a name="h431-2"></a>

## Nucleus for the Web of Data

<a name="p25125-8"></a>

Within the [W3C Linking Open Data (LOD) community effort](http://esw.w3.org/topic/SweoIG/TaskForces/CommunityProjects/LinkingOpenData "Outgoing link (in new window)"), an increasing number of data providers have started to publish and interlink data on the Web according to Tim Berners-Lee&#146;s [Linked Data](http://en.wikipedia.org/wiki/Linked_Data "Outgoing link (in new window)") principles. The resulting Web of Data currently consists of several billion RDF triples and covers domains such as geographic information, people, companies, online communities, films, music, books and scientific publications. In addition to publishing and interlinking datasets, there is also ongoing work on Linked Data browsers, Linked Data crawlers, Web of Data search engines and other applications that consume Linked Data from the Web.

<a name="p25125-9"></a>

The DBpedia knowledge base is served as Linked Data on the Web. As DBpedia defines Linked Data URIs for millions of concepts, various data providers have started to set RDF links from their data sets to DBpedia, making DBpedia one of the central interlinking-hubs of the emerging Web of Data.

<a name="h431-3"></a>

## Wiki Contents

<a name="p25125-10"></a>

This Wiki provides information about the DBpedia community project:

* [Datasets](http://wiki.dbpedia.org/Datasets2014?v=x4h "Datasets 2014") gives an overview about the DBpedia knowledge base.
* [Ontology](http://wiki.dbpedia.org/Ontology2014?v=l4h "Ontology 2014") gives an overview about the DBpedia ontology.
* [Online Access](OnlineAccess?v=whw "Online Access") describes how the data set can be accessed via a SPARQL endpoint and as Linked Data.
* [Downloads](Downloads2014?v=jd3 "Downloads 2014") provides the DBpedia data sets for download.
* [Interlinking](Interlinking?v=18v8 "Interlinking") describes how the DBpedia data set is interlinked with various other datasets on the Web.
* [Use Cases](UseCases?v=275 "Use Cases") lists different use cases for the DBpedia data set.
* [Extraction Framework](Documentation?v=11kh "Documentation") describes the DBpedia information extraction framework.
* [Data Provision Architecture](http://wiki.dbpedia.org/Architecture?v=14cg "Architecture") paints a picture of the software and protocols used to serve DBpedia on the Web.
* [Community](Support?v=cta "Support") explains how the DBpedia community collaborates and how people can contribute to the DBpedia effort.
* [DBpedia Mapping Wiki](http://mappings.dbpedia.org/index.php/Main_Page "Outgoing link (in new window)") containing the mappings used by the DBpedia extraction.
* [DBpedia Internationalization Effort](http://dbpedia.org/Internationalization "Outgoing link (in new window)") working towards providing multiple language-specific versions of DBpedia.
* [DBpedia-Live](DBpediaLive?v=k62 "DBpedia Live") presents the new DBpedia-Live framework.
* [DBpedia Spotlight](http://spotlight.dbpedia.org "Outgoing link (in new window)") presents the DBpedia Spotlight tool for the semantic annotation of textual content.
* [Credits](Team?v=ane "Team") lists the people and institutions that have contributed to DBpedia so far.
* [Change Log](http://wiki.dbpedia.org/Changelog?v=x0k "Changelog") lists the DBpedia releases and gives an overview about the changes for earch release.
* [Next steps](http://wiki.dbpedia.org/NextSteps?v=8ld "Next Steps") describes ideas and future plans for the DBpedia project.

<a name="p25125-11"></a>

[![This material is Open Knowledge](http://m.okfn.org/images/ok_buttons/od_80x15_red_green.png)](http://www.opendefinition.org/)

<a name="p25125-12"></a>

![](http://dws.informatik.uni-mannheim.de/fileadmin/templates/gfx/logo_uni_en.gif)
![](http://wiki.dbpedia.org/files/openlinklogo_wstrap_190x70.png)
![](http://www4.wiwiss.fu-berlin.de/dbpedia-docs/logo_leipzig.gif)

<a name="p25125-13"></a>

For a recent overview paper about DBpedia, please refer to:

* Jens Lehmann, Robert Isele, Max Jakob, Anja Jentzsch, Dimitris Kontokostas, Pablo N. Mendes, Sebastian Hellmann, Mohamed Morsey, Patrick van Kleef, S&#246;ren Auer, Christian Bizer: [![PDF Document](http://wiki.dbpedia.org/themes/dbpedia2007/icons/page_white_pdf.png) DBpedia &#8211; A Large-scale, Multilingual Knowledge Base Extracted from Wikipedia](http://svn.aksw.org/papers/2013/SWJ_DBpedia/public.pdf). To appear in the [Semantic Web Journal](http://www.semantic-web-journal.net/content/dbpedia-large-scale-multilingual-knowledge-base-extracted-wikipedia-0 "Outgoing link (in new window)"), 2014.
* Further papers about DBpedia can be found at [Publications](Publications.md?v=14xl "Publications")
