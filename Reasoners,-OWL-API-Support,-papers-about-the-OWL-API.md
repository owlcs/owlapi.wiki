# Reasoners

A reasoner is a key component for working with OWL ontologies. 
In fact, virtually all querying of an OWL ontology (and its imports closure) 
should be done using a reasoner. 
This is because knowledge in an ontology might not be explicit 
and a reasoner is required to deduce implicit knowledge so that 
the correct query results are obtained. 

The OWL API includes the `OWLReasoner` interface for accessing OWL reasoners.
In order to access a reasoner via the API a reasoner implementation is needed.
The following reasoners (in alphabetical order) provide implementations of the 
OWL API `OWLReasoner` interface:

* Chainsaw
* FaCT++
* JFact
* HermiT
* Pellet
* RacerPro (via OWLLink)

To use any of these reasoners you must download the appropriate libraries and place them in your classpath.
All of these reasoner implement the `OWLReasoner` interface and provide implementations of the `OWLReasonerFactory` interface for instantiating the appropriate OWLReasoner implementation.

Note that FaCT++ is developed in C++ and released as a binary library - it is interfaced to its Java
adapter through JNI, so to use it you will have to set up your JNI properties as well.


# Support for OWL API

Looking for support? Subscribe to [OWLAPI mailing list](mailto:owlapi-developer@lists.sourceforge.net).
Alternatively, raise an issue and mark it as a question here on GitHub on the (Issues)[https://github.com/owlcs/owlapi/issues] page. You can also ask questions on StackOverflow and mark them with `owl-api`, and the same can be done on (answers.semanticweb.com)[http://answers.semanticweb.com/].

## Issues and feature requests

Please, feel free to create issues here on GitHub or on our [SourceForge site](http://owlapi.sourceforge.net).

Please note that support is provided on a 'best effort' basis - we do our best to help understanding the API and identifying bugs, provide workarounds and fixes, but you will be expected to actively contribute to
resolve the issue. Provide code snippets, stack traces, examples of troublesome ontologies, detailed
explanations of the issues - this is the best way to elicit prompt and useful answers.


# Publications

If you use the OWL API for any work that is published, we would be grateful if you could cite the following publication. 

*Matthew Horridge, Sean Bechhofer* _The OWL API: A Java API for OWL Ontologies_
Semantic Web Journal 2(1), Special Issue on Semantic Web Tools and Systems, pp. 11-21, 2011.
[PDF](http://www.semantic-web-journal.net/sites/default/files/swj107_2.pdf)

## Other publications describing earlier versions of the OWL API.

*Matthew Horridge, Sean Bechhofer* _The OWL API: A Java API for Working with OWL 2 Ontologies_
OWLED 2009, 6th OWL Experienced and Directions Workshop, Chantilly, Virginia, October 2009
[PDF](http://www.webont.org/owled/2009/papers/owled2009_submission_29.pdf)

*Matthew Horridge, Sean Bechhofer, Olaf Noppens* _Igniting the OWL 1.1 Touch Paper: The OWL API_
OWLED 2007, 3rd OWL Experienced and Directions Workshop, Innsbruck, Austria, June 2007
[PDF](http://sunsite.informatik.rwth-aachen.de/Publications/CEUR-WS//Vol-258/paper19.pdf)

*Sean Bechhofer, Phillip Lord, Raphael Volz* _Cooking the Semantic Web with the OWL API_
2nd International Semantic Web Conference, ISWC, Sanibel Island, Florida, October 2003. 
[DBLP](http://dblp.uni-trier.de/db/conf/semweb/iswc2003.html#BechhoferVL03)