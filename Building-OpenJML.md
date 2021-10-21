# Building OpenJML

The source code for OpenJML is in the `OpenJML/OpenJDKModule` folder in the development installation.
To build
* cd to the `OpenJML/OpenJDKModule` folder
* for a first time build, run `bash ./configure`
* After that
   * run `make openjml` to build OpenJML
   * run `make clean` to clean the build environment
   * run `make release-trial` to make a trial release.  This target does a clean, reconfigure, rebuild, and assembles the release .zip file for the host OS.
The release is not published; the zip file is `release-temp/openjml.zip`. The purpose of this trial release is to be able to test that
all the expected components are assembled into the release and that the release can run.
   * run `make reconfigure` to rerun the configuration script
   * run `make dist-clean; bash ./configure` to clean and reconfigure as if a fresh clone were made
* if *$S* is the absolute or relative path to the OpenJDKModule folder, you can instead execute `make -C $S openjml` (and similarly for other targets)