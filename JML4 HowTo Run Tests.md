Prerequisites: 

  * You must have [set up Eclipse and your workspace](JML4%20Setup%20Eclipse%2C%20workspace). 

To run the **JML4 tests**: 

  * Select the org.jmlspecs.eclipse.jdt.core.tests project from the Java perspective's Project Explorer tab. 
  * Open the project and navigate to: 

> org.jmlspecs.eclipse.jdt.core.tests &gt;&gt; src &gt;&gt; org.jmlspecs.eclipse.jdt.core.tests 

  * If you do not have ESC4, right click RunJml4_WithoutEsc4_Tests.java and select Run As &gt;&gt; JUnit Test. 

> If you do have ESC4, right click RunJml4Tests.java and select Run As &gt;&gt; JUnit Test. 

To run the **Eclipse JDT tests**: 

  * Find the org.eclipse.jdt.core.tests.model project from the Java perspective's Project Explorer tab. 
  * Open up the project until you reach: 

> org.eclipse.jdt.core.tests.model &gt;&gt; src &gt;&gt; org.eclipse.jdt.core.tests &gt;&gt; RunJDTCoreTests.java. 

  * Right-click on the java file: Run As &gt;&gt; JUnit Plug-in Test. 
  * FYI: test results as of Feb. 20, 2008, expect 
    * Win and/or Cygwin: 1 error and 22 failures (out of about 25000 tests). 
    * Linux: 1 error and 22 failures (out of about 25000 tests). 
    * Mac: (OS X/PPC) 17 errors and 69 failures, and (on Mac OS X/Intel) 1 error and 37 failures [Dan Zimmerman]. 

If you encounter the following error message while attempting to run the Eclipse JDT tests (i.e. no tests are run, you only get this error):   


> Failed to invoke suite(): java.lang.**NoClassDefFoundError**: org/eclipse/jdt/internal/compiler/**IDebugRequestor**   
java.lang.reflect.InvocationTargetException   


Then you need to _remove_ the 1.4 JRE from your list of installed JREs (Windows &gt;&gt; Preferences &gt;&gt; Java &gt;&gt; Installed JREs); i.e. it is insufficient to have a 1.4 JRE in the list but not checked, you need to remove all 1.4 JREs. 
