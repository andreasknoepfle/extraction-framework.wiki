# Create a better DBpedia for your language / new DBpedia language chapter

TODO

## Guide for Internationalization Developers
General information about the [extraction framework](https://github.com/dbpedia/extraction-framework/wiki/The-DBpedia-Information-Extraction-Framework) is in the main [documentation](https://github.com/dbpedia/extraction-framework/wiki/Extraction-Instructions). The procedure is exactly the same but you will have to change some configuration files for better results. Most internationalization (I18n) configuration options are in the core module under org.dbpedia.extraction.config

Questions may be asked on the [DBpedia developers list](https://lists.sourceforge.net/lists/listinfo/dbpedia-developers).

You are also encouraged to read the DBpedia I18n paper before proceeding further, all issues in this page are discussed there
* [DBpedia – A Large-scale, Multilingual Knowledge Base Extracted from Wikipedia](http://svn.aksw.org/papers/2013/SWJ_DBpedia/public.pdf)
* [Internationalization of Linked Data: The case of the Greek DBpedia edition](http://svn.aksw.org/papers/2011/DBpedia_I18n/public.pdf)
* [Publications about DBpedia](http://wiki.dbpedia.org/Publications)

## Encoding / resource namespace / titles
We encourage you to use xx.dbpedia.org as the namespace of your localized extraction of language xx. 
However, if you want, you can choose the generic domain name dbpedia.org instead of the default xx.dbpedia.org.
The option (for now) is in the following file:
`[extraction_framework/core/src/main/scala]
org.dbpedia.extraction.util.Language.scala

     // default: no language use generic domain
     val generic = Set[String]()

     // change to this if language xx should be extracted using the generic domain
     val generic = Set("xx")`
A setting in dump/extract.properties selects if URIs are serialized as URIs, IRIs, or both. For example, with the following settings, files with the suffix iri.nt (containing IRIs in N-Triples format) and uri.nq (containing URIs in N-Quads format) are written.


`formats=iri.nt,uri.nq`


Currently, these format combinations are available: iri or uri, followed by a dot and one of nt (N-Triples), nq (N-Quads), ttl (Turtle), tql (Turtle Quads – N-Quads with Turtle encoding), triples.trix, quads.trix.

## Extractor / Parser tuning
**org.dbpedia.extraction.config**

Some extractors/Parsers are language sensitive, and you need to set up language specific options for them to work:
* Disambiguation Extractor
* Homepage Extractor
* Image Extractor
* Infobox Extractor
* Inter Language Links Extractor
* Template Parameter Extractor
* Date Time Parser
* Duration
* Flag Template Parser
* Unit Value Parse

If you want to know a list of extractors that you should use for your language, see:
[http://mappings.dbpedia.org/index.php/DBpedia_datasets](http://mappings.dbpedia.org/index.php/DBpedia_datasets)

## Interlinking
In order to create links to the English DBpedia and to the LOD Cloud, you will have to run some scripts. Go to `scripts/shell-script`, and run the `interwiki` links, and then the `interlinking` scripts.

Interwiki creates `owl:sameAs` links between two Wikipedias / DBpedias. It uses the Inter Language Links Extractor, but it removes all one-way links. It has been shown that one-way links (<10%) are responsible for >90% of errors in article linking. (See [DBpedia I18n paper](http://svn.aksw.org/papers/2011/DBpedia_I18n/public.pdf) sec 5.1)

The interlinking script takes the `owl:sameAs` links (output of the previous script), downloads all the databases linking DBpedia to other datasources, and filters them down to the common triples.

## Loading triples

## Dereferenceable IRIs / URIs

## Setting up Apache

## Setting up your i18n chapter
If you want to set up a new DBpedia chapter, you first have to download the extraction framework and look at the i18n-specific changes described in this page.

When you are done, you can set up your chapter. Please perform the following steps:<br /> 
1. Add your URLs to the table of chapters: http://wiki.dbpedia.org/Internationalization/Chapters.<br /> 
2. Add your name to the contacts: http://dbpedia.org/Internationalization.<br /> 
3. Send to [dbpedia-developers](https://lists.sourceforge.net/lists/listinfo/dbpedia-developers) a pull request for modifications you've made to the code.<br /> 
4. Add to the wiki any instructions that were missing when you started, adding the things that you had to figure out yourself.<br /> 
5. Set up a landing page acknowledging the mapping editors and other people that supported the creation of your chapter. <br /> 
6. Give us the IPs for redirection/forwarding to your subdomain (e.g. es.dbpedia.org)<br /> 
6.1 Send us the URL to your landing page<br /> 
6.2 Send us the URL to one example resource in your Linked Data deployment<br /> 
6.3 Send us the URL to your SPARQL endpoint<br /> 
7. Make sure you've spelled DBpedia correctly (it is not DBPedia or dbPedia, it is **DBpedia**).<br /> 
8. We recommend naming your chapter **DBpedia “Insert Language Name”**. Examples: DBpedia Portuguese, DBpedia Italiano, DBpédia en français. Avoid using country names or nationalities, specially in cases where the language is spoken in multiple countries. Prefer less esoteric names: Italiano may sound better than Italophone.<br /> 
9. Create (and update on every release) your entry to datahub.io. You can take complete examples form the [English DBpedia](http://datahub.io/dataset/dbpedia-pt), the [Greek](http://datahub.io/dataset/dbpedia-pt) or the [Dutch](http://datahub.io/dataset/dbpedia-pt). The following validator service should also be used (if you wan tto be also included in the LOD Cloud): http://validator.lod-cloud.net/validate.php<br /> 