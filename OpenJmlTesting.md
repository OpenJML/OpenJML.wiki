# OpenJML Testing

This page describes how to run the tests for OpenJML. 

The tests are contained in the development environment folder `OpenJML/OpenJMLTest`. If *$S* is an absolute or relative path to that folder, the tests can be run as `make -C $S openjml-test`. For convenience, `make -C $S openjml` does an update build of the openjml source.

The tests take about TTT minutes to run.

TODO - more about the kinds and organization of the tests




# Obsolete material

### JUnit tests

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

The build process is an ant program that calls a bash script. The release tests are also a bash script run in the shell. These are intentionally run outside of Eclipse to simulate a user's environment (though that is not completely the case). The release tests run openjml from its jar file on various combinations of options and files, recording the output of the program. The output is then compared to that stored in an 'expected' output file. Thus these tests can be sensitive to minor changes in formatting, file name, presence of options, presence of debug statements, etc. If the output changes legitimately, you need to copy the 'actual' output onto the 'expected' output and commit the new expected output. For example, there is a test that the help message works correctly. The output for this test lists all the command-line options from the program and will change (and the test fail) if the set of options changes. In that case the file /OpenJML/releaseTests/testHelp/actual will be left-behind (don't commit it) and be different from /OpenJML/releaseTests/testHelp/expected. The 'actual' output file is deleted if the test succeeds. If not, you verify that the change is expected and then copy the actual to the expected (the 'Compare with each other' option is nice for this). 

After correcting the output of tests (presuming the source code did not change), you run the 'Test OpenJML Release' launch configuration to verify that things are now correct, before doing the SVN commit. 
