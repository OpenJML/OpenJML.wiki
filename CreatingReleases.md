# Creating a New OpenJML Release

Creating a new OpenJML release involves two major steps:

1. Creating a distribution 
2. 

## Publishing the Release

To begin the release process, do the following: 

1. Ensure the local repository is in the committed state and there are no pending changes or merges.
2. Create a new branch based on your current branch. If this is not a bugfix release (that is, a minor revision to a previous release) the branch you are currently on should be `master`. 

In the following command, you should replace `x.x.x` with the version number of the release. 

    # git checkout -b x.x.x

Next you'll need to create a distribution. Do do this, use the following command: 

    # ant -f build-bash.xml release

This will create two files in your current directory: `openjml-<version>.tar.gz` and `openjml-<version>.zip`. 

To publish your work, do the following: 

4. Push your new branch to GitHub. 
5. Visit the releases page, here: https://github.com/OpenJML/OpenJML/releases/new
6. Title the release with the previously supplied version string in step 2. 
7. Expand the "target" dropdown and select the branch you just created as the basis for the release. 
8. In the form area below, attach the previously created distribution bundles. After they are uploaded, save the release. 






