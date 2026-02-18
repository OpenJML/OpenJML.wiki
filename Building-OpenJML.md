# Building OpenJML

The source code for OpenJML is in the `OpenJML/OpenJMLsrc` folder in the development installation.
Set up your build environment (OS requirements. tools, and source code) as described [here](OpenJML-Development-Environment-Setup).

With your system setup correctly:
* cd to the `OpenJML/OpenJMLsrc` folder
* for a first time build, run `bash ./configure`.
    * On Linux WSL, these parameters help: `bash ./configure --build=x86_64-unknown-linux-gnu --host=x86_64-unknown-linux-gnu`
* After that
   * run `make openjml` to build OpenJML
   * run `make clean` to clean the build environment
   * run `make clean-release` to do a full clean and then a release build
   * run `make release` to make a trial release locally.  This target does an incremental build and assembles the release .zip file for the host OS.
   * run `make release-test` to run simple tests on the local trial release

The release is not published; the zip file is `release-temp/openjml.zip`. The purpose of this trial release is to be able to test that
all the expected components are assembled into the release and that the release can run.

* Also
   * run `make reconfigure` to rerun the configuration script (rarely needed)
   * run `make dist-clean; bash ./configure` to clean and reconfigure as if a fresh clone were made (also rarely needed)
* if *$S* is the absolute or relative path to the OpenJMLsrc folder, you can instead execute `make -C $S openjml` (and similarly for other targets)