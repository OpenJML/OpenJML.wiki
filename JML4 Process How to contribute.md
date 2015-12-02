Tier 1 reviewers/committers strongly encourage all contributors follow the follow process: 

  * Pick one item from the [JML4 ToDo](JML4TODO) page and add your initials in the appropriate table cell. 
    * Post a memo to the Reloaded list to inform others what you plan on working on. 
    * For now, avoid implementing RAC. 
  * Write test cases for your feature (and ensure they fail :). 
    * If you are testing parsing functionality, add your tests to DbcTestCompiler. 
  * Ensure you understand the current design and implementation, if you unsure ask. 
  * Make your changes in **small** increments: aim for less than 500 lines of change. 
    * Work from SVN head. 
    * Make your changes in a manner that is compatible with the design style, design idioms and coding styles of the existing code. 
  * [Run all tests](JML4%20HowTo%20Run%20Tests) and exprot your test results to a file (which will be submitted with your patch later on). Notes: 
    * Run both the JML4 tests (which will include your newly written tests) and the JDT tests. 
    * See the [journal](JML4%20Journal) page for a description of the expected number of test failures. 
  * Do an **SVN Update** JML4 projects. 
  * Sync with repository so that you ca: 
    * **Review all of your code changes**, file by file, delta by delta: ensure that you are not introducing unnecessary changes (e.g. blank lines, temporary code). 
    * As you are review all these changes, create a **ChangeLog.txt** file explaining, in high-level terms, what the nature of each change to each file is. 
  * If you have made any significant code changes during your code review, skip back to "Run all tests" above. 
  * **Create a patch** of your changes. Notes: 
    * Set the patch **Group** to JML4. 
    * Mac developers must use [Subclipse](http://subclipse.tigris.org/) (Subversive creates patches that are not usable by Eclipse). 
  * Create a bundle (zip) containing your 
    * code patch 
    * ChangeLog.txt 
    * Test run export file. 
  * Submit this bundle as a [SourceFourge patch on JML's site](http://sourceforge.net/tracker/?group_id=65346&atid=510631). 
  * Tier 1 reviewers/committers (currently Perry and me) will review the patch and either: 
    * commit the patch as is (or with minor adjustments), acknowledging your contribution, or 
    * send you a list of recommended changes. 
  * In the latter case, integrate the changes, run tests and resubmit the patch (without adding new functionality). 
  * Once the patch is committed you can mark the item done on the [ToDo](JML4TODO) page, and move on to another item :). 

Please keep these points? in mind   
Once level 1 parsing and checking is done we might want to consider using tickets, but until then I believe that the ToDo list should be fine. 

(This page is based on the e-mail send to the Reloaded list, "[Jmlspecs-reloaded] [JML4] reaching level 1 parsing/checking first, and development "process"" on 2008-03-28.) 
