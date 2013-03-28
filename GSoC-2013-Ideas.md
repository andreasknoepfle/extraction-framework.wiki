Google Summer of Code

(joint proposal for \
DBpedia and DBpedia Spotlight )

TIMELINE
========

Mo, March 25th: This document will be moved to
[http://wiki.dbpedia.org/gsoc2013](http://wiki.dbpedia.org/gsoc2013/ideas/)

Fri, March 29th, 19:00, UTC+0: Deadline for submission at Google Melange

TODO
====

1.  help expand the introduction section
2.  add ideas in the idea section
3.  add comments to this document
4.  add yourself as mentor

[TIMELINE](#h.osdbypxuylck)

[TODO](#h.wt4r323g45a5)

[Introduction](#h.p7xc5fl8aavi)

[GSoC-2013 Ideas](#h.45tme72vlbn5)

[DBpedia Ideas](#h.uzchvnwfd7sh)

[Mapping service from Wikidata properties to DBpedia
ontology](#h.p4bbf2h70ksz)

[Extend infobox mapping syntax](#h.1to9s8dofzgz)

[Continuous extraction](#h.woeutmwb2lj0)

[I18n data fusion](#h.5yjqt3uhwton)

[Type inference to extend coverage](#h.nojbhc7j1i1j)

[Design a better / interactive display page](#h.vy70knocbljj)

[Ontology consistency check](#h.qz7q6jl3sgh)

[Wiktionary2RDF Assistance GUI (also any other MediaWiki, e.g.
TravelWiki)](#h.m1778o47h5gv)

[Massive extraction of triples from MediaWikis](#h.h72z15bbft87)

[Crowdsource tests and extraction rules](#h.l21mlbwd2xie)

[DBpedia Spotlight Ideas](#h.tgws3on9vgor)

[Generalize input formats and add support for Google mention
corpus](#h.2bfzkl9v8p3v)

[Efficient graph-based disambiguation and general performance
improvements](#h.1ubj5vijpss1)

[Prerequisites](#h.2qpv65wbac27)

[Mentors (alphabetically)](#h.tsmjjneqkik8)

[More Information](#h.9tfocihs7269)

Introduction
============

Almost every major Web company has now announced their work on a
knowledge graph, including Google’s Knowledge Graph, Yahoo!’s Web of
Objects, Walmart Lab’s Social Genome, Microsoft's Satori Graph and
Facebook’s Entity Graph.

[DBpedia](http://wiki.dbpedia.org/) is a community-run project that has
been working on a free, open-source knowledge graph since 2006. DBpedia
currently exists in 97 different languages, and is interlinked with many
other databases (e.g. Freebase, New York Times, CIA Factbook) and
hopefully, with this GSoC to [Wikidata](https://www.wikidata.org), too.
The knowledge in DBpedia is exposed through a set of technologies called
Linked Data. [Linked
Data](http://www.w3.org/DesignIssues/LinkedData.html) has been
revolutionizing the way applications interact with the Web. While the
[Web2.0 technologies](http://en.wikipedia.org/wiki/Web_2.0#Technologies)
opened up much of the “guts” of websites for third-parties to reuse and
repurpose data on the Web, they still require that developers create one
client per target API. With Linked Data technologies, all APIs are
interconnected via standard Web protocols and languages.

One can navigate this Web of facts with standard Web browsers, automated
crawlers or select subsets with SQL-like query languages (e.g. SPARQL).

This new Web of interlinked databases provides useful knowledge that can
complement the textual Web in many ways. See, for example, how bloggers
tag their posts or assign them to categories in order to organize and
interconnect their blog posts. Or see how BBC has created the [World Cup
2010
website](http://www.bbc.co.uk/blogs/bbcinternet/2010/07/bbc_world_cup_2010_dynamic_sem.html)
by interconnecting textual content and facts from their knowledge base.
Identifiers and data provided by
[DBpedia](http://wtlab.um.ac.ir/parameters/wtlab/filemanager/LD_resources/other/eswc2009-bbc-dbpedia.pdf)
was greatly involved in creating this knowledge graph.

Furthermore, Watson used DBpedia in the Jeopardy challenge.
^[[a]](#cmnt1)^

[DBpedia Spotlight](http://spotlight.dbpedia.org/) is an open source
(Apache license) text annotation tool that connects text to Linked Data
by marking names of things in text (we call that Spotting) and selecting
between multiple interpretations of these names (we call that
Disambiguation). For example, “Washington” can be interpreted in more
than 50 ways including a
[state](http://en.wikipedia.org/wiki/Washington_%28state%29), a
[government](http://en.wikipedia.org/wiki/Federal_government_of_the_United_States)
or a [person](http://en.wikipedia.org/wiki/George_Washington). You can
already imagine that this is not a trivial task, especially when we're
talking 3.64 million “things” of 320 different “types” with over half a
billion “facts” (July 2011).

After a successful GSoC2012 with DBpedia Spotlight, this year we join
forces with DBpedia. We got excited with our new ideas, we hope you get
too!

GSoC-2013 Ideas
===============

will be moved to
[http://wiki.dbpedia.org/gsoc2013/ideas/](http://wiki.dbpedia.org/gsoc2013/ideas/)
later

DBpedia Ideas
-------------

### Mapping service from Wikidata properties to DBpedia ontology

DBpedia already [has a mechanism](http://mappings.dbpedia.org) to map
Wikipedia infoboxes to the DBpedia ontology. The idea here is to reuse
(if possible) the same codebase & mapping syntax in order to map the
Wikidata properties to the DBpedia ontology.

mentors: Dimitris

### Extend infobox mapping syntax

Extend mapping syntax with the following: a) construct object by adding
prefixes / suffixes (issue
[\#20](https://github.com/dbpedia/extraction-framework/issues/20),), b)
Extend conditional mappings to more complex conditions (issue
[\#19](https://github.com/dbpedia/extraction-framework/issues/19)), c)
Option to map only the first / last occurrence of a property (issue
[\#18](https://github.com/dbpedia/extraction-framework/issues/18)), e)
proper handling of multiple templates in a page (issue
[\#17](https://github.com/dbpedia/extraction-framework/issues/17)), d)
map categories to classes (issue
[\#21](https://github.com/dbpedia/extraction-framework/issues/21)).
Finally, add a new extractor that will be the combination of infobox &
mapping extractor and only produce triples in the property namespace if
they they are not mapped (issue
[\#22](https://github.com/dbpedia/extraction-framework/issues/22)). All
the aforementioned extensions can be considered of similar difficulty.
Depending on the work load (d) could be omitted from the deliverables.

mentors: Dimitris, Marco

### Continuous extraction^[[b]](#cmnt2)^

Make the extraction framework always check for an available new dump,
download it, extract it and update the static version of DBpedia.

Currently, a new DBpedia release involves a lot of manual work: there
are many different scripts and processes that need to be run in a
certain order, different spots where configuration arguments must be set
- often using complicated syntax - and there are hundreds of things that
might go wrong and can only be fixed by human intervention. In the past,
this meant that preparing a new DBpedia release took several weeks, if
not months.

All this could be vastly improved. Here’s a rough roadmap towards
Continuous Extraction Nirvana:

1.  Unify and simplify configuration.

1.  Ideally, there should be one place where parameters are set. On the
    other hand, we must take care that we do not get one huge unwieldy
    file.
2.  It would be nice if an IDE like Eclipse could point out errors or
    omissions in configuration files and suggest allowed values.

2.  Integrate all the different extraction steps.

1.  For example, we need to find out which pages are redirect pages
    before we extract any actual data. Currently, the different
    extraction phases are not well defined.
2.  There must be a reliable, fail-safe way for one step of the
    extraction to signal if it succeeded or failed, so the system can
    either start the next step, retry a step, or stop the whole process.
3.  Make good use of CPU, network and file system resources. For
    example, while we extract data from one language, we can download
    the next one. Regularly delete old files to avoid running out of
    disk space.

3.  Provide a comfortable, clean and powerful control interface

1.  Sometimes, we need to fix, adapt and improve the extraction code.
    Ideally, we could do so without interrupting the continuous
    extraction, but even if we have to interrupt it, it should be a
    graceful shutdown, so we don’t end up with unusable half-finished
    heaps of extracted data.
2.  We want to monitor the progress of the extraction and any potential
    problems. A web interface would be perfect.

The goal doesn’t necessarily have to be complete automization. A
significant reduction of complexity and manual effort would also be a
great improvement.

mentors: Dimitris, Christopher

### I18n data fusion

Merge data from across different DBpedia / Wikipadia language editions.
See [this
paper](http://www.wiwiss.fu-berlin.de/en/institute/pwo/bizer/research/publications/Mendes-Muehleisen-Bizer-Sieve-LWDM2012.pdf)
for more details.

![image](images/image00.png)

mentors: (Pablo?), (DImitris?)

### Type inference to extend coverage

There were a number of papers published recently that use different
features (e.g. categories, infoboxes, abstracts, other DBpedia
properties, etc.) to infer the type of an entity, and therefore extend
the coverage of the ontology. There was one in WoLE2012 by Aleksander
Pohl, one in ISWC2012 by Aldo Gangemi (Tipalo), one upcoming in ESWC2013
by U. Trento, etc.

Also, in the dbpedia-discussion list, Christopher has pointed out that
we can use the presence of coordinates (geolocation) to automatically
infer that something could be a location. Also, Freebase has more types
than DBpedia. Creating a clean pipeline that imports all typing
information for DBpedia would be extremely useful.

mentor: (Pablo?), (Dimitris?)

### Design a better / interactive display page

The general idea is to improve the DBpedia resource display page and
make it more interactive.

For instance, this is what we get for 'Presidency\_of\_Barack\_Obama' in
[DBpedia](http://dbpedia.org/page/Presidency_of_Barack_Obama)[,](http://dbpedia.org/page/Presidency_of_Barack_Obama)this
is what
[Freebase](http://www.freebase.com/view/en/presidency_of_barack_obama)
shows and this is what others show with just DBpedia data:
[semanticreports](http://semanticreports.com/?uri=http://dbpedia.org/resource/Presidency_of_Barack_Obama),
[fluidops](http://iwb.fluidops.com/resource/?uri=http%3A%2F%2Fdbpedia.org%2Fresource%2FPresidency_of_Barack_Obama)
&
[graphite](http://graphite.ecs.soton.ac.uk/browser/?uri=http://dbpedia.org/resource/Presidency_of_Barack_Obama).
The new interface must work for all I18n DBpedia editions, display by
default the browser's language (for labels) and maybe fetch on the fly
data from other language editions or other datasets. Regarding the
technology, we should try to minimize the backend dependency and use
HTML/CSS/Javascript as much as possible. For now, the display pages uses
VSP & Virtuoso as backend (VSP is a PHP-like scripting language
developed by OpenLink) but we can see about that later

mentor: Dimitris

### Ontology consistency check

As we all know, given the Wiki nature of the DBpedia ontology, anyone
can edit it and add/delete/change its classes and properties. This has
led to a ‘chaotic’ conceptual structure, which is in complete contrast
with the idea behind an ontology, i.e., to provide consistency to the
heterogeneous data coming from the different Wikipedia chapters.

The recently proposed^[[c]](#cmnt3)^ automatic approaches for type
inference can be a valid starting point to clean the current state of
the ontology, at least for the classes hierarchy.

Also, they can be used as a tool to prevent redundancy, i.e., to alert a
human contributor when he or she is trying to add some new class or
property that is already out there under a similar name.

mentors: Marco, Julien

### Wiktionary2RDF Assistance GUI (also any other MediaWiki, e.g. TravelWiki)

The recently created generic extractor for Wiktionary
([http://dbpedia.org/Wiktionary](http://dbpedia.org/Wiktionary)) can be
configured to bascially extract RDF from very heterogenously structured
MediaWiki deployments. The goal is that you do not need a developer with
Scala+Maven+Git skills to extract triples, but that Wiki users can
create such configs with the help of a GUI. The Wiktionary community
might be interested to help testing such a GUI and give feedback (We
would still need to ask there, however)

mentors: Sebastian

### Massive extraction of triples from MediaWikis

The recently created generic extractor for Wiktionary
([http://dbpedia.org/Wiktionary](http://dbpedia.org/Wiktionary)) can be
configured to bascially extract RDF from very heterogenously structured
MediaWiki deployments. The goal of this task is to extract useful
triples from as many MediaWiki deployments:
[http://www.mediawiki.org/wiki/Sites\_using\_MediaWiki](http://www.mediawiki.org/wiki/Sites_using_MediaWiki)
(Might be done by brute force writing of configs, for the existing
extractor, or maybe machine learning?)

mentors: Sebastian

### Crowdsource tests and extraction rules^[[d]](#cmnt4)^

Extend the DBpedia mappings wiki and the code that accesses it such that
the community can also contribute automated extraction tests, data value
extraction rules, and ontology data types, in addition to template
mapping rules and ontology classes and properties.

DBpedia tries to extract high-quality data from Wikipedia text pages
that are filled with dozens or hundreds of different formats and units
for physical properties like height, depth, or weight, financial or
sociological data like income, population density and so on, and - maybe
worst of all - calendar dates.

Currently, we try to fix extraction problems on an ad-hoc basis: when a
user points out where DBpedia misinterpreted a part of a Wikipedia page,
we try to adapt the process, but we must be very careful, because we
don’t know how many new errors this change may introduce and we have
only a few automated tests.

A few years ago, we started a wiki where anyone can modify the settings
of the extraction process, but only at the highest levels: wiki editors
can specify from which Wikipedia templates and properties DBpedia should
extract data, but they cannot modify the rules of the data formats. For
example, DBpedia has a list of month names and date formats, but to
extend this list for a new language or locale, someone needs to change
the source code.

It would be great if the active and growing community of DBpedia mapping
wiki editors could also specify how Wikipedia text should be parsed, for
example that on the English Wikipedia dates and amounts of money are
often written like “March 26, 2013”, “$2,000.00” or “US$ 2.5 billion”,
while in German common formats are “26.03.2013”, “2.000,00€” and “2,5
Mrd. EUR”.

Most of the DBpedia ontology can also be edited on the wiki, but the
data types are missing: physical units, currencies, and so on. These
still live in a source code file. Moving them to wiki pages and
extending the code that already loads most of the ontology from the wiki
could probably be done in a few days and may be a good starting point
for this project.

Aditionally - and this is probably even more important - the community
should be able to contribute tests that are specified on the wiki and
automatically run on another DBpedia server. There are many ways and
levels on which these tests could operate. Examples:

1.  A test could list many different examples of how numbers may be
    spelled on certain Wikipedia editions, along with the expected
    extraction results in a canonical format.
2.  For another kind of test, an editor could copy a part or all of the
    current text from a Wikipedia page and attach the expected
    extraction result as a list of triples.

We would also need a way to specify for each test (or group of tests) to
which Wikipedia languages they apply.

mentors: Christopher, …?

DBpedia Spotlight Ideas
-----------------------

### Generalize input formats and add support for Google mention corpus

The indexing pipeline can be extended to use other input formats than
the Wikipedia dump. You would create this feature by generalizing from
the Wikipedia input format and add an input format for the new Google
mention corpus
(http://googleresearch.blogspot.nl/2013/03/learning-from-big-data-40-million.html).

### Efficient graph-based disambiguation and general performance improvements

One of the results of last year’s GSoC is an implementation of
graph-based disambiguation. You would integrate this implementation with
the existing database-backed backend in an efficient manner. Further,
you would benchmark and optimize the general annotation time
performance.^[[e]](#cmnt5)^

Prerequisites
=============

Soft skills:

1.  We would like to work with people that are energetic programmers,
    passionate about open source, and really interested in the topics
    around DBpedia & DBpedia Spotlight. You don't need to worry about
    convincing us about this. We can tell from how much preparation went
    into your proposal.
2.  Although the mentors are here to help you, we expect you to be able
    to search and find answers for most questions for yourself. Search
    engines like easy questions, mentors like the tough ones. When you
    ask a question, show that you've looked for the answer before
    asking.

Programming languages we love:

1.  Java: we love cross-platform code and object oriented programming.
2.  Scala: adds functional programming to the Java world, and in our
    opinion allows one to write more concise code, and write it in less
    time.
3.  Linux/Bash: a lot of common tasks can be done with
    cat/sort/uniq/grep/sed/cut. We use them every day.
4.  Python: we commonly write scripts in python for quick, small tasks.
5.  R: very convenient for analyzing your data and looking into anything
    that involves statistics.

You don't need to know all of them. Solid knowledge in Java/Scala is
enough for most of what we do. Our build process is based on Maven2.

Mentors (alphabetically)
========================

Note: please use the format: $FullName ( $Project, $Availabilty,
$Gmail\_name ) with $Project = “DBpedia” | “DBpedia Spotlight” and
$Availability= “full mentor” | “co-mentor only” and $Gmail\_name= “the
part before @gmail.com in your google account”

1.  please also add your name under the ideas you wish to mentor

1.  if you submitted an idea, you should at least be a co-mentor for
    this idea

List of mentors:

1.  Christopher Sahnwaldt (DBpedia, co-mentor (full mentor if time
    allows), jcsahnwaldt) lives in Berlin and tries to make a living
    writing software. He was paid for writing and running code for
    DBpedia in 2009 and 2012, at other times he volunteers while working
    on other projects. Just to confuse his friends and colleagues, he
    sometimes uses his other first name Jona.
2.  Dirk Weissenborn (DBpedia Spotlight)
3.  Julien Cojan (DBpedia, co-mentor) lives in Nice. He works in Inria
    lab, and maintains DBpedia in French.
4.  Joachim Daiber (DBpedia Spotlight, co-mentor only, jodaiber) studies
    Natural Language Processing in Prague and Groningen. He co-maintains
    the DBpedia Spotlight project.
5.  Marco Fossati (DBpedia, co-mentor only, hell.j.fox) lives in Trento,
    Italy. He works in the Web of Data unit at [Fondazione Bruno
    Kessler](http://www.fbk.eu/) (FBK) and in
    [SpazioDati](http://spaziodati.eu/spaziodati-2/). He is responsible
    of the Italian DBpedia data curation.
6.  Sebastian Hellmann (DBpedia, full mentor, kurzum) lives in Leipzig
    and develops the NLP Interchange Format
    ([http://nlp2rdf.org](http://nlp2rdf.org)). He was a GSoC mentor two
    years ago for DBpedia (on behalf of Apertium) and has developed the
    initial version of the DBpedia-Live extraction. Furthermore he
    (co-)chaired the Open Knowledge Conference 2011, the Linked Data Cup
    2012 and is a member of over a dozen open source projects on Google
    code
    ([http://code.google.com/u/117755417768006836964](http://code.google.com/u/117755417768006836964))
    and Sourceforge
    [https://sourceforge.net/users/kurzum/](https://sourceforge.net/users/kurzum/)
7.  Max Jakob (DBpedia Spotlight, co-mentor only, maxjakob) lives in
    Berlin. He works at[](http://www.neofonie.de/)[Neofonie
    GmbH](http://www.neofonie.de/) and is co-creator of DBpedia
    Spotlight. He also formerly maintained the DBpedia project.
8.  Dimitris Kontokostas (DBpedia, full mentor, jimkont). Dimitris lives
    in Veria, Greece. He is a Researcher at AKSW Group of Leipzig
    University and co-maintains the DBpedia project.
9.  Pablo N. Mendes (DBpedia & DBpedia Spotlight, co-mentor only,
    pablomendes) is Brazilian, now living in Berlin. He is researching
    Linked Data and Information Extraction. He co-created and maintains
    the projects[](http://spotlight.dbpedia.org)[DBpedia
    Spotlight](http://spotlight.dbpedia.org),[](http://pt.dbpedia.org)[DBpedia
    Portuguese](http://pt.dbpedia.org),[](http://twarql.sf.net)[Twarql](http://twarql.sf.net),
    and[](http://cuebee.sf.net)[Cuebee](http://cuebee.sf.net).
10. Lydia Pintscher (Wikidata, not a mentor but a point of contact for
    Wikidata) lives in Berlin. She does community communications for
    Wikidata at Wikimedia Deutschland.

Interested students:

1.  

More Information
================

1.  [More about our project proposal from
    2013](http://www.google.com/url?q=http%3A%2F%2Fwiki.dbpedia.org%2Fgsoc2013&sa=D&sntz=1&usg=AFQjCNHmftSjAvTIJbK_KZt8s0oW0_r7mA)
2.  [An application to help you explore GSoC projects
    (TODO)](http://spotlight.dbpedia.org/gsoc-searcher/)
3.  Where can I apply? Directly at the[GSoC2013
    website](http://www.google-melange.com/gsoc/homepage/google/gsoc2013).
4.  Where can I get more information about GSoC2013? Directy at the[GSoC
    FAQs](http://www.google-melange.com/gsoc/document/show/gsoc_program/google/gsoc2012/faqs).
5.  What should I include in my application? We've put together
    a[template
    application](http://wiki.dbpedia.org/spotlight/gsoc2012/apply) for
    you.
6.  DBpedia

1.  [publications](http://dbpedia.org/Publications)
2.  Documentation: DBpedia ([public
    wiki](http://www.google.com/url?q=http%3A%2F%2Fwiki.dbpedia.org%2Fdocumentation&sa=D&sntz=1&usg=AFQjCNFrk76ZfX4P_TVI_EXCz9bbOrjx0A)
    , [github](https://github.com/dbpedia/extraction-framework/wiki))
3.  [Codebase](https://github.com/dbpedia/extraction-framework)
4.  Out codebase: [DBpedia]() & [DBpedia
    Spotlight](http://github.com/dbpedia-spotlight/dbpedia-spotlight)
5.  [Open issues / feature
    requests](https://github.com/dbpedia/extraction-framework/issues?state=open)
6.  [Our users mailing list
    archives](http://lists.sourceforge.net/mailman/listinfo/dbpedia-discussion)
7.  [Our developers mailing list
    archives](http://lists.sourceforge.net/mailman/listinfo/dbpedia-developers)

7.  DBpedia Spotlight

1.  [Our
    publications](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/publications)
2.  [Documentation](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki)
3.  [Our
    codebase](http://github.com/dbpedia-spotlight/dbpedia-spotlight)
4.  [Our feature
    requests](https://github.com/dbpedia-spotlight/dbpedia-spotlight/issues)
5.  [Our users mailing list
    archives](http://sourceforge.net/mailarchive/forum.php?forum_name=dbp-spotlight-users)
6.  [Our developers mailing list
    archives](http://sourceforge.net/mailarchive/forum.php?forum_name=dbp-spotlight-developers)

[[a]](#cmnt_ref1)Sebastian Hellmann:

Todo: add reference link

* * * * *

Jona Christopher Sahnwaldt:

http://www.aaai.org/Magazine/Watson/watson.php

[[b]](#cmnt_ref2)Sebastian Hellmann:

this doesn't sound like a 5000 USD task, yet

* * * * *

Jona Christopher Sahnwaldt:

I extended it. What do you think? Is it too long?

[[c]](#cmnt_ref3)Marco Fossati:

already pointed out above:

Pohl, Gangemi and Palmero Aprosio

[[d]](#cmnt_ref4)Jona Christopher Sahnwaldt:

Too long? Let me know and I'll shorten it.

[[e]](#cmnt_ref5)Joachim Daiber:

Both of these together would make 1 GSoC project supervised be me, Max
and Pablo.