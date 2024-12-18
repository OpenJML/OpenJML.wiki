# OpenJML Testing

This page describes how to run the tests for OpenJML. 

The tests are contained in the development environment folder `OpenJML/OpenJMLTest`. If *$S* is an absolute or relative path to that folder, the tests can be run as `make -C $S openjml-test`. For convenience, `make -C $S openjml` does an update build of the openjml source.

The tests take several hours to run. The tests are broken up into sections that can be run simultaneously, to the extent your
environment can support concurrent heavy-duty computation.

The useful makefile targets for running tests are these:
* `make -C $S openjml-test` -- runs all the tests, using up to 8 threads

The following subsections describe the various kinds of tests. The easiest way to add a new test is to add a file-based esc or rac test.

## **File-based esc tests**

The file-based tests are 
tests of esc behavior and are mostly contained in
`OpenJMLTest/test`. This folder holds a large number of subfolders, e.g. gitbug257. 
Each subfolder contains the sources for the test and possibly a `config` file.
The test consists of running `openjml -esc` on those files, with the command-line arguments as given in `OpenJMLTest/scripttests/config`
and in the `config` file in the test folder. The output from the test is expected to match the content of one of the `expected`
files in the test folder; the exit code is expected to be 0 or to be given by the `EXIT` variable in the `config` file.

Not all of the folders in `OpenJML/test` are esc tests. Those omitted are
* any test listed in `OpenJMLTest/scripttests/skips`
* any test those test folder contains either a `skip` file or a `rac` file\
* any test folder whose name begins with `rac`

You can add a new esc test simply by adding a new folder with the sources in `OpenJMLTest`, and setting the `config` file, `EXIT` variable, and `expected` file as needed. Some tests have non-deterministic output, so there may be more than one `expected` file.
Additional ones are named `expected1`, `expected2`, etc.

To run one or more individual tests, run `<path to OpenJMLTest>/scripttests/escfiles` listing the names of the test folders as arguments.

To obtain a stable (sorted) output, run `<path to OpenJMLTest>/scripttests/escfiles-sort`

## **File-based rac tests** (These tests have not yet been restored)

These are also file-based tests, like the esc tests, with test folders in the `OpenJMLTest/test` folder.
Rac tests have `expected-compile` and `expected-run` oracle files.
The rac tests in `OpenJMLTest/test` are those test folders (a) whose name begins with `rac` or (b) contain a file `rac` in the test folder.

## Unit tests

There are a set of classic JUnit tests. (These used to be run under Eclipse, but are now standalone.) These are contained in the classes
under `OpenJMLTest/src`; the unit tests themselves are in the java files in `OpenJMLTest/src/org/jmlspecs/openjmltest/testcases`. 

The tests are run by the OpenJMLTest/unittests/runtests` script. All the tests in one .java file, e.g. `escaccessible`, can be run with the command `runtests escaccessible` (multiple class names are allowed on the command-line). An individual test, say `testConstructor` in `escaccessible` can be run as `runtests escaccessible.testConstructor` (just one at a time).

All of the unit tests can be run with (in `OpenJMLTest`) `make unittests-seq` to run them sequentially or
`make unittests-par` to run them with multiple processes.

## Tests of specifications

TODO 

## Tests of tutorial files

The openjml.org site contains a JML/OpenJML tutorial, with many examples. Those examples are tested using `make tutorial-tests` (in `$OPENJML/OpenJML/OpenJMLTest`).

## Tests of examples in the documentation

TODO

## Tests of releases

If a release has been built using `make release` (in `$OPENJML/OpenJML/OpenJML21`), that just created release can be tested 
using `make release-test`. This runs only a selection of simple smoke tests that check that all the components of a release are
present and that they function correctly on simple tasks. This same test is run as part of publishing a release.


# Obsolete material - Eclipse-based JUnit tests

### Unit tests

The code for the JUnit tests is contained within the 'tests' source folder of the OpenJML project. You run them by executing the "OpenJML-Test" launch configuration. There are currently more than 2000 tests; they generally take several minutes to an hour to run, depending on the platform. These have all been converted to JUnit4. 

One set can be turned off temporarily if need be: The SpecsBase tests check that each of the library specification files contains valid JML. It finds all the current library specs files dynamically and executes a test suite for them. You can turn these off by setting the 'dotests' field in /OpenJML/tests/tests/SpecBase.java (line 83) to false. Don't commit this change, however. 

_An important note:_ a few JUnit tests require that the jmlruntime.jar file be present, as they test using it. These tests will be skipped if that jar file is not present. The jar file is created when a release is created, in which case these JUnit tests will check it. However, if the most recently built release is obsolete, these tests may fail; to remedy this failure, either delete the jars/jmlruntime.jar file or rerun the Build-Release procedure to build a release. 

If you want to test an individual test or individual file of tests, it is easiest to do so by 

  * start a complete JUnit run by launching 'OpenJML-Test' 
  * abort it with the red button on the JUnit view 
  * then select the test you want to run and execute or debug it alone (using the right-click context menu) 

If you do want to make your own launch configuration, it is best to copy the appropriate 'OpenJML-Test' configuration and modify it. That way you get all the option and environment variable settings that are required. 

### Release tests

The release tests are meant to be a smoke test that the release was successfully built. There is an 'External Tools' launch configuration that does the build, one that just tests, and one that does both. Typically you should run the 'Build and Test OpenJML Release' configuration. 

The build process is an ant program that calls a bash script. The release tests are also a bash script run in the shell. These are intentionally run outside of Eclipse to simulate a user's environment (though that is not completely the case). The release tests run openjml from its jar file on various combinations of options and files, recording the output of the program. The output is then compared to that stored in an 'expected' output file. Thus these tests can be sensitive to minor changes in formatting, file name, presence of options, presence of debug statements, etc. If the output changes legitimately, you need to copy the 'actual' output onto the 'expected' output and commit the new expected output. For example, there is a test that the help message works correctly. The output for this test lists all the command-line options from the program and will change (and the test fail) if the set of options changes. In that case the file /OpenJML21/releaseTests/testHelp/actual will be left-behind (don't commit it) and be different from /OpenJML21/releaseTests/testHelp/expected. The 'actual' output file is deleted if the test succeeds. If not, you verify that the change is expected and then copy the actual to the expected (the 'Compare with each other' option is nice for this). 

After correcting the output of tests (presuming the source code did not change), you run the 'Test OpenJML Release' launch configuration to verify that things are now correct, before doing the SVN commit. 
