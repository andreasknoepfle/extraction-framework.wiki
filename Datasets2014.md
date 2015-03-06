
<a name="p19778-1"></a>
<a name="h35476-1"></a>

# The DBpedia Data Set (2014)

<a name="p35476-1"></a>

The DBpedia data set uses a large multi-domain ontology which has been derived from Wikipedia. The English version of the DBpedia 2014 data set currently describes 4.58 million &#147;things&#148; with 583 million &#147;facts&#148;.

<a name="p35476-2"></a>

In addition, we provide localized versions of DBpedia in 125 languages. All these versions together describe 38.3 million things, out of which 23.8 million overlap (are interlinked) with concepts from the English DBpedia. The full DBpedia data set features 38 mln abstracts in 125 different languages, 25.2 million links to images and 29.8 million links to external web pages; 80.9 million links to Wikipedia categories, and 41.2 million YAGO categories. Altogether the DBpedia 2014 release consists of 3 billion pieces of information (RDF triples) out of which 583 million were extracted from the English edition of Wikipedia, 2.46 billion were extracted from other language editions, and about 50 million are links to external data sets.

## Contents

1. [Background](#h434-1)
2. [Content of the DBpedia Data Set](#h434-2)
3. [Denoting or Naming &#147;things&#148;](#h434-3)
4. [Describing &#147;things&#148;](#h434-4)
	1. [Basic Information](#h434-5)
	2. [Classifications](#h434-6)
		1. [Wikipedia Categories](#h434-7)
		2. [YAGO Classes](#h434-8)
		3. [Wordnet](#h434-9)
	3. [Infobox Data](#h434-10)
		1. [Querying the Infobox Dataset](#h434-11)
		2. [Querying the Infobox Ontology](#h434-12)
	4. [External Links](#h434-13)
		1. [FOAF Homepage](#h434-14)
		2. [Owl:sameAs Links](#h434-15)
	5. [Geo-Coordinates](#h434-16)
5. [Provenance Meta-Data](#h434-17)
6. [Localized Datasets](#h434-18)
	1. [Directory structure and file names](#h434-19)
	2. [Data Set Statistics](#h434-20)
7. [iPopulator](#h434-21)
8. [Datasets for Natural Language Processing (NLP)](#h434-22)
9. [DBpedia as Tables](#h434-23)
10. [License](#h434-24)

<a name="h434-1"></a>

## 1. Background

<a name="p31398-1"></a>

[Wikipedia](http://www.wikipedia.org/ "Outgoing link (in new window)") has grown into one of the central knowledge sources of mankind and is maintained by thousands of contributors. Wikipedia articles consist mostly of free text, but also contain different types of structured information, such as [infobox templates](http://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Infoboxes "Outgoing link (in new window)"), [categorisation information](http://en.wikipedia.org/wiki/Portal:Contents/Categories "Outgoing link (in new window)"), images, geo-coordinates, and links to external Web pages. For instance, the figure below shows the source code and the visualisation of an infobox template containing structured information about the town of Innsbruck.

<a name="p31398-2"></a>

![](http://wiki.dbpedia.org/Datasets/files?get=wikipediatemplate.png)

<a name="p31398-3"></a>

The DBpedia project extracts various kinds of structured information from Wikipedia editions in 125 languages and combines this information into a huge, cross-domain knowledge base.

<a name="p31398-4"></a>

DBpedia uses the [Resource Description Framework (RDF](http://www.w3.org/TR/rdf-primer/ "Outgoing link (in new window)")) as a flexible data model for representing extracted information and for publishing it on the Web. We use the [SPARQL](http://www.w3.org/TR/rdf-sparql-query/ "Outgoing link (in new window)") query language to query this data. Please refer to the [Developers Guide to Semantic Web Toolkits](http://wifo5-03.informatik.uni-mannheim.de/bizer/toolkits/ "Outgoing link (in new window)") to find a development toolkit in your preferred programming language to process DBpedia data.

<a name="h434-2"></a>

## 2. Content of the DBpedia Data Set

<a name="p31398-5"></a>

The English version of the DBpedia knowledge base describes 4.58 million things, out of which 4.22 million are classified in a consistent [ontology](http://wiki.dbpedia.org/Ontology2014?v=l4h "Ontology 2014"), including 1,445,000 persons, 735,000 places (including 478,000 populated places), 411,000 creative works (including 123,000 music albums, 87,000 films and 19,000 video games), 241,000 organizations (including 58,000 companies and 49,000 educational institutions), 251,000 species and 6,000 diseases.

<a name="p31398-6"></a>

In addition, we provide localized versions of DBpedia in 125 languages. All these versions together describe [38.3 million things](http://wiki.dbpedia.org/Datasets/DatasetStatistics), out of which 23.8 million are localized descriptions of things that also exist in the English version of DBpedia. The full DBpedia data set features 38 million labels and abstracts in 125 different languages, 25.2 million links to images and 29.8 million links to external web pages; 80.9 million links to Wikipedia categories, and 41.2 million links to YAGO categories. DBpedia is connected with other [Linked Datasets](http://en.wikipedia.org/wiki/Linked_data "Outgoing link (in new window)") by around 50 million RDF links. Altogether the DBpedia 2014 release consists of 3 billion pieces of information (RDF triples) out of which 580 million were extracted from the English edition of Wikipedia, 2.46 billion were extracted from other language editions. Detailed statistics about the DBpedia datasets in 28 popular languages are provided at [Dataset Statistics](http://wiki.dbpedia.org/Datasets/DatasetStatistics?v=lcc "Datasets / Dataset Statistics")
.

<a name="p31398-7"></a>

The table below contains links to some example &#147;things&#148; from the data set:

| Class | Examples |
|-------|----------|
| City  | [Cambridge](http://dbpedia.org/resource/Cambridge "Outgoing link (in new window)"),  [Berlin](http://dbpedia.org/resource/Berlin "Outgoing link (in new window)"), [Manchester](http://dbpedia.org/resource/Manchester "Outgoing link (in new window)") |
| Country | [Spain](http://dbpedia.org/resource/Spain "Outgoing link (in new window)"), [Iceland](http://dbpedia.org/resource/Iceland "Outgoing link (in new window)") , [South Korea](http://dbpedia.org/resource/South_Korea "Outgoing link (in new window)") |
| Politician | [George W. Bush](http://dbpedia.org/resource/George_W._Bush "Outgoing link (in new window)"), [Nicolas Sarkozy](http://dbpedia.org/resource/Nicolas_Sarkozy "Outgoing link (in new window)"), [Angela Merkel](http://dbpedia.org/resource/Angela_Merkel "Outgoing link (in new window)") | 
| Musician | [AC/DC](http://dbpedia.org/resource/AC/DC "Outgoing link (in new window)") ,[Diana Ross](http://dbpedia.org/resource/Diana_Ross "Outgoing link (in new window)"),[R&#246;yksopp](http://dbpedia.org/resource/R&#246;yksopp "Outgoing link (in new window)") | 
| Music album | [Led Zeppelin III](http://dbpedia.org/resource/Led_Zeppelin_III "Outgoing link (in new window)"), [Like a Virgin](http://dbpedia.org/resource/Like_a_Virgin "Outgoing link (in new window)"), [Thriller](http://dbpedia.org/resource/Thriller_(album) "Outgoing link (in new window)") | 
| Director  | [Woody Allen](http://dbpedia.org/resource/Woody_Allen "Outgoing link (in new window)"), [Oliver Stone](http://dbpedia.org/resource/Oliver_Stone "Outgoing link (in new window)"), [Takashi Miike](http://dbpedia.org/resource/Takashi_Miike "Outgoing link (in new window)") | 
| Film | [The Great Beauty](http://dbpedia.org/resource/The_Great_Beauty "Outgoing link (in new window)"), [Hysterical Blindness](http://dbpedia.org/resource/Hysterical_Blindness_(film) "Outgoing link (in new window)"), [Breakfast at Tiffany's](http://dbpedia.org/resource/Breakfast_at_Tiffany "Outgoing link (in new window)") | 
| Book | [The Lord of the Rings](http://dbpedia.org/resource/The_Lord_of_the_Rings "Outgoing link (in new window)"), [The Adventures of Tom Sawyer](http://dbpedia.org/resource/The_Adventures_of_Tom_Sawyer "Outgoing link (in new window)"), the [Bible](http://dbpedia.org/resource/Bible "Outgoing link (in new window)") | 
| Computer Game | [Tetris](http://dbpedia.org/resource/Tetris "Outgoing link (in new window)"), [World of Warcraft](http://dbpedia.org/resource/World_of_Warcraft "Outgoing link (in new window)"), [Sam &amp; Max hit the Road](http://dbpedia.org/resource/Sam_&amp;_Max_Hit_the_Road "Outgoing link (in new window)") | 
| Technical Standard | [HTML](http://dbpedia.org/resource/HTML "Outgoing link (in new window)"), [RDF](http://dbpedia.org/resource/Resource_Description_Framework "Outgoing link (in new window)"), [URI](http://dbpedia.org/resource/Uniform_resource_identifier "Outgoing link (in new window)") |

<a name="p31398-8"></a>

You can also use Richard Cyganiak's PHP script to [view random things](http://richard.cyganiak.de/2007/09/random-dbpedia.php "Outgoing link (in new window)") from the DBpedia data set.

<a name="p31398-9"></a>

Find the properties used in the different DBpedia data sets here.

<a name="h434-3"></a>

## 3. Denoting or Naming &#147;things&#148;

<a name="p31398-10"></a>

Each thing in the DBpedia data set is _denoted_ by a de-referenceable [IRI](http://tools.ietf.org/html/rfc3987 "Outgoing link (in new window)") or [URI](http://tools.ietf.org/html/rfc3986 "Outgoing link (in new window)") based reference of the form http://dbpedia.org/resource/Name, where _Name_ is _derived_ from the URL of the source Wikipedia article, which has the form http://en.wikipedia.org/wiki/Name . Thus, each DBpedia entity is tied directly to a Wikipedia article. Every DBpedia entity name resolves to a description-oriented Web document (or Web resource).

<a name="p31398-11"></a>

Until DBpedia release 3.6, we only used article names from the English Wikipedia, but since DBpedia release 3.7, we also provide [localized datasets](#h338-18) that contain IRIs like http://xx.dbpedia.org/resource/Name, where _xx_ is a Wikipedia language code and _Name_ is taken from the source URL, http://xx.wikipedia.org/wiki/Name .

<a name="p31398-12"></a>

Starting with DBpedia release 3.8, we use IRIs for most DBpedia entity names. IRIs are more readable and generally preferable to URIs, but for backwards compatibility, we still use URIs for DBpedia resources extracted from the English Wikipedia and IRIs for all other languages. Triples in Turtle files use IRIs for_all_languages, even for English.

<a name="p31398-13"></a>

There are several details on the [encoding of URIs](http://wiki.dbpedia.org/URIencoding?v=9oh "UR Iencoding") that should always be taken into account.

<a name="h434-4"></a>

## 4. Describing &#147;things&#148;

<a name="p31398-14"></a>

Each DBpedia entity is described by various properties. Below, we give an overview about the most important types of properties.

<a name="h434-5"></a>

### 4.1. Basic Information

<a name="p31398-15"></a>

Every DBpedia resource is described by a label, a short and long English abstract, a link to the corresponding Wikipedia page, and a link to an image depicting the thing (if available).

<a name="p31398-16"></a>

If a thing exists in multiple language versions of Wikipedia, then short and long abstracts within these languages and links to the different language Wikipedia pages are added to the description. The DBpedia data set contains the following numbers of abstracts for the top 12 languages (September 2014):

<a name="p31398-17"></a>


| Language | Number of Abstracts |
|----------|---------------------|
| English | 4,636,000 | 
| Dutch | 1,809,000 | 
| French | 1,799,000 |
| German | 1,781,000 | 
| Swedish | 1,779,000 | 
| Russian | 1,737,000 | 
| Japanese | 1,661,000 | 
| Chinese | 1,402,000 | 
| Polish | 1,307,000 | 
| Spanish | 1,254,000 | 
| Italian | 1,156,000 | 
| Vietnamese | 1,061,000 |

<a name="h434-6"></a>

### 4.2. Classifications

<a name="p31398-18"></a>

DBpedia provides three different classification schemata for things.

1. **Wikipedia Categories** are represented using the [SKOS vocabulary](http://www.w3.org/2004/02/skos/ "Outgoing link (in new window)") and [DCMI terms](http://www.dublincore.org/documents/dcmi-terms/ "Outgoing link (in new window)").
2. The **YAGO Classification** is derived from the Wikipedia category system using Word Net. Please refer to [![PDF Document](http://wiki.dbpedia.org/themes/dbpedia2007/icons/page_white_pdf.png) Yago: A Core of Semantic Knowledge - Unifying WordNet and Wikipedia (PDF](http://www2007.org/papers/paper391.pdf)) for more details.
3. **Word Net Synset Links** were generated by manually relating Wikipedia infobox templates and Word Net synsets, and adding a corresponding link to each thing that uses a specific template. In theory, this classification should be more precise then the Wikipedia category system.

<a name="p31398-19"></a>

Using these classifications within SPARQL queries allows you to select things of a certain type.

<a name="h434-7"></a>

#### 4.2.1. Wikipedia Categories

* [NBA Teams](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3ANational_Basketball_Association_teams%3E.%0D%0A} "Outgoing link (in new window)") (Does not work with Internet Explorer)
* [Car manufacturers](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3ACar_manufacturers%3E.%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
<a name="h434-8"></a>

#### 4.2.2. YAGO Classes

* [European Capitals](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fclass%2Fyago%2FCapitalsInEurope%3E.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0A%3Fsubject+rdfs%3Acomment+%3Fabstract.%0D%0AFILTER+%28lang%28%3Flabel%29+%3D+%22en%22+%26%26+lang%28%3Fabstract%29+%3D+%22en%22%29%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
* [Birds of the United States](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fclass%2Fyago%2FBirdsOfTheUnitedStates%3E.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0A%3Fsubject+rdfs%3Acomment+%3Fabstract.%0D%0AFILTER+%28lang%28%3Flabel%29+%3D+%22en%22+%26%26+lang%28%3Fabstract%29+%3D+%22en%22%29%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
<a name="h434-9"></a>

#### 4.2.3. Wordnet

* [Software](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+%7B%0D%0A%3Fsubject+dbpedia2%3Awordnet_type+%3Chttp%3A%2F%2Fwww.w3.org%2F2006%2F03%2Fwn%2Fwn20%2Finstances%2Fsynset-software-noun-1%3E.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0A%3Fsubject+rdfs%3Acomment+%3Fabstract.%0D%0AFILTER+%28lang%28%3Flabel%29+%3D+%22en%22+%26%26+lang%28%3Fabstract%29+%3D+%22en%22%29%0D%0A%7D+LIMIT+20 "Outgoing link (in new window)")
* [Airlines](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+%7B%0D%0A%3Fsubject+dbpedia2%3Awordnet_type+%3Chttp%3A%2F%2Fwww.w3.org%2F2006%2F03%2Fwn%2Fwn20%2Finstances%2Fsynset-airline-noun-2%3E.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0A%3Fsubject+rdfs%3Acomment+%3Fabstract.%0D%0AFILTER+%28lang%28%3Flabel%29+%3D+%22en%22+%26%26+lang%28%3Fabstract%29+%3D+%22en%22%29%0D%0A%7D+LIMIT+20 "Outgoing link (in new window)")

<a name="h434-10"></a>

### 4.3. Infobox Data

<a name="p31398-20"></a>

Wikipedia infoboxes contain very specific information about things and are thus a very valuable source of structured information that can be used to ask expressive queries against Wikipedia. The DBpedia project currently extracts three different datasets from the Wikipedia infoboxes.

1. The **Infobox Dataset** is created using our initial, now three year old infobox parsing approach. This extractor extracts all properties from all infoboxes and templates within all Wikipedia articles. Extracted information is represented using properties in the `http://dbpedia.org/property/` namespace. The names of the these properties directly reflect the name of the Wikipedia infobox property. Property names are not cleaned or merged. Property types are not part of a subsumption hierarchy and there is no consistent ontology for the infobox dataset. Currently, there are approximately 8000 different property types. The infobox extractor performs only a minimal amount of property value clean-up, e.g., by converting a value like &#147;June 2009&#148; to the XML Schema format &#147; 2009-06 &#148;. You should therefore use the infobox dataset only if your application requires complete coverage of all Wikipeda properties and you are prepared to accept relatively noisy data.
2. The **Mapping-based Datasets**. With the DBpedia 3.2 release, we introduced a new infobox extraction method which is based on hand-generated mappings of Wikipedia infoboxes/templates to a newly created [DBpedia ontology](http://wiki.dbpedia.org/Ontology2014?v=l4h "Ontology 2014"). The mappings adjust weaknesses in the Wikipedia infobox system, like using different infoboxes for the same type of thing (class) or using different property names for the same property. Therefore, the instance data within the Mapping-based Dataset is much cleaner and better structured than the Raw Infobox Dataset, but currently doesn't cover all infobox types and infobox properties within Wikipedia. Starting with DBpedia release 3.5, we provide three different Mapping-based Datasets:
	* The **Mapping-based Types** dataset contains the `rdf:types` of the instances which have been extracted from the infoboxes.
	* The **Mapping-based Properties** dataset contains the actual data values that have been extracted from infoboxes. The data values are represented using ontology properties (e.g., 'volume') that may be applied to different things (e.g., the volume of a lake and the volume of a planet). This restricts the number of different properties to a minimum, but has the drawback that it is not possible to automatically infer the class of an entity based on a property. For instance, an application that discovers an entity described using the volume property cannot infer that the entity is a lake and then, for example, use a map to visualize the entity. Properties are represented using properties following the `http://dbpedia.org/ontology/{propertyname}` naming schema. All values are normalized to their respective SI unit.
	* The **Mapping-based Properties (Specific)** dataset contains properties which have been specialized for a specific class using a specific unit. e.g. the property height is specialized on the class Person using the unit centimetres instead of metres. Specialized properties follow the `http://dbpedia.org/ontology/{Class}/{property}` naming schema (e.g. `http://dbpedia.org/ontology/Person/height`). The properties have a single class as rdfs:domain and rdfs:range and can therefore be used for classification reasoning. This makes it easier to express queries against the data, e.g., finding all lakes whose volume is in a certain range. Typically, the range of the properties are not using SI units, but a unit which is more appropriate in the specific domain.

<a name="p31398-21"></a>

All three data sets are available for [download](http://wiki.dbpedia.org/Datasets2014?v=jd3 "Downloads 2014") as well as being available for queries via the DBpedia SPARQL endpoint.

<a name="p31398-22"></a>

The mapping-based data enables sophisticated, fine-grained queries over the data set. Some example queries are shown below:

<a name="h434-11"></a>

#### 4.3.1. Querying the Infobox Dataset

* [Abstracts of movies starring Tom Cruise, released before 1999](http://dbpedia.org/snorql/?query=SELECT+%3Fsubject+%3Flabel+%3Freleased+%3Fabstract+WHERE+{%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FFilm%3E.%0D%0A%3Fsubject+dbpedia2%3Astarring+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FTom_Cruise%3E.%0D%0A%3Fsubject+rdfs%3Acomment+%3Fabstract.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0AFILTER%28lang%28%3Fabstract%29+%3D+%22en%22+%26%26+lang%28%3Flabel%29+%3D+%22en%22%29.%0D%0A%3Fsubject+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FreleaseDate%3E+%3Freleased.%0D%0AFILTER%28xsd%3Adate%28%3Freleased%29+%3C+%222000-01-01%22^^xsd%3Adate%29.%0D%0A}+ORDER+BY+%3Freleased%0D%0ALIMIT+20%0D%0A "Outgoing link (in new window)")
* [The official websites of companies with more than 50000 employees](http://dbpedia.org/snorql/?query=SELECT+DISTINCT+%3Fsubject+%0D%0A++++++++++++++++%3Femployees+%0D%0A++++++++++++++++%3Fhomepage+%0D%0A++WHERE+%0D%0A++++{%0D%0A++++++%3Fsubject++rdf%3Atype+++++++++++++++%3Chttp%3A%2F%2Fdbpedia.org%2Fclass%2Fyago%2FCompany108058098%3E++.%0D%0A++++++%3Fsubject++dbpedia2%3AnumEmployees++%3Femployees%0D%0A++++++++FILTER++%28+xsd%3Ainteger%28%3Femployees%29+%3E%3D+50000+%29+++++++++++++++++++++++++++++++++++++.%0D%0A++++++%3Fsubject++foaf%3Ahomepage++++++++++%3Fhomepage+++++++++++++++++++++++++++++++++++++++++.%0D%0A++++}+%0D%0A++ORDER+BY++DESC%28xsd%3Ainteger%28%3Femployees%29%29%0D%0A++LIMIT++20%0D%0A "Outgoing link (in new window)")
* [Cities with more than 2 million habitants](http://dbpedia.org/snorql/?query=SELECT+%3Fsubject+%3Fpopulation+WHERE+{%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FCity%3E.%0D%0A%3Fsubject+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FpopulationUrban%3E+%3Fpopulation.%0D%0AFILTER+%28xsd%3Ainteger%28%3Fpopulation%29+%3E+2000000%29%0D%0A}%0D%0AORDER+BY+DESC%28xsd%3Ainteger%28%3Fpopulation%29%29%0D%0ALIMIT+20 "Outgoing link (in new window)")
<a name="h434-12"></a>

#### 4.3.2. Querying the Infobox Ontology

<a name="p31398-23"></a>

List all episodes of the HBO television series The Sopranos ordered by their air-date:

<a name="p31398-24"></a>
<textarea class="code" readonly="readonly" rows="10">
SELECT *
WHERE
{
?e &lt;http://dbpedia.org/ontology/series&gt; &lt;http://dbpedia.org/resource/The_Sopranos&gt; .
?e &lt;http://dbpedia.org/ontology/releaseDate&gt; ?date   .
?e &lt;http://dbpedia.org/ontology/episodeNumber&gt; ?number   .
?e &lt;http://dbpedia.org/ontology/seasonNumber&gt; ?season
}
ORDER BY DESC(?date)
</textarea>
<a name="p31398-25"></a>

[SPARQL Result](http://dbpedia.org/sparql?default-graph-uri=http%3A%2F%2Fdbpedia.org&amp;query=select+*%0D%0Awhere%0D%0A{%0D%0A%3Fe+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2Fseries%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FThe_Sopranos%3E+.%0D%0A%3Fe+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FreleaseDate%3E+%3Fdate+.%0D%0A%3Fe+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FepisodeNumber%3E+%3Fnumber+.%0D%0A}%0D%0Aorder+by+desc(%3Fdate)&amp;format=text%2Fhtml&amp;debug=on "Outgoing link (in new window)")

<a name="p31398-26"></a>

Software developed by an organisation founded in California:

<a name="p31398-27"></a>
<textarea class="code" readonly="readonly" rows="9">
SELECT *
WHERE
{ 
?company a   &lt;http://dbpedia.org/ontology/Organisation&gt; .
?company &lt;http://dbpedia.org/ontology/foundationPlace&gt; &lt;http://dbpedia.org/resource/California&gt; .
?product &lt;http://dbpedia.org/ontology/developer&gt; ?company   .
?product a   &lt;http://dbpedia.org/ontology/Software&gt;
}
</textarea>
<a name="p31398-28"></a>

[SPARQL Result](http://dbpedia.org/sparql?default-graph-uri=http%3A%2F%2Fdbpedia.org&amp;query=select+*%0D%0Awhere%0D%0A{+%3Fcompany+a+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FOrganisation%3E+.%0D%0A%3Fcompany+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FfoundationPlace%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCalifornia%3E+.%0D%0A%3Fproduct+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2Fdeveloper%3E+%3Fcompany++.%0D%0A%3Fproduct++a+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FSoftware%3E+.%0D%0A}%0D%0A&amp;format=text%2Fhtml&amp;debug=on "Outgoing link (in new window)")

<a name="h434-13"></a>

### 4.4. External Links

<a name="p31398-29"></a>

The DBpedia data set contains HTML links to external web pages as well as RDF links into external data sources.

<a name="p31398-30"></a>

There are two types of links to HTML pages: `dbpedia:reference` links point to several web pages about a thing. In addition, some things also have `[foaf:homepage](http://xmlns.com/foaf/0.1/#term_homepage)` links that point to web pages that can be considered the &#147;official homepage&#148; of a thing.

<a name="p31398-31"></a>

RDF links are represented using the `owl:sameAs` property. Please refer to [Interlinking](Interlinking?v=ma7 "Interlinking 2014") for more information about RDF links and the interlinked data sets.

<a name="h434-14"></a>

#### 4.4.1. FOAF Homepage

* [Official websites of Universities](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+%7B%0D%0A%3Fs+foaf%3Ahomepage+%3Fh.%0D%0A%3Fs+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fclass%2Fyago%2FUniversity108286163%3E.%0D%0A%7D+LIMIT+20 "Outgoing link (in new window)")
* [Official websites of Capitals](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fcity+foaf%3Ahomepage+%3Fhomepage+.%0D%0A%3Fcountry+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FCountry%3E+.%0D%0A%3Fcountry+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2Fcapital%3E+%3Fcity+.%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
<a name="h434-15"></a>

#### 4.4.2. Owl:sameAs Links

* Geographical (to [GeoNames.org](http://geonames.org "Outgoing link (in new window)"), [Eurostat data](http://www4.wiwiss.fu-berlin.de/eurostat/ "Outgoing link (in new window)"), and the RDF version of the [CIA Factbook](http://www4.wiwiss.fu-berlin.de/factbook/ "Outgoing link (in new window)")):
	* [Countries](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+owl%3AsameAs+%3Flink.%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FCountry%3E%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
* Authors / Books (to [quotationsbook.com](http://quotationsbook.com "Outgoing link (in new window)") and [Project Gutenberg RDF](http://www4.wiwiss.fu-berlin.de/gutendata/ "Outgoing link (in new window "). Links to the [RDF Book Mashup](http://sites.wiwiss.fu-berlin.de/suhl/bizer/bookmashup/ "Outgoing link (in new window)") will follow soon ):
	* [Authors](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+owl%3AsameAs+%3Flink.%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2FWriter%3E%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
* Computer Scientist publications [DBLP](http://www4.wiwiss.fu-berlin.de/dblp/ "Outgoing link (in new window)"):
	* [DBLP](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+%7B%0D%0A%3Fsubject+owl%3AsameAs+%3Flink.%0D%0A%3Fsubject+rdf%3Atype+%3Chttp%3A%2F%2Fdbpedia.org%2Fclass%2Fyago%2FProgrammer110481268%3E%0D%0A%7D+LIMIT+20 "Outgoing link (in new window)")
* U.S. Census Statistical Data [rdfabout.com](http://rdfabout.com/demo/census/ "Outgoing link (in new window)"), RDF version by [Joshua Tauber](http://razor.occams.info/ "Outgoing link (in new window)"):
	* [Links for States of the U.S.A.](http://dbpedia.org/snorql/?query=SELECT+*+WHERE+{%0D%0A%3Fsubject+owl%3AsameAs+%3Flink.%0D%0A%3Fsubject++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AStates_of_the_United_States%3E+.%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
<a name="h434-16"></a>

### 4.5. Geo-Coordinates

<a name="p31398-32"></a>

Besides coordinates extracted from infoboxes, the DBpedia data set contains additional geo-coordinates for 1,094,000 geographic locations. Geo-coordinates are expressed using the [W3C Basic Geo Vocabulary](http://www.w3.org/2003/01/geo/ "Outgoing link (in new window)").

<a name="p31398-33"></a>

Besides simple listings of geo-coordinates (e.g., [German soccer stadiums](http://dbpedia.org/snorql/?query=PREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2003%2F01%2Fgeo%2Fwgs84_pos%23%3E%0D%0ASELECT+%3Fsubject+%3Flat+%3Flong+WHERE+{%0D%0A%3Fsubject+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AFootball_venues_in_Germany%3E.%0D%0A%3Fsubject+geo%3Alat+%3Flat.%0D%0A%3Fsubject+geo%3Along+%3Flong.%0D%0A}+LIMIT+20 "Outgoing link (in new window)")), the new geo-coordinates allow sophisticated queries, like &#147;show me all things next to the&#148;:

* [Eiffel Tower](http://dbpedia.org/snorql/?query=PREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2003%2F01%2Fgeo%2Fwgs84_pos%23%3E%0D%0ASELECT+%3Fsubject+%3Flabel+%3Flat+%3Flong+WHERE+{%0D%0A%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FEiffel_Tower%3E+geo%3Alat+%3FeiffelLat.%0D%0A%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FEiffel_Tower%3E+geo%3Along+%3FeiffelLong.%0D%0A%3Fsubject+geo%3Alat+%3Flat.%0D%0A%3Fsubject+geo%3Along+%3Flong.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0AFILTER%28%3Flat+-+%3FeiffelLat+%3C%3D+0.05+%26%26+%3FeiffelLat+-+%3Flat+%3C%3D+0.05+%26%26%0D%0A%3Flong+-+%3FeiffelLong+%3C%3D+0.05+%26%26+%3FeiffelLong+-+%3Flong+%3C%3D+0.05+%26%26%0D%0Alang%28%3Flabel%29+%3D+%22en%22%0D%0A%29.%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
* [Brandenburg Gate](http://dbpedia.org/snorql/?query=PREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2003%2F01%2Fgeo%2Fwgs84_pos%23%3E%0D%0ASELECT+%3Fsubject+%3Flabel+%3Flat+%3Flong+WHERE+{%0D%0A%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FBrandenburg_Gate%3E+geo%3Alat+%3FbrandenburgLat.%0D%0A%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FBrandenburg_Gate%3E+geo%3Along+%3FbrandenburgLong.%0D%0A%3Fsubject+geo%3Alat+%3Flat.%0D%0A%3Fsubject+geo%3Along+%3Flong.%0D%0A%3Fsubject+rdfs%3Alabel+%3Flabel.%0D%0AFILTER%28%3Flat+-+%3FbrandenburgLat+%3C%3D+0.05+%26%26+%3FbrandenburgLat+-+%3Flat+%3C%3D+0.05+%26%26%0D%0A%3Flong+-+%3FbrandenburgLong+%3C%3D+0.05+%26%26+%3FbrandenburgLong+-+%3Flong+%3C%3D+0.05+%26%26%0D%0Alang%28%3Flabel%29+%3D+%22en%22%0D%0A%29.%0D%0A}+LIMIT+20 "Outgoing link (in new window)")
<a name="h434-17"></a>

## 5. Provenance Meta-Data

<a name="p31398-34"></a>

In addition to the triples provided by the N-Triples datasets, the N-Quads datasets include a provenance URI to each statement. The provenance URI denotes the origin of the extracted triple in Wikipedia.

<a name="p31398-35"></a>

The provenance URI is composed of the URI of the article from Wikipedia where the statement has been extracted and a number of parameters denoting the exact source line.

The following parameters are set:

* `absolute-line:` The (absolute) line in the Wikipedia article source. The first line of a source has the line number 1.
* `relative-line:` The line in the Wikipedia article source in respect of the current section.
* `section:` The section inside the article

<a name="p31398-36"></a>

**Example:** `http://en.wikipedia.org/wiki/BMW_7_Series#section=E23&amp;relative-line=1&amp;absolute-line=23`

The source of the given statement can be found in the 23th line. It is located in the first line of the section &#147;E23&#148;.

<a name="h434-18"></a>

## 6. Localized Datasets

<a name="p31398-37"></a>

The localized datasets contain the complete DBpedia data from non-English Wikipedias. Until DBpedia release 3.6, we extracted data from non-English Wikipedia pages only if there exists an equivalent English page, as we wanted to have a single URI to identify a resource across all 97 languages. However, since there are many pages in the non-English Wikipedia editions that do not have an equivalent English page (especially small towns in different countries, e.g. the Austrian village Endach, or legal and administrative terms that are just relevant for a single country) relying on English URIs only had the negative effect that DBpedia did not contain data for these entities and many DBpedia users have complained about this shortcoming.

<a name="p31398-38"></a>

Since the DBpedia 3.7 release, we provide localized DBpedia editions for download that contain data from all Wikipedia pages in a specific language. In DBpedia 3.7, these localized editions covered the following 15 languages: ca, de, el, es, fr, ga, hr, hu, it, nl, pl, pt, ru, sl, tr. Starting with DBpedia 3.8, we provide localized DBpedia editions for all languages.

<a name="p31398-39"></a>

The IRIs identifying entities in these internationalized datasets are constructed directly from the non-English title and a language-specific URI namespaces (e.g. [http://ja.dbpedia.org/resource/&#12505;&#12523;&#12522;&#12531;](http://ja.dbpedia.org/page/%E3%83%99%E3%83%AB%E3%83%AA%E3%83%B3 "Outgoing link (in new window)")), so there are now many different URIs in DBpedia that refer to Berlin.

<a name="p31398-40"></a>

We also extract the inter-language links from the different Wikipedia editions. Thus, whenever an inter-language links between a non-English Wikipedia page and its English equivalent exists, the resulting owl:sameAs link can be used to relate the localized DBpedia URI to the equivalent in the main (English) DBpedia edition. The localized DBpedia editions are provided for download on the [DBpedia download page](Downloads?v=jd3 "Downloads 2014").

<a name="p31398-41"></a>

Note that not all localized editions provide public SPARQL endpoints, nor do all localized URIs dereference. This might change in the future, as more local DBpedia chapters are set up in different countries as part of the [DBpedia internationalization effort](http://wiki.dbpedia.org/Internationalization?v=kme "Internationalization").

<a name="p31398-42"></a>

All DBpedia IRIs/URIs in the canonicalized datasets use the generic namespace `http://dbpedia.org/`. For backwards compatibility, the N-Triples files (.nt, .nq) use URIs, e.g. [http://dbpedia.org/resource/Bo%C3%B6tes](http://dbpedia.org/resource/Bo%C3%B6tes "Outgoing link (in new window)"). The Turtle (.ttl) files use IRIs, e.g. [http://dbpedia.org/resource/Bo&#246;tes](http://dbpedia.org/resource/Bo&#246;tes "Outgoing link (in new window)").

<a name="p31398-43"></a>

The localized datasets use DBpedia IRIs (not URIs) and language-specific namespaces, e.g. [http://el.dbpedia.org/resource/&#914;&#949;&#961;&#959;&#955;&#943;&#957;&#959;](http://el.dbpedia.org/resource/%CE%92%CE%B5%CF%81%CE%BF%CE%BB%CE%AF%CE%BD%CE%BF "Outgoing link (in new window)").

<a name="h434-19"></a>

### 6.1. Directory structure and file names

<a name="p31398-44"></a>

For the DBpedia 3.7 release, we created two separate folders on the [download server](http://downloads.dbpedia.org/ "Outgoing link (in new window)"):
[/3.7/](http://downloads.dbpedia.org/3.7/ "Outgoing link (in new window)")
for the datasets using 'English' URIs, [/3.7-i18n/](http://downloads.dbpedia.org/3.7-i18n/ "Outgoing link (in new window)")
for the datasets using 'local' URIs. Since the 3.8 release, we abandoned this high-level distinction and instead offer different dataset files in the download folder for each language, where the files with 'local' IRIs are named after their dataset, while the files with 'English' URIs/IRIs append__en_uris_to the dataset name. Examples:

* [/3.7/de/labels_de.nt.bz2](http://downloads.dbpedia.org/preview.php?file=3.7_sl_de_sl_labels_de.nt.bz2 "Outgoing link (in new window)") -&gt; [/3.8/de/labels_en_uris_de.nt.bz2](http://downloads.dbpedia.org/preview.php?file=3.8_sl_de_sl_labels_en_uris_de.nt.bz2 "Outgoing link (in new window)") (Canonicalized dataset, 'English' URIs)
* [/3.7-i18n/de/labels_de.nt.bz2](http://downloads.dbpedia.org/preview.php?file=3.7-i18n_sl_de_sl_labels_de.nt.bz2 "Outgoing link (in new window)") -&gt; [/3.8/de/labels_de.nt.bz2](http://downloads.dbpedia.org/preview.php?file=3.8_sl_de_sl_labels_de.nt.bz2 "Outgoing link (in new window)") (Internationalized dataset, 'local' IRIs) 

<a name="h434-20"></a>

### 6.2. Data Set Statistics

* [Dataset Statistics](http://wiki.dbpedia.org/Datasets/DatasetStatistics?v=lcc "Datasets / Dataset Statistics")
provides detailed statistics about the DBpedia datasets in 28 languages.
* [Cross-Language Statistics](http://wiki.dbpedia.org/Datasets/CrossLanguageOverlapStatistics?v=23h "Datasets / Cross Language Overlap Statistics")
provides statistics about the cross-language overlap of instances and property values between these lanuages.

<a name="h434-21"></a>

## 7. iPopulator

<a name="p31398-45"></a>

[iPopulator](http://www.hpi.uni-potsdam.de/naumann/projekte/completed_projects/ipopulator.html "Outgoing link (in new window)") is a system that automatically populates infoboxes of Wikipedia articles by extracting attribute values from the article's text. The dataset contains new extracted information and complements DBpedia's attribute values.

<a name="h434-22"></a>

## 8. Datasets for Natural Language Processing (NLP)

<a name="p31398-46"></a>

Each and every dataset from DBpedia is potentially useful for several tasks related to Natural Language Processing (NLP) and Computational Linguistics. We have described in [Datasets/NLP](http://wiki.dbpedia.org/Datasets/NLP?v=yqj "Datasets / NLP") a few examples of how to use these datasets. Moreover, we describe a number of extended datasets that were generated during the creation of DBpedia Spotlight and other NLP-related projects.

<a name="h434-23"></a>

## 9. DBpedia as Tables

<a name="p31398-47"></a>

As some of the potential users of DBpedia might not be familiar with the RDF data model and the SPARQL query language, we provide some of the core DBpedia data also in the form of Comma-Seperated-Values (CSV) files that can easily be processed using standard tools such as spreadsheet applications, relational databases or data mining tools. More infomation about the tabular version of DBpedia is found at[DBpediaAsTables](http://wiki.dbpedia.org/DBpediaAsTables?v=15os "DBpedia As Tables").

<a name="h434-24"></a>

## 10. License

<a name="p31398-48"></a>

DBpedia is derived from [Wikipedia](http://www.wikipedia.org/ "Outgoing link (in new window)") and is distributed under the same licensing terms as Wikipedia itself. As Wikipedia has moved to dual-licensing, we also dual-license DBpedia starting with release 3.4.

<a name="p31398-49"></a>

DBpedia data from version 3.4 on is licensed under the terms of the [Creative Commons Attribution-ShareAlike 3.0](http://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License "Outgoing link (in new window)") license and the [GNU Free Documentation License](http://en.wikipedia.org/wiki/Wikipedia:Text_of_the_GNU_Free_Documentation_License "Outgoing link (in new window)"). All DBpedia releases up to and including release 3.3 are licensed under the terms of the [GNU Free Documentation License](http://en.wikipedia.org/wiki/Wikipedia:Text_of_the_GNU_Free_Documentation_License "Outgoing link (in new window)") only.

<a name="p31398-50"></a>
_Attribution_ in this case means_keep DBpedia URIs visible and active through at least one (preferably all) of `@href`, `&lt;link /&gt;`, or `&#147;Link:"`._If live links are impossible (e.g., when printed on paper), a textual blurb-based attribution is acceptable.

<a name="p31398-51"></a>

![](http://m.okfn.org/images/ok_buttons/od_80x15_red_green.png)
This material is Open Knowledge.
