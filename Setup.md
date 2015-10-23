# OpenJML setup

The following instructions set up a clean development environment for OpenJML. These instructions are for the Eclipse development environment; they will need to be adapted by the developer for other environments.

## Create a working copy from github
The OpenJML source code resides in several repositories. Within a working copy, clones of these repositories are expected to reside in a specific relationship to each other. There are two simple means to create this structure.

### Using Eclipse
This option creates all the relevant Eclipse projects directly within a Eclipse workspace
  * Download the Eclipse projectSet.psf file from [here]()
  * Start Eclipse (version Mars or later) with a new workspace of your choice.
  * Activate the File >> Import >> Team >> Team Project Set menu command
  * Enter the URL: http://jmlspecs.sourceforge.net/OpenJML-projectSet.psf
  * Click 'Finish'

### Using Git commands directly
This option allows you to have the working copy of the code separate from the Eclipse workspace itself.
  * Create and cd to a new directory (designated $OPENJML) that will hold the working copies
  * Execute the commands
`       git clone https://github.com/OpenJML/OpenJML.git`
`       git clone https://github.com/OpenJML/JMLAnnotations.git`
`       git clone https://github.com/OpenJML/OpenJMLDemo.git`
`       git clone https://github.com/OpenJML/Specs.git`
`       git clone https://github.com/OpenJML/OpenJML-UpdateSite.git`
  * Start Eclipse (version Mars or later) in a new workspace
  * Activate the File >> Import menu command
  * Select General >> 'Existing Projects into Workspace', and click 'Next'
  * Enter the path to the $OPENJML directory above as the root directory
  * Make sure that all the projects are selected
  * Click Finish

## Create the openjml.properties file


