# Introduction

to Refactoring Java Contracts 

## Java Contracts

  * Representation of JML using Java code by [Patrice Chalin &amp; Robby](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs/org.jmlspecs.javacontract/trunk/doc/overview.doc)
  * Reuses JML 5 Annotations by [Kristina Taylor](http://archives.cs.iastate.edu/documents/disk0/00/00/05/79/index.html)
  * Inspired by Code Contracts in .net, by Microsoft 

![](/raw-attachment/wiki/RefactorIntroduction/JavaContractExample.png)

## Java Contract Types

  * Method based - java methods used to encode the specification. 
    * Invariants 
    * Model Fields 
  * Statement based - java statement used to encode the specification. 
    * Preconditions 
    * Postconditions 
  * Block Based - java statement followed by a java block. 
    * SpecCase?

## Refactoring Operations

  * Pull Up 
    * Select for Super type to pull up to. 
    * Ensure destination method exists for Statement refactorings 
    * Ensure all code require for the contract is available in destination type 
  * Push Down 
    * Select for Sub type to push down to. 
    * Ensure destination method exists for Statement refactorings 
    * Ensure all code require for the contract is available in destination type 

## Refactoring Plugin

![](/raw-attachment/wiki/RefactorIntroduction/JavaContractView.png)

![](/raw-attachment/wiki/RefactorIntroduction/PullupExampleBefore.png)

![](/raw-attachment/wiki/RefactorIntroduction/PluginStructure.png)
