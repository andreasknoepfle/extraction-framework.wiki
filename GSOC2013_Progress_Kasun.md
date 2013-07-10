### Proposal

Type inference to extend coverage [Project Proposal](https://docs.google.com/document/d/17lCj6axY2ub-gtukcIuAgVr0Xv2Svv11GHONvajNwMM/edit?usp=sharing)

[Sources for type inference.](https://docs.google.com/document/d/19iAwQzfXtkAiAUE0w4PKAZF1jGkKyRZYZoyEIEfhGws/edit?usp=sharing) The list is based on the comments by Aleksander Pohl on the project proposal 
### Project Updates
**Warm Up period (27th May - 16th June)**

* Setup the public clone of [Extraction Framework](https://github.com/kkasunperera/extraction-framework/)
* Setting up extraction-framework code on IDEA IDE, Building the code ect. 
* Working on the [Issue#33](https://github.com/dbpedia/extraction-framework/issues/33)
* Familiarize with Scala, git, and IDEA 

**Week 1 (17th June- 23rd June)**
*  integrate the Airpedia [triples classes in 31 languages](http://www.airpedia.org/download/dbpedia-entity-types-in-31-languages/) to the[Dbpedia-links](https://github.com/kkasunperera/dbpedia-links). 
* Integrate triples obtained from the Wikipedia infoboxes, introductory sentences, categories and direct mapping between Wikipedia and Cyc to the Dbpedia-links. [Aleksander's classification outputs ](http://klon.wzks.uj.edu.pl/wiki-types/)(not completed)

**Week 2 (24th June- 30th June)**
* Identify Wikipedia leaf categories [#Issue16](https://github.com/dbpedia/dbpedia-links/issues/16)Investigate on YAGO approach, read YAGO paper again 
* Mail discuss tread on choosing the source data for leaf category identification [Link to mail tread](http://sourceforge.net/mailarchive/forum.php?thread_name=51CD5F8D.1080009%40fbk.eu&forum_name=dbpedia-developers)
* Method of leaf category identification
1) get all parent categories
2) get all child categories
3) substitute "1" from "2" result is the all leaf categories. 
* Processing Wikipedia categories [#issue17](https://github.com/dbpedia/dbpedia-links/issues/17) 
Save parent-child relationship of the categories to a MySQL database in-order to address the requirement of the #issue17 

* Created tables
* Node Table

***

_CREATE TABLE IF NOT EXISTS `node` (_
  _`node_id` int(10) NOT NULL AUTO_INCREMENT,_
  _`category_name` varchar(40) NOT NULL,_
  _`is_leaf` tinyint(1) NOT NULL,_
  _`is_prominent` tinyint(1) NOT NULL,_
  _`score_interlang` double DEFAULT NULL,_
  _`score_edit_histo` double NOT NULL,_
  _PRIMARY KEY (`node_id`),_
  _UNIQUE KEY `category_name` (`category_name`)_
_) ENGINE=InnoDB DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;_

* Edge Table

***

_CREATE TABLE IF NOT EXISTS `edges` (_
  _`parent_id` int(10) NOT NULL,_
  _`child_id` int(10) NOT NULL,_
  _PRIMARY KEY (`parent_id`,`child_id`)_
_) ENGINE=InnoDB DEFAULT CHARSET=utf8;_
 
**Week 3 (1st July- 7th July)**
The leaf node detection, finding parent-child relationship approach mentioned in the 2nd week was abandoned due to following reasons.

* "categories that don't have a broader category are not included in skos_categories dump"  
evidence for this claim is discussed here [1](https://github.com/dbpedia/dbpedia-links/issues/16) [2](http://sourceforge.net/mailarchive/forum.php?thread_name=51CD5F8D.1080009%40fbk.eu&forum_name=dbpedia-developers)
* data freshness issues- since Dbpedia dumps nearly 1 year old and unavailability of synchronized sub-dumps for data analyze 

New approach using Wikipedia Category and Categorylinks SQL dumps is drafted [here] (https://docs.google.com/document/d/1kXhaQu4UrEKX-v1DPwC6V2Sk9SNTDIwvgDtOZX5bZgk/edit?usp=sharing)  
* [Wikipedia Data Dump dated 2013/06/04] (http://dumps.wikimedia.org/enwiki/20130604/) was used for above mentioned work