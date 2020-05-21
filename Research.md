# Research

Currently the research consists of any jargon or subjects that I wasn't familiar with when starting the project. Further research question will go into the actual developement of the product in question. Probably about the end-user as well as researching certain assumptions I make during brainstorming/developement.

## Structured vocabulary

Structured vocabulary or sometimes also called controlled vocabularies are a collection of different terms organised according to methodology that can specify the relationship between different concepts to help the access to that information.
They are a great way to describe, organize and provide acces to information.

## Linked Data

Linked Data is a term that refers to the best practices when publishing structured data on the internet.
The principles as well as the information I used can be found on the W3 page for [Linked Data](https://www.w3.org/wiki/LinkedData)

## URI

Another defining characteristic of Linked Data is that all entities are represented by a URI, a Uniform Resource Identifier. This means the same entity can be used by different people for different purposes -but as long as they have the same URI, they will mean the same thing.

## Knowledge graphs

A knowledge graph is knowledge organized in a way that a machine can read, understand and get information from. It's about entities, nodes, attributes and relationships between those.
A collection of descriptions of entities in a formal structure where both the machine and people can process them in an efficient matter.

## Turtle

Turtle is a textual syntax for RDF (which I will mention next).
This will provide a way for a RDF graph to be writtin in a natural text for with abbreviations and patterns.
These .ttl-files will also be the format I will be using for my project.
Wallscope was nice enough to deliver their RDF/XML in Turtle wince it was more readable and had more of the 'mess' removed.

## RDF

RDF stands for Resource Description Framework, and it is a standard for representation and interchange of data.
Its defining characteristic is that it represents data as statements composed of three parts, subject, predicate and object.
These are also called a triple.
You declare a subject which is connected to an object through a predicate.
In the Turtle format this will be:
`dbr:Bob_Marley foaf:knows dbr:Lee_Scratch_Perry .`
Bob Marley is connected to Lee Scratch Perry through a predicate; knows.

## OWL

OWL is a Semantic Web Language. OWL is W3C's Web Ontology Language designed to represent rich and complex knowledge about thing and the relationship between those things.
OWL is part of the W3C Semantic Web technology stack which also includes RDF which I also explained in the section above and SPARQL which is being used by Wallscope as well.
More information can be found on the [W3.org page for Web Ontology Language](https://www.w3.org/2001/sw/wiki/OWL)
