`<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
	<meta name="keywords" content="">
	<meta name="description" content="">
	
 	<link rel="stylesheet" type="text/css" href="./wiki.dbpedia.org   Documentation_files/default.css.php">
	<link media="screen,projection" rel="stylesheet" type="text/css" href="./wiki.dbpedia.org   Documentation_files/screen.css">	
	<link media="print" rel="stylesheet" type="text/css" href="./wiki.dbpedia.org   Documentation_files/print.css">
	<script language="JavaScript" type="text/javascript">
		var ThisIsAFuckingMSIE = false;
	</script>
  <!--[if lte IE 6]>

    <style type="text/css">
	  	@import url("http://wiki.dbpedia.org/themes/dbpedia2007/layout/msie-fixes.css");
    </style>

	<script language="JavaScript" type="text/javascript">
		/* emuliert max-width fuer MSIE bei zu grossen Bildern */
		function ImageMaxWidth()
		{
			var imgmaxwidth = 0.68; // maximaler Anteil #content-Breite 

			// Breite von #content in Pixel
			var contentwidth = document.getElementById("content").offsetWidth;

			// alle Bilder
			var images = document.getElementsByTagName("img");

			// teste Bildbreite aller Bilder und verkleinere, falls noetig
			for (var i=0; i < images.length; i++)
			{
				// muss longDesc als Speicher fuer eigentliche Breite verwenden
				if (images[i].longDesc < images[i].width) images[i].longDesc = images[i].width;

				if (images[i].longDesc > contentwidth*imgmaxwidth) images[i].width = contentwidth*imgmaxwidth;
			}
		}

		// Initialisierung muss direkt unter <body> erfolgen, da MSIE sonst nicht auf Objekte/Elemente zugreifen kann
		var ThisIsAFuckingMSIE = true;

	</script>

  <![endif]-->
  <!--[if IE 7]>
    <style type="text/css">
	  	@import url("http://wiki.dbpedia.org/themes/dbpedia2007/layout/msie7-fixes.css");
    </style>
  <![endif]-->
	<link rel="start" href="http://wiki.dbpedia.org/Homepage">
	<title>wiki.dbpedia.org : Documentation</title>
	<link rel="shortcut icon" href="http://wiki.dbpedia.org/themes/dbpedia2007/icons/favicon.ico" type="image/x-icon">
	<link rel="alternate" type="application/rss+xml" title="RecentChanges in RSS" href="http://wiki.dbpedia.org/xml/recentchanges_wikidbpediaorg.xml">
	<link rel="alternate" type="application/rss+xml" title="History/revisions of Documentation in RSS" href="http://wiki.dbpedia.org/Documentation/revisions.xml">
	<script language="JavaScript" type="text/javascript" src="./wiki.dbpedia.org   Documentation_files/default.js"></script>
	<script language="JavaScript" type="text/javascript" src="./wiki.dbpedia.org   Documentation_files/protoedit.js"></script>
	<script language="JavaScript" type="text/javascript" src="./wiki.dbpedia.org   Documentation_files/wikiedit2.js"></script>
	<script src="http://www.google-analytics.com/urchin.js" type="text/javascript"></script>
	<script type="text/javascript"> _uacct="UA-1095961-2";  urchinTracker(); </script>
 <script language="JavaScript" type="text/javascript">
		 var logEditor = false;
	 </script>
</head>
<body onload="all_init(); ">

<script type="text/javascript" language="javascript">
	/* nur im Internet Explorer initialisieren */
	if (ThisIsAFuckingMSIE == true) {
		window.onload = ImageMaxWidth;
		window.onresize = ImageMaxWidth;
	}
</script>


<div id="sitewrapper">

	<div id="borderleft">
	<div id="borderright">
	<div id="site">
		<div id="header"><div style="margin-left:40px; margin-top:5px"><img src="./wiki.dbpedia.org   Documentation_files/dbpedia_logo.png" height="120px"> &nbsp; <a href="http://blog.dbpedia.org/">DBpedia Blog</a> | <a href="http://wiki.dbpedia.org/Development">Get Involved</a> | <a href="http://wiki.dbpedia.org/GetHelp">Get Help</a></div>
	
		  <!--<span style="font-size: 250%;color:#800;margin-left:40px">DBpedia.org</span>-->
  <!--<div id="tagline" style="font-weight:bold;margin-left:40px;">Querying Wikipedia like a  Database.</div>-->
			<a href="http://wiki.dbpedia.org/" class="title">AKSW</a>
			<ul id="accessmenu">
				<li><a href="http://wiki.dbpedia.org/Documentation#content" travel="content">zum Seiteninhalt spingen</a></li>
				<li><a href="http://wiki.dbpedia.org/Documentation#navigation" travel="navigation">zur Navigation springen</a></li>
				<!--<li id="search"><form action="http://wiki.dbpedia.org/TextSearch"  method="get" >
<fieldset><label for="phrase">Search: </label> <input type="text" name="phrase" id="phrase" size="15" class="textinput" /><input  class="submitinput onlyAural" type="submit" value="&raquo;" alt="Search!" title="Search!" /></fieldset></form>
</li>-->
			</ul>
			<!--<ul id="metamenu">
				<li><a href="http://wiki.dbpedia.org/">DBpedia Home</a></li>
				<li><a href="http://blog.dbpedia.org/">Blog</a></li>
				<li><a href="http://sf.net/projects/dbpedia">SourceForge Project</a></li>
			</ul>-->
		</div>

		<div id="infomenu">
			<!-- div id="languages">
				<a href="http://wiki.dbpedia.org/de/Aktuelles"><img src="http://wiki.dbpedia.org/themes/dbpedia2007/icons/de.gif" alt="" title="Deutsche Webseite" class="contexticon" /><span class="onlyAural">Deutsche Webseite</span></a>
			</div -->
			<div id="breadcrumb">
				<span class="onlyAural">Your are here:</span>
				<!-- a href="http://www.informatik.uni-leipzig.de">Department of Computer Science</a> &raquo; -->
				<!--<a href="http://wiki.dbpedia.org/"><abbr title="DBpedia Project">DBpedia Project</abbr></a> <strong style="font-size:larger;line-height:1;">&raquo;</strong>
				 Documentation-->
			</div>
		</div>

		<div id="content">
<div class="pageBefore"><img src="./wiki.dbpedia.org   Documentation_files/z.gif" width="1" height="1" border="0" alt="" style="display:block" align="top"></div><div class="page">
<a name="h25-1"></a><h1>The DBpedia Information Extraction Framework</h1>
<br><a name="p51271-1"></a><p class="auto" id="p51271-1">
The&nbsp;DBpedia community uses a&nbsp;flexible and&nbsp;extensible framework to&nbsp;extract different kinds of&nbsp;structured information from Wikipedia. The&nbsp;DBpedia extraction framework is&nbsp;written using Scala 2.8. The&nbsp;framework is&nbsp;available from the&nbsp;DBpedia <a href="http://dbpedia.hg.sourceforge.net:8000/hgroot/dbpedia/extraction_framework" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">Mercurial</a> (GNU GPL&nbsp;License). See&nbsp;also the&nbsp;<a name="changelog" href="http://wiki.dbpedia.org/Changelog" class="" title="Change Log">change log</a> for&nbsp;recent developments.<br>
This page is&nbsp;the entry point to&nbsp;the developer documentation of&nbsp;the DBpedia framework. For&nbsp;historic reasons, the&nbsp;documentation of&nbsp;the old, superseded PHP-based DBpedia extraction framework is&nbsp;still available <a href="http://wiki.dbpedia.org/PHPframework" target="_blank" title="" class="outerlink">here</a>.</p><br><a name="p51271-2"></a><p class="auto" id="p51271-2">
<!--notypo--></p><fieldset><legend><strong> Contents   </strong></legend><div class="toc1"><a href="http://wiki.dbpedia.org/Documentation#h25-2" travel="h25-2">1.  Getting started </a></div><div class="toc1"><a href="http://wiki.dbpedia.org/Documentation#h25-3" travel="h25-3">2.  Overview </a></div><div class="toc1"><a href="http://wiki.dbpedia.org/Documentation#h25-4" travel="h25-4">3.  Core Module </a></div><div class="toc1"><a href="http://wiki.dbpedia.org/Documentation#h25-5" travel="h25-5">4.  Dump extraction Module </a></div><div class="toc2"><a href="http://wiki.dbpedia.org/Documentation#h25-6" travel="h25-6">4.1.  Configuration </a></div><div class="toc2"><a href="http://wiki.dbpedia.org/Documentation#h25-7" travel="h25-7">4.2.  Running the&nbsp;dump extraction </a></div><div class="toc2"><a href="http://wiki.dbpedia.org/Documentation#h25-8" travel="h25-8">4.3.  Running Abstract Extraction </a></div><div class="toc1"><a href="http://wiki.dbpedia.org/Documentation#h25-9" travel="h25-9">5.  Step by&nbsp;Step Guide </a></div><div class="toc1"><a href="http://wiki.dbpedia.org/Documentation#h25-10" travel="h25-10">6.  Server Module </a></div><div class="toc2"><a href="http://wiki.dbpedia.org/Documentation#h25-11" travel="h25-11">6.1.  Configuration </a></div><div class="toc2"><a href="http://wiki.dbpedia.org/Documentation#h25-12" travel="h25-12">6.2.  Running the&nbsp;extraction server </a></div></fieldset><!--/notypo--><p></p><a name="h25-2"></a><h2>1.  Getting started </h2><a name="p51271-3"></a><p class="auto" id="p51271-3">
Before you&nbsp;can start developing you&nbsp;need to&nbsp;take care of&nbsp;some prerequisites:</p><ul><li> <strong>DBpedia Extraction Framework</strong> Get&nbsp;the most recent revision from the&nbsp;<a href="https://github.com/dbpedia/extraction-framework" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">Github repository</a>.
<ul><li> <tt>git clone git://github.com/dbpedia/extraction-framework.git (read only)</tt>
</li></ul></li><li> <strong>Java Development Kit</strong> The&nbsp;DBpedia extraction framework uses Java. Get&nbsp;the most recent JDK&nbsp;from <a href="http://java.sun.com/" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">http://java.sun.com/</a>. DBpedia requires at&nbsp;least Java 7 (v1.7.0). To&nbsp;compile and&nbsp;run it&nbsp;with an&nbsp;earlier version, delete or&nbsp;blank the&nbsp;following two&nbsp;files. (The launchers <em>purge-download</em> and&nbsp;<em>purge-extract</em> in&nbsp;the <em>dump</em> module won't work, but&nbsp;they are&nbsp;not vitally necessary.)
<ul><li> core/src/main/scala/org/dbpedia/extraction/util/Rich&nbsp;Path.scala
</li><li> dump/src/main/scala/org/dbpedia/extraction/dump/clean/Clean.scala
</li></ul></li><li> <strong>Maven</strong> is&nbsp;used for&nbsp;project management and&nbsp;build automation. Get&nbsp;it&nbsp;from: <a href="http://maven.apache.org/" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">http://maven.apache.org/</a>. Both Maven 2 and&nbsp;3 should work.</li></ul>
 <br><a name="p51271-4"></a><p class="auto" id="p51271-4">
This is&nbsp;enough to&nbsp;compile and&nbsp;run the&nbsp;DBpedia extraction framework. The&nbsp;required input files, the&nbsp;wikimedia dumps, will be&nbsp;downloaded by&nbsp;extractor code if&nbsp;configured to&nbsp;do so&nbsp;(see below).</p><br><a name="p51271-5"></a><p class="auto" id="p51271-5">
If&nbsp;you'd like to&nbsp;use a&nbsp;IDE for&nbsp;coding there are&nbsp;a&nbsp;number of&nbsp;options:</p><ul><li> <a href="http://www.jetbrains.com/idea/" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">IntelliJ IDEA</a> Currently the&nbsp;most stable IDE&nbsp;for developing with Scala. To&nbsp;get the&nbsp;most recent Scala Plugin get&nbsp;the current <a href="http://confluence.jetbrains.net/display/IDEADEV/EAP" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">early access version</a> and&nbsp;install the&nbsp;Scala plugin from the&nbsp;official repository. Please follow the&nbsp;<a name="documentation.intellij" href="http://wiki.dbpedia.org/Documentation/IntelliJ" class="" title="Documentation / Intelli J">DBpedia &amp; IntelliJ Quick Start Guide</a>
</li><li> <a href="http://www.eclipse.org/" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">Eclipse</a>: Please follow the&nbsp;<a name="documentation.eclipse" href="http://wiki.dbpedia.org/Documentation/Eclipse" class="" title="Documentation / Eclipse">DBpedia &amp; Eclipse Quick Start Guide</a>.
</li><li> <a href="http://netbeans.org/" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">Netbeans</a> also offers a&nbsp;Scala plugin.</li></ul>
<a name="h25-3"></a><h2>2.  Overview </h2><a name="p51271-6"></a><p class="auto" id="p51271-6">
The&nbsp;DBpedia extraction framework is&nbsp;structured into different modules</p><ul><li> <strong>Core Module</strong>: Contains the&nbsp;core components of&nbsp;the framework.
</li><li> <strong>Dump extraction Module</strong>: Contains the&nbsp;DBpedia dump extraction application.</li></ul>
<br><a name="p51271-7"></a><p class="auto" id="p51271-7">
The&nbsp;Live, Wiktionary and&nbsp;Server modules are&nbsp;not necessary for&nbsp;running the&nbsp;extraction, and&nbsp;can be&nbsp;disabled from the&nbsp;pom.xml for&nbsp;that use&nbsp;case.</p><a name="h25-4"></a><h2>3.  Core Module </h2><a name="p51271-8"></a><p class="auto" id="p51271-8">
<img src="./wiki.dbpedia.org   Documentation_files/DataFlow.png" alt="http://www4.wiwiss.fu-berlin.de/dbpedia/wiki/DataFlow.png" title="http://www4.wiwiss.fu-berlin.de/dbpedia/wiki/DataFlow.png"></p><br><a name="p51271-9"></a><p class="auto" id="p51271-9">
<strong>Components</strong></p><ul><li> <a name="developerdocumentation.source" href="http://wiki.dbpedia.org/DeveloperDocumentation/Source" class="" title="Developer Documentation / Source">Source</a>: The&nbsp;Source package provides an&nbsp;abstraction over a&nbsp;source of&nbsp;Media&nbsp;Wiki pages.
</li><li> <a name="developerdocumentation.wikiparser" href="http://wiki.dbpedia.org/DeveloperDocumentation/WikiParser" class="" title="Developer Documentation / Wiki Parser">WikiParser</a>: The&nbsp;Wiki&nbsp;Parser package specifies a&nbsp;parser, which transforms an&nbsp;Media&nbsp;Wiki page source into an&nbsp;Abstract Syntax Tree (AST).
</li><li> <a name="developerdocumentation.extractor" href="http://wiki.dbpedia.org/DeveloperDocumentation/Extractor" class="" title="Developer Documentation / Extractor">Extractor</a>: An&nbsp;extractor is&nbsp;a mapping from a&nbsp;page node to&nbsp;a graph of&nbsp;statements about it.
</li><li> <a name="developerdocumentation.destination" href="http://wiki.dbpedia.org/DeveloperDocumentation/Destination" class="" title="Developer Documentation / Destination">Destination</a>: The&nbsp;Destination package provides an&nbsp;abstraction over a&nbsp;destination of&nbsp;RDF statements.</li></ul><a name="p51271-10"></a><p class="auto" id="p51271-10">
In&nbsp;addition to&nbsp;the core components, a&nbsp;number of&nbsp;utility packages offers essential functionality to&nbsp;be used by&nbsp;the extraction code:</p><ul><li> <strong>Ontology</strong> Classes used to&nbsp;represent an&nbsp;ontology. Methods for&nbsp;both, reading and&nbsp;writing ontologies are&nbsp;provided. All&nbsp;classes are&nbsp;located in&nbsp;the namespace <a href="http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/org/dbpedia/extraction/ontology/package.html" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">org.dbpedia.extraction.ontology</a>
</li><li> <strong>DataParser</strong> Parsers to&nbsp;extract data from nodes in&nbsp;the abstract syntax tree. All&nbsp;classes are&nbsp;located in&nbsp;the namespace <a href="http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/org/dbpedia/extraction/dataparser/package.html" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">org.dbpedia.extraction.dataparser</a>
</li><li> <strong>Util</strong> Various utility classes. All&nbsp;classes are&nbsp;located in&nbsp;the namespace <a href="http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/org/dbpedia/extraction/util/package.html" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">org.dbpedia.extraction.util</a></li></ul><a name="p51271-11"></a><p class="auto" id="p51271-11">
For&nbsp;details about a&nbsp;package follow the&nbsp;links.<br>
You&nbsp;can find the&nbsp;complete scaladoc <a href="http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/index.html" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">here</a></p><a name="h25-5"></a><h2>4.  Dump extraction Module </h2>
<br>
<div class="indent">More recent configuration options can&nbsp;be&nbsp;found here: <a href="https://github.com/dbpedia/extraction-framework/wiki/Extraction-Instructions" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">https://github.com/dbpedia/extraction-framework/wiki/Extraction-Instructions</a>.<br>
When the&nbsp;above link is&nbsp;100% complete we&nbsp;will remove this section.</div>
<br><a name="p51271-12"></a><p class="auto" id="p51271-12">
The&nbsp;framework is&nbsp;under a&nbsp;lot of&nbsp;refactoring and&nbsp;the following sections are&nbsp;not 100% correct. For&nbsp;now you&nbsp;should use&nbsp;the 'dump' branch for&nbsp;bump-based extraction.</p><div class="indent">$git clone git://github.com/dbpedia/extraction-framework.git<br>
$cd extraction-framework<br>
$mvn clean install<br>
$cd dump<br>
$../run download config=download.properties.file<br>
$../run extraction extraction.properties.file</div><a name="p51271-13"></a><p class="auto" id="p51271-13">
The&nbsp;extraction and&nbsp;download property files contain many documentation comments and&nbsp;can be&nbsp;easily adapted to&nbsp;your needs</p><a name="h25-6"></a><h3>4.1.  Configuration </h3><a name="p51271-14"></a><p class="auto" id="p51271-14">
All&nbsp;configuration is&nbsp;read from a&nbsp;Java properties file named dump/config.properties. After a&nbsp;fresh checkout you&nbsp;will need to&nbsp;copy it&nbsp;from the&nbsp;.default and&nbsp;modify according your needs (e.g. like removing unwanted languages to&nbsp;be extracted).</p><br><a name="p51271-15"></a><p class="auto" id="p51271-15">
 The&nbsp;following properties are&nbsp;available:</p><ul><li> <strong>dumpDir</strong> The&nbsp;directory where the&nbsp;dumps are&nbsp;located. The&nbsp;DEF expects to&nbsp;see subdirs of&nbsp;the type «enwiki/[date]" inside
</li><li> <strong>updateDumps</strong> If&nbsp;true, the&nbsp;extraction framework will download every dump which is&nbsp;either missing or&nbsp;not up-to-date. If&nbsp;you want to&nbsp;use your own&nbsp;dumps or&nbsp;don't want the&nbsp;framework to&nbsp;update the&nbsp;dumps, set&nbsp;it&nbsp;to false and&nbsp;be&nbsp;sure that dumps are&nbsp;available in&nbsp;dumpDir/&lt;lang&gt;/&lt;date&gt;/&lt;lang&gt;wiki-&lt;date&gt;-pages-articles.xml (uncompressed).
</li><li> <strong>outputDir</strong> The&nbsp;output directory.
</li><li> <strong>languages</strong> The&nbsp;languages of&nbsp;the Wikipedia dumps to&nbsp;be extracted.
</li><li> <strong>extractors</strong> The&nbsp;extractor classes to&nbsp;be used for&nbsp;the extraction. See&nbsp;<a href="http://wiki.dbpedia.org/DeveloperDocumentation/Extractor" class="" title="Developer Documentation / Extractor">Available Extractors</a>. Language specific extractors can&nbsp;be&nbsp;configured using a&nbsp;property of&nbsp;the format <strong>extractors.{wikiCode}</strong> e.g. extractors.en</li></ul>
<a name="h25-7"></a><h3>4.2.  Running the&nbsp;dump extraction </h3><a name="p51271-16"></a><p class="auto" id="p51271-16">
Before you&nbsp;can start the&nbsp;extraction you&nbsp;need to&nbsp;install the&nbsp;framework into your maven repository by&nbsp;running <tt>mvn install</tt> from the&nbsp;<tt>extraction</tt> directory.<br>
The&nbsp;dump extraction is&nbsp;started by&nbsp;running <tt>mvn scala:run</tt> from the&nbsp;directory <tt>extraction/dump</tt>.</p><a name="h25-8"></a><h3>4.3.  Running Abstract Extraction </h3>
<br><a name="p51271-17"></a><p class="auto" id="p51271-17">
Abstracts are&nbsp;not generated by&nbsp;the Simple&nbsp;Wiki&nbsp;Parser, they are&nbsp;produced by&nbsp;a local wikipedia clone using a&nbsp;modified mediawiki installation. <br>
In&nbsp;order to&nbsp;generate clean abstracts from Wikipedia articles one&nbsp;needs to&nbsp;render wiki templates as&nbsp;they would be&nbsp;rendered in&nbsp;the original Wikipedia instance. So&nbsp;in order for&nbsp;the DBpedia Abstract&nbsp;Extractor to&nbsp;work, a&nbsp;running Media&nbsp;Wiki instance with Wikipedia data in&nbsp;a database is&nbsp;necessary.</p><br><a name="p51271-18"></a><p class="auto" id="p51271-18">
See:<br>
<a href="http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/d580c99b5bbc/core/src/main/scala/org/dbpedia/extraction/mappings/AbstractExtractor.scala#l66" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/d580c99b5bbc/core/src/main/scala/org/dbpedia/extraction/mappings/AbstractExtractor.scala#l66</a></p><br><a name="p51271-19"></a><p class="auto" id="p51271-19">
<a href="http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/file/efc0afb0faa3/abstractExtraction/README.txt" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/file/efc0afb0faa3/abstractExtraction/README.txt</a></p><a name="h25-9"></a><h2>5.  Step by&nbsp;Step Guide </h2>
<br><a name="p51271-20"></a><p class="auto" id="p51271-20">
Extraction <a name="extractiononubuntu" href="http://wiki.dbpedia.org/ExtractionOnUbuntu" class="" title="Extraction On Ubuntu">on Ubuntu</a>.</p><br><a name="p51271-21"></a><p class="auto" id="p51271-21">
<strong>Internationalization</strong><br>
If&nbsp;you leave the&nbsp;<strong>updateDumps</strong> setting to&nbsp;false you&nbsp;could download the&nbsp;dump you&nbsp;are interested with from <a href="http://dumps.wikimedia.org/backup-index.html" target="_blank" title="Outgoing link (in new window)" class="outerlink"><img src="./wiki.dbpedia.org   Documentation_files/world_link.png" alt="" class="contexticon">http://dumps.wikimedia.org/backup-index.html</a>, pick the&nbsp;latest complete one&nbsp;from &lt;lang&gt;wiki (e.g. itwiki) and&nbsp;choose the&nbsp;pages-articles.xml.bz2 one&nbsp;(e.g. itwiki-20120226-pages-articles.xml.bz2), the&nbsp;input file must be&nbsp;placed in&nbsp;dumpDir/&lt;lang&gt;/&lt;date&gt; (e.g. /srv/dbpedia/dumps/it/201220226/itwiki-20120226-pages-articles.xml.bz2 if&nbsp;dumpDir is&nbsp;/srv/dbpedia/dumps).</p><br>
<a name="h25-10"></a><h2>6.  Server Module </h2><a name="p51271-22"></a><p class="auto" id="p51271-22">
This module is&nbsp;intended for&nbsp;testing the&nbsp;framework.</p><a name="h25-11"></a><h3>6.1.  Configuration </h3><a name="p51271-23"></a><p class="auto" id="p51271-23">
There are&nbsp;two Scala classes that configure the&nbsp;parameters of&nbsp;the server:</p><ul><li> In&nbsp;<tt>org.dbpedia.extraction.server.Configuration</tt>, you&nbsp;can configure the&nbsp;possible languages and&nbsp;URL to&nbsp;the mappings wiki API.
</li><li> In&nbsp;<tt>org.dbpedia.extraction.server.ExtractionManager</tt> in&nbsp;the function <tt>loadExtractor</tt>, you&nbsp;can configure the&nbsp;extractors that should be&nbsp;used by&nbsp;the extraction server. See&nbsp;<a href="http://wiki.dbpedia.org/DeveloperDocumentation/Extractor" class="" title="Developer Documentation / Extractor">Available Extractors</a>.</li></ul>
<a name="h25-12"></a><h3>6.2.  Running the&nbsp;extraction server </h3><a name="p51271-24"></a><p class="auto" id="p51271-24">
Before you&nbsp;can start the&nbsp;server you&nbsp;need to&nbsp;install the&nbsp;framework into your maven repository by&nbsp;running <tt>mvn install</tt> from the&nbsp;<tt>extraction</tt> directory.<br>
The&nbsp;extraction server is&nbsp;started by&nbsp;running <tt>mvn scala:run</tt> from the&nbsp;directory <tt>extraction/server</tt>. The&nbsp;standard port is&nbsp;9999.<br>
A&nbsp;browser window should open in&nbsp;which you&nbsp;can specify the&nbsp;language and&nbsp;the URI&nbsp;that you&nbsp;would like to&nbsp;extract.</p>   <script language="JavaScript" type="text/javascript">
   var dbclick = "page";
  </script>
 <br style="clear:both">&nbsp;
</div>
    <div class="filesheader">
    There are no files on this page.    
    [<a href="http://wiki.dbpedia.org/Documentation?show_files=1#files">Display files/form</a>]

    </div>
    
    <div class="commentsheader">
    There is no comment on this page.    
    [<a href="http://wiki.dbpedia.org/Documentation?show_comments=1#comments">Display comments/form</a>]

    </div>
    
				<div id="sitesuffix">
			<div id="siteinfo">
				<h2 class="onlyAural">Information</h2>
				<p>
															Last Modification: <a href="http://wiki.dbpedia.org/Documentation/revisions" title="Click to view recent page revisions" id="page_diff"><span class="backendbutton"></span><img class="contexticon" src="./wiki.dbpedia.org   Documentation_files/page_diff.png" alt="">2013-03-29 15:13:24</a> by Ahmed&nbsp;Ktob
				</p>
							</div>
					</div>
		
		</div>

		<div id="navigation">
			<div class="sitemenu">
				<div id="mainmenu"><ol><li><a href="http://wiki.dbpedia.org/About">About / News</a></li><li><a href="http://wiki.dbpedia.org/Applications">Applications</a></li><li><a href="http://wiki.dbpedia.org/UseCases">Use Cases</a></li><li><a href="http://wiki.dbpedia.org/Datasets">Datasets</a></li><li><a href="http://wiki.dbpedia.org/OnlineAccess">Online Access</a></li><li><a href="http://wiki.dbpedia.org/DBpediaLive">DBpedia Live</a></li><li><a href="http://wiki.dbpedia.org/Downloads">Downloads</a></li><!-- <li><a href="http://wiki.dbpedia.org/ChangeLog">ChangeLog</a></li> --><li><a href="http://wiki.dbpedia.org/Interlinking">Interlinking</a></li><li><a href="http://wiki.dbpedia.org/Development">Development</a></li><!-- <li><a href="http://wiki.dbpedia.org/Documentation">Framework</a></li> --><li><a href="http://wiki.dbpedia.org/Support">Support</a></li><li><a href="http://wiki.dbpedia.org/Publications">Publications</a></li><!-- <li><a href="http://blog.dbpedia.org">Blog</a></li> --><li><a href="http://wiki.dbpedia.org/Team">Credits</a></li><li><a href="http://wiki.dbpedia.org/Imprint">Contact / Imprint</a></li></ol></div>
			</div>
			<!-- div id="userinfo">
							</div -->
					</div>

		<hr>

		<div id="footer">
			<ul>
				<!-- li><a href="http://uni-leipzig.de/" id="unibutton"><span>University</span></a></li -->
				<!-- li><a href="http://www.informatik.uni-leipzig.de/" id="ifibutton"><span>Department of Computer Science</span></a></li -->
								<!-- li><a href="http://wiki.dbpedia.org/de/Impressum">Impressum</a></li -->
				<li id="system_logout"><a href="http://wiki.dbpedia.org/Login">Login</a></li>
			</ul>
		</div>
	</div>
	</div>
	</div>

</div>

</body></html>`