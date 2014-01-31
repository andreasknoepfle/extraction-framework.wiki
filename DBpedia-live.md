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

### NginX configuration
 ???

## Virtuoso setup

    DB.DBA.RDF_GRAPH_GROUP_CREATE ('http://XX.dbpedia.org',1);
    DB.DBA.RDF_GRAPH_GROUP_INS ('http://XX.dbpedia.org','http://live.XX.dbpedia.org');
    DB.DBA.RDF_GRAPH_GROUP_INS ('http://XX.dbpedia.org','http://static.XX.dbpedia.org');
    DB.DBA.RDF_GRAPH_GROUP_INS ('http://XX.dbpedia.org','http://XX.dbpedia.org/resource/classes#');
