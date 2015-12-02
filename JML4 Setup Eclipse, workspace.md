These notes are intended for JML developers willing to test and/or contribute to the JML4 project. 

### Getting and setting up Eclipse

  * Obtain the latest 3.4.0 version of Eclipse (**_not_** 3.4.1 or later) from [here](http://download.eclipse.org/eclipse/downloads/) or [here](http://www.eclipse.org/downloads/). 
  * Install the [Subclipse](http://subclipse.tigris.org/) plug-in, e.g., using the update site: <http://subclipse.tigris.org/update_1.6.x> (See note ![1].) 
  * If you are planning on viewing and/or editing the JDT grammar and you would like syntax highlighting, hyperlinks, etc., then install [gedit_1.0.2](http://downloads.sourceforge.net/jgedit/gedit_1.0.2.jar?use_mirror=easynews). Follow the link to get a jar file, then drop the .jar in your Eclipse plugins directory. (See note ![2].) 

### Setting up your workspace

The following needs to be done **every time** you create a **new workspace**. 

  * Ensure that your default Java runtime for Eclipse is **JDK 1.6**, as follows: 
    * Navigate to Window &gt;&gt; Preferences &gt;&gt; Java ... &gt;&gt; Installed JREs (or Eclipse &gt;&gt; Preferences &gt;&gt; Java ... &gt;&gt; Installed JREs on OS X). 
    * Ensure that you have a [Java 6 JDK](http://java.sun.com/javase/downloads/index.jsp) installed. (This is a **JDK**, _not_ a JRE.) 
    * Select the check box for the jdk1.6 (so that it will be used by default). 
  * Ensure that the compiler compliance level is set to 1.6 (Window &gt;&gt; Preferences &gt;&gt; Java ... &gt;&gt; Compiler). 
  * [_optional_] Open the SVN perspective and add a new SVN repository using the URL: `https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs`

> For more information about JmlSpecs subversion access see [here](http://sourceforge.net/svn/?group_id=65346). (This step is optional because importing the project set file mentioned below will create the necessary CVS and SVN repository entries for you.) 

### Checking out and building JML4

The easiest way to load JML4 and all of the required test files is to: 

  * Download the [jml4+jdttests.psf](http://jmlspecs.svn.sourceforge.net/viewvc/*checkout*/jmlspecs/jml4/trunk/jml4-utils/misc/jml4+jdttests.psf) project set file. (See note ![3].) 
    * When asked for a login and password for the [dev.eclipse.org pserver](EclipseCvsRepository), use login "_anonymous_" and an empty password. 
  * Import this project set file using File &gt;&gt; Import ... Team &gt;&gt; Team Project Set. (See note ![4].) 

### Notes

  * ![1] If your Eclipse does not have the Mylyn plug-in, then you will want to unselect the "integration with mylar, mylyn, etc" when you get the error concerning the missing org.eclipse.mylar* plug-in. You will have to expand the tree to see the options. 
  * ![2] If you relaunch Eclipse and you do not get syntax highlighting (i.e. color) when viewing java.g, then you need to exit and relaunch Eclipse again, but this time add you might have to provide it with the -clean flag. 
  * ![3] If you're trying to use Eclipse 3.3 still (not recommended), the 3.3 version of the project set file is [jml4+jdttests-3.3.psf](http://jmlspecs.svn.sourceforge.net/viewvc/*checkout*/jmlspecs/jml4/branches/3.3/jml4-utils/misc/jml4%2Bjdttests-3.3.psf). 
  * ![4] Sometimes, there is a feature interaction problem with certain versions of Eclipse 3.4 and the Subclipse plug-in such that the projects in a project set file do not load in one go. Here is the workaround in case the problem persists in your environment: 
    * Do _not_ check the "Run the import in the background" checkbox. Instead click "Finish", which will load only _one_ svn project. 
    * After this project is loaded, click on "Finish" again; when prompted whether you want to replace the already loaded project select "No to all". 
    * Repeat this process as many times as needed (which is currently should be 5 or 6, i.e. the number of projects that are under svn). 
