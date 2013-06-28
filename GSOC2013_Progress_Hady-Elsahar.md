## integrating WikiData in DBpedia

### proposal
[full project proposal](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2013/hadyelsahar/25001)

### Students
* [Hady Elsahar](https://github.com/hadyelsahar)

### Mentors
* Sebastian Hellman 
* Dimitris kontokostas 


***
#Project Progress:
### **week 1 :**
* [public clone](https://github.com/hadyelsahar/extraction-framework) of Extraction framework
* preparing development environment 
* compiling the Extraction framework
* Getting to know DBpedia main classes structures of the extraction framework

**readings**
* papers No. #1 #2 #4  in [DBpedia publications](http://wiki.dbpedia.org/Publications)
* http://wiki.dbpedia.org/Documentation

**important discussions :**
* [Warmup task - URI Schema to use for wikiData - using or not the WikiData RDF format](https://sourceforge.net/mailarchive/forum.php?thread_name=CA%2Bu4%2Ba3apMLtJY0S0UY-fM%3DEpA96jTRvjc2D7WuoL4uD0DZDkw%40mail.gmail.com&forum_name=dbpedia-developers)


***
### **week 2 [17-6-2013] :**
* exploring the PubSubHubbub Protocol 
* installing a local Hub and subscribing to some RSS Feed

[Overview about the PubSubHubbub protocol](https://docs.google.com/document/d/1aUKksUAbCkgx9jsTDIlz_FXhHKrwJioxW7t1p9mC5oc/edit)

**readings**
* PubSubHubbub home page : https://code.google.com/p/pubsubhubbub/

**important discussions :**
* [Reliability and Hadware Requirements of PubSubHubbub](https://groups.google.com/forum/#!topic/pubsubhubbub/NcgvDIzWysU)
* [Rate of new changes in WikiData](http://lists.wikimedia.org/pipermail/wikidata-l/2013-June/002418.html)



***
### **week 3 [24-6-2013] :**
* Create a RDF dump out of 1-2K WikiData entities
* work on the language links from API:
  1.  process Wikidata info, generate master IL links file.
  2.  produce language-specific same_as files from master IL links file,
* Create a few mappings in the mappings wiki (as owl:equivalentProperty). The most common ones in the dumps

**important discussions :**
* [Different Language links Files ](http://sourceforge.net/mailarchive/message.php?msg_id=31106920)
