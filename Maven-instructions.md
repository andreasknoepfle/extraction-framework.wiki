DBpedia is now [available in maven central](http://search.maven.org/#search%7Cga%7C1%7Cdbpedia) and you can include it in your project like this:

    <dependencies>
      ...
      <dependency>
        <groupId>org.dbpedia.extraction</groupId>
        <artifactId>{artifact}</artifactId>
        <version>{version}</version>
      </dependency>
      ...
    </dependencies>

For versions prior to 3.9 you need to include the following repositories

    <repositories>
      ...
      <repository>
      <id>maven.aksw.internal</id>
        <name>University Leipzig, AKSW Maven2 Repository</name>
        <url>http://maven.aksw.org/repository/internal</url>
      </repository>
      <repository>
        <id>maven.aksw.snapshots</id>
        <name>University Leipzig, AKSW Maven2 Repository</name>
        <url>http://maven.aksw.org/repository/snapshots</url>
      </repository>
     ...   
    </repositories>



