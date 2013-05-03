## DBpedia [SPARQL Endpoint](http://dbpedia.org/sparql)
There is a public SPARQL endpoint over the DBpedia data set at:

http://DBpedia.org/sparql

The endpoint is provided using [OpenLink Virtuoso](http://dbpedia.org/page/Virtuoso_Universal_Server) as the back-end database engine.

You can ask queries against DBpedia using:

* the Leipzig query builder at http://querybuilder.dbpedia.org;
* the OpenLink Interactive SPARQL Query Builder (iSPARQL) at http://dbpedia.org/isparql;
* the SNORQL query explorer at http://dbpedia.org/snorql (does not work with Internet Explorer); or 
* any other SPARQL-aware client(s).

There is [a list of all DBpedia data sets that are currently loaded](http://wiki.dbpedia.org/DatasetsLoaded?v=tbg) into the SPARQL endpoint. This may not always include all available DBpedia data sets.

## Some example queries using the [SNORQL](http://dbpedia.org/snorql) query explorer:

* [people who were born in Berlin before 1900](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fname+%3Fbirth+%3Fdeath+%3Fperson+WHERE+{%0D%0A+++++%3Fperson+dbo%3AbirthPlace+%3ABerlin+.%0D%0A+++++%3Fperson+dbo%3AbirthDate+%3Fbirth+.%0D%0A+++++%3Fperson+foaf%3Aname+%3Fname+.%0D%0A+++++%3Fperson+dbo%3AdeathDate+%3Fdeath+.%0D%0A+++++FILTER+%28%3Fbirth+%3C+%221900-01-01%22^^xsd%3Adate%29+.%0D%0A}%0D%0AORDER+BY+%3Fname)
* [German musicians with German and English descriptions](http://dbpedia.org/snorql/?query=SELECT+%3Fname+%3Fdescription_en+%3Fdescription_de+%3Fmusician+WHERE+{%0D%0A+++++%3Fmusician+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AGerman_musicians%3E+.%0D%0A+++++%3Fmusician+foaf%3Aname+%3Fname+.%0D%0A+++++OPTIONAL+{%0D%0A+++++++++%3Fmusician+rdfs%3Acomment+%3Fdescription_en+.%0D%0A+++++++++FILTER+%28LANG%28%3Fdescription_en%29+%3D+%27en%27%29+.%0D%0A+++++}%0D%0A+++++OPTIONAL+{%0D%0A+++++++++%3Fmusician+rdfs%3Acomment+%3Fdescription_de+.%0D%0A+++++++++FILTER+%28LANG%28%3Fdescription_de%29+%3D+%27de%27%29+.%0D%0A+++++}%0D%0A+++})
* [German musicians who were born in Berlin](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fname+%3Fbirth+%3Fdescription+%3Fperson+WHERE+{%0D%0A+++++%3Fperson+dbo%3AbirthPlace+%3ABerlin+.%0D%0A+++++%3Fperson+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AGerman_musicians%3E+.%0D%0A+++++%3Fperson+dbo%3AbirthDate+%3Fbirth+.%0D%0A+++++%3Fperson+foaf%3Aname+%3Fname+.%0D%0A+++++%3Fperson+rdfs%3Acomment+%3Fdescription+.%0D%0A+++++FILTER+%28LANG%28%3Fdescription%29+%3D+%27en%27%29+.%0D%0A}%0D%0AORDER+BY+%3Fname)
* [French films](http://dbpedia.org/snorql/?query=SELECT+%3Ffilm%0D%0AWHERE+{+%3Ffilm+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AFrench_films%3E+})
* [First-person shooter computer games](http://dbpedia.org/snorql/?query=SELECT+%3Ftitle%0D%0AWHERE+{%0D%0A++++%3Fgame+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3AFirst-person_shooters%3E+.%0D%0A++++%3Fgame+foaf%3Aname+%3Ftitle+.%0D%0A}%0D%0AORDER+by+%3Ftitle%0D%0A)
* [Luxury cars](http://dbpedia.org/snorql/?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0D%0A%0D%0ASELECT+%3Fmanufacturer+%3Fname+%3Fcar%0D%0AWHERE+{%0D%0A++++%3Fcar+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fsubject%3E+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FCategory%3ALuxury_vehicles%3E+.%0D%0A++++%3Fcar+foaf%3Aname+%3Fname+.%0D%0A++++%3Fcar+dbo%3Amanufacturer+%3Fman+.%0D%0A++++%3Fman+foaf%3Aname+%3Fmanufacturer%0D%0A}%0D%0AORDER+by+%3Fmanufacturer+%3Fname%0D%0A)

## Other nice examples of DBpedia use:
* rendering DBpedia Data with Fluidops Information Workbench: http://iwb.fluidops.com/resource/Berlin
* rendering DBpedia Data with Google Map: [Capitals in Europe](http://champin.net/spark/gmapv3.html)

## About SPARQL
### SPARQL Tutorial
A SPARQL tutorial is available at this Apache Jena site: http://jena.apache.org/tutorials/sparql.html
### SPARQL implementations:
Some SPARQL implementations are listed at: http://www.w3.org/wiki/SparqlImplementations