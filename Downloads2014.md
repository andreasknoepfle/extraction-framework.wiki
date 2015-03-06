
<a name="p36369-1"></a>
<a name="h394-1"></a>

# DBpedia 2014 Downloads

<a name="p36369-2"></a>

This pages provides downloads of the DBpedia datasets. The DBpedia datasets are licensed under the terms of the [Creative Commons Attribution-ShareAlike License](http://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License "Outgoing link (in new window)") and the [GNU Free Documentation License](http://en.wikipedia.org/wiki/Wikipedia:Text_of_the_GNU_Free_Documentation_License "Outgoing link (in new window)"). ![](http://m.okfn.org/images/ok_buttons/od_80x15_red_green.png) The downloads are provided as N-Triples and N-Quads, where the N-Quads version contains additional provenance information for each statement. All files are [bzip2](http://www.bzip.org/ "Outgoing link (in new window)") <sup>[1](#ftnd1)</sup> packed.

In addition to the RDF version of the data, we also provide a tabular version of some of the core DBpedia data sets as CSV and JSON files. See [DBpediaAsTables](http://wiki.dbpedia.org DBpediaAsTables?v=15os "DBpedia As Tables").

Older Versions:

* [DBpedia 3.9](http://wiki.dbpedia.org/Downloads39?v=2zd "Downloads 39")
* [DBpedia 3.8](http://wiki.dbpedia.org/Downloads38?v=6c5 "Downloads 38")
* [DBpedia 3.7](http://wiki.dbpedia.org/Downloads37?v=u9u "Downloads 37")
* [DBpedia 3.6](http://wiki.dbpedia.org/Downloads36?v=ebv "Downloads 36")
* [DBpedia 3.5.1](http://wiki.dbpedia.org/Downloads351?v=13ws "Downloads 351")
* [DBpedia 3.5](http://wiki.dbpedia.org/Downloads35?v=pb8 "Downloads 35")
* [DBpedia 3.4](http://wiki.dbpedia.org/Downloads34?v=hmc "Downloads 34")
* [DBpedia 3.3](http://wiki.dbpedia.org/Downloads33?v=sxh "Downloads 33")
* [DBpedia 3.2](http://wiki.dbpedia.org/Downloads32?v=18x3 "Downloads 32")
* [DBpedia 3.1](http://wiki.dbpedia.org/Downloads31?v=a41 "Downloads 31")
* [DBpedia 3.0](http://wiki.dbpedia.org/Downloads30?v=17x1 "Downloads 30")
* [DBpedia 3.0RC](http://wiki.dbpedia.org/Downloads30RC?v=k04 "Downloads 30 RC")
* [DBpedia 2.0](http://wiki.dbpedia.org/Downloads20?v=167f "Downloads 20")

<a name="p36369-3"></a>

See also the [change log](http://wiki.dbpedia.org/Changelog?v=x0k "Change Log") for recent changes and developments.

<a name="p36369-4"></a>

## Contents

[1. Wikipedia Input Files](#h394-2)
[2. Ontology](#h395-1)
[3. Canonicalized Datasets](#h398-1)
[4. Localized Datasets](#h407-1)
[5. Links to other datasets](#h417-1)
[6. Dataset Descriptions](#h416-1)
[7. NLP Datasets](#h27850-1)

<a name="h394-2"></a>

## 1. Wikipedia Input Files

<a name="p36369-5"></a>

The datasets were extracted from [Wikipedia dumps](http://dumps.wikimedia.org/ "Outgoing link (in new window)") generated in late April / early May 2014. We used a [Wikidata](http://www.wikidata.org/ "Outgoing link (in new window)") cross-language link dump from June 2014 to interconnect concepts between languages. See also all [specific dump dates and times](http://wiki.dbpedia.org/DumpDatesDBpedia2014?v=kh9 "Dump Dates DBpedia 2014").

<a name="p36369-6"></a>
<a name="p26502-1"></a>
<a name="h395-1"></a>

## 2. Ontology



| Dataset | owl |
|---------|-----|
| [](#download-dbpedia-ontology)[DBpedia Ontology](#dbpedia-ontology) | [owl](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/dbpedia_2014.owl.bz2 "Lines: 29.5K; File size (download): 137KiB; File size (unpacked): 2.2MiB") [?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_dbpedia_2014.owl.bz2.txt) | 

<a name="p26502-2"></a>

<a name="p27028-1"></a>
<a name="h398-1"></a>

## 3. Canonicalized Datasets

<a name="p27028-2"></a>

These datasets contain triples extracted from the respective Wikipedia whose subject and object resource have an equivalent English article.
[more...](Datasets?v=zf#h18-19 "Datasets")

<a name="p27028-3"></a>

All DBpedia IRIs/URIs in the canonicalized datasets use the generic namespace_http://dbpedia.org/resource/_. For backwards compatibility, the N-Triples files (.nt, .nq) use URIs, e.g._http://dbpedia.org/resource/Bras%C3%ADlia_. The Turtle (.ttl) files use IRIs, e.g._http://dbpedia.org/resource/Bras&#237;lia_.

<a name="p27028-4"></a>

**NOTE: You can find DBpedia dumps in 125 languages at our [DBpedia download server](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/ "Outgoing link (in new window)").**

<a name="p27028-5"></a>
_Click on the dataset names to obtain additional information. Click on the question mark next to a download link to preview file contents._

//TODO


<a name="p15329-2"></a>
<a name="p39167-1"></a>
<a name="h407-1"></a>

## 4. Localized Datasets

<a name="p39167-2"></a>

These datasets contain triples extracted from the respective Wikipedia, including the ones whose URIs do not have an equivalent English article.
[more...](Datasets?v=zf#h18-19 "Datasets")

<a name="p39167-3"></a>

The localized datasets use DBpedia IRIs (not URIs) and language-specific namespaces, e.g._http://pt.dbpedia.org/resource/Bras&#237;lia_.

<a name="p39167-4"></a>

**NOTE: You can find DBpedia dumps in 125 languages at our [DBpedia download server](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/ "Outgoing link (in new window)").**

<a name="p39167-5"></a>
_Click on the dataset names to obtain additional information. Click on the question mark next to a download link to preview file contents._
//TODO

<a name="p15319-1"></a>

<a name="p13576-2"></a>

<a name="p40350-1"></a>
<a name="h417-1"></a>

## 5. Links to other datasets

<a name="p40350-2"></a>

These datasets contain triples linking DBpedia to many other datasets.

<a name="p40350-3"></a>

The URIs in these dumps use the generic namespace_http://dbpedia.org/resource/_.

<a name="p40350-4"></a>

**NOTE: You can find DBpedia dumps in 125 languages at our [DBpedia download server](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/ "Outgoing link (in new window)").**

<a name="p40350-5"></a>
_Click on the dataset names to obtain additional information. Click on the question mark next to a download link to preview file contents._

<a name="p13727-1"></a>



| Dataset | links | 
|---------|--------|
| [](#download-links-to-amsterdam-museum-data)[Links to Amsterdam Museum data](#links-to-amsterdam-museum-data) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/amsterdammuseum_links.nt.bz2 "Lines: 627; File size (download): 6.8KiB; File size (unpacked): 84.1KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_amsterdammuseum_links.nt.bz2.txt) | 
| [](#download-links-to-bbc-wildlife-finder)[Links to BBC Wildlife Finder](#links-to-bbc-wildlife-finder) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/bbcwildlife_links.nt.bz2 "Lines: 444; File size (download): 4.8KiB; File size (unpacked): 63.8KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_bbcwildlife_links.nt.bz2.txt) | 
| [](#download-links-to-rdf-bookmashup)[Links to RDF Bookmashup](#links-to-rdf-bookmashup) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/bookmashup_links.nt.bz2 "Lines: 9.1K; File size (download): 71KiB; File size (unpacked): 1.3MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_bookmashup_links.nt.bz2.txt) | 
| [](#download-links-to-bricklink)[Links to Bricklink](#links-to-bricklink) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/bricklink_links.nt.bz2 "Lines: 10.1K; File size (download): 24.8KiB; File size (unpacked): 1.3MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_bricklink_links.nt.bz2.txt) | 
| [](#download-links-to-cordis)[Links to CORDIS](#links-to-cordis) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/cordis_links.nt.bz2 "Lines: 314; File size (download): 2.7KiB; File size (unpacked): 50.2KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_cordis_links.nt.bz2.txt) | 
| [](#download-links-to-dailymed)[Links to DailyMed](#links-to-dailymed) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/dailymed_links.nt.bz2 "Lines: 894; File size (download): 8.5KiB; File size (unpacked): 138.5KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_dailymed_links.nt.bz2.txt) | 
| [](#download-links-to-dblp)[Links to DBLP](#links-to-dblp) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/dblp_links.nt.bz2 "Lines: 196; File size (download): 2.4KiB; File size (unpacked): 28.2KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_dblp_links.nt.bz2.txt) | 
| [](#download-links-to-dbtune)[Links to DBTune](#links-to-dbtune) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/dbtune_links.nt.bz2 "Lines: 838; File size (download): 16.4KiB; File size (unpacked): 147.2KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_dbtune_links.nt.bz2.txt) | 
| [](#download-links-to-diseasome)[Links to Diseasome](#links-to-diseasome) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/diseasome_links.nt.bz2 "Lines: 2.3K; File size (download): 18.9KiB; File size (unpacked): 342.8KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_diseasome_links.nt.bz2.txt) | 
| [](#download-links-to-drugbank)[Links to DrugBank](#links-to-drugbank) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/drugbank_links.nt.bz2 "Lines: 4.8K; File size (download): 31.7KiB; File size (unpacked): 723.7KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_drugbank_links.nt.bz2.txt) | 
| [](#download-links-to-eunis)[Links to EUNIS](#links-to-eunis) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/eunis_links.nt.bz2 "Lines: 11.2K; File size (download): 99KiB; File size (unpacked): 1.4MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_eunis_links.nt.bz2.txt) | 
| [](#download-links-to-eurostat-linked-statistics)[Links to Eurostat (Linked Statistics](#links-to-eurostat-linked-statistics)) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/eurostat_linkedstatistics_links.nt.bz2 "Lines: 253; File size (download): 2.3KiB; File size (unpacked): 33.5KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_eurostat_linkedstatistics_links.nt.bz2.txt) | 
| [](#download-links-to-eurostat-wbsg)[Links to Eurostat (WBSG](#links-to-eurostat-wbsg)) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/eurostat_wbsg_links.nt.bz2 "Lines: 137; File size (download): 1.6KiB; File size (unpacked): 20.3KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_eurostat_wbsg_links.nt.bz2.txt) | 
| [](#download-links-to-cia-world-factbook)[Links to CIA World Factbook](#links-to-cia-world-factbook) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/factbook_links.nt.bz2 "Lines: 545; File size (download): 3.8KiB; File size (unpacked): 77.7KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_factbook_links.nt.bz2.txt) | 
| [](#download-links-to-flickr-wrappr)[Links to flickr wrappr](#links-to-flickr-wrappr) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/flickrwrappr_links.nt.bz2 "Lines: 4M; File size (download): 56MiB; File size (unpacked): 725.2MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_flickrwrappr_links.nt.bz2.txt) | 
| [](#download-links-to-freebase)[Links to Freebase](#links-to-freebase) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/freebase_links_en.nt.bz2 "Lines: 10M; File size (download): 106.8MiB; File size (unpacked): 1.2GiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_en_sl_freebase_links_en.nt.bz2.txt) | 
| [](#download-links-to-gadm)[Links to GADM](#links-to-gadm) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/gadm_links.nt.bz2 "Lines: 65.6K; File size (download): 496.1KiB; File size (unpacked): 7.8MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_gadm_links.nt.bz2.txt) | 
| [](#download-links-to-geonames)[Links to GeoNames](#links-to-geonames) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/geonames_links_en_en.nt.bz2 "Lines: 457K; File size (download): 3.3MiB; File size (unpacked): 53.8MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_en_sl_geonames_links_en_en.nt.bz2.txt) | 
| [](#download-links-to-geospecies)[Links to GeoSpecies](#links-to-geospecies) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/geospecies_links.nt.bz2 "Lines: 16K; File size (download): 177.2KiB; File size (unpacked): 2.1MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_geospecies_links.nt.bz2.txt) | 
| [](#download-links-to-gho)[Links to GHO](#links-to-gho) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/gho_links.nt.bz2 "Lines: 196; File size (download): 1.7KiB; File size (unpacked): 20.4KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_gho_links.nt.bz2.txt) | 
| [](#download-links-to-project-gutenberg)[Links to Project Gutenberg](#links-to-project-gutenberg) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/gutenberg_links.nt.bz2 "Lines: 2.5K; File size (download): 39KiB; File size (unpacked): 437KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_gutenberg_links.nt.bz2.txt) | 
| [](#download-links-to-italian-public-schools)[Links to Italian Public Schools](#links-to-italian-public-schools) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/italian_public_schools_links.nt.bz2 "Lines: 5.8K; File size (download): 47.9KiB; File size (unpacked): 803.3KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_italian_public_schools_links.nt.bz2.txt) | 
| [](#download-links-to-linkedgeodata)[Links to LinkedGeoData](#links-to-linkedgeodata) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/linkedgeodata_links.nt.bz2 "Lines: 103.6K; File size (download): 911.6KiB; File size (unpacked): 13.4MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_linkedgeodata_links.nt.bz2.txt) | 
| [](#download-links-to-linkedmdb)[Links to LinkedMDB](#links-to-linkedmdb) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/linkedmdb_links.nt.bz2 "Lines: 13.8K; File size (download): 127.3KiB; File size (unpacked): 1.8MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_linkedmdb_links.nt.bz2.txt) | 
| [](#download-links-to-musicbrainz)[Links to MusicBrainz](#links-to-musicbrainz) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/musicbrainz_links.nt.bz2 "Lines: 23K; File size (download): 595.7KiB; File size (unpacked): 3.5MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_musicbrainz_links.nt.bz2.txt) | 
| [](#download-links-to-new-york-times)[Links to New York Times](#links-to-new-york-times) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/nytimes_links.nt.bz2 "Lines: 9.7K; File size (download): 147.8KiB; File size (unpacked): 1.2MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_nytimes_links.nt.bz2.txt) | 
| [](#download-links-to-opencyc)[Links to OpenCyc](#links-to-opencyc) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/opencyc_links.nt.bz2 "Lines: 27.1K; File size (download): 445KiB; File size (unpacked): 3.7MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_opencyc_links.nt.bz2.txt) | 
| [](#download-links-to-openei-open-energy-info)[Links to OpenEI (Open Energy Info](#links-to-openei-open-energy-info)) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/openei_links.nt.bz2 "Lines: 678; File size (download): 7.4KiB; File size (unpacked): 88.2KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_openei_links.nt.bz2.txt) | 
| [](#download-links-to-revyu)[Links to Revyu](#links-to-revyu) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/revyu_links.nt.bz2 "Lines: 6; File size (download): 440; File size (unpacked): 1008")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_revyu_links.nt.bz2.txt) | 
| [](#download-links-to-sider)[Links to SIDER](#links-to-sider) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/sider_links.nt.bz2 "Lines: 2K; File size (download): 16.4KiB; File size (unpacked): 294.2KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_sider_links.nt.bz2.txt) | 
| [](#download-links-to-rdf-tcm)[Links to RDF-TCM](#links-to-rdf-tcm) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/tcm_links.nt.bz2 "Lines: 904; File size (download): 8.2KiB; File size (unpacked): 135.5KiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_tcm_links.nt.bz2.txt) | 
| [](#download-links-to-umbel)[Links to UMBEL](#links-to-umbel) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/umbel_links.nt.bz2 "Lines: 896.4K; File size (download): 5.7MiB; File size (unpacked): 122.5MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_umbel_links.nt.bz2.txt) | 
| [](#download-links-to-us-census)[Links to US Census](#links-to-us-census) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/uscensus_links.nt.bz2 "Lines: 12.6K; File size (download): 154KiB; File size (unpacked): 2.2MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_uscensus_links.nt.bz2.txt) | 
| [](#download-links-to-wikicompany)[Links to WikiCompany](#links-to-wikicompany) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/wikicompany_links.nt.bz2 "Lines: 8.3K; File size (download): 81KiB; File size (unpacked): 1.3MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_wikicompany_links.nt.bz2.txt) | 
| [](#download-links-to-wordnet-classes)[Links to WordNet Classes](#links-to-wordnet-classes) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/wordnet_links.nt.bz2 "Lines: 467.1K; File size (download): 3.1MiB; File size (unpacked): 72.8MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_wordnet_links.nt.bz2.txt) | 
| [](#download-yago-links)[YAGO links](#yago-links) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/yago_links.nt.bz2 "Lines: 2.9M; File size (download): 27.2MiB; File size (unpacked): 403.1MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_yago_links.nt.bz2.txt) | 
| [](#download-yago-type-links)[YAGO type links](#yago-type-links) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/yago_type_links.nt.bz2 "Lines: 450.2K; File size (download): 4.6MiB; File size (unpacked): 79.5MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_yago_type_links.nt.bz2.txt) | 
| [](#download-yago-types)[YAGO types](#yago-types) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/yago_types.nt.bz2 "Lines: 41.2M; File size (download): 194.9MiB; File size (unpacked): 5.9GiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_yago_types.nt.bz2.txt) | 
| [](#download-yago-type-hierarchy)[YAGO type hierarchy](#yago-type-hierarchy) | [nt](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/links/yago_taxonomy.nt.bz2 "Lines: 455K; File size (download): 3.4MiB; File size (unpacked): 69.1MiB")[?](http://data.dws.informatik.uni-mannheim.de/dbpedia/previews/2014_sl_links_sl_yago_taxonomy.nt.bz2.txt) | 
<a name="p13727-2"></a>

<a name="p12405-1"></a>
<a name="h416-1"></a>

## 6. Dataset Descriptions

<a name="p12405-2"></a>
[](#dbpedia-ontology)
<a name="h416-2"></a>

### DBpedia Ontology

<a name="p12405-3"></a>
_The DBpedia ontology in OWL. See [![PDF Document](http://wiki.dbpedia.org/themes/dbpedia2007/icons/page_white_pdf.png) our SWJ paper](http://svn.aksw.org/papers/2013/SWJ_DBpedia/public.pdf) for more details._[](#mapping-based-types)
<a name="h416-3"></a>

### Mapping-based Types

<a name="p12405-4"></a>
_Contains triples of the form $object rdf:type $class from the mapping-based extraction._[](#mapping-based-types-heuristic)
<a name="h416-4"></a>

### Mapping-based Types (Heuristic)

<a name="p12405-5"></a>
_Contains 3.4M additional triples of the form $object rdf:type $class that were generated using the heuristic described in [![PDF Document](http://wiki.dbpedia.org/themes/dbpedia2007/icons/page_white_pdf.png) Paulheim/Bizer: Type Inference on Noisy RDF Data (ISWC 2013](http://www.heikopaulheim.com/documents/iswc2013.pdf)). The estimated precision of those statements is 95%._[](#mapping-based-properties)
<a name="h416-5"></a>

### Mapping-based Properties

<a name="p12405-6"></a>
_High-quality data extracted from Infoboxes using the mapping-based extraction. The predicates in this dataset are in the /ontology/ namespace._Note that this data is of much higher quality than the Raw Infobox Properties in the /property/ namespace. For example, there are three different raw Wikipedia infobox properties for the birth date of a person. In the the /ontology/ namespace, they are all **mapped onto one relation** [http://dbpedia.org/ontology/birthDate](http://dbpedia.org/ontology/birthDate "Outgoing link (in new window)"). It is a strong point of DBpedia to unify these relations.

<a name="p12405-7"></a>
[](#mapping-based-properties-cleaned)
<a name="h416-6"></a>

### Mapping-based Properties (Cleaned)

<a name="p12405-8"></a>
_This file contains the statements from the Mapping-based Properties, with incorrect statements identified by heuristic inference being removed._[](#mapping-based-properties-specific)
<a name="h416-7"></a>

### Mapping-based Properties (Specific)

<a name="p12405-9"></a>
_Infobox data from the mapping-based extraction, using units of measurement more convenient for the resource type, e.g. square kilometres instead of square metres for the area of a city._[](#titles)
<a name="h416-8"></a>

### Titles

<a name="p12405-10"></a>
_Titles of all Wikipedia Articles in the corresponding language._[](#short-abstracts)
<a name="h416-9"></a>

### Short Abstracts

<a name="p12405-11"></a>
_Short Abstracts (max. 500 characters long) of Wikipedia articles._[](#extended-abstracts)
<a name="h416-10"></a>

### Extended Abstracts

<a name="p12405-12"></a>
_Full abstracts of Wikipedia articles, usually the first section._[](#images)
<a name="h416-11"></a>

### Images

<a name="p12405-13"></a>
_Main image and corresponding thumbnail from Wikipedia article._[](#geographic-coordinates)
<a name="h416-12"></a>

### Geographic Coordinates

<a name="p12405-14"></a>
_Geographic coordinates extracted from Wikipedia._[](#raw-infobox-properties)
<a name="h416-13"></a>

### Raw Infobox Properties

<a name="p12405-15"></a>
_Information that has been extracted from Wikipedia infoboxes. Note that this data is in the less clean /property/ namespace. The Mapping-based Properties (/ontology/ namespace) should always be preferred over this data._[](#raw-infobox-property-definitions)
<a name="h416-14"></a>

### Raw Infobox Property Definitions

<a name="p12405-16"></a>
_All properties / predicates used in infoboxes._[](#homepages)
<a name="h416-15"></a>

### Homepages

<a name="p12405-17"></a>
_Links to homepages of persons, organizations etc._[](#persondata)
<a name="h416-16"></a>

### Persondata

<a name="p12405-18"></a>
_Information about persons (date and place of birth etc.) extracted from the English and German Wikipedia, represented using the FOAF vocabulary._[](#inter-language-links)
<a name="h416-17"></a>

### Inter-Language Links

<a name="p12405-19"></a>
_Dataset linking a DBpedia resource to the same resource in other languages and in [Wikidata](http://www.wikidata.org "Outgoing link (in new window)"). Since the inter-language links were moved from Wikipedia to Wikidata, we now extract these links from the Wikidata dump, not from Wikipedia pages._[](#articles-categories)
<a name="h416-18"></a>

### Articles Categories

<a name="p12405-20"></a>
_Links from concepts to categories using the SKOS vocabulary._[](#categories-labels)
<a name="h416-19"></a>

### Categories (Labels)

<a name="p12405-21"></a>
_Labels for Categories._[](#categories-skos)
<a name="h416-20"></a>

### Categories (Skos)

<a name="p12405-22"></a>
_Information which concept is a category and how categories are related using the SKOS Vocabulary._[](#external-links)
<a name="h416-21"></a>

### External Links

<a name="p12405-23"></a>
_Links to external web pages about a concept._[](#links-to-wikipedia-article)
<a name="h416-22"></a>

### Links to Wikipedia Article

<a name="p12405-24"></a>
_Dataset linking DBpedia resource to corresponding article in Wikipedia._[](#wikipedia-pagelinks)
<a name="h416-23"></a>

### Wikipedia Pagelinks

<a name="p12405-25"></a>
_Dataset containing internal links between DBpedia instances. The dataset was created from the internal links between Wikipedia articles. The dataset might be useful for structural analysis, data mining or for ranking DBpedia instances using Page Rank or similar algorithms._[](#redirects)
<a name="h416-24"></a>

### Redirects

<a name="p12405-26"></a>
_Dataset containing redirects between articles in Wikipedia._[](#transitive-redirects)
<a name="h416-25"></a>

### Transitive Redirects

<a name="p12405-27"></a>
_Redirects dataset in which multiple redirects have been resolved and redirect cycles have been removed._[](#disambiguation-links)
<a name="h416-26"></a>

### Disambiguation links

<a name="p12405-28"></a>
_Links extracted from Wikipedia [disambiguation](http://en.wikipedia.org/wiki/Wikipedia:Disambiguation "Outgoing link (in new window)") pages. Since Wikipedia has no syntax to distinguish disambiguation links from ordinary links, DBpedia has to use heuristics._[](#iri-same-as-uri-links)
<a name="h416-27"></a>

### IRI-same-as-URI links

<a name="p12405-29"></a>
_owl:sameAs links between the [IRI](http://tools.ietf.org/html/rfc3987 "Outgoing link (in new window)") and [URI](http://tools.ietf.org/html/rfc3986 "Outgoing link (in new window)") format of DBpedia resources. Only extracted when IRI and URI are actually different._[](#page-ids)
<a name="h416-28"></a>

### Page IDs

<a name="p12405-30"></a>
_Dataset linking a DBpedia resource to the page ID of the Wikipedia article the data was extracted from._[](#revision-ids)
<a name="h416-29"></a>

### Revision IDs

<a name="p12405-31"></a>
_Dataset linking a DBpedia resource to the revision ID of the Wikipedia article the data was extracted from. Until DBpedia 3.7, these files had names like 'revisions_en.nt'. Since DBpedia 3.9, they were renamed to 'revisions_ids_en.nt' to distinguish them from the new 'revision_uris_en.nt' files._[](#revision-uris)
<a name="h416-30"></a>

### Revision URIs

<a name="p12405-32"></a>
_Dataset linking DBpedia resource to the specific Wikipedia article revision used in this DBpedia release._[](#surface-forms)
<a name="h416-31"></a>

### Surface Forms

<a name="p12405-33"></a>
_Texts used to refer to Wikipedia articles. Includes the anchor texts data, the names of redirects pointing to an article and the actual article name._[](#page-length)
<a name="h416-32"></a>

### Page Length

<a name="p12405-34"></a>
_Numbers of characters contained in a Wikipedia article's source._[](#page-outdegree)
<a name="h416-33"></a>

### Page Outdegree

<a name="p12405-35"></a>
_Number of links emerging from a Wikipedia article and pointing to another Wikipedia article._[](#old-interlanguage-links)
<a name="h416-34"></a>

### Old Interlanguage Links

<a name="p12405-36"></a>
_Remaining interlanguage extracted directly from Wikipedia articles. However, the main part of interlanguage links has been moved to Wikidata._[](#links-to-amsterdam-museum-data)
<a name="h416-35"></a>

### Links to Amsterdam Museum data

<a name="p12405-37"></a>
_Links between DBpedia and [Amsterdam Museum](http://semanticweb.cs.vu.nl/lod/am/ "Outgoing link (in new window)"). Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/amsterdammuseum "Outgoing link (in new window)")._[](#links-to-bbc-wildlife-finder)
<a name="h416-36"></a>

### Links to BBC Wildlife Finder

<a name="p12405-38"></a>
_Links between DBpedia and [BBC Wildlife Finder](http://www.bbc.co.uk/wildlifefinder/ "Outgoing link (in new window)"). Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/bbcwildlife "Outgoing link (in new window)")._[](#links-to-rdf-bookmashup)
<a name="h416-37"></a>

### Links to RDF Bookmashup

<a name="p12405-39"></a>
_Links between books in DBpedia and data about them provided by the [RDF Book Mashup](http://www4.wiwiss.fu-berlin.de/bizer/bookmashup/ "Outgoing link (in new window)"). Update mechanism: copy over from previous release._[](#links-to-bricklink)
<a name="h416-38"></a>

### Links to Bricklink

<a name="p12405-40"></a>
_Links between DBpedia and [Bricklink](http://kasabi.com/dataset/bricklink "Outgoing link (in new window)"). Links created manually._[](#links-to-cordis)
<a name="h416-39"></a>

### Links to CORDIS

<a name="p12405-41"></a>
_Links between DBpedia and [CORDIS](http://www4.wiwiss.fu-berlin.de/cordis/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/cordis "Outgoing link (in new window)")._[](#links-to-dailymed)
<a name="h416-40"></a>

### Links to DailyMed

<a name="p12405-42"></a>
_Links between DBpedia and [DailyMed](http://www4.wiwiss.fu-berlin.de/dailymed/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/dailymed "Outgoing link (in new window)")._[](#links-to-dblp)
<a name="h416-41"></a>

### Links to DBLP

<a name="p12405-43"></a>
_Links between computer scientists in DBpedia and their publications in the [DBLP](http://www.informatik.uni-trier.de/~ley/db/ "Outgoing link (in new window)") database. Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/dblp "Outgoing link (in new window)")._[](#links-to-dbtune)
<a name="h416-42"></a>

### Links to DBTune

<a name="p12405-44"></a>
_Links between DBpedia and [DBTune](http://dbtune.org/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/dbtune "Outgoing link (in new window)")._[](#links-to-diseasome)
<a name="h416-43"></a>

### Links to Diseasome

<a name="p12405-45"></a>
_Links between DBpedia and [Diseasome](http://www4.wiwiss.fu-berlin.de/diseasome/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/diseasome "Outgoing link (in new window)")._[](#links-to-drugbank)
<a name="h416-44"></a>

### Links to DrugBank

<a name="p12405-46"></a>
_Links between DBpedia and [DrugBank](http://www4.wiwiss.fu-berlin.de/drugbank/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/drugbank "Outgoing link (in new window)")._[](#links-to-eunis)
<a name="h416-45"></a>

### Links to EUNIS

<a name="p12405-47"></a>
_Links between DBpedia and [EUNIS](http://eunis.eea.europa.eu "Outgoing link (in new window)"). Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/eunis "Outgoing link (in new window)")._[](#links-to-eurostat-linked-statistics)
<a name="h416-46"></a>

### Links to Eurostat (Linked Statistics)

<a name="p12405-48"></a>
_Links between DBpedia and [Eurostat (Linked Statistics](http://eurostat.linked-statistics.org "Outgoing link (in new window)")). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/eurostat_linkedstatistics "Outgoing link (in new window)")._[](#links-to-eurostat-wbsg)
<a name="h416-47"></a>

### Links to Eurostat (WBSG)

<a name="p12405-49"></a>
_Links between countries and regions in DBpedia and data about them from [Eurostat (WBSG](http://www4.wiwiss.fu-berlin.de/eurostat/ "Outgoing link (in new window)")). Links created manually._[](#links-to-cia-world-factbook)
<a name="h416-48"></a>

### Links to CIA World Factbook

<a name="p12405-50"></a>
_Links between DBpedia and the [CIA World Factbook](http://www4.wiwiss.fu-berlin.de/factbook/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/factbook "Outgoing link (in new window)")._[](#links-to-flickr-wrappr)
<a name="h416-49"></a>

### Links to flickr wrappr

<a name="p12405-51"></a>
_Links between DBpedia concepts and photo collections depicting them generated by [flickr wrappr](http://www4.wiwiss.fu-berlin.de/flickrwrappr/ "Outgoing link (in new window)"). Links created by [Scala extractor](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/dump/core/src/main/scala/org/dbpedia/extraction/mappings/FlickrWrapprLinkExtractor.scala "Outgoing link (in new window)")
._[](#links-to-freebase)
<a name="h416-50"></a>

### Links to Freebase

<a name="p12405-52"></a>
_Links between DBpedia and [Freebase (MIDs](http://www.freebase.com/ "Outgoing link (in new window)")). Links created by [Scala script](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/dump/scripts/src/main/scala/org/dbpedia/extraction/scripts/CreateFreebaseLinks.scala "Outgoing link (in new window)")._[](#links-to-gadm)
<a name="h416-51"></a>

### Links to GADM

<a name="p12405-53"></a>
_Links between DBpedia and [GADM](http://gadm.geovocab.org/ "Outgoing link (in new window)"). Links created by [Java program](https://github.com/dbpedia/dbpedia-links/tree/master/datasets/dbpedia.org/gadm.geovocab.org/scripts "Outgoing link (in new window)")._[](#links-to-geonames)
<a name="h416-52"></a>

### Links to GeoNames

<a name="p12405-54"></a>
_Links between geographic places in DBpedia and data about them from [GeoNames](http://www.geonames.org/ "Outgoing link (in new window)"). Update mechanism: [generated from latest GeoNames datasets](https://github.com/dbpedia/extraction-framework/blob/dump/scripts/src/main/bash/process-geonames.txt "Outgoing link (in new window)")._[](#links-to-geospecies)
<a name="h416-53"></a>

### Links to GeoSpecies

<a name="p12405-55"></a>
_Links between DBpedia and [GeoSpecies](http://lod.geospecies.org/ "Outgoing link (in new window)"). Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/geospecies "Outgoing link (in new window)")._[](#links-to-gho)
<a name="h416-54"></a>

### Links to GHO

<a name="p12405-56"></a>
_Links between DBpedia and [GHO](http://gho.aksw.org "Outgoing link (in new window)") (Global Health Observatory). Links created by [LIMES](http://aksw.org/Projects/LIMES "Outgoing link (in new window)")._[](#links-to-project-gutenberg)
<a name="h416-55"></a>

### Links to Project Gutenberg

<a name="p12405-57"></a>
_Links between writers in DBpedia and data about them from Project Gutenberg. Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/gutenberg "Outgoing link (in new window)")._[](#links-to-italian-public-schools)
<a name="h416-56"></a>

### Links to Italian Public Schools

<a name="p12405-58"></a>
_Links between DBpedia and [Italian Public Schools](http://www.linkedopendata.it/datasets/scuole "Outgoing link (in new window)"). Links created by [Silk link specification](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/italian-public-schools "Outgoing link (in new window)")._[](#links-to-linkedgeodata)
<a name="h416-57"></a>

### Links to LinkedGeoData

<a name="p12405-59"></a>
_Links between DBpedia and [LinkedGeoData](http://linkedgeodata.org "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/linkedgeodata "Outgoing link (in new window)")._[](#links-to-linkedmdb)
<a name="h416-58"></a>

### Links to LinkedMDB

<a name="p12405-60"></a>
_Links between DBpedia and [LinkedMDB](http://www.linkedmdb.org "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/linkedmdb "Outgoing link (in new window)")._[](#links-to-musicbrainz)
<a name="h416-59"></a>

### Links to MusicBrainz

<a name="p12405-61"></a>
_Links between artists, albums and songs in DBpedia and data about them from [MusicBrainz](http://musicbrainz.org/ "Outgoing link (in new window)"). Update mechanism: copy over from previous release._[](#links-to-new-york-times)
<a name="h416-60"></a>

### Links to New York Times

<a name="p12405-62"></a>
_Links between [New York Times](http://www.nytimes.com/ "Outgoing link (in new window)") subject headings and DBpedia concepts. Links copied from the original data set._[](#links-to-opencyc)
<a name="h416-61"></a>

### Links to OpenCyc

<a name="p12405-63"></a>
_Links between DBpedia and [OpenCyc](http://opencyc.org/ "Outgoing link (in new window)") concepts. [Details](http://wiki.dbpedia.org/OpenCyc?v=qau "Open Cyc"). Links created by [PHP script](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/opencyc "Outgoing link (in new window)")._[](#links-to-openei-open-energy-info)
<a name="h416-62"></a>

### Links to OpenEI (Open Energy Info)

<a name="p12405-64"></a>
_Links between DBpedia and [OpenEI](http://en.openei.org "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/openei "Outgoing link (in new window)")._[](#links-to-revyu)
<a name="h416-63"></a>

### Links to Revyu

<a name="p12405-65"></a>
_Links between DBpedia and [Revyu](http://revyu.com "Outgoing link (in new window)"). Update mechanism: copy over from previous release._[](#links-to-sider)
<a name="h416-64"></a>

### Links to SIDER

<a name="p12405-66"></a>
_Links between DBpedia and [SIDER](http://www4.wiwiss.fu-berlin.de/sider/ "Outgoing link (in new window)"). Links created by [Silk link specifications](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/external_datasets/sider "Outgoing link (in new window)")._[](#links-to-rdf-tcm)
<a name="h416-65"></a>

### Links to RDF-TCM

<a name="p12405-67"></a>
_Links between DBpedia and [TCMGeneDIT](http://code.google.com/p/junsbriefcase/wiki/RDFTCMData "Outgoing link (in new window)"). Links copied from the original data set._[](#links-to-umbel)
<a name="h416-66"></a>

### Links to UMBEL

<a name="p12405-68"></a>
_Links between DBpedia and [UMBEL](http://umbel.org/ "Outgoing link (in new window)"). Update mechanism: copy over from previous release._[](#links-to-us-census)
<a name="h416-67"></a>

### Links to US Census

<a name="p12405-69"></a>
_Links between US cities and states in DBpedia and data about them from [US Census](http://www.rdfabout.com/demo/census/ "Outgoing link (in new window)"). Update mechanism: copy over from previous release._[](#links-to-wikicompany)
<a name="h416-68"></a>

### Links to WikiCompany

<a name="p12405-70"></a>
_Links between companies in DBpedia and companies in [WikiCompany](http://www4.wiwiss.fu-berlin.de/wikicompany/ "Outgoing link (in new window)"). Update mechanism: copy over from previous release._[](#links-to-wordnet-classes)
<a name="h416-69"></a>

### Links to WordNet Classes

<a name="p12405-71"></a>
_Classification links to [RDF representations](http://www.w3.org/TR/wordnet-rdf/ "Outgoing link (in new window)") of [WordNet](http://wordnet.princeton.edu/ "Outgoing link (in new window)") classes. Update mechanism: copy over from previous release._[](#yago-links)
<a name="h416-70"></a>

### YAGO links

<a name="p12405-72"></a>
_Dataset containing owl:sameAs links between DBpedia and [YAGO](http://www.mpi-inf.mpg.de/yago-naga/yago/ "Outgoing link (in new window)") instances. Update mechanism: [generated from latest YAGO datasets](https://github.com/dbpedia/extraction-framework/blob/dump/scripts/src/main/bash/process-yago.txt "Outgoing link (in new window)")._[](#yago-type-links)
<a name="h416-71"></a>

### YAGO type links

<a name="p12405-73"></a>
_Dataset containing owl:equivalentClass links between types in the http://dbpedia.org/class/yago/ and http://yago-knowledge.org/resource/ namespaces. Update mechanism: [generated from latest YAGO datasets](https://github.com/dbpedia/extraction-framework/blob/dump/scripts/src/main/bash/process-yago.txt "Outgoing link (in new window)")._[](#yago-types)
<a name="h416-72"></a>

### YAGO types

<a name="p12405-74"></a>
_Dataset containing [YAGO](http://www.mpi-inf.mpg.de/yago-naga/yago/ "Outgoing link (in new window)") type information for DBpedia resources. Update mechanism: [generated from latest YAGO datasets](https://github.com/dbpedia/extraction-framework/blob/dump/scripts/src/main/bash/process-yago.txt "Outgoing link (in new window)")._[](#yago-type-hierarchy)
<a name="h416-73"></a>

### YAGO type hierarchy

<a name="p12405-75"></a>
_Dataset containing the hierarchy of [YAGO](http://www.mpi-inf.mpg.de/yago-naga/yago/ "Outgoing link (in new window)") classes in the http://dbpedia.org/class/yago/ namespace. Update mechanism: [generated from latest YAGO datasets](https://github.com/dbpedia/extraction-framework/blob/dump/scripts/src/main/bash/process-yago.txt "Outgoing link (in new window)")._
<a name="p27850-1"></a>
<a name="h27850-1"></a>

## 7. NLP Datasets

<a name="p27850-2"></a>

DBpedia also includes a number of [NLP Datasets](http://wiki.dbpedia.org/Datasets/NLP?v=yqj "Datasets / NLP") &#8212; datasets specifically targeted at supporting Computational Linguistics and Natural Language Processing (NLP) tasks. Among those, we highlight the Lexicalization Dataset, Topic Signatures, Thematic Concepts and Grammatical Genders.

<a name="p36369-7"></a>

<sup>[1](#ftnd1)</sup> Most files were packed with [pbzip2](http://compression.ca/pbzip2/ "Outgoing link (in new window)"), which generates concatenated streams. Some older bzip2 decompressors, for example [Apache Commons Compress before version 1.4](https://issues.apache.org/jira/browse/COMPRESS-162 "Outgoing link (in new window)"), cannot handle this format. Please make sure that you use the latest version. [Let us know](https://lists.sourceforge.net/lists/listinfo/dbpedia-discussion/ "Outgoing link (in new window)") if you experience any problems.

<a name="p36369-8"></a>
