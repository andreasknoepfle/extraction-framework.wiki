The full setup requires:
* Eclipse
* JDK 7+
* Maven 3

Additionnaly, Eclipse requires:
* Scala support
* Git support
* There is a Maven integration plugin for Eclipse (M2E), but it is discouraged: there are [conflicts between M2E and canonical Maven] (https://bugs.eclipse.org/bugs/show_bug.cgi?id=374332#c14) that seem unlikely to be fixed, even though [there is a workaround for it](https://stackoverflow.com/questions/10564684/how-to-fix-error-updating-maven-project-unsupported-iclasspathentry-kind-4)
* GitHub Repository read-only URL: https://github.com/dbpedia/extraction-framework/

In Eclipse: “File” >> “New” >> “Project” >> Git >> “Clone Existing Git Repository”


***

(The text below needs cleaning up)


***

* install [m2eclipse Plugin](http://m2eclipse.sonatype.org/) (eclipse update site: [http://download.eclipse.org/technology/m2e/releases](http://download.eclipse.org/technology/m2e/releases))

*Maven Plugin? At first I installed it, but it has tons of dependencies, so in later installations I left it out. I only use Maven on the command line.
http://alchim31.free.fr/m2e-scala/update-site/m2eclipse-scala/ (includes m2eclipse)
Or http://download.eclipse.org/technology/m2e/releases

This might also be useful: http://www.mkyong.com/maven/how-to-configure-m2_repo-variable-in-eclipse-ide/


* install [Scala Plugin](http://www.scala-lang.org/node/94) (eclipse update site: [http://download.scala-ide.org/nightly-scala-ide-4.0.x-210x](http://download.scala-ide.org/nightly-scala-ide-4.0.x-210x))

*Scala Plugin
**In Eclipse, go to Help, Install... , add New Update Site. 
http://download.scala-ide.org/releases-29/stable/site
Or http://download.scala-ide.org/releases-28/stable/site



Minimal Eclipse installation
I used Eclipse 3.6 (because in February 2012 I read somewhere that the Scala Plugin doesn’t work well with 3.7, but that seems to have changed). 
**For Eclipse 3.6, go to http://download.eclipse.org/eclipse/downloads/drops/R-3.6.2-201102101200/. 
**For Eclipse 3.7, go to http://download.eclipse.org/eclipse/downloads/drops/R-3.7.2-201202080800/.

Download only the following:
*Platform Runtime Binary
*JDT Runtime Binary. Attention: this is now a p2 pepository. With older versions, I used to unzip this file into the Eclipse installation folder, but that doesn’t work anymore. Start Eclipse, go to Help, Install... , add New Update Site. Click ‘Archive...’ and select the ZIP file. Deactivate “Contact all update sites”!!! Otherwise installation takes forever. Deactivate “grouped items” (don’t know the precise name), otherwise Eclipse won’t list any items in the archive.