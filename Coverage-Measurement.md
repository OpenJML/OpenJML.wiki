# Measuring code coverage of the OpenJML test suite

The OpenJML test suite uses [JaCoCo](https://www.eclemma.org/jacoco/) to measure code coverage. The targets below are in `OpenJMLTest/Makefile`; run them from `OpenJMLTest`.

## The customized JaCoCo

`OpenJMLTest/jacoco/lib` holds a customized build of JaCoCo (0.8.16-SNAPSHOT, from the `coverage-suppression-filters` branch of the fork `davidcok/jacoco`), not a stock release. jSMTLIB and KotlinSL use the same build. Its changes affect only how coverage is counted and reported:

* **Calls that never return.** `System.exit` and `Runtime.halt` never return, so stock JaCoCo's probe after the call never fires, and an executed call is reported as not covered. The fork places the probe before such a call, so it shows as covered when reached.
* **Dead code after those calls** (`KnownTerminatorReturnFilter`). The compiler-generated `return` (closing brace) after a terminator call at the end of a method is reported as empty rather than missed, and so is a "construct an exception and throw it" tail right after such a call.
* **Intentionally unreachable code** (`NeverExecutedFilter`). A block whose first statement is a call to a public static no-argument void method named `jacocoNeverExecuted` (in any class) is treated as deliberately dead: the block, and the branches that lead into it, are left out of the coverage counts rather than reported as missed. The body of `jacocoNeverExecuted` itself is ignored too. The marker must be the first statement of the dead block; otherwise JaCoCo logs a warning with the file and line and ignores the marker.

In OpenJML the marker is `org.jmlspecs.openjml.Utils.jacocoNeverExecuted()`. Use it for defensive code that cannot run in a correct program, so that it doesn't show up as a coverage gap:

    if (!(sym instanceof ClassSymbol)) {
        Utils.jacocoNeverExecuted(); // only reachable through an implementation bug
        utils.error("jml.internal", "...");
        return null;
    }

If it is called anyway, it prints a message and a stack trace, since a call means the "unreachable" code did run. jSMTLIB has the same method, `org.smtlib.Utils.jacocoNeverExecuted`. JaCoCo matches the call by name and signature only, so any such method works. The script test `OpenJMLTest/scripttests/jacoco-marker-test` (run by `make release-test` in `OpenJMLsrc`) checks the marker with the vendored JaCoCo.

`coverage-analyzer` (below) runs on the `org.jacoco.core` and ASM jars from the same build. That matters when it maps probes to source lines: the fork places some probes differently from stock JaCoCo, so the analyzer must use the same probe layout as the agent that recorded the data.

## Whole-suite coverage

* `make cov-clean` deletes all collected coverage data.
* `make cov-test` runs every part of the test suite with coverage enabled: the JSON tests, the release (smoke) tests, the tutorial examples, the user guide examples, the unit tests (`runpar`) and the LSP tests.
* `make cov-report` merges all collected data into an HTML report in `cov/html`; `make cov-show` opens it in a browser.
* `make cov-all` does all of these in turn: `cov-clean`, `cov-test`, `cov-report`, `cov-show`.

Coverage is enabled by setting the environment variable `COV` (to any value, even empty), so any single test can also be run with coverage. For example, `COV= unittests/runtests access` runs the `access` unit test suite and adds its data to `cov/`. Each run adds to the data already collected; `cov-test` does not clear it first, so the results of separate runs accumulate until `make cov-clean`.

The data files in `cov/` are:
* unit tests: one file per test suite, `unit-<suite>.exec`
* LSP tests: one file per test class, `lsp-<class>.exec`
* JSON, release, tutorial and user guide tests: one file per test (input file, release test, example), named `json-...`, `release-...`, `tutorial-...` and `userguide-...`

What is measured:
* OpenJML's code (`org.jmlspecs.openjml`, `org.openjml`), the javac code it extends (`com.sun.tools.javac`), the LSP server, and the RAC runtime (`org.jmlspecs.runtime`, `org.jmlspecs.lang`, which live in the JDK's `java.base` module). Only these packages are instrumented.
* Every JVM a test starts gets the coverage agent: `openjml` and `openjml-java` runs, the runs of RAC-compiled programs, and LSP servers started by the tests.

To see how new tests change coverage:
* Run `make cov-clean cov-test cov-report` to create a full baseline report.
* Add the new tests and run the suite that contains them, with `COV` set.
* Rerun `make cov-report` and refresh the browser (`make cov-show`).

To compare old and new reports side by side, copy `cov/html` somewhere before regenerating it.

## Per-test coverage

`make cov-test-by-test` runs the tests with each test's coverage in its own file, `cov/by-test/<test>.exec`, and then analyzes the result with [coverage-analyzer](https://github.com/davidcok/coverage-analyzer). The analysis finds tests that add nothing to coverage (empty, duplicate and subsumed tests) and a minimum-run-time set of tests that covers everything the suite covers. The summary goes to the terminal and `cov/by-test-report.txt`; full results are in CSV files in `cov/by-test-report/`.

* Unit and LSP tests get one file per test method; LauncherIntegrationTest's child servers and the child JVMs a unit test starts write into the running test's file. Whatever runs outside any test (class initialization, `@BeforeClass`) goes to `_outside-tests.exec`.
* JSON, release, tutorial and user guide tests get one file per test.
* `index-*.tsv` files map each data file to its test, with its outcome (PASS, FAIL, TIMEOUT) and run time. The user guide's scripts don't report outcomes, so its tests show status UNKNOWN.

`cov/by-test` is cleared at the start of each run. `COV_PIECES` chooses which parts run (default: `unittests lsp json release tutorial userguide`) and `SUITES` chooses unit test suites, e.g.

    make cov-test-by-test COV_PIECES="unittests json" SUITES="escfiles3 typechecking"

Related targets:
* `make cov-analyze-by-test` re-runs the analysis on existing data; `COV_ANALYZER_ARGS` changes its options.
* `make cov-report-by-test` merges the per-test files into one HTML report, to check that splitting lost nothing.

### Finding redundant tests

The analysis compares tests by the code they cover. By default it counts only OpenJML's code, the javac code it extends and the RAC runtime (`COV_ANALYZER_ARGS` sets the `--include` patterns), and each test's weight is its run time. `cov/by-test-report.txt` starts with a table that puts every test in one class:

| class | meaning |
| --- | --- |
| `EMPTY` | covers nothing in the selected code |
| `DUPLICATE` | covers exactly what another test covers (the cheapest of each group is kept) |
| `SUBSUMED` | covers a proper subset of what one other test covers |
| `JOINTLY_REDUNDANT` | each part of its coverage is covered by some other test, though no single test covers all of it |
| `IN_COVER` | covers nothing unique, but is part of the minimum cover |
| `ESSENTIAL` | covers something no other test covers |

The **minimum cover** is the cheapest set of tests that together cover everything the whole run covers. The tests outside it can all be dropped together without losing coverage. The report then lists the duplicate groups, the subsumed tests (with the test that contains each), the empty tests, and the essential tests that add the least per unit of run time.

The full results are CSV files in `cov/by-test-report/`:
* `tests.csv`: every test, with its class, weight, status, number of covered elements, unique elements, whether it is in the minimum cover, and the related test (the kept twin of a duplicate, or the cheapest test that contains a subsumed one)
* `duplicates.csv`: the groups of identical tests
* `cover.csv`: the minimum cover, with the essential tests marked
* `unique.csv`: each test with unique coverage, and where that coverage is in the source

Useful options (set them in `COV_ANALYZER_ARGS`, keeping the `--include` patterns, then run `make cov-analyze-by-test`, which doesn't rerun the tests):
* `--exclude-status FAIL,TIMEOUT,UNKNOWN` leaves out tests that didn't pass, or whose outcome is unknown
* `--granularity line` compares tests by source line rather than by JaCoCo probe (branch edge)
* `--top N` shows more rows per section of the summary
* `--matrix` also writes `matrix.csv`, every element each test covers

Treat the results as a list to review, not a list of tests to delete:
* Coverage shows which code a test ran, not what it checked. Two tests that run the same code may still check different results, e.g. two ESC tests whose expected warnings differ.
* Table-driven code runs the same instructions whatever table entry it uses, so tests that exercise different entries of a table cover the same code and appear redundant even though each checks a different entry.
* The SMT solver runs outside the JVM, so ESC tests that differ only in what the solver has to prove can look like duplicates.
* A test that times out may keep running in the background, and its later coverage is then credited to the following tests.
* The user guide examples have status `UNKNOWN`, and their run times are approximate.

## Mechanism

`OpenJMLTest/setup-coverage` sets up the JaCoCo agent and is sourced by each test script. `openjml` is a version of `javac`, but the agent is an option for `java`, so with coverage enabled the `openjml` script runs OpenJML through `java` (`org.openjml.RunOpenJML`) with the agent options taken from `OPENJML_JVM`.

Per-test coverage of the unit and LSP tests uses JaCoCo's runtime API to read out and reset each test's coverage (`PerTestCoverage.java`). Script-run tests call `setup-coverage <name>` when a test starts and `cov_record` when it ends.

## Run times

On an Apple M5 Max with runpar's default 8 jobs:

| piece | without coverage | `cov-test` | `cov-test-by-test` |
| --- | --- | --- | --- |
| JSON tests | 19 s | 29 s | |
| release tests | 32 s | 45 s | |
| tutorial examples | 33 min | 33 min | |
| user guide examples | 2.7 min | 3.5 min | |
| unit tests (`runpar`) | 22 min | 22 min, plus 11 min of retries | 22 min |
| LSP tests | 3.3 min | 3.5 min | |
| total | 62 min | 74 min | 63 min, including the analysis |

Coverage itself costs little: the unit tests take the same time with it, and the other pieces up to a third longer, which is a minute or two in all. The tutorial's time is mostly examples that wait out a 5-minute timeout. `cov-test` took longer because it retried three unit tests that failed in that run; `cov-test-by-test` does not retry failed tests. `make cov-report` takes a few seconds.
