# Setting up an OpenJML development environment

The following instructions set up a clean development environment for OpenJML. These instructions are for the Eclipse development environment; they will need to be adapted by the developer for other environments.

## Install Java
Because OpenJML uses OpenJDK, it turns out that you must develop the OpenJML for Java 8 with a Java 8 compiler and runtime environment. (Similarly you must have Java 7 to work on OpenJML for Java 7, which uses OpenJDK for Java 7).
All new development is being applied to Java8.

So install the appropriate versions of Java on your machine. It is acceptable to have multiple versions present, though then you have to tell Eclipse which to use, in the list of installed JREs under the Java Preferences.
Releases of Java can be obtained from OpenJDK (http://openjdk.java.net/projects/jdk8u/) or Oracle (http://www.oracle.com/technetwork/java/javase/downloads).

## Install Eclipse
If you use Eclipse to develop Java programs, install a current version of Eclipse
for your platform from http://www.eclipse.org/downloads/. 
We are currently using Neon.3 and Oxygen.1 on MacOS
Typically, install the 'Eclipse IDE for Eclipse Committers'

To work with OpenJML, Eclipse typically needs more than the default amount of memory.
  * In the eclipse.ini file in the Eclipse installation, change the -Xmx entry to something like -Xmx4096m

You will need at least the following plugins (included in the 'Committers' package):
  * Eclipse Java Development Tools (JDT)
  * Git
  * Eclipse Plugin Development Environment (PDE) [Not included in the 'Java Developers' package]

These are suggested:
  * Eclipse RCP Testing Tool Project (for GUI tests) - from the Eclipse Marketplace
  * EclEmma coverage plugin (from http://update.eclemma.org/)

You also need to setup Eclipse to use the correct version of Java.
  * Under Preferences >> Java >> Installed JREs, add a JRE pointing to the location of the Java installation on your system (on a Mac, this is typically the /Library/Java/JavaVirtualMachines/jdk????/Contents/Home folder).
  * Check the new Installed JRE as the default

## Customize the workspace Preferences
   * In `Window >> Preferences >> Java >> Installed JREs`, add a JRE for the version of Java you want to use. It is acceptable to have multiple installed JREs for different versions, but the version you are going to use must be the default.
   * In `Window >> Preferences >> Java >> Compiler`, se/home/dcok/apps/eclipse-java-neon2t the Workspace preferences for the JDK Compiler compliance level for your chosen version of Java. Also choose the checkbox for 'Use default compliance settings'.
   * General - Editors - Test Editors
      * Enable 'Insert spaces for tabs'
      * Set 'Tab Width' to 4
   * Java - Code Style - Import
      * Import openjml-formal.xml
   * Team - Git - Commiting
      * Uncheck 'Use staging View'
   * Run/Debug - Console
      * Uncheck 'Limit console output'

## Create a working copy from github
The OpenJML source code resides in several repositories. Within a working copy, clones of these repositories are expected to reside in a specific relationship to each other. There are two simple means to create this structure.

You may need to clean and rebuild all the projects after they have been constructed in Eclipse.

### Using Eclipse
This option creates a github clone, working copy and all the relevant Eclipse projects directly within a Eclipse workspace
  * Start Eclipse (version Mars or later) with a new workspace of your choice.
  * Activate the `File >> Import >> Team >> Team Project Set` menu command
  * Enter the URL: https://github.com/OpenJML/OpenJML/releases/download/0.6.3/openjml-master.psf
  * Click `Finish`

### Using Git commands directly
This option allows you to have the repository clone and working copy of the code separate from the Eclipse workspace itself.
  * Create and cd to a new directory (designated $OPENJML) that will hold the working copies
  * Execute the commands  
`       git clone https://github.com/OpenJML/OpenJML.git`  
`       git clone https://github.com/OpenJML/JMLAnnotations.git`  
`       git clone https://github.com/OpenJML/OpenJMLDemo.git`  
`       git clone https://github.com/OpenJML/Specs.git`  
`       git clone https://github.com/OpenJML/OpenJML-UpdateSite.git`  
`       git clone https://github.com/OpenJML/Solvers.git`  
`       git clone https://github.com/OpenJML/SMTSolvers.git`  
  * Start Eclipse (version Neon or later) in a new workspace
  * Activate the `File >> Import...` menu command
  * Select `General >> Existing Projects into Workspace`, and click `Next`
  * Enter the path to the $OPENJML directory above as the root directory
  * Make sure that all the projects are selected
  * Click Finish

Note that SMT Solvers are supplied in the 'Solvers' project.


## Optional: Create the openjml.properties file
You can customize your environment by creating a openjml.properties file. This file contains property definitions that
are then the defaults instead of any built-in defaults. For example, this mechanism can be used to set default
command-line options. The openjml.properties file can reside in the current working directory or in your home directory or in the OpenJML installation directory.
  * Create the openjml.properties file by copying $OPENJML/OpenJML/OpenJML/openjml-template.properties to openjml.properties. 
  * Once created, edit it, providing property definitions in the usual property name = property value format, typically without spaces.

## Structure of the development environment
The following projects will be in your Eclipse workspace:
  * JMLAnnotations - TODO
  * OpenJDK - TODO
  * OpenJML - TODO
  * OpenJMLDemo - TODO
  * OpenJMLFeature - TODO
  * OpenJMLGUITests - TODO
  * OpenJMLTest - TODO
  * OpenJMLUI - TODO
  * Specs - TODO
  * Solvers - contains SMT solvers usable by OpenJML
  * SMTSolvers - the Eclipse feature for the Solvers plug-in
  * vendor - TODO

## Running OpenJMLTest within Eclipse
This is a good check to make sure your environment is set up correctly. To run the tests, right-click on OpenJMLTest. Go to `Run As -> Run Configurations...`. Select the category for JUnit tests, and click on OpenJMLTest. Hit `Run`.

It will be obvious if the setup is incorrect; keep an eye on the console output.

## Running OpenJML tests as a command-line task
Be sure that 'ant' and 'java' are available on your $PATH and that $JAVA_HOME is properly set.

In the OpenJMLTest directory, run the command 
`ant -f build_OpenJMLTest.xml -Declipse.home=/path/to/eclipse cleanall build OpenJMLTest || exit 1`
in which '/path/to/eclipse' is replaced by the absolute path to the Eclipse installation directory (i.e., the directory that contains the eclipse executable). 
The results of the tests are contained in HTML pages in OpenJMLTest/junit.
