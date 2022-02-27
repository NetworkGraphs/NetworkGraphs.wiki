# List
* GML : https://en.wikipedia.org/wiki/Graph_Modelling_Language
* JSON Graph : 
  * repo : https://github.com/jsongraph/json-graph-specification
  * website : http://jsongraphformat.info/
* DOT Graphviz : https://en.wikipedia.org/wiki/DOT_(graph_description_language)

## List from Gephi Framework
* https://gephi.org/users/supported-graph-formats/

## JSON vs JSON Graph
* Any JSON or xml document can represent a compact form of a graph definition
* JSON files often use references to other nodes in the same document using their keys.
* References often rely on implicit type definition and assumption on where to find the list of referred to items
* a Graph Format is a document that removes all implicit relations assumptions and lists each edge explicitly
* Also in a Graph Format, it's still possible to decide to have attributes that do not represent their own nodes and connect with relationships
* An example is Tagging and Grouping, that could be visualized with either edges or a Box englobing all participants
* Another example is coloring the nodes of the same Type with the same color
* In General, attributes, properties and Tags can have an equal and reversible representation as a graph node

# Decentralized Graph
* A Decentralized graph refers to the construction of a theoretically unique Graph constructed from multiple documents
* The problematic of decentralized graph involves agreements about unique identifications in case the different documents are issued from different entities not necessarily in agreement with each other with regards to nomination standards or unique identification indices

## Related
* W3C Decentralized Identifiers : https://w3c.github.io/did-core/
