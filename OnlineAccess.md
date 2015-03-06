

<a name="h28-1"></a>

# Accessing the DBpedia Data Set over the Web

<a name="p31039-1"></a>

The DBpedia data set can be accessed online via a SPARQL query endpoint and as Linked Data.

<a name="p31039-2"></a>

## Contents

1. [Querying DBpedia](#h28-2)

	1. [Public SPARQL Endpoint](#h28-3)

	2. [Public Faceted Web Service Interface](#h28-4)

	3. [Demo Query Script for Text Search on Virtuoso](#h28-5)

	4. [Example queries displayed with the Berlin SNORQL query explorer](#h28-6)

	5. [Examples rendering DBpedia Data with Fluidops Information Workbench](#h28-7)

	6. [Examples rendering DBpedia Data with Google Map](#h28-8)

	7. [Example displaying DBpedia Data with Exhibit](#h28-9)

	8. [Example displaying DBpedia Data with gFacet](#h28-10)

2. [Linked Data](#h28-11)

	1. [Background](#h28-12)

	2. [The DBpedia Linked Data Interface](#h28-13)

	3. [Sample Resources](#h28-14)

	4. [Sample Views of 2 Sample DBpedia Resources](#h28-15)

3. [Web Traffic on DBpedia](#h28-16)

4. [Semantic Web Crawling Sitemap](#h28-17)

<a name="h28-2"></a>

## 1. Querying DBpedia

<a name="p31039-3"></a>

The DBpedia data set enables quite astonishing query answering possibilities against Wikipedia data.

<a name="h28-3"></a>

### 1.1. Public SPARQL Endpoint

<a name="p31039-4"></a>

There is a public SPARQL endpoint over the DBpedia data set at
[http://dbpedia.org/sparql](http://dbpedia.org/sparql "Outgoing link (in new window)")
. The endpoint is provided using
[OpenLink Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server "Outgoing link (in new window)")
as both the back-end database engine and the HTTP/SPARQL server.

<a name="p31039-5"></a>

There is [a list of all DBpedia data sets that are currently loaded](http://wiki.dbpedia.org DatasetsLoaded?v=yve "Datasets Loaded") into the SPARQL endpoint._This may not always include all available DBpedia data sets._
<a name="p31039-6"></a>

You can ask queries against DBpedia using:

* the Leipzig query builder at [http://querybuilder.dbpedia.org](http://querybuilder.dbpedia.org "Outgoing link (in new window)")
* the OpenLink Interactive SPARQL Query Builder (iSPARQL) at [http://dbpedia.org/isparql](http://dbpedia.org/isparql "Outgoing link (in new window)")
* the SNORQL query explorer at [http://dbpedia.org/snorql](http://dbpedia.org/snorql "Outgoing link (in new window)") (does not work with Internet Explorer); or
* any other SPARQL-aware client(s).
<a name="p31039-7"></a>

<span class="cite">
Fair Use Policy:

Please read [this post](http://lists.w3.org/Archives/Public/public-lod/2011Aug/0028.html "Outgoing link (in new window)") for information about restrictions on the public DBpedia endpoint. These might also be usefull: [1](http://sourceforge.net/mailarchive/message.php?msg_id=30412765 "Outgoing link (in new window)"), [2](http://sourceforge.net/mailarchive/message.php?msg_id=29172307 "Outgoing link (in new window)"),

<a name="h28-4"></a>

### 1.2. Public Faceted Web Service Interface

<a name="p31039-8"></a>

There is a public Faceted Browser &#147;search and find&#148; user interface at [http://dbpedia.org/fct](http://dbpedia.org/fct "Outgoing link (in new window)"), and a corresponding faceted web service over the DBpedia data set at [http://dbpedia.org/fct/service](http://dbpedia.org/fct/service "Outgoing link (in new window)"). Usage details can be found in the [Virtuoso Facets Web Service](http://virtuoso.openlinksw.com/dataspace/dav/wiki/Main/VirtuosoFacetsWebService "Outgoing link (in new window)") documentation.

<a name="h28-5"></a>

### 1.3. Demo Query Script for Text Search on Virtuoso

<a name="p31039-9"></a>

We published a simple script which was developed as a software study before the development of_Relfinder_started.

We think that it will help you get familiar with SPARQL + String search on a Virtuoso server which hosts DBpedia.

The demo is deployed [here](http://dbpedia.aksw.org/dbpedia_demo/dbpedia/tutorials/ranked_keyword_search/demo.php "Outgoing link (in new window)")
and you can find the source code [here](https://github.com/dbpedia/dbpedia/tree/master/tutorials/ranked_keyword_search "Outgoing link (in new window)").

<a name="p31039-10"></a>

Another demo is deployed [here](http://dbpedia.aksw.org/dbpedia_demo/dbpedia/tutorials/relfinder_search/demo_relfinder.php "Outgoing link (in new window)") for getting familiar with_Relfinder_and the query plan. The code for such demo exists [here](https://github.com/dbpedia/dbpedia/tree/master/tutorials/relfinder_search "Outgoing link (in new window)").

<a name="h28-6"></a>

### 1.4. Example queries displayed with the Berlin SNORQL query explorer

* [People who were born in Berlin before 1900](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fname+%3Fbirth+%3Fdeath+%3Fperson+WHERE+{%0D%0A+++++%3Fperson+dbo%3AbirthPlace+%3ABerlin+.%0D%0A+++++%3Fperson+dbo%3AbirthDate+%3Fbirth+.%0D%0A+++++%3Fperson+foaf%3Aname+%3Fname+.%0D%0A+++++%3Fperson+dbo%3AdeathDate+%3Fdeath+.%0D%0A+++++FILTER+%28%3Fbirth+%3C+%221900-01-01%22^^xsd%3Adate%29+.%0D%0A}%0D%0AORDER+BY+%3Fname "Outgoing link (in new window)")
* [German musicians with German and English descriptions](http://dbpedia.org/snorql/?query=SELECT+%3Fname+%3Fdescription_en+%3Fdescription_de+%3Fmusician+WHERE+{%0D%0A+++++%3Fmusician+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AGerman_musicians%3E+.%0D%0A+++++%3Fmusician+foaf%3Aname+%3Fname+.%0D%0A+++++OPTIONAL+{%0D%0A+++++++++%3Fmusician+rdfs%3Acomment+%3Fdescription_en+.%0D%0A+++++++++FILTER+%28LANG%28%3Fdescription_en%29+%3D+%27en%27%29+.%0D%0A+++++}%0D%0A+++++OPTIONAL+{%0D%0A+++++++++%3Fmusician+rdfs%3Acomment+%3Fdescription_de+.%0D%0A+++++++++FILTER+%28LANG%28%3Fdescription_de%29+%3D+%27de%27%29+.%0D%0A+++++}%0D%0A+++} "Outgoing link (in new window)")
* [German musicians who were born in Berlin](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fname+%3Fbirth+%3Fdescription+%3Fperson+WHERE+{%0D%0A+++++%3Fperson+dbo%3AbirthPlace+%3ABerlin+.%0D%0A+++++%3Fperson+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AGerman_musicians%3E+.%0D%0A+++++%3Fperson+dbo%3AbirthDate+%3Fbirth+.%0D%0A+++++%3Fperson+foaf%3Aname+%3Fname+.%0D%0A+++++%3Fperson+rdfs%3Acomment+%3Fdescription+.%0D%0A+++++FILTER+%28LANG%28%3Fdescription%29+%3D+%27en%27%29+.%0D%0A}%0D%0AORDER+BY+%3Fname "Outgoing link (in new window)")
* [French films](http://dbpedia.org/snorql/?query=SELECT+%3Ffilm%0D%0AWHERE+{+%3Ffilm+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AFrench_films%3E+} "Outgoing link (in new window)")
* [First-person shooter computer games](http://dbpedia.org/snorql/?query=SELECT+%3Ftitle%0D%0AWHERE+{%0D%0A++++%3Fgame+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AFirst-person_shooters%3E+.%0D%0A++++%3Fgame+foaf%3Aname+%3Ftitle+.%0D%0A}%0D%0AORDER+by+%3Ftitle%0D%0A "Outgoing link (in new window)")
* [Luxury cars](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fmanufacturer+%3Fname+%3Fcar%0D%0AWHERE+{%0D%0A++++%3Fcar+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3ALuxury_vehicles%3E+.%0D%0A++++%3Fcar+foaf%3Aname+%3Fname+.%0D%0A++++%3Fcar+dbo%3Amanufacturer+%3Fman+.%0D%0A++++%3Fman+foaf%3Aname+%3Fmanufacturer%0D%0A}%0D%0AORDER+by+%3Fmanufacturer+%3Fname%0D%0A "Outgoing link (in new window)")
<a name="h28-7"></a>

### 1.5. Examples rendering DBpedia Data with Fluidops Information Workbench

* [http://iwb.fluidops.com/resource/Berlin](http://iwb.fluidops.com/resource/Berlin "Outgoing link (in new window)")
<a name="h28-8"></a>

### 1.6. Examples rendering DBpedia Data with Google Map

* [Capitals in Europe](http://champin.net/spark/gmapv3.html "Outgoing link (in new window)")
<a name="h28-9"></a>

### 1.7. Example displaying DBpedia Data with Exhibit

* [Persons by birthplace](http://www.lespetitescases.net/semweblabs/dbpedia/dbpedia-ville-personne.php "Outgoing link (in new window)") (in French, does not work with Internet Explorer) - demo does not appear to work anymore as of # 2009-11-09 - the link might be removed in the future

<a name="h28-10"></a>

### 1.8. Example displaying DBpedia Data with gFacet

* gFacet is a new approach for browsing RDF data, which combines graph based visualization and faceted filtering techniques. A demo for DBpedia and other Linked Data resources is available online: [http://www.visualdataweb.org/gfacet.php](http://www.visualdataweb.org/gfacet.php "Outgoing link (in new window)")
<a name="h28-11"></a>

## 2. Linked Data

<a name="p31039-11"></a>

[Linked Data](http://linkeddata.org/ "Outgoing link (in new window)") is a method of publishing RDF data on the Web and of interlinking data between different data sources.

<a name="h28-12"></a>

### 2.1. Background

<a name="p31039-12"></a>

Linked Data on the Web can be accessed using Semantic Web browsers, just as the traditional Web of documents is accessed using HTML browsers. However, instead of blindly following nondescript links between HTML pages, Semantic Web browsers enable users to navigate between different data sources by following self-described RDF links. This allows the user to start off at one data source, and then move through a potentially endless Web of data sources connected by RDF links. It also allows the robots of Semantic Web search engines to follow these links to crawl the Semantic Web.

<a name="p31039-13"></a>

Please see Tim Berners-Lee's [Web Design Note about Linked Data](http://www.w3.org/DesignIssues/LinkedData.html "Outgoing link (in new window)") and the tutorial on [How to publish Linked Data on the Web](http://wifo5-03.informatik.uni-mannheim.de/bizer/pub/LinkedDataTutorial/ "Outgoing link (in new window)") for more information about Linked Data.

<a name="h28-13"></a>

### 2.2. The DBpedia Linked Data Interface

<a name="p31039-14"></a>

The DBpedia data set is served as Linked Data, meaning that all DBpedia URIs are dereferenceable.

<a name="p31039-15"></a>

This allows you to browse the DBpedia data set with Semantic Web browsers like [DISCO](http://wifo5-03.informatik.uni-mannheim.de/bizer/ng4j/disco/ "Outgoing link (in new window)"),
[Marbles](http://wiki.dbpedia.org/Marbles?v=hox "Marbles"), the [OpenLink Data Explorer](http://ode.openlinksw.com/ "Outgoing link (in new window)"), [Tabulator](http://www.w3.org/2005/ajar/tab "Outgoing link (in new window)"), or the [Fluidops Information Workbench](http://iwb.fluidops.com/ "Outgoing link (in new window)").

<a name="h28-14"></a>

### 2.3. Sample Resources

<a name="p31039-16"></a>

Some example Linked Data URIs from the DBpedia data set are listed below. To start surfing the Semantic Web, please enter any of these URIs into the navigation bar of one of the Semantic Web browsers listed above.

* [http://dbpedia.org/resource/The_Lord_of_the_Rings](http://dbpedia.org/resource/The_Lord_of_the_Rings "Outgoing link (in new window)")
* [http://dbpedia.org/resource/Berlin](http://dbpedia.org/resource/Berlin "Outgoing link (in new window)")
* [http://dbpedia.org/resource/Category:Cities_in_England](http://dbpedia.org/resource/Category:Cities_in_England "Outgoing link (in new window)")
* [http://dbpedia.org/resource/The_Beatles](http://dbpedia.org/resource/The_Beatles "Outgoing link (in new window)")
* [http://dbpedia.org/resource/Paul_McCartney](http://dbpedia.org/resource/Paul_McCartney "Outgoing link (in new window)")
* [http://dbpedia.org/resource/Category:English_musicians](http://dbpedia.org/resource/Category:English_musicians "Outgoing link (in new window)")
* [http://dbpedia.org/resource/Semantic_Web](http://dbpedia.org/resource/Semantic_Web "Outgoing link (in new window)")
* [http://dbpedia.org/resource/Tetris](http://dbpedia.org/resource/Tetris "Outgoing link (in new window)")
* [http://dbpedia.org/resource/SPARQL](http://dbpedia.org/resource/SPARQL "Outgoing link (in new window)")
<a name="h28-15"></a>

### 2.4. Sample Views of 2 Sample DBpedia Resources


| Resource | in OpenLink Data Explorer| in Fluidops IWB | in DISCO | in Marbles | in Tabulator |
|----------|--------------------------|-----------------|----------|------------|--------------|
| [The Lord of the Rings](http://dbpedia.org/resource/TheLordoftheRings "Outgoing link (in new window)") | [View](http://uriburner.com/ode/?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheLordoftheRings "Outgoing link (in new window)") | [View](http://iwb.fluidops.com/resource/TheBeatles "Outgoing link (in new window)") | [View](http://www4.wiwiss.fu-berlin.de/rdfbrowser/?browseuri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheLordoftheRings "Outgoing link (in new window)") (broken) | [View](http://beckr.org/marbles?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheLordoftheRings "Outgoing link (in new window)") (broken) | [View](http://dig.csail.mit.edu/2005/ajar/release/tabulator/0.8/tab.html?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheLordoftheRings "Outgoing link (in new window)") (broken) | 
| [The Beatles](http://dbpedia.org/resource/TheBeatles "Outgoing link (in new window)") | [View](http://uriburner.com/ode/?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheBeatles "Outgoing link (in new window)") | [View](http://iwb.fluidops.com/resource/TheLordoftheRings "Outgoing link (in new window)") | [View](http://www4.wiwiss.fu-berlin.de/rdfbrowser/?browseuri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheBeatles "Outgoing link (in new window)") (broken) | [View](http://beckr.org/marbles?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheBeatles "Outgoing link (in new window)") (broken) | [View](http://dig.csail.mit.edu/2005/ajar/release/tabulator/0.8/tab.html?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FTheBeatles "Outgoing link (in new window)") (broken) | 

<a name="h28-16"></a>

## 3. Web Traffic on DBpedia

<a name="p31039-17"></a>

The Web Sci' 2010 paper [![PDF Document](http://wiki.dbpedia.org/themes/dbpedia2007/icons/page_white_pdf.png) Learning from Linked Open Data Usage: Patterns &amp; Metrics](http://linkeddata.deri.ie/sites/default/files/lod-usage-websci-2010.pdf) reports on the analysis of DBpedia log files dating from 2009-06-30 to 2009-10-25

(i.e., 118 days; almost 4 months). According to this analysis, during that period the average number of hits per day for DBpedia URIs as well as the SPARQL endpoint were:

* DBpedia URIs: 561,277 hits per day
* DBpedia SPARQL endpoint: 177,734 queries per day

<a name="h28-17"></a>

## 4. Semantic Web Crawling Sitemap

<a name="p31039-18"></a>

[Semantic Web Crawling: a Sitemap Extension](http://sw.deri.org/2007/07/sitemapextension/ "Outgoing link (in new window)") defines an extension for the Sitemap protocol targeted at the efficient discovery and use of RDF data. Data publishers can state where RDF is located and provide alternative means to access it. Semantic Web clients and Semantic Web crawlers can use this information to access required RDF data in the most efficient way for the task they have to perform.

<a name="p31039-19"></a>

The DBpedia project supports this sitemap extension. The DBpedia sitemap, pointing at the SPARQL endpoint, the downloads, and some example instances, is found [here](http://dbpedia.org/sitemap.xml "Outgoing link (in new window)"). There is also a [VoID description](http://dbpedia.org/void/Dataset "Outgoing link (in new window)") of the DBpedia datasets.
