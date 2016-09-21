# Creating a New OpenJML Release

Creating a new OpenJML release involves three major steps:

1. Preparing the local repository structure for a release.
2. Creating a release build.
3. Publishing the release. 
4. Switch back to the master branch.

The following sections document this process. 

## Preparing the local repository 

First

* Ensure the local repository is in the committed state and there are no pending changes or merges.

Then, set the version number. 

1. Choose the version, say x.x.x
1. Open feature.xml in the OpenJMLFeature project
1. On the Overview page, enter the version number in the 'Version:' field
1. Under 'Exporting' (lower right), click 'Synchronize'.
1. On the resulting dialog, choose 'Force feature version into plug-in and fragment manifests" and click 'Finish'.
1. Save all files
1. Run the External Run Cunfiguration named 'Build and Test Release' (to ensure there are current jar files for OpenJML and the tests are successful). If the tests fails, debug and start over with the release.
1. Open site.xml in OpenJML-UpdateSite
1. Select the category 'org.jmlspecs.openjml.OpenJMLPlugin' with a single-click
1. Click 'Add Feature', select the current version of org.jmlspecs.openjml.OpenJMLFeature from the list (likely near the bottom). It should have the same version number as above. Click OK.
1. Click 'Build'
1. Save all files again
1. Commit the changes. Note that changes need to be committed in multiple repositories: OpenJML itself, JMLAnnotations, Specs, OpenJML-UpdateSite.

Then do the following: 

Create a new branch based on your current branch. If this is not a bugfix release (that is, a minor revision to a previous release) the branch you are currently on should be `master`, using the commands to follow. 

Change directories to the OpenJML directory (which will depend on the location of your working copy)

    # cd .../OpenJML/OpenJML

In the following command, you should replace `x.x.x` with the version number of the release. 

    # git checkout -b x.x.x

## Creating a Release Build

Next you'll need to create a distribution. Do do this, use the following command: 

    # ant -f build-bash.xml release

This will create two files in your current directory: `openjml-<version>-<date>.tar.gz` and `openjml-<version>-<date>.zip`. 

## Publishing the Release

To publish your work, do the following: 

1. Push your new branch to GitHub. 
2. Visit the releases page, here: https://github.com/OpenJML/OpenJML/releases/new
3. Title the release with the previously supplied version string in step 2. 
4. Expand the "target" dropdown and select the branch you just created as the basis for the release. 
5. In the form area below, attach the previously created distribution bundles. After they are uploaded, save the release. 

## Switch back to the working branch

    # git checkout master




