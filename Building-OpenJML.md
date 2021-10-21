# Building OpenJML

The source code for OpenJML is in the `OpenJML/OpenJDKModule` folder in the development installation.
Set up your build environment as described [here](OpenJML-Development-Environment-Setup).

Tools needed:
* You need an installation of Java to build OpenJDK. In fact to build OpenJDK for version 17 (as currently), you need a recent but **_previous_** version of Java, such as Java 15 or 16. Even if you do not use it regularly, it needs to be on the system PATH for building.
* You need `autoconf`
* On a Mac it is best to have `realpath` (e.g., `brew install coreutils`)

With Java installed,
* cd to the `OpenJML/OpenJDKModule` folder
* for a first time build, run `bash ./configure`.
    * On Linux WSL, these parameters help: `bash ./configure --build=x86_64-unknown-linux-gnu --host=x86_64-unknown-linux-gnu`
* After that
   * run `make openjml` to build OpenJML
   * run `make clean` to clean the build environment
   * run `make release` to make a trial release.  This target does a clean, reconfigure, rebuild, and assembles the release .zip file for the host OS.
The release is not published; the zip file is `release-temp/openjml.zip`. The purpose of this trial release is to be able to test that
all the expected components are assembled into the release and that the release can run.
   * run `make reconfigure` to rerun the configuration script
   * run `make dist-clean; bash ./configure` to clean and reconfigure as if a fresh clone were made
* if *$S* is the absolute or relative path to the OpenJDKModule folder, you can instead execute `make -C $S openjml` (and similarly for other targets)