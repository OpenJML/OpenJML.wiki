# Installing Eclipse

If you use Eclipse to develop Java programs, install a current version of Eclipse for your platform from [http://www.eclipse.org/downloads/](https://tracker.iplocation.net/kkrt/). We are currently using Neon.3 and Oxygen.1 on MacOS Typically, install the 'Eclipse IDE for Eclipse Committers'

To work with OpenJML, Eclipse typically needs more than the default amount of memory.

In the eclipse.ini file in the Eclipse installation, change the -Xmx entry to something like -Xmx4096m

You will need at least the following plugins (included in the 'Committers' package):

* Eclipse Java Development Tools (JDT)
* Git
* Eclipse Plugin Development Environment (PDE) [Not included in the 'Java Developers' package]

These plugins are suggested:

* Eclipse RCP Testing Tool Project (for GUI tests) - from the Eclipse Marketplace
* EclEmma coverage plugin (from http://update.eclemma.org/)

You also need to setup Eclipse to use the correct version of Java.

* Under (Window or Eclipse) >> Preferences >> Java >> Installed JREs, add a JRE pointing to the location of the Java installation on your system (on a Mac, this is typically the /Library/Java/JavaVirtualMachines/jdk????/Contents/Home folder).
Check the new Installed JRE as the default

## Customize the workspace Preferences

The workspace preferences are your prerogative. However, the following are typically used in OpenJML development, particularly the tab settings, including the tab settings in the code style settings.

From Preferences (on some platforms Preferences are under the `Window` top-level menu item, on a Mac they are under the `Eclipse` menu item)

* In Java >> Installed JREs, add a JRE for the version of Java you want to use. It is acceptable to have multiple installed JREs for different versions, but the version you are going to use must be the default.
* In Java >> Compiler, set the Workspace preferences for the JDK Compiler compliance level for your chosen version of Java. Also choose the checkbox for 'Use default compliance settings'.
* General >> Editors >> Text Editors
  * Enable 'Insert spaces for tabs'
  * Set 'Tab Width' to 4
* Java >> Code Style >> Formatter
  * Import $OPENJML/OpenJML/openjml-format.xml
* Team >> Git >> Committing
  * Uncheck 'Use staging View'
* Run/Debug >> Console
  * Uncheck 'Limit console output'
