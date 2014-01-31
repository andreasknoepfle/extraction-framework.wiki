## Local Wikipedia mirror of Wikipedia
To setup a running DBpedia Live instance you need to import a local wikipedia mirror. We use the [mwdumper](https://www.mediawiki.org/wiki/Manual:MWDumper) for this job.

First download the following files from the latest [Wikipedia dump](http://dumps.wikimedia.org/)

1. pages-articles.xml.bz2
1. imagelinks.sql.gz
1. image.sql.gz
1. langlinks.sql.gz
1. templatelinks.sql.gz

and unzip the latest [mediawiki](http://www.mediawiki.org/wiki/Download) into a folder visible to your apache server.

Edit the maintenace/tables.sql file of your mediawiki installation and append `DEFAULT CHARACTER SET binary` after every table definition. E.g.:

    CREATE TABLE /*_*/user_former_groups (
      -- Key to user_id
      ufg_user int unsigned NOT NULL default 0,
      ufg_group varbinary(255) NOT NULL default ''
    ) /*$wgDBTableOptions*/ DEFAULT CHARACTER SET binary  ;`

Create a MySQL database i.e. `dbpedia_live` and load the tables.sql in that database. Then run the following command:

    java -jar mwdumper.jar --format=sql:1.5 pages_full.xml.bz2 
    | mysql -u <username> -p -f --default-character-set=utf8 <databasename>

If the import fails due to UTF-8 errors, try to "clean" the xml dump with the following command ` iconv -f utf-8 -t utf-8 -c` (or try a different dump). After a successful import, load the other tables dumps (image, imagelinks, langlinks, templatelinks) into the database.

### Setup OAI

## Generate initial cache

## Apache configuration

You must place the following in you apache website configuration

    # Enable cross origin policy
    Header set Access-Control-Allow-Origin "*"  

    # Avoid open your server to proxying
    ProxyRequests Off

    # Let apache pass the original host not the ProxyPass one
    ProxyPreserveHost On
    ProxyTimeout 1200

    # Virtuoso / DBpedia VAD proxying
    ProxyPass        /conductor   http://localhost:XXXX/conductor
    ProxyPassReverse /conductor   http://localhost:XXXX/conductor
    ProxyPass        /about       http://localhost:XXXX/about
    ProxyPassReverse /about       http://localhost:XXXX/about
    ProxyPass        /category    http://localhost:XXXX/category
    ProxyPassReverse /category    http://localhost:XXXX/category
    ProxyPass        /class       http://localhost:XXXX/class
    ProxyPassReverse /class       http://localhost:XXXX/class
    ProxyPass        /data4       http://localhost:XXXX/data4
    ProxyPassReverse /data4       http://localhost:XXXX/data4
    ProxyPass        /data3       http://localhost:XXXX/data3
    ProxyPassReverse /data3       http://localhost:XXXX/data3
    ProxyPass        /data2       http://localhost:XXXX/data2
    ProxyPassReverse /data2       http://localhost:XXXX/data2
    ProxyPass        /data        http://localhost:XXXX/data
    ProxyPassReverse /data        http://localhost:XXXX/data
    ProxyPass        /describe    http://localhost:XXXX/describe
    ProxyPassReverse /describe    http://localhost:XXXX/describe
    ProxyPass        /delta.vsp   http://localhost:XXXX/delta.vsp
    ProxyPassReverse /delta.vsp   http://localhost:XXXX/delta.vsp
    ProxyPass        /fct         http://localhost:XXXX/fct
    ProxyPassReverse /fct         http://localhost:XXXX/fct
    ProxyPass        /isparql     http://localhost:XXXX/isparql
    ProxyPassReverse /isparql     http://localhost:XXXX/isparql
    ProxyPass        /ontology    http://localhost:XXXX/ontology
    ProxyPassReverse /ontology    http://localhost:XXXX/ontology
    ProxyPass        /page        http://localhost:XXXX/page
    ProxyPassReverse /page        http://localhost:XXXX/page
    ProxyPass        /property    http://localhost:XXXX/property
    ProxyPassReverse /property    http://localhost:XXXX/property
    ProxyPass        /rdfdesc     http://localhost:XXXX/rdfdesc
    ProxyPassReverse /rdfdesc     http://localhost:XXXX/rdfdesc
    ProxyPass        /resource    http://localhost:XXXX/resource
    ProxyPassReverse /resource    http://localhost:XXXX/resource
    ProxyPass        /services    http://localhost:XXXX/services
    ProxyPassReverse /services    http://localhost:XXXX/services
    ProxyPass        /snorql      http://localhost:XXXX/snorql
    ProxyPassReverse /snorql      http://localhost:XXXX/snorql
    ProxyPass        /sparql-auth http://localhost:XXXX/sparql-auth
    ProxyPassReverse /sparql-auth http://localhost:XXXX/sparql-auth
    ProxyPass        /sparql      http://localhost:XXXX/sparql
    ProxyPassReverse /sparql      http://localhost:XXXX/sparql
    ProxyPass        /statics     http://localhost:XXXX/statics
    ProxyPassReverse /statics     http://localhost:XXXX/statics
    ProxyPass        /void        http://localhost:XXXX/void
    ProxyPassReverse /void        http://localhost:XXXX/void
    ProxyPass        /wikicompany http://localhost:XXXX/wikicompany
    ProxyPassReverse /wikicompany http://localhost:XXXX/wikicompany

### NginX configuration
 ???

## Virtuoso setup

    DB.DBA.RDF_GRAPH_GROUP_CREATE ('http://XX.dbpedia.org',1);
    DB.DBA.RDF_GRAPH_GROUP_INS ('http://XX.dbpedia.org','http://live.XX.dbpedia.org');
    DB.DBA.RDF_GRAPH_GROUP_INS ('http://XX.dbpedia.org','http://static.XX.dbpedia.org');
    DB.DBA.RDF_GRAPH_GROUP_INS ('http://XX.dbpedia.org','http://XX.dbpedia.org/resource/classes#');

## Setup Linked Data interface

The same way with the normal xx.dbpedia.org installation. Check https://github.com/dbpedia/dbpedia-vad-i18n for details