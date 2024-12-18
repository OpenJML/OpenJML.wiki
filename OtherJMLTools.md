
![JML logo](http://www.eecs.ucf.edu/~leavens/JML/images/jml-logo-med.png)

# Other JML projects and tools

The [Java Modeling Language](http://jmlspecs.org/) (JML) is a behavioral interface specification language that can be used to specify the behavior of Java modules (as in design by contract—DBC). It has many tools to do assertion checking, documentation generation, unit testing, static checking, verification, etc. 

## Tools

See the [JMLSpecs](http://www.jmlspecs.org) web site for [information on downloading various JML tools](http://jmlspecs.org/download.shtml). 

### OpenJML

[OpenJML](OpenJml) is the next generation of the core JML tools and supports Java 1.21 (as of December 2024). It is based on [OpenJDK](http://openjdk.java.net/). 

  * The current release is available from [the OpenJML web site](https://github.com/OpenJML/OpenJML/releases). 
  * The OpenJML Eclipse plug-in is currently out of date, but was available from the Eclipse update site: <http://jmlspecs.sourceforge.net/openjml-updatesite>
  * The source code is a module in the [github repository for the OpenJML project](https://github.com/OpenJML). Note that the repository on sourceforge contains JML material but is obsolete for OpenJML (which is now on GitHub).
  * Some informational files are also available from the [JML sourceforge project site](https://sourceforge.net/projects/jmlspecs/files/OpenJML/). 
 

### Other Projects and Experimental Efforts -- all obsolete or abandoned

  * [JAJML](JAJML) is an experimental implementation of JML based on JastAdd.  
  * [JMLTests](JMLTests) is a subproject devoted to creating a common testing framework that incorporates the test corpus from [JML2] and can be used by the developers of a variety of JML-based tools.  
  * [JmlEclipse](JMLEclipse) offers experimental support for JML via the Eclipse JDT compiler. [JmlEclipse] offers preliminary support for the [JML Intermediate Representation](JIR) ([JIR]), [Java Contracts (JC)](JavaContracts) and more. It has been largely inspired by the following (now superseded) projects: 
    * [JML4](JML4) is a project that investigated a deep embedding of JML tools in the Eclipse JDT. 
    * [JML6](JML6) is an incomplete, experimental implementation of JML features using Java annotations and Java Contract (JC). 
  * [OpenJIR](OpenJir) is an experimental version of [OpenJml] supporting the embedding of JML specifications into class files in the form of [JIR]. 
  * [SafeJML](SafeJML) is a new variant of JML designed to specify Safety Critical Java (SCJ) programs. 
  * [temporalJML] is an extension of JML that supports specification and checking of temporal properties of programs. 
  * [DevelopmentNotes] on future directions for JML and JML tool support.  

### Legacy Tools

The first publicly available JML tool suite, the [Common JML Tools](JML2) or "JML2", targeted Java 1.4 and earlier. 

## Documentation

  * The OpenJML tool set is documented on [its web site](http://openjml.org) and in a [user guide](http://www.openjml.org/documentation/OpenJMLUserGuide.pdf). 
  * The older [JML2 Tool Suite](JML2) tools are documented using Texinfo and the man file format. A summary of this information is found on the [JML2 documentation webpage](http://jmlspecs.org/documentation.shtml). 
  * _Information for developers who need to update the documentation can be found on the [[JmlDocumentation](JmlDocumentation)] page._

## Examples

  * OpenJML has a [examples page](http://www.openjml.org/examples) and a [tutorial](http://www.openjml.org/tutorial).
  * The [JML2 Tool Suite](JML2) comes with a [large collection of example JML-annotated programs](http://jmlspecs.org/examples.shtml). 

## Semantics and Discussion Summaries

  * [Discussions about JML's Semantics](SemanticDiscussionIndex) are summarized on the Wiki, but largely carried out on the [jmlspecs-interest](http://sourceforge.net/mail/?group_id=65346) mailing list. 

## Specifications

  * [JML2](JML2) Javadoc API 
  * [OpenJml] Javadoc API 
  * A Beginner's Guide to Specification Writing 
  * Specification Writing MobiusPve? workspace 

## Teaching Materials

JML is used in a variety of courses, from early undergraduate through post-graduate, and in industrial and research tutorials. Several people have also developed screencasts and other online resources on formal methods techniques using JML. We’ve begun collecting these materials and links to other resources on our [Teaching Materials](TeachingMaterials) page. 

## Credit

  * [Those responsible for JML](http://jmlspecs.org/acknowledgements.shtml). 

* * *