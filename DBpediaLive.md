
<a name="h156-1"></a>

# DBpedia Live

<a name="p39217-1"></a>

DBpedia is considered the Semantic Web mirror of Wikipedia. Over time, Wikipedia articles are revised, which makes the data in DBpedia outdated. The main objective of DBpedia Live is to keep DBpedia always in synchronization with Wikipedia.

<a name="p39217-2"></a>

## Contents

1. [Overview](#h156-2)
2. [DBpedia Live System Architecture](#h156-3)
3. [New Features](#h156-4)
4. [Important Pointers](#h156-5)
5. [FAQ](#h156-6)

<a name="h156-2"></a>

## 1. Overview

<a name="p39217-3"></a>

The core of DBpedia consists of an infobox extraction process. Infoboxes are templates contained in many Wikipedia articles. They are usually displayed in the top right corner of articles and contain factual information.

<a name="p39217-4"></a>

In addition to the infobox extraction process, the framework has currently 19 extractors which process the following types of Wikipedia content:

* _Labels_
* _Abstracts_
* _Interlanguage links_
* _Images_
* _Redirects_
* _Disambiguation_
* _External links_
* _Page links_
* _Homepages_
* _Geo-coordinates_
* _Person data_
* _PND_
* _SKOS categories_
* _Page ID_
* _Revision ID_
* _Category label_
* _Article categories_
* _Mappings_
* _Infobox_

<a name="h156-3"></a>

## 2. DBpedia Live System Architecture

<a name="p39217-5"></a>

![http://live.dbpedia.org/DBpedia_Architecture_large.png](http://live.dbpedia.org/DBpedia_Architecture_large.png "http://live.dbpedia.org/DBpedia_Architecture_large.png")

The main components of the DBpedia Live system are as follows:

* _Local Wikipedia_: We have installed a local copy of Wikipedia that will be kept in synchronization with Wikipedia. The Open Archives Initiative Protocol for Metadata Harvesting (OAI-PMH) enables an application to get a continuous stream of updates from a wiki. OAI-PMH is also used to feed updates into the DBpedia Live Extraction Manager.
* _Mapping Wiki_: DBpedia mappings can be found at
[http://mappings.dbpedia.org](http://mappings.dbpedia.org "Outgoing link (in new window)")
. It is also a wiki. We can also use OAI-PMH to get a stream of updates in DBpedia mappings. Basically, a change of mapping affects several Wikipedia pages, which should be reprocessed.
* _DBpedia Live Extraction Manager_: This component is the actual DBpedia Live extraction framework. When there is a page that should be processed, the framework applies the extractors to it. After processing a page, the newly extracted triples are inserted into the backend triple store (Virtuoso), overwriting the old triples. The newly extracted triples are also written as N-Triples file and compressed. Other applications or DBpedia Live mirrors that should always be in synchronization with our DBpedia Live can download those files and feed them into their own triple stores. The extraction manager is discussed in more detail below.
<a name="h156-4"></a>

## 3. New Features

<a name="p39217-6"></a>

The old PHP-based framework is deployed on one of the [OpenLink](http://www.openlinksw.com/ "Outgoing link (in new window)")
servers; it currently has a SPARQL endpoint at [http://dbpedia-live.openlinksw.com/sparql](http://dbpedia-live.openlinksw.com/sparql "Outgoing link (in new window)").

In addition to the migration to Java, the new DBpedia Live framework has the following new features:

1. _Abstract extraction_: The abstract of of a Wikipedia article contains the first few paragraphs of that article. The new framework has the ability to cleanly extract the abstract of an article.
2. _Mapping-affected pages_: Upon a change in mapping, the pages affected by that mapping should be reprocessed and their triples should be updated to reflect that change.
3. _Updating unmodified pages_: Sometimes a change in the system occurs, e.g. a change in the implementation of an extractor. This change can affect many pages even if they are not modified. In DBpedia Live, we use a low-priority queue for such changes, such that the updates will eventually appear in DBpedia Live, but recent Wikipedia updates are processed first.
4. _Publication of changesets_: Upon modification, old triples are replaced with updated triples. The added and/or deleted triples are also written as N-Triples files and then compressed. Any client application or DBpedia Live mirror can download the files and integrate (and, hence, update) a local copy of DBpedia. This enables that application to stay in synchronization with our version of DBpedia Live.
5. _Development of synchronization tool_: The synchronization tool enables a DBpedia Live mirror to stay in synchronization with our live endpoint. It downloads the changeset files sequentially, decompresses them, and integrates them with another DBpedia Live mirror.
<a name="h156-5"></a>

## 4. Important Pointers

* _SPARQL-endpoint_: The DBpedia Live SPARQL-endpoint can be accessed at [http://live.dbpedia.org/sparql](http://live.dbpedia.org/sparql "Outgoing link (in new window)").
* _DBpedia Live Statistics_: Some simple statistics are provided upon extraction on
[http://live.dbpedia.org/statistics](http://live.dbpedia.org/statistics "Outgoing link (in new window)").
* _Updates_: The N-Triples files containing the updates can be found at [http://live.dbpedia.org/changesets](http://live.dbpedia.org/changesets "Outgoing link (in new window)").
* _DBpedia Live Sourcecode_: [https://github.com/dbpedia/extraction-framework/](https://github.com/dbpedia/extraction-framework/ "Outgoing link (in new window)").
* _Synchronization Tool_: [https://github.com/dbpedia/dbpedia-live-mirror/](https://github.com/dbpedia/dbpedia-live-mirror/ "Outgoing link (in new window)").

<a name="h156-6"></a>

## 5. FAQ

<a name="p39217-7"></a>

**Q:** Does DBpedia Live automatically resume from the point where it has stopped, or start from the current timestamp?

**A:** DBpedia Live will start from the last point at which it has stopped.

<a name="p39217-8"></a>

**Q:** The live-updates of DBpedia (changesets) have the structure year/month/day/hour/xxxx.nt.gz. What does it mean if there are some gaps in between, e.g. a folder for some hour is missing?

**A:** This means that the service was down at that time.

<a name="p39217-9"></a>

**Q:** Can the speed of processing of DBpedia Live cope with the speed of data-stream?

**A:** According to our statistics, 1.4 Wikipedia articles are modified per second which results in 84 articles per minute. DBpedia Live can, on average, process about 105 pages per minute.

<a name="p39217-10"></a>

**Q:** Does an article change in Wikipedia result in only 2 files per article (one for delete and one for added triples) or do you spread this over several files?

**A:** Actually, an article update results in two sets of triples: one for the added triples and one for the deleted triples.

In order not to have too many files in our updates folder available at [http://live.dbpedia.org/liveupdates/](http://live.dbpedia.org/liveupdates/ "Outgoing link (in new window)"), we combine the triples of several articles into one file.

<a name="p39217-11"></a>

**Q:** Does DBpedia Live also address the issue of a change in infobox mappings?

**A:** Yes.

<a name="p39217-12"></a>

**Q:** If I want to maintain a DBpedia Live mirror, why do I need to download the latest DBpedia Live dump from [http://live.dbpedia.org/dumps/](http://live.dbpedia.org/dumps/ "Outgoing link (in new window)")?

**A:** Basically, you don't have to download the latest dump, but this strategy is faster: you will start from a filled triple store, so you will have to download a smaller number of changeset files.

<a name="p39217-13"></a>

**Q:** Where can I find the synchronization tool for DBpedia Live, i.e., the tool that synchronizes a DBpedia Live mirror with ours?

**A:** You can download the DBpedia Integrator tool from [https://github.com/dbpedia/dbpedia-live-mirror](https://github.com/dbpedia/dbpedia-live-mirror "Outgoing link (in new window)").

<a name="p39217-14"></a>

**Q:** If I find a bug in the extraction framework, how can I report that bug?

**A:** You can use the DBpedia bug tracker to post the bug.
