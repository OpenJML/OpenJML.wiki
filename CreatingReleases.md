# Creating a New OpenJML Release

Creating a new OpenJML release involves two major steps:

1. Creating a distribution 
2. 

## Creating a Distribution 

To Create a distribution you may use the following command in the root of the OpenJML source distribution. Note you must take care to ensure you are in the `master` branch prior to creating a release. 

    # ant -f build-bash.xml release

This will create two files in your current directory.... 

## Publishing the Release

To publish the release, do the following. 

1. Ensure the local repository is in the committed state and there are no pending changes or merges.
2. Create a distribution as detailed in the previous section. 
3. Create a new branch based on your current branch. If this is not a bugfix release (that is, a minor revision to a previous release) the branch you are currently on should be `master`. 

    # git checkout -b vx.x.x

In the above command, you should ensure that 





