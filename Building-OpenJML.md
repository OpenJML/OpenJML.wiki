# Building OpenJML

The source code for OpenJML is in the `OpenJML/OpenJDKModule` folder in the development installation.
To build
* cd to the `OpenJML/OpenJDKModule` folder
* run `make release` for a first time build
* run `make openjml` for subsequent builds
* if *$S* is the absolute or relative path to the OpenJDKModule folder, you can instead execute `make -C *$S* release` or `make -C *$S* openjml`