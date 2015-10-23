# OpenJML setup

The following instructions set up a clean development environment for OpenJML. These instructions are for the Eclipse development environment; they will need to be adapted by the developer for other environments.

## **Create a working copy from github**
The OpenJML source code resides in several repositories. Within a working copy, clones of these repositories are expected to reside in a specific relationship to each other. There are two simple means to create this structure.

### _Using Eclipse_
This option creates all the relevant Eclipse projects directly within a Eclipse workspace
  * Download the Eclipse projectSet.psf file from [here]()
  * Start Eclipse (version Mars or later) with a new workspace of your choice.
  * Activate the File >> Import >> Team >> Team Project Set menu command
  * Enter the URL: http://jmlspecs.sourceforge.net/OpenJML-projectSet.psf
  * Click 'Finish'

### _Using Git commands directly_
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

## **Create the openjml.properties file**
The development environment requires some customization to your local environment. This customization is specified in the file $OPENJML/OpenJML/OpenJML/openjml.properties.
  * Create this file by copying $OPENJML/OpenJML/OpenJML/openjml-template.properties to $OPENJML/OpenJML/OpenJML/openjml.properties and editing it
  * In particular
    * Obtain a copy of Z3 4.3 (not the more recent 4.4) from [here](https://z3.codeplex.com/releases)
    * In openjml.properties, add the (absolute) path to the executable as the value of `openjml.prover.z3_4_3=`

## **Structure of the development environment**

