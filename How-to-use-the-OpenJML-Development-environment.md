# How to launch an instance of Eclipse that includes the current development version of the OpenJML Plugin

This is launched using the *OpenJML-Plugin* Run configuration (under _Eclipse Applications_).

The plugin is not yet operational for Eclipse Neon.

# How to run the OpenJML Unit tests
The OpenJML command-line and programmatic tests are written as JUnit tests using the usual Eclipse integration of JUnit.
All the source code and expected results for the tests are in the OpenJMLTests project.

The tests are run using the *OpenJMLTest* Run configuration (under _JUnit_).

Note that many tests require SMT solvers. The solvers tested are enumerated in a data list in EscBase.java. Also the locations of the named solvers must be specified in the _openjml.properties_ file.


# How to run the OpenJML GUI tests

... TBD ...

# How to create an OpenJML release

See [How to create an OpenJML release](Releases)