Triple2NL allows for converting triples into natural language.

Suppose we have the triple
`<http://dbpedia.org/resource/Albert_Einstein> <http://dbpedia.org/ontology/birthPlace> <http://dbpedia.org/resource/Ulm>`

We can run the code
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
TripleConverter converter = new TripleConverter(endpoint);

//convert the triple into natural language
String text = converter.convertTripleToText(t);
```