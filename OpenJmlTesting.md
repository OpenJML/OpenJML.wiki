# OpenJML Testing

This page describes how to run the tests for OpenJML. Here
* *$T* represents an absolute or relative path to the OpenJML/OpenJMLTest folder (which contains all the OpenJML test material)
* *$S* represents an absolute or relative path to the OpenJML/OpenJMLsrc folder (which contains all the OpenJML source code)

The tests take a few hours to run. The tests are broken up into sections that can be run simultaneously, to the extent your
environment can support concurrent heavy-duty computation.

The useful makefile targets for running tests are these:
* `make -C $T openjml` -- updates the build, equivalent to `make -C $S openjml`
* `make -C $T openjml-clean` -- cleans and rebuilds OpenJML, equivalent to `make -C $S clean; make -C $S openjml`
* `make -C $T release` -- builds a trial release, equivalent to `make -C $S release`
* `make -C $T openjml-test` -- runs all the tests, using multiple concurrent jobs -- 5 by default

The following subsections describe the various kinds of tests.

* Release tests - This is a small set of smoke tests that are run on a built release (`make -C $T release-tests`)
* Userguide tests - This tests that all the examples in the OpenJML User Guide execute and give the expected output. The source and output files that are tested are included directly in the LaTeX sources of the user guide. (`make -C $T userguide-tests`)
* Json tests - tests the generation of a JSON representation of Java+JML AST (`make -C $T json-tests`)
* Tutorial tests - tests all the examples included in the online tutorial (`make -C $T tutorial-tests`)
* Unit tests - this is the bulk of the testing (`make -C $T unittests-par`). The number of parallel jobs running unit tests can be set like this:  `JOBS=4 make -C $T unittests-par`. The current default is 5 parallel jobs. The command `make -C $T unittests-seq` runs the unit tests sequentially (but this takes several hours).

# Unit tests

The unit tests are JUnit-based and are divided into about 100 test suites, each suite having many individual test cases.
The suites are all contained in `$T/src/org/jmlspecs/openjmltest/testsuites`.
* An individual suite can be run using `$T/unittests/runtests <suite-name>` (e.g. `unittests/runtests esc1`)
* An individual test case can be run using  `$T/unittests/runtests <suite-name>.<test-name>` (e.g. `unittests/runtests esc1.testAssert`)

Tests come in different styles.  The easiest way to add a new test is to add a file-based esc or rac test.
* Run-based tests. The source material for these tests are in folders within `$T/test`. Running a test consists of executing the `run` script within a folder. Examples are the tests in the `runscripts` suite, with specific tests like `$T/tests/prefer1`. These tests do their own checking of outputs and exit codes, and cleanup of temporary files, emitting a success or failure exit code from the `run` script.  The run scripts will need to be implemented in a way that accommodates coverage testing; they likely also need the flag 
-jmltesting to make the test output portable.
* File-based tests. The source material for these tests are in folders within `$T/test`. These are run with standard command-lines (like the run-based tests but with a common `run` file) and can be either esc or rac tests. Examples are tests in the `escfiles` and `racfiles` suites, with specific tests like `$T/tests/racbigint`. A `config` file in the folder can provide some customization.
`expected` files in the folder contain the expected output from the test. Given a Java+JML file that exhibits a bug, it is easy to 
create a unit test for it by putting the source for the bug in a new folder within `$T/test`. That will automatically run a test in
one of the escfileslist* suites; alternatively, add the test case into a file-test driver suite like escfiles2 or racfiles.
* Source-based tests. These have the source code for a pseudo-compilation unit embedded directly as a string in the unit test code. Examples are tests in suites like `$T/tests/esc1.java`. Expected output is contained as strings in the source code of the test.
These tests are a bit harder to create and maintain than file-based tests, but generally run more quickly.

Most tests provide a simple compilation unit to be tested for success or errors (i.e. feature tests), but some are classic unit tests that test specific functionality, such as parsing, scanning or tokenization.

