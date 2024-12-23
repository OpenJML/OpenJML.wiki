# Measuring code coverage of the OpenJML test suite

The OpenJML test suite is set up to use the [Jacoco](https://www.eclemma.org/jacoco/) tool to measure code coverage.
There are three steps to measuring code coverage of the OpenJML teset suite, each of which is a Makefile target in `OpenJMLTest/Makefile`:
* `make cov-clean` deletes any retained code coverage information
* `make cov-test` runs the test suite with code coverage collection enabled. Alternatively, one can run any test with the `COV` environment variable set (even to an empty string). For example `COV= unittests/runtests access` runs the unit tests within the `access` suite, adding the coverage information to the `OpenJMLTest/cov` folder. Multiple individual tests can be run with coverage enabled; each run adds to the coverage data. (Requiring an explicit cleaning of the coverage data enables this incremental collection of coverage data.)
* `make cov-report` analyzes all collected coverage data, creating an html report.

Once `make cov-report` has completed, `make cov-show` can be run to open the browser on the coverage report.

Coverage is enabled by defining the environment variable `COV`. Coverage is not enabled by default because rough measurements indicate that test suites can take up 50% or so longer with coverage enabled.

To incrementally observe the effect on coverage measurements of adding some additional tests, do the following:
* Run `make cov-clean cov-test cov-report` to create a full baseline report.
* Add new tests and run the test suite containing those tests, with `COV` set.
* Rerun `make cov-report` and then open or refresh the browser (with `make cov-show`) to note any changes.

To compare old and new reports visually, one can capture a snapshot of a coverage report by copying the folder `OpenJMLTest/cov/html` 
to a new location, and then bringing up the current and the snapshot reports in side-by-side browsers.

## Tests for which coverage is implemented

* `unittests/runtests` -- coverage is implemented for the full collection of test suites (`COV= unittests/runtests`) and for individual suites (`COV= unittests/runtests suite-name`)
* `scripttests/escfiles` -- coverage is implemented for the full collection of script tests (`COV= scripttests/escfiles-sort`) and for individual files (`COV= scripttests/escfiles dir-name`) (except those that use a `run` script)
* json tests (`COV= make jsontests`) -- creates a single coverage data file
* tutorial tests (`COV= make tutorial-tests`) -- not all working and change to create a data file for each test
* release tests -- to be implemented

## To be implemented

* `unittests/runtests` for individual unit tests within a suite
* `scripttests/escfiles` for tests that use a `run` script
* `make tutorial-tests` -- some tests fail; one does not complete; need to make individual output data files
* `releaseTests/runtests`