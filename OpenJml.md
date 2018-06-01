# OpenJML

OpenJML is a suite of tools that operate on Java programs annotated with specifications in the Java Modeling Langauge (JML); the tools include runtime assertion checking and static deductive verification. 
It is the next generation of the core JML tools, following in the tools developed at ISU.

It supports analysis of Java 1.8 and previous versions of Java.
OpenJML is built on Oracle™'s OpenJDK, the open source implementation of javac. 
It requires Java 1.8 to run.
Porting to Java 9 will happen in the near future.

The tool is licensed under GLPv2 (the license used by OpenJDK).

The source code is a module in the [github repository for the JML project](https://github.com/OpenJML/OpenJML/).
  * Note that the SVN repository at sourceforge is obsolete, since the development has moved to github.
  * Additional information about JML and past projects and tools can be found at the [JML site](http://www.jmlspecs.org).

## Users

Users can download the command-line tool from <http://jmlspecs.sourceforge.net> or from the 
[github release page](https://github.com/OpenJML/OpenJML/releases). 

The Eclipse plugin's update site is maintained at <http://jmlspecs.sourceforge.net/openjml-updatesite>. 

[A github project website](https://www.openjml.org) contains user-guide information about setting up and using OpenJML and about the implementation status of various JML features in OpenJML. 

Information for developers is maintained on the wiki containing this page ([here](https://github.com/openjml/openjml/wiki))


## Developers

This wiki contains information for developers: how to setup a git-based working copy of the relevant git repositories, the structure of the code and its tests

Instructions for those editing the OpenJML source code: 

Additional information is found on these pages and links therein:
  * [How to setup a development environment](OpenJML-Development-Environment-Setup)
  * [How to use the development environment](How-to-use-the-OpenJML-development-environment)
  * [How to create an OpenJML release](CreatingReleases)
  * [Setup](OpenJmlSetup). 
  * [Running Tests](OpenJmlTesting). 
  * [the OpenJDK vendor branch](OpenJdkVendor)







