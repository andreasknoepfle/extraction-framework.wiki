To setup a running DBpedia Live instance you need to import a local wikipedia mirror. We use the [mwdumper](https://www.mediawiki.org/wiki/Manual:MWDumper) for this job.

First download the following files from the latest [Wikipedia dump](http://dumps.wikimedia.org/)

1. pages-articles.xml.bz2
1. imagelinks.sql.gz
1. image.sql.gz
1. langlinks.sql.gz
1. templatelinks.sql.gz

and unzip the latest [mediawiki](http://www.mediawiki.org/wiki/Download) into a folder visible to your apache server.

