* required: Eclipse and Java 7 or higher
* install [MercurialEclipse Plugin](http://www.javaforge.com/project/HGE) (eclipse update site: [http://cbes.javaforge.com/update](http://cbes.javaforge.com/update))
* install [m2eclipse Plugin](http://m2eclipse.sonatype.org/) (eclipse update site: [http://download.eclipse.org/technology/m2e/releases](http://download.eclipse.org/technology/m2e/releases))
* install [Scala Plugin](http://www.scala-lang.org/node/94) (eclipse update site: [http://download.scala-ide.org/nightly-scala-ide-4.0.x-210x](http://download.scala-ide.org/nightly-scala-ide-4.0.x-210x))
in Eclipse: “File” >> “New” >> “Project” >> Mercurial >> “Clone Existing Mercurial Repository”
* Repository URL 
read-only access: https://github.com/dbpedia/extraction-framework/

(The text below is outdated, - It still need an update)

Minimal Eclipse installation
I used Eclipse 3.6 (because in February 2012 I read somewhere that the Scala Plugin doesn’t work well with 3.7, but that seems to have changed). 
**For Eclipse 3.6, go to http://download.eclipse.org/eclipse/downloads/drops/R-3.6.2-201102101200/. 
**For Eclipse 3.7, go to http://download.eclipse.org/eclipse/downloads/drops/R-3.7.2-201202080800/.

Download only the following:
*Platform Runtime Binary
*JDT Runtime Binary. Attention: this is now a p2 pepository. With older versions, I used to unzip this file into the Eclipse installation folder, but that doesn’t work anymore. Start Eclipse, go to Help, Install... , add New Update Site. Click ‘Archive...’ and select the ZIP file. Deactivate “Contact all update sites”!!! Otherwise installation takes forever. Deactivate “grouped items” (don’t know the precise name), otherwise Eclipse won’t list any items in the archive.

*Scala Plugin
**In Eclipse, go to Help, Install... , add New Update Site. 
http://download.scala-ide.org/releases-29/stable/site
Or http://download.scala-ide.org/releases-28/stable/site

*Mercurial Plugin
In Eclipse, go to Help, Install... , add New Update Site.
http://cbes.javaforge.com/update 

*Maven Plugin? At first I installed it, but it has tons of dependencies, so in later installations I left it out. I only use Maven on the command line.
http://alchim31.free.fr/m2e-scala/update-site/m2eclipse-scala/ (includes m2eclipse)
Or http://download.eclipse.org/technology/m2e/releases
Clone repo
ssh://<username>@dbpedia.hg.sourceforge.net/hgroot/dbpedia/extraction_framework, default branch
