# The OWL API

[Download the latest release](https://github.com/owlcs/releases) or search for it on [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22net.sourceforge.owlapi%22). Release notes for this version are available [here](ReleaseNotes).

Planning to upgrade to version 5? List of changes that need to be made to migrate from versions 4 [here](Migrate-to-version-5).

Planning to upgrade to version 4? List of changes that need to be made to migrate from versions 3.4 and 3.5 [here](Migrate-from-version-3.4-and-3.5-to-4.0).

Looking for support? Subscribe to [OWLAPI mailing list](mailto:owlapi-developer@lists.sourceforge.net).
Alternatively, raise an issue and mark it as a question here on GitHub on the [Issues](https://github.com/owlcs/owlapi/issues) page. You can also ask questions on StackOverflow and mark them with `owl-api`, and the same can be done on [answers.semanticweb.com](http://answers.semanticweb.com/).

The **OWL API** is a **Java** API for creating, parsing, manipulating and 
serialising **OWL Ontologies**. Version 3.1 and newer ones are designed for [OWL 2](http://www.w3.org/2007/OWL/)

The OWL API is released under a dual license mode: **LGPL** and **Apache**. Both licenses are **Open Source**.

The following components are included:
* An API for OWL 2.
* an in-memory reference implementation for this API.
* RDF/XML, OWL/XML, OWL Functional Syntax, Manchester OWL Syntax, Turtle, KRSS and OBO Flat file parsers and renderers - extended in version 4 to also use the [RIO parsers](http://rdf4j.org/sesame/2.7/docs/users.docbook?view).
* Reasoner interfaces for external reasoners. 

Reasoners known to support these interfaces and relative factory classes:
* FaCT++ (`uk.ac.manchester.cs.factplusplus.owlapiv3.FaCTPlusPlusReasonerFactory`, version 4 support [ready](https://bitbucket.org/dtsarkov/factplusplus/)) FaCT++ 1.6.4 works with OWLAPI 4.
* HermiT (`org.semanticweb.HermiT.ReasonerFactory`, version 4.3.1 support [here](http://search.maven.org/#artifactdetails%7Cnet.sourceforge.owlapi%7Corg.semanticweb.hermit%7C1.3.8.431%7Cbundle), version 5.1.0 support [here](http://search.maven.org/#artifactdetails%7Cnet.sourceforge.owlapi%7Corg.semanticweb.hermit%7C1.3.8.510%7Cbundle)) This is a fork whose purpose is to allow compatibility with 4.3.1 and 5.1.0.
* Pellet (`com.clarkparsia.pellet.owlapiv3.PelletReasonerFactory`, version 4 support [available](https://github.com/ignazio1977/pellet/blob/releases/pellet-2.4.0-ignazio1977-dist.zip)) This is a fork of Pellet whose express purpose is to provide compatibility with OWLAPI 4.0.2. See [Openllet](https://github.com/Galigator/openllet) for an OWLAPI 5 compliant version.
* JFact (`uk.ac.manchester.cs.jfact.JFactFactory`, version 4 support [ready](https://github.com/owlcs/jfact/tree/version4)) Download version 4.0.4 from Maven Central. Version 5 support [ready](https://github.com/owlcs/jfact/tree/version5) Download version 5.0.1 from Maven Central.
* Chainsaw (to be built manually)
* TrOWL (`eu.trowl.owlapi3.rel.reasoner.dl.RELReasonerFactory`, version 4 support plans unknown)
* MORe (`org.semanticweb.more.MOReRLrewReasonerFactory`, version 4 support plans unknown)
* ELK (`org.semanticweb.elk.owlapi.ElkReasonerFactory`, version 4 support [ready](https://github.com/liveontologies/elk-reasoner))
* Snorocket (`au.csiro.snorocket.owlapi.SnorocketReasonerFactory`, version 4 support [ready](https://github.com/aehrc/snorocket)) The latest master is compatible with OWLAPI 4.0.2.

Note that the information on this list is incomplete and might change without notice: most of these reasoners are developed by third parties. Version 4 support might work out of the box for a few of them, because the `OWLReasoner` interface has not changed, but we have not tried all of them. The reasoners marked with *imminent* and *possible* are reasoners for which an OWLAPI 4 version can be built by checking out the linked repositories.

# History

The original version of the OWL API for OWL 1.0 was developed as part of the 
[WonderWeb](http://wonderweb.semanticweb.org) project.

Version 2.0.0 of the OWL API for was  developed as part of the [Co-ODE](http://www.co-ode.org) 
and [TONES](http://www.tonesproject.org) projects.

Version 3.0.0 was developed primarily at the University of Manchester.

More recent versions, starting with 3.3.0, are maintained by Matthew Horridge, currently in Stanford, 
and Ignazio Palmisano, currently an Open Source developer in his spare time, coding under cover of the dark, not the developer the OWL API deserves but the one it needs (No, I'm not BatMan).
Version 4 and 5 have seen also significant contributions by [Peter Ansell](https://github.com/ansell) and [Simon Spero](https://github.com/sesuncedu).
Many contributions and bug fixes have also been provided by the OWL API users community, 
which can be found on the [OWLAPI mailing list](mailto:owlapi-developer@lists.sourceforge.net).

Other contributors include:
* [Clark &amp; Parsia LLC](http://clarkparsia.com) which contributed explanation and modularity code.
* [University of Ulm](http://www.informatik.uni-ulm.de/ki/noppens.html) which contributed KRSS2 syntax parser and renderer. 

# Future directions

Version 4.3.1 and 5.1.0 are the current main version of the OWL API.

If you have a pet peeve or a great idea you'd like to share, please do so :-) fill in an issue or email the list with your proposal.
Or, implement the change you would like to see in the API and issue a pull request.

# Documentation

[All Wiki pages](https://github.com/owlcs/owlapi/wiki/_pages)

# Acknowledgements

The OWL API development is supported by various toolmakers:

## YourKit Profiler

YourKit is kindly supporting Open Source projects with its full-featured Java Profiler,
and free licenses were provided to the OWL API developers.
[YourKit, LLC](http://www.yourkit.com) is the creator of innovative and intelligent tools 
for profiling Java and .NET applications.

## IntelliJ
<div>
<img width="50px" src="http://s18.postimg.org/6gcq0qtih/intellij_idea_logo_400x400.png"/>
</div>

Some of the OWL API developers are proud to use [IntelliJ IDEA](http://www.jetbrains.com/idea)


## Eclipse

... while others are happy with [Eclipse](http://www.eclipse.org).