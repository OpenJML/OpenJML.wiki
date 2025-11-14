# Setting up an OpenJML development environment

The following instructions set up a clean development environment for the current module-based version of OpenJML. 

## System Setup

### On Mac

* Install `realpath`. For example, `brew install coreutils`

### On Ubuntu

Install various packages, depending on your version:

* `sudo apt-get install libxext-dev libxtst-dev libxrandr-dev libcups2-dev libasound2-dev autoconf libxt-dev libfontconfig1-dev git`

### On Windows

* Install WSL

## Install Java

You do not need Java installed in order to *run* OpenJML, but you do need Java installed to *build* OpenJML.
And depending on the time in the release cycle, you may need a version of Java one prior to the current (at present install Java 21).
See [jdk.java.net/archive](https://jdk.java.net/archive)

## Clone the repositories

Create a new, empty directory and `cd` into it (here referred to as `$OPENJML`). Then execute
```
git clone -b master-21 https://github.com/OpenJML/OpenJML.git
git clone -b master-21 https://github.com/OpenJML/Specs.git
git clone -b master-21 https://github.com/OpenJML/OpenJMLDemo.git
git clone -b master https://github.com/OpenJML/Solvers.git
git clone -b master https://github.com/OpenJML/JMLAnnotations.git
```
If you are going to edit the tutorial or build releases (which copies tutorial material into the release), then also clone
```
git clone -b master https://github.com/OpenJML/openjml.github.io.git
```
If you will need to edit the SMT-LIB interface (generally unlikely), then you also need
```
git clone -b master https://github.com/smtlib/jSMTLIB.git
```

## Explanation of the repositories
* `OpenJML/OpenJML21` contains the source code for the Java-21-based version of OpenJML/OpenJDK
* `OpenJML/OpenJMLTests` contains all of the tests for OpenJML
* `Specs/specs` contains JML specification files for the Java libraries
* `JMLAnnotations` contains the definitions of the Java annotations defined by OpenJML (e.g. `@Pure`)
* `Solvers` contains the SMT solvers used by OpenJML
* `OpenJMLDemo` contains some publicly available demonstration files (which are also tested when tests are run)
* `openjml.github.io` contains the source files for the GitHub pages-hosted user documentation (at [https://www.openjml.org](https://www.openjml.org))
* `jSMTLIB` contains the source files for the SMT interface used by OpenJML. If you are not modifying the interface, you do not need a clone of this repository.

The clones must all be in the same folder so that the cloned file trees are siblings, so that various build scripts can find their
companion files.

To use the current development version of OpenJML, set the OpenJML and Specs projects to the 'dev-21' branch instead of the 'master-21' branch.

## Do an initial build

See [here](Building-OpenJML)

## Run the tests

See [here](OpenJMLTesting)

## Optional: Create the openjml.properties file
You can customize your environment by creating a `openjml.properties` file. This file contains property definitions that
are then the defaults, overriding any built-in defaults. For example, this mechanism can be used to set default
command-line options. The `openjml.properties` file can reside in the current working directory or in your home directory or in the OpenJML installation directory.
  * Create the `openjml.properties` file by copying `$OPENJML/OpenJML/OpenJML21/openjml.properties-template` to `openjml.properties`
  (where `$OPENJML` is the folder into which the development environment was cloned). 
  * Once created, edit it, providing property definitions in the usual property name = property value format, typically without spaces.
  * The format and use of properties files is explained in more detail in the OpenJML User Guide.


