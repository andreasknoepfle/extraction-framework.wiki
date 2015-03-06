

<a name="h80-1"></a>

# DBpedia Applications

<a name="p55181-1"></a>

This page lists a number of applications (in no particular order) to get you started using DBpedia:

<a name="p55181-2"></a>

## Contents

* [Faceted Browsers](#h80-2)
* [User Applications](#h80-3)
* [Query Results Visualization](#h80-4)
* [URI Lookup Services](#h80-5)
* [Query Builders](#h80-6)
* [SPARQL query interfaces](#h80-7)
* [Browser enhancements](#h80-8)
* [Annotation and/or Information Extraction](#h80-9)
* [Natural Language Processing (NLP) Services](#h80-10)

<a name="h80-2"></a>

## Faceted Browsers

* [Faceted Wikipedia Search](http://wiki.dbpedia.org/FacetedSearch?v=z2g "Faceted Search") - allows you to explore Wikipedia via a faceted browsing interface.
* [spacetime](http://latemar.science.unitn.it/spacetime/spacetime.html "Outgoing link (in new window)") - A geo-temporal search and visualisation engine for DBpedia data (see [demo](http://latemar.science.unitn.it/spacetime/usecase.html "Outgoing link (in new window)")).
* [OpenLink Virtuoso built-in Faceted Browser, and Search &amp; Find Service](http://dbpedia.org/fct/ "Outgoing link (in new window)"), on the DBpedia host instance - offers several paths of DBpedia data exploration, starting from Keyword or URI or Label.
* [gFacet](http://www.visualdataweb.org/gfacet.php "Outgoing link (in new window)") combines graph based visualization and faceted filtering techniques for browsing RDF data. A demo for DBpedia is available at [http://gfacet.visualdataweb.org](http://gfacet.visualdataweb.org "Outgoing link (in new window)").
* The [Graphity Browser at Semantic Reports](http://semanticreports.com/?uri=http://dbpedia.org/resource/Copenhagen "Outgoing link (in new window)") - generic Linked Data Browser
* [OOBIAN](http://dbpedia.oobian.com/ "Outgoing link (in new window)") - provides graphical, textual, and map, and other interfaces through which to explore and work with the DBpedia data set
* [LodLive](http://en.lodlive.it/?http://dbpedia.org/resource/Wolfgang_Amadeus_Mozart "Outgoing link (in new window)") - generic Linked Data browser.

<a name="h80-3"></a>

## User Applications

* [DayLikeToday](http://el.dbpedia.org/apps/DayLikeToday/ "Outgoing link (in new window)") presents facts from DBpedia scoped to a given day and presented via a timeline control
* [AboutThisDay.com is a date-based &#147;on this day in history&#148; style search engine](http://www.aboutthisday.com "Outgoing link (in new window)") of facts like births &amp; deaths of people, events and holidays. Provides year range and category filters to refine the results and a home-grown popularity algorithm to sort the results.
* [DBpedia Mobile](http://wiki.dbpedia.org/DBpediaMobile) - provides a map view annotated with DBpedia entities and information from other knowledge bases
* [RelFinder](http://www.visualdataweb.org/relfinder.php "Outgoing link (in new window)") - enter objects and find out what connects them (Flash-based)
* [SemLens](http://www.visualdataweb.org/semlens.php "Outgoing link (in new window)") - uses scatter plots for the analysis of DBpedia data and semantic lenses for further exploration (Flash-based)
* [Force-directed graph of music band genres pulled from dbpedia](http://www.bradybutterfield.com/musicGenreFDG/ "Outgoing link (in new window)")
* [DBpedia Navigator](http://navigator.dbpedia.org/ "Outgoing link (in new window)") - navigate through DBpedia data_(declared offline for some months as of 2010-06-06
* [DBpedia Places](http://dbpediaplaces.tk/ "Outgoing link (in new window)") - shows DBpedia entities on a map around your position (based on IP address or GPS) or anywhere.
[Android App](https://play.google.com/store/apps/details?id=com.lauer.dbpediaplacesandroid "Outgoing link (in new window)") now available.

<a name="h80-4"></a>

## Query Results Visualization

* [Sgvizler](http://code.google.com/p/sgvizler/ "Outgoing link (in new window)") - is JavaScript which renders the result of SPARQL SELECT queries into charts or HTML elements. They have [many live examples](http://sgvizler.googlecode.com/svn/release/0.5/example/index.html "Outgoing link (in new window)"), such as [this map showing DBpedia results](http://sgvizler.googlecode.com/svn/release/0.5/example/exDBpedia1.html "Outgoing link (in new window)").
<a name="h80-5"></a>

## URI Lookup Services

* [DBpedia Lookup](http://wiki.dbpedia.org/Lookup?v=1cn6 "Lookup") - find DBpedia URIs for keywords
* [OpenLink Virtuoso built-in Faceted Browser, and Search &amp; Find Service](http://dbpedia.org/fct/ "Outgoing link (in new window)"), on the DBpedia host instance - offers several paths of DBpedia data exploration, starting from Keyword or URI or Label
<a name="h80-6"></a>

## Query Builders

* [OpenLink iSPARQL Visual Query Builder](http://dbpedia.org/isparql "Outgoing link (in new window)") - drag-and-drop visual interface for construction of SPARQL queries against DBpedia and/or other data sets
* [DBpedia Query Builder](http://querybuilder.dbpedia.org "Outgoing link (in new window)") - build your own DBpedia queries_(currently under construction and not working)_<a name="h80-7"></a>

## SPARQL query interfaces

* [SNORQL Query Builder](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fname+%3Fbirth+%3Fdeath+%3Fperson+WHERE+{%0D%0A+++++%3Fperson+dbpedia2%3AbirthPlace+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FBerlin%3E+.%0D%0A+++++%3Fperson+dbo%3AbirthDate+%3Fbirth+.%0D%0A+++++%3Fperson+foaf%3Aname+%3Fname+.%0D%0A+++++%3Fperson+dbo%3AdeathDate+%3Fdeath%0D%0A+++++FILTER+(%3Fbirth+%3C+%221900-01-01%22^^xsd%3Adate)+.%0D%0A} "Outgoing link (in new window)") - query DBpedia using the SPARQL query language
* [OpenLink Virtuoso built-in SPARQL endpoint](http://dbpedia.org/sparql "Outgoing link (in new window)"), on the DBpedia host instance
* [Demo Query Virtuoso](http://dbpedia.aksw.org/demo/dbpedia/relfinder/version2/src/php/demo_query_virtuoso.php "Outgoing link (in new window)") - Querying Relfinder using both SPARQL and SNORQL
<a name="h80-8"></a>

## Browser enhancements

* [DBpedia UserScript](http://wiki.dbpedia.org/DBpediaUserScript) - enhances Wikipedia pages with links to their corresponding DBpedia page
* [OpenLink Data Explorer (ODE](http://ode.openlinksw.com/ "Outgoing link (in new window)")) - allows Web users to explore the raw data and data relationships that underlie any Web page. The extension enables users to switch between [Hypertext](http://dbpedia.org/resource/Hypertext "Outgoing link (in new window)") and [Hyperdata](http://dbpedia.org/resource/Hyperdata "Outgoing link (in new window)") link traversal of Web data.
* [Sztakipedia](http://pedia.sztaki.hu/ "Outgoing link (in new window)") - uses DBpedia Spotlight, among other tools to suggest links when editing Wikipedia pages
<a name="h80-9"></a>

## Annotation and/or Information Extraction

* [Entityclassifier.eu](http://www.entityclassifier.eu/ "Outgoing link (in new window)") - a NER tool for annotating entities in free English, German and Dutch texts. It provides entity spotting, disambiguation, classification and linking with DBpedia and YAGO2S resources. The recent version also assigns entity salience information - the level of importance of each entity to the text.
* [DBpedia Spotlight](http://dbpedia.org/spotlight "Outgoing link (in new window)") - tool for annotating mentions of DBpedia resources in natural language text, providing capabilities useful for [Named Entity Recognition](http://en.wikipedia.org/wiki/Named_entity_recognition "Outgoing link (in new window)"), [Name Resolution](http://en.wikipedia.org/wiki/Name_resolution#Name_resolution_in_semantics_and_text_extraction "Outgoing link (in new window)"), amongst other information extraction tasks.
* [WordPress PoolParty Plugin](http://wordpress.org/extend/plugins/poolparty-thesaurus/ "Outgoing link (in new window)") - helps to make Word Press blogs and websites more understandable by linking posts with key terms and key terms with other key terms
* [Vague Places extractor](https://github.com/kxtells/vague-places "Outgoing link (in new window)") - experimental tool for extracting area polygons/multipolygons using the name of a place, or simply extract DBpedia points in a WKT format. Examples can be found on the [developers blog](http://jcastellssala.wordpress.com/2012/07/31/dbpedia-world/ "Outgoing link (in new window)"). For more insight the project report is [available online](http://www.mendeley.com/c/5017402831/p/616791/sala-2012-defining-vague-places-with-web-knowledge--a-semantic-approach/ "Outgoing link (in new window)").
* [ImageSnippets&#153;](http://www.imagesnippets.com/ "Outgoing link (in new window)") - an application for creating and editing metadata about images using linked data (structured data) techniques, in beta testing as of this writing, which leverages and builds on the DBpedia data set. Their [SPARQL endpoint](http://www.imagesnippets.com/sparql/images "Outgoing link (in new window)")
is updated daily, and they have built a lightweight ontology for the project [[1](http://www.imagesnippets.com/lio/lio.owl "Outgoing link (in new window)")] [[2](http://linkeddata.uriburner.com/describe/?uri=http%3A%2F%2Fwww.imagesnippets.com%2Flio%2Flio.owl "Outgoing link (in new window)")] [[3](http://linkeddata.uriburner.com/about/html/http/www.imagesnippets.com/lio/lio.owl "Outgoing link (in new window)")].
<a name="h80-10"></a>

## Natural Language Processing (NLP) Services

* [Entityclassifier.eu](http://www.entityclassifier.eu/ "Outgoing link (in new window)") - a NER tool for annotating entities in free English, German and Dutch texts. It provides entity spotting, disambiguation, classification and linking with DBpedia and YAGO2S resources. The recent version also assigns entity salience information - the level of importance of each entity to the text.
* [AlchemyAPI](http://www.alchemyapi.com/ "Outgoing link (in new window)") - cloud-based text mining platform provides semantic tagging through a set of natural language processing capabilities including named entity extraction, sentiment analysis, concept tagging, author extraction, relations extraction, web page cleaning, language detection, keyword extraction, quotations extraction, intent mining, and topic categorization.
* [Cicero On-Demand API](http://www.languagecomputer.com/ciceroserver "Outgoing link (in new window)") (replaced [Extractiv](http://extractiv.com/ "Outgoing link (in new window)")) - provides a RESTful interface that wraps LCC's Cicero Lite and other NLP components.
* [DBpedia Spotlight](http://dbpedia.org/spotlight "Outgoing link (in new window)") - tool for annotating mentions of DBpedia resources in natural language text, providing capabilities useful for [Named Entity Recognition](http://en.wikipedia.org/wiki/Named_entity_recognition "Outgoing link (in new window)"), [Name Resolution](http://en.wikipedia.org/wiki/Name_resolution#Name_resolution_in_semantics_and_text_extraction "Outgoing link (in new window)"), amongst other information extraction tasks.
* [Lupedia enrichment service](http://lupedia.ontotext.com/ "Outgoing link (in new window)") - handles texts of up to 7000 characters, looking up discovered entities in the DBpedia knowledge base and returning the enriched text.
* [dataTXT semantic text API](https://dandelion.eu/products/datatxt/ "Outgoing link (in new window)") - dataTXT is a set of semantic APIs to extract meaning and insights from texts in several languages. It's optimized for short texts, such as tweets and other social media. dataTXT extracts entities (such as persons, places and events), categorizes documents in user-defined categories, augments the text with tags and links to external knowledge graphs and more.
* [Yahoo! Content Analysis API](http://developer.yahoo.com/contentanalysis/ "Outgoing link (in new window)") - detects entities/concepts, categories, and relationships within unstructured content. It ranks those detected entities/concepts by their overall relevance, resolves those if possible into Wikipedia pages, and annotates tags with relevant meta-data.
* [Quepy](http://quepy.machinalis.com/ "Outgoing link (in new window)") - a python framework to transform natural language questions to queries in a database query language, can be easily customized to different kinds of questions in natural language and database queries.
