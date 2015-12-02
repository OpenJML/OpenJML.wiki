[TOC]

![http://cis.ksu.edu/~chalin/image/JML_ECLIPSE_web_logo.gif](http://cis.ksu.edu/~chalin/image/JML_ECLIPSE_web_logo.gif)

# JML Eclipse

[JmlEclipse] is an [Eclipse](http://www.eclipse.org)-based **Integrated Verification Environment** (**IVE**) for Java 6. It uses the [Java Modeling Language](http://www.jmlspeccs.org) ([JML](http://www.jmlspeccs.org)) as a specification notation and it currently supports: 

  * Runtime Assertion Checking (RAC). 
  * Extended Static Checker (pre-alpha). 
  * Full Static Program Verification (pre-alpha). 
  * Static Verification via Symbolic Execution. 
  * Test case generation, including the graphical representation of complex heap structures. 

The former is achieved by [JML4c](http://www.cs.utep.edu/cheon/download/jml4c/), the [JML4]-based RAC tool by Amritam Sarcar and [Yoonsik Cheon](http://cs.utep.edu/cheon/). The latter two features are offered by [Sireum/Kiasan for Java](http://www.sireum.org/?q=node/21) by [Robby](http://people.cis.ksu.edu/~robby/Home.html) and other members of the SAnToS team at Kansas State University (KSU). 

[JmlEclipse] development is being led by [Patrice Chalin](PatriceChalin) ([DSRG.org](http://www.dsrg.org)), joined by [Robby](http://people.cis.ksu.edu/~robby/Home.html) ([SAnToS](http://santos.cis.ksu.edu/)). For those of you how know a bit about the history of JML tools, [JmlEclipse] is the successor of [JML4] (well, actually, successor of the various JML_n_ projects). It runs under [Eclipse](http://www.eclipse.org) **3.5.2**, reads JML specifications in the [JML2] input syntax and emits classes files with JML embedded in the [JML Intermediate Representation](JIR) ([JIR]) format. For those of you who recall, this is actually a rebirth of the old [SAnToS](http://santos.cis.ksu.edu/) [JmlEclipse] plug-in. The main paper on [JmlEclipse] is: 

  * Patrice Chalin, Robby, P. R. James, J. Lee, and G. Karabotsos, ** “[Towards an Industrial Grade IVE for Java and Next Generation Research Platform for JML](http://goo.gl/2EAKjf)” **, _Int. J. on Software Tools for Technology Transfer_ (STTT), 12(6): 429-446, 2010 ([Preprint](http://people.cis.ksu.edu/~chalin/paper/ChalinEtAl10-STTT-v7j2.pdf) last updated: January, 2010). [Springer page](http://link.springer.com/article/10.1007%2Fs10009-010-0164-8). 

Also see: 

  * [JML4c](http://www.cs.utep.edu/cheon/download/jml4c/): [A New Eclipse-Based JML Compiler Built Using AST Merging](http://www.cs.utep.edu/cheon/techreport/tr10-08.pdf), Amritam Sarcar and Yoonsik Cheon. TR-10-08 March 2010. 
    * Subversion: <http://opuntia.cs.utep.edu/svn/repos/jml4/trunk/>. 
  * [JML Intermediate Representation](JIR) ([JIR]). 
  * [OpenJIR](OpenJir). 

## Using [JmlEclipse]

  * A first official (non-beta) release of [JmlEclipse] is targeted for **TBD** \- until we get more developer resources, we might stay in beta for a while [Chalin - 2010/11]. 
  * Our current release [roadmap](/roadmap): [JmlEclipse] release for ... 
    * Eclipse **3.6**: [alpha](/milestone/JmlEclipse-for-Eclipse3.6-alpha), [beta](/milestone/JmlEclipse-for-Eclipse3.6-beta), [official](/milestone/JmlEclipse-for-Eclipse3.6). 
    * Eclipse **3.7** or **e4**: no plans yet. 
  * [Download and configuration instructions](JmlEclipseDownloadAndConfigurationInstructions). 

## JDT Relevant information

  * Eclipse.org page on [Extending JDT for Java like languages](http://wiki.eclipse.org/Extending_JDT_For_Java_Like_Languages). 
  * [Bug 186342](https://bugs.eclipse.org/bugs/show_bug.cgi?id=186342) \- [compiler][null]Using annotations for null checking. 

## [JmlEclipse] Developer Notes

Note that in some cases a reference is given to a corresponding [JML4] page when the information it contains is still relevant. 

### Process

  * [How to contribute to development of the JmlEclipse JDT core](JML4%20Process%20How%20to%20contribute) (workflow). 

### How to …

  * [Setup](JmlEclipseSetup) Eclipse for [JmlEclipse] and [run tests](JmlEclipseRunTests) to verify installation. 
  * [Build](JML4%20HowTo%20Build%20the%20Parser) the parser. 
  * [Commit](Commit%20Eclipse%20Package%20To%20Our%20SVN) an Eclipse.org "vendor" release. 
  * [Merge](JML4%20HowTo%20Merge%20Vendor%20Release) the changes of a vendor release into the JML4 JDT Core. 
  * Launch [JmlEclipse]: Select menu Run &gt;&gt; Run Configurations ... . In the dialog that opens, under Eclipse Applications, choose "[JmlEclipse] (JML4)", then hit the Run button. 
  * [Export](JmlEclipseHowToExport): [JmlEclipse] as a plug-in and `jml-runtime.jar`. 

### Notes and information

  * [Developer Journal](JmlEclipseDeveloperJournal). 
  * [Architecture and Detailed Design](JmlEclipseDesign). 
  * [JmlEclipse KSU Jazz Repository](JmlEclipseJazzRepository). 

Older [JML4] notes that may still be relevant: 

  * [JML4 Repository](JML4%20Repository)
  * [JDT, Jikes parser notes](JDT%2C%20Jikes%20parser%20notes)
  * JML4 [Grammar](JML4%20Grammar)
  * Developer [Questions and Concerns](Developer%20Questions%20and%20Concerns) \-- A place for questions and concerns about the JDT architecture. 
  * Other: [TO DO Matrix](JML4TODO), Winter School?. 
