These instructions are intended for JML4 developers. They will guide you in obtaining and testing the JDT using Eclipse's Junit tests. 

  * Open the CVS perspective and insert [Eclipse's CVS repository](EclipseCvsRepository). Use anonymous as the login with an empty password. Use pserver mode. 
  * You need to checkout the following projects: 
    * **org.eclipse.core.resources - HEAD**
    * **org.eclipse.core.tests.harness - HEAD**
    * **org.eclipse.core.tests.resources - HEAD** (actually v20070723 was needed to test v_772a_R33x for Eclipse 3.3) 
    * **org.eclipse.debug.core - HEAD**
    * **org.eclipse.test.performance - HEAD**
    * **org.eclipse.jdt.core.tests.builder - version specific**. 
    * **org.eclipse.jdt.core.tests.compiler - version specific**. 
    * **org.eclipse.jdt.core.tests.model - version specific**. 
    * **org.eclipse.jdt.core.tests.performance - version specific**
  * To know which "**version specific**" version is required please check the table in the [JML4 Repository](JML4%20Repository) page. In particular you need to match the JML4 version (under column "Eclipse JDT CVS tag...") with Eclipse's tag (under column "Eclipse JDT CVS tag"). As of 2007-09-19 this tag is v_772a_R33x. 
    * When doing a checkout of a particular version in Eclipse's CVS perspective, use "Check Out As ...", then click "Next" twice, and when you get to "select a tag" type the tag (as described above) in the dialog box, and then be sure to click the "Refresh Tags" button. You should then see a version matching that tag; click on that to select it, and then click on "Finish". To confirm you have a particular version, when you are looking at the package explorer view (in the Java perspective), you should see the tag listed to the right of the package name. If you don't see a tag, you got the HEAD version. 
  * To run the JDT tests navigate to: 
    * org.eclipse.jdt.core.tests.model -&gt; src -&gt; org.eclipse.jdt.core.tests -&gt; RunJDTCoreTests.java 
  * Right click on that file and select **Run As -&gt; JUnit Plug-in Test**. All tests should go through but 9. 
