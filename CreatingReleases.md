# Creating a New OpenJML Release

Note that the `master-X` branch holds releases of `openjml` that are compatible with OpenJDK-X, for various values of `X`,
most notably `21`, and, in the near future, `25`. The `dev-X` branch is the corresponding development branch, where all code 
development is staged and tested before being merged to master and pushed to the public github. In the instructions below, 
replace `X` by the version number (e.g., `21`).

Because the Java library API changes from release to release, the library specs will also change from Java version to Java version.
Consequently, there are `master-X` branches of the Specs repository corresponding to the supported OpenJDK versions.

Note that a new release is posted to GitHub when the appropriate `master-X` branch of the OpenJML repository is pushed (and perhaps when the 
`dev-X` branch is pushed). You must have administrative permissions on the github repository to perform this action. 
All development should be integrated 
on the `dev-X` branch. Then the `dev-X` branch should be merged into the `master-X` branch. And when you are confident in the release, then `git push` the changes in the `master-X` branch to the GitHub repository, which will launch a github workflow to create a release.

   * Switch to the `master-X` branch
   * Be sure that all changes are merged and committed, that there are no outstanding edited files, that any changes in the repository have been pulled, and that tests are successful.
   * Be sure that everything is committed and merged to the master-X branch _and pushed_ for the `Specs` repo as well.
   * Manually update the .pdf documents:
      * cd to OpenJMLsrc in your git workspace
      * run `make update-docs`
      * run `make push-docs`
      * In OpenJMLsrc/release-files, also `git add`, and commit the new pdfs
   * Edit and commit the `OpenJML/version.txt` file, with a new version number. The same commit updates the other version strings:
      * `OpenJMLFeature/feature.xml` and `OpenJMLUI/META-INF/MANIFEST.MF`
      * the VS Code extension's `package.json` and `package-lock.json` (two fields): in `OpenJMLlsp/vscode-extension` run `npm version <version> --no-git-tag-version`.
        The release build runs `npm version` too; a lockfile changed by the build means this step was missed.
      * the expected outputs of `OpenJMLTest/apitests/{exec,fullversion,version}` and `OpenJMLTest/releaseTests/testJmlVersion`
   * To double-check the release (replace `OpenJMLsrc` and `OpenJMLTest` here with the paths to those folders in your working copy):
      * Run a clean build: `make -C OpenJMLsrc clean-release`
      * Run quick tests: `make -C OpenJMLsrc release-test` (~3 min). If these fail, the automated build will fail as well, so any errors do need to be fixed before the next step.
      * Run tests: `make -C OpenJMLTest openjml-test`. These include the release-test above (~3 min), tests of the tutorial examples,
userguide tests, json output tests, and the regular unit tests (a few hours). It is not essential to the automated build that these all pass.
   * `git push` the `master-X` branch of the `OpenJML` repo
   * Soon, a draft release will be shown on the releases page: `https://github.com/OpenJML/OpenJML/releases`; after about 30 minutes, it will be populated with zip files for the platforms being built
      * You can check progress and the presence of any errors by looking at the workflow actions: `https://github.com/OpenJML/OpenJML/actions`
   * Verify that there are releases for all supported OSes -- at least one each of macos and ubuntu
   * Edit the description of the release
   * Press the `Publish` button to make the draft release public
   * Add a tag naming the newly made version to the Specs repository: e.g. in Specs, `git tag V21-0.99`; `git push origin --tags`
   * Edit the `version.txt` file to include a `-dev` appended to the release number, to guard against overwriting the published release; commit (but do not push the change)

If an error was made in the release preparation, delete the draft or public release, fix the problem and redo the release.
   * <b>It is crucial to delete a failed previous release from the releases page, because the release process will not create a new release with the same release number (in case you forgot to update the release number).</b>

The automated release script performs a clean checkout of the OpenJML repo, then builds from scratch on each supported OS, performs a small smoke test of the build, creates a GitHub release, and constructs and uploads the release zip files. The process takes a bit under 30 minutes. Note that the script is automated by a GitHub action, which is in `.github/workflows/build.yml` at the top of the OpenJML repository.

It is unfortunate that occasionally the GitHub action environment can non-deterministically fail during a build. The response is to choose to 
re-run all the jobs. So, do not publish a release until you know that it has succeeded for all the platforms being built and that all of
the build artifacts (the .zip files) are uploaded.

Releases are hosted on github and are no longer hosted on sourceforge.

# Obsolete: Creating releases of the Eclipse and Java 8 based OpenJML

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
