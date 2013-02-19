## Download

    $ git clone git://github.com/dbpedia/extraction-framework.git

or use [this page](https://github.com/dbpedia/extraction-framework/wiki/_access) for more detailed instructions

## Dump-Based Extraction

In the root directory run the following commands

    $ mvn clean install # Compiles the code
    $ cd dump
    $ ../run download config=download-config-file # Downloads the wikipedia dumps
    $ ../run extraction extraction-config-file # Extracts triples form the downloaded dumps

For _download-config-file_ & _extract-config-file_ you can either re-use existing files from the repository or adapt them to your needs

### Abstract Extraction

To install and start the MySQL server, you can use dump/src/main/bash/mysql.sh .

To import the data, you need to run the Scala 'import' launcher:

First you have to adapt the settings for the 'import' launcher in
dump/pom.xml:

    <arg>/home/release/wikipedia</arg><!-- path to folder containing Wikipedia XML dumps -->
    <arg>/home/release/data/projects/mediawiki/core/maintenance/tables.sql</arg><!--file containing MediaWiki table definitions -->
    <arg>localhost</arg><!--  MySQL host:port - localhost should work if you use mysql.sh -->
    <arg>true</arg><!--  require-download-complete -->
    <arg>10000-</arg><!-- languages and article count ranges, comma-separated, e.g. "en,de" -->

Then you need to cd to dump/ and call

    ../run import

This should import all the templates into the MySQL tables. Then you
can run the abstract extractor.

## Download Ontology
To download a fresh copy of the DBpedia ontology from the mappings wiki, use the following commands

    $ cd ../core
    $ ../run download-ontology

