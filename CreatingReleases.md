# Creating a New OpenJML Release

Releases of OpenJML are hosted in two places
  * The GitHub site contains zip files of each release, downloadable as is customary for GitHub
  * The Sourceforge project site at http://jmlspecs.sourceforge.net contains both downloadable files for
    the command-line tool and the Eclipse update site for the Eclipse plugin. (Currently GitHub does not have
    a means to host Eclipse plugin sites, so the sourceforge site has been retained for this purpose.)

## Scripts that automate the creation of a new release
The following mostly automated procedure is the simplest means to create a new release.
If a manual process is desired, or if the Solvers have been changed, then follow the manual steps described in succeeding sections

* Be sure that the current branch is master, that all tests pass, and all changes are committed
* Select the new version number as $VER
* Run the script OpenJML/OpenJML/scripts/package-release.sh $VER
* In the Eclipse GUI, open site.xml in OpenJML-UpdateSite
   1. Select the category 'org.jmlspecs.openjml.OpenJMLPlugin' with a single-click
   1. Click 'Add Feature', select the current version of org.jmlspecs.openjml.OpenJMLFeature from the list (likely near the bottom). It should have the same version number as above. Click OK.
   1. Click 'Build' 
* Run the script OpenJML/OpenJML/scripts/release-branches.sh
* Go to the releases page, https://github.com/OpenJML/OpenJML/releases, and edit the release notes



## Adjusting the version in the Eclipse plugins

This step adjusts the version number of the various Eclipse plugins and creates the release plugins in the update site staging area.

First

* Ensure the local repository has the 'master' branch checked out, is in the committed state, and there are no pending changes or merges.

Then, set the version number. 

1. Choose the version, say x.y.z (it may be more than three digits)
1. Open feature.xml in the OpenJMLFeature project
1. On the Overview page, enter the version number in the 'Version:' field
1. Under 'Exporting' (lower right), click 'Synchronize'.
1. On the resulting dialog, choose 'Force feature version into plug-in and fragment manifests" and click 'Finish'.
1. If changes have been made to the Solvers project (e.g., changing the set of solvers shipped), then repeat the steps 1-5 for the SMTSolvers feature project, using its own new version number.
1. Save all files
1. Run the External Run Configuration named 'Build and Test OpenJML Release' (to ensure there are current jar files for OpenJML and the tests are successful). If the tests fail, debug and start over with the release.
1. Open site.xml in OpenJML-UpdateSite
1. Select the category 'org.jmlspecs.openjml.OpenJMLPlugin' with a single-click
1. Click 'Add Feature', select the current version of org.jmlspecs.openjml.OpenJMLFeature from the list (likely near the bottom). It should have the same version number as above. Click OK.
1. Click 'Build'
1. If the Solvers project has a new version, then repeat the lasts three steps, this time selecting the current version of org.jmlspecs.SMTSolvers as the feature to add
1. Save all files again
1. Commit the changes. Note that changes need to be committed in multiple repositories: OpenJML itself, JMLAnnotations, Specs, OpenJML-UpdateSite, Solvers, SMTSolvers.

## Pushing the new version to Git and the update site

### Using a command-line script

This action is automated in the following script, which must be run in the OpenJML/OpenJML directory in 
your git working copy.

./scripts/release-branches.sh x.y.z

where x.y.z is the new version number.
This script creates new branches and tags for the release and pushes the staged update site to the sourceforge directory that holds the update site (http://jmlspecs.sourceforge.net/openjml-updatesite)

It also creates the release file in the <code>.../OpenJML/OpenJML/releaseBuilds</code> directory:
  <code>openjml-<I>&lt;version&gt;</I>-<I>&lt;date&gt;</I>.zip</code>. 

### Using Eclipse [NOT UP TO DATE]
The above action is more conveniently completed in Eclipse by executing the External Run Configuration named 
'Make release branches and push to sourceforge'. This action automatically determines the most recent release and executes the release script for that release.

## Publishing the Release to GitHub

To publish the release to GitHub, do the following: 

1. Visit the releases page, here: https://github.com/OpenJML/OpenJML/releases/new
1. Expand the "target" dropdown and select the branch named x.y.z as the basis for the release. 
1. Fill in the text fields to read:  
   * Line 1) x.y.z @ target: x.y.z
   * Line 2) Vx.y.z
   * Line 3) Add appropriate description in the comment box
1. In the form area below, attach the previously created distribution bundle. The file to be uploaded is in <code>.../OpenJML/OpenJML/releaseBuilds</code> and is named 
<code>openjml-<I>&lt;version&gt;</I>-<I>&lt;date&gt;</I>.zip</code> . 
After the file is uploaded, publish the release. 
