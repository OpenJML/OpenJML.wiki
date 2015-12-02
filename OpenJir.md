# OpenJIR

OpenJIR is an experimental version of [OpenJml] supporting the embedding of JML specifications into class files in the form of [JIR]. 

## Users

  * [Download](https://sourceforge.net/projects/jmlspecs/files/JIR/OpenJIR/) from SF. 
  * Also see the [2010-01-25, official announcement](https://sourceforge.net/mailarchive/message.php?msg_name=96888b671001251458m2ca482cbg8d9b53bd41ccebcc%40mail.gmail.com). 

## Notes for developers

### Preparation

Outside of Eclipse: 

  * Ensure you have OpenJDK6 installed. As of March 2010, the only way to get OpenJDK6 is as a [precompiled binary](http://formalmethods.insttech.washington.edu/files/openjdk6.tgz). There is quite a bit of activity on [MacPorts ticket #20956](https://trac.macports.org/ticket/20956) in early November 2010 attempting to fix this problem. 
  * Download the OpenJIR src+distribution bundle from this distribution folder: [jmlspecs/files/JIR/OpenJIR/](https://sourceforge.net/projects/jmlspecs/files/JIR/OpenJIR/). 
  * Unzip and untar the bundle; this will result in a directory named "openjir". 
    * Inside the src folder, unzip and untar the src bundle. 

### Eclipse Setup: OpenJIR project (only)

The OpenJIR distribution is self-contained. It can be used by end-users outside of Eclipse and by developers who wish to load OpenJIR as a project inside Eclipse. 

In Eclipse, when working from a new workspace: 

  * Under the Preferences: 
    * Team &gt;&gt; SVN: set the "SVN interface" to "SVNKit (pure Java)". 
    * _Java_ &gt;&gt; Compiler: set the JDK Compliance to 1.6. 
    * _Java_ &gt;&gt; _Installed JREs_: 
      * Set "JVM 1.6.x" as your default JRE. 
      * Add a "MacOS X VM" named "JVM OpenJDK6" linked to your OpenJDK6 directory. We typically bind this to the execution environment named "JavaSE-1.6". 

Setting up the "openjir" project in Eclipse: 

  * Create a new project from "openjir": i.e. invoke "New Project" &gt;&gt; "Java Project" &gt;&gt; Create project from existing source: select the openjir folder created earlier. 
  * Open the openjir project properities and ensure that: 
    * The Java compiler compliance level is set to 1.6. 
    * The _Java Build Path_ &gt;&gt; _Libraries_ &gt;&gt; _JRE System Library_: as an "Alternate JRE" select "JVM OpenJDK6" or change the project's execution environment. 

### Eclipse Setup: bringing in OpenJML and the other JIR projects

  * Load and configure the Eclipse OpenJDK project (source:OpenJML/trunk/OpenJDK) 
    * Load via the subversion URL: <https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/OpenJML/trunk/OpenJDK>, **revision 2126**. 
    * Open the project Properties and select Edit on the _Java Build Path_ &gt;&gt; _Libraries_ &gt;&gt; _JRE System Library_: as an "Alternate JRE" select "JVM OpenJDK6" or change the project's execution environment. 
  * The other JIR projects are here: source:JIR/trunk. Load them via the subversion URL <https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/JIR/trunk>. **Note that as of 2010/11/05, we have yet to update these JIR projects and they might not currently build.**
