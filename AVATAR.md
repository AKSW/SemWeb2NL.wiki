### About
AVATAR provides entity summarization and its verbalization.
### Example

Supposed we want to summarize the information about [Albert Einstein](https://en.wikipedia.org/wiki/Albert_Einstein), a famous theoretical physicist, and use [DBpedia](http://dbpedia.org/resource/Albert_Einstein) as knowledge base. The summarization would be as follows

> Albert Einstein is a scientist. His death date is April 16, 1955. This scientists' birth places are Ulm, Baden - Württemberg, German Empire and Kingdom of Württemberg. His birth date is March 12, 1879. His field is Physics.

### Installation
#### From Source
To install AVATAR you need to download it via [Git](http://en.wikipedia.org/wiki/Git_(software)) and install it via [Maven](http://maven.apache.org/).
```bash
git clone https://github.com/AKSW/SemWeb2NL.git
cd SemWeb2NL
mvn clean install
```
Afterwards you have to add the dependency to your pom.xml
```xml
<dependency>
  <groupId>org.aksw.semweb2nl</groupId>
  <artifactId>AVATAR</artifactId>
  <version>0.1-SNAPSHOT</version>
</dependency>
```
#### Using Maven Release
<span>1</span>. Add AKSW Maven repository to your pom.xml
```xml
<repository>
  <id>maven.aksw.snapshot</id>
  <name>University Leipzig, AKSW Maven2 Repository</name>
  <url>http://maven.aksw.org/archiva/repository/snapshots</url>
</repository>

<repository>
  <id>maven.aksw.internal</id>
  <name>University Leipzig, AKSW Maven2 Internal Repository</name>
  <url>http://maven.aksw.org/archiva/repository/internal</url>
</repository>
```
 <span>2</span>. Add dependency to your pom.xml
```xml
<dependency>
  <groupId>org.aksw.semweb2nl</groupId>
  <artifactId>AVATAR</artifactId>
  <version>0.1-SNAPSHOT</version>
</dependency>
```
### Usage
``` java
//set up the SPARQL endpoint, in our case it's DBpedia
SparqlEndpoint endpoint = SparqlEndpoint.getEndpointDBpedia();

//create the verbalizer used to generate the textual summarization
Verbalizer verbalizer = new Verbalizer(endpoint);

//define the entity to summarize
Individual ind = new Individual("http://dbpedia.org/resource/Albert_Einstein");

//compute summarization of the entity and verbalize it
String summary = verbalizer.summarize(ind);
```