## Welcome to the Cascades FBP wiki!

Cascades is language-agnostic [dataflow](http://en.wikipedia.org/wiki/Dataflow_programming) programming framework that implements a number of the [Flow-Based Programming](http://en.wikipedia.org/wiki/Flow-based_programming) (FBP) concepts. Although we consider Cascades to be a general-purpose programming framework we have created it having a, as J. P. Morrison described: a *data factory mental image in mind, where the application is expressed as a series of transforms on data streams - which requires fundamental changes from the old von Neumann thinking in the way programmers build applications*. 

### Features

 * Cascades is cross-platform (can be used on OSX/Linux/Windows, tested also on Raspberry PI and Beagleboard Black) and completely written in [Go](http://golang.org/) programming language. 
 * Uses [ZeroMQ](http://zeromq.org) for connections between the components.
 * The core components are also written in Go, but you are free to choose any programming language of your choice as long as there are bindings for it (currently it supports: C, C++, C#, CL, Delphi, Erlang, F#, Felix, Haskell, Java, Objective-C, PHP, Python, Lua, Ruby, Ada, Basic, Clojure, Go, Haxe, Node.js, ooc, Perl, and Scala)
 * Supports flows defined using NoFlo's [JSON](http://noflojs.org/documentation/json/) format or FBP [DSL](http://noflojs.org/documentation/fbp/) language.

## Similar works

* [JavaFBP](https://github.com/jpaulm/javafbp) - Java Implementation of Flow-Based Programming (FBP)
* [NoFlo.js](http://noflojs.org) - An FBP-like dataflow framework for the Web and non-CPU-intensive applications written in JavaScript
* [NYT Labs Streamtools](https://github.com/nytlabs/streamtools) - A general purpose, graphical tool for dealing with streams of data.
* [IBM's Node-RED](http://nodered.org) - Node-RED is a tool for wiring together hardware devices, APIs and online services in new and interesting ways.
* [Apache Camel](http://camel.apache.org) - *a rule-based routing and mediation engine that provides a Java object-based implementation of the Enterprise Integration Patterns using an API (or declarative Java Domain Specific Language) to configure routing and mediation rules* ([Wikipedia](http://en.wikipedia.org/wiki/Apache_Camel))
