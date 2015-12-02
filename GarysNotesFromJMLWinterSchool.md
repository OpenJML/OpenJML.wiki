# Notes from the JML Winter School, at UCF, Orlando Feb. 23-24 2008

These notes were originally taken by Gary T. Leavens during the [JML Winter School](JML%20Winter%20School) that was held at the Harris Center on the [University of Central Florida's](http://www.ucf.edu/) Orlando campus February 23-24, 2008. The Winter School was taught by [Patrice Chalin](http://www.cs.concordia.ca/~chalin/) and Perry James who have pioneered the JML4 work and who also made up the exercises. [Gary T. Leavens](http://www.eecs.ucf.edu/~leavens/) was the host of the Winter school and organized it. Funding was provided by the US National Science Foundation under a Computing Research Infrastructure (CRI) grant jointly to several institutions, including CNS 08-08913 at the University of Central Florida). We also thank the [School of Electrical Engineering and Computer Science at UCF](http://www.eecs.ucf.edu/) for providing the facilities for the Winter School. 

You can see [Perry James's photos from the JML Winter School](http://picasaweb.google.com/perry.dsrg/JMLWinterSchoolPhotos?authkey=OI2m1I4hu5s) for some of the atmosphere of the Winter School. A smaller group of photos selected from this set, plus a few taken by Gary, appear on the page of [Pictures of JML Developers](http://jmlspecs.org/pictures.shtml). 

## Goal of the JML4 Effort

The goal is one "front end" for all JML tools. 

## Architecture

For an overview of the architecture, see the following paper. 

  * P. Chalin, P. R. James, and G. Karabotsos, “[An Integrated Verification Environment for JML: Architecture and Early Results](http://eecs.ucf.edu/~leavens/SAVCBS/2007/papers/Chalin-James-Karabotsos.pdf)”. Proceedings of the Sixth International Workshop on Specification and Verification of Component-Based Systems (SAVCBS), Cavtat, Croatia, Sept. 3-4, 2007. 

What worked well in JML2 effort was the building on an existing Java compiler maintained by others. 

JML4 is not a plug-in. It's just a compiler. We'll make only changes to the core of the Java Development Tools compiler, JDT. JML4 is replacement for the JDT plugin + additional UI plugin. 

## Coding Conventions

They don't duplicate code, but they put "tags" in the org.eclipse.jdt packages. The new code lives in org.jmlspecs.eclipse packages. 

A very important principle is to make minimal changes to the source code from Eclipse, to allow for convenient and easy merging from the Eclipse project when it makes updates. Thus, for example, programmers can't change the committed format, because that will cause trouble with merging, which depends on differences. So it's best not to change any existing formats. 

## Status

Currently about 1/3 of the JML level 0 and 1 parts are done. 

It might be good to work first on the parsing, and then work on the the RAC later. (However, when we did exercises in class, we added RAC features as we went along.) 

## Launching JML4 as an Eclipse Application

To launch JML4, in the Java perspective, select the org.jmlspecs.eclipse.jdt.ui project and right click (or use the Run menu) to get "Run as Eclipse Application". What you then see running is your JML4 application, which can be used for testing of the result of your work. You can exit from this using the File menu's exit part. 

## Exercises

There is a page of exercises for learning JML4 that corresponds to the exercises we did at the Winter School. Most of the rest of these notes are about what Perry and Patrice told us about how to do exercise 1. 

Exercise 1 was about adding invariants for while loops. 

### Tests

We first added a test case, by copying one of the tests in org.jmlspecs.eclipse.jdt.core.tests.dbc, and putting in a test case for the new syntax (loop_invariant) we're adding. 

The test cases are in strings that get compiled. We copied an existing test file to start with. 

### Grammar Files

Editing the grammar file (java.g in org.eclipse.jdt.core). The differences/additions in the modified grammar are all to be contained in lines like: &lt;pre&gt;   
\-- &lt;jml-start id="jml.feature-name" /&gt;   
\-- &lt;jml-end id="jml.feature-name" /&gt;   
&lt;/pre&gt;

In the grammar, each production is followed by 1 or 2 additional lines. There is a semantic action line and a line that gives the readable name for a nonterminal. The semantic actions are required in productions that use ::= and look like 

&lt;pre&gt;   
/.$putCase consume[Something](); $break ./   
&lt;/pre&gt;

The call to consume[Something]() does the associated semantic action. The second line looks like 

&lt;pre&gt;   
/:$readableName Something:/   
&lt;/pre&gt;

The "$readableName" gives a readable name for error messages, so should be a user-understandable name.   
In the grammar, use -&gt; for productions with no semantic actions; when there is no semantic action, you also don't use a $putCase line. Use ::= for productions with semantic actions, which must have a $putCase line. 

You can have multiple rules with the same left hand side or you can use "|" for alternatives. 

Use ExitJmlClause (a nonterminal) in the production just before the ";" that ends a clause. This shifts the scanner out of JML clause mode. 

Keywords are added to the java.g grammar file in the $Terminals section. 

It's convenient to use a working set in Eclipse to keep track of what's going on. 

### The Parser.java file

There are several stacks maintained by the parser. The main kinds deal with identifiers, expressions, and ASTs. There's also an intStack for token positions. 

The identifier stacks store particular names and keywords. 

The identifier stack has 3 parts: itself, the position, and length; these are 3 separate arrays. This is used for lexemes, which are only needed if there are synonyms for a keyword, and you're storing the lexeme in the tree. To grab the lexeme you have to get the information (arrays of chars) from the identifierStack then the position. The right shift by 32 bits of the sourceStart gets the chars from the start of the file to the start of the lexeme. Using the endStatementPosition gets you the position of the semicolon. The scanner keeps track of whether a keyword has a _redundantly suffix in a boolean. 

There are separate stacks for expressions and ASTs. An AST for an expression will be on the expression stack, but not in the AST stack. The clause as a whole gets pushed into the AST stack. 

Terminal symbol names are by convention enclosed in single quotes, like 'InformalDescription'. 

### The Scanner.java file

You add keywords by changing the static initializer for the Map JML_KEYWORD_TO_TOKEN_ID_MAP. 

### Abstract Syntax Trees

The abstract syntax trees are done with classes in org.jmlspecs.jml4.ast. The AST for JML annotated while loops in our exercise were added as a subtype of the existing WhileStatement AST. These need to have a constructor, an analyzeCode method, a resolve method and other methods for doing things like generating runtime assertion checking code. The resolve() method is an override, and is used in an early phase of the compiler for name resolution (to get fully-qualified names). The analyzeCode() method does static analysis (e.g., definite assignment). For clauses with JML assertions, there will be no resulting FlowInfo returned, since they have no side effects. The analyzeCode method will check things like use before def and unused variables, so it must be called, even for clauses, although its result isn't used. 

For generating code make a new hook (like checkLoopInvariant()). You can call the expression's generateCheck method (with null for the method name if it's not easy to get at). For our example it was 

&lt;pre&gt;   
invariant.generateCheck(currentScope, null, codeStream);   
&lt;/pre&gt;

The codeStream contains the byte codes. 

The JmlLoopInvariant AST has a generateCheck method in this example, which calls &lt;pre&gt;   
generateEvaluateAndThrowIfFalse(currentScope, codeStream);   
&lt;/pre&gt;

The supertype of JmlWhileStatement, the WhileStatement, had calls to the hook method checkLoopInvariant, inserted at appropriate places. 

### Testing code

Tests are written using this.runConformTest, which takes 2 arguments: a String array and a String. The String array has a "file name" and the second element is the code of that file (as a big String). The second String is the expected result. These tests are JUnit tests and are run as such. 
