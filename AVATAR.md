### About
AVATAR provides entity summarization and its verbalization.
### Example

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
  <groupId>org.aksw</groupId>
  <artifactId>AVATAR</artifactId>
  <version>0.0.1-SNAPSHOT</version>
</dependency>
```
#### Using Maven Release
<span>1</span>. Add AKSW Maven repository to your pom.xml
```xml
<repository>
  <id>maven.aksw.internal</id>
  <name>University Leipzig, AKSW Maven2 Repository</name>
  <url>http://maven.aksw.org/archiva/repository/internal</url>
</repository>
```
 <span>2</span>. Add dependency to your pom.xml
```xml
<dependency>
  <groupId>org.aksw</groupId>
  <artifactId>AVATAR</artifactId>
  <version>0.0.1-SNAPSHOT</version>
</dependency>
```
### Usage
``` java
//create the triple we want to convert by using JENA API
Triple t = Triple.create(
			 NodeFactory.createURI("http://dbpedia.org/resource/Albert_Einstein"),
			 NodeFactory.createURI("http://dbpedia.org/ontology/birthPlace"),
			 NodeFactory.createURI("http://dbpedia.org/resource/Ulm"));

//set up the SPARQL endpoint, in our case it's DBpedia
SparqlEndpoint endpoint = SparqlEndpoint.getEndpointDBpedia();

//create the triple converter
Verbalizer verbalizer = new Verbalizer(endpoint);

//define the class of the entity
NamedClass cls = new NamedClass("http://dbpedia.org/ontology/Scientist");

//define the entity to summarize
Individual ind = new Individual("http://dbpedia.org/resource/Albert_Einstein");

//compute summarization of the entity and verbalize it
String summary = verbalizer.summarize(ind);
```