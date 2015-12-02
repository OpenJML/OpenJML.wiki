Currently, the only "vendor" source that we "mirror" in the JmlSpecs SVN repository is for the JDT Core. Eventually we are likely to mirror some of the test packages as well. 

Prerequisites: 

  * You have already [setup](JML4%20Setup%20Eclipse%2C%20workspace) Eclipse and your workspace. 

Suppose that you want to merge the JDT Core release **$relTag** (e.g. v_827) then: 

  * Update all your projects, in particular: 
    * jml4-utils 
    * org.eclipse.jdt.core 
  * Right-click on org.eclipse.jdt.core, Team &gt;&gt; Merge. 
  * In the Merge dialog: 
    * **Note**: I've had problems lately using Subclipse to merge (it just hangs at 100% but never seems to complete). Hence, instead, I have performed the merge from the command line: e.g. 
            
            cd <org.eclliipse.jdt.core project directory>
            svn merge -r2120:2121 https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/eclipse.org/trunk/org.eclipse.jdt.core
            

    * If the version of Subclipse you are using asks you which kind of merge you want, then select "Merge two different trees". Click Next. 
    * From URL: in the URL change "jml4" to "eclipse.org". Hence you should end up with a URL like: <https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/eclipse.org/trunk/org.eclipse.jdt.core>. 
    * From and To revision numbers. Figure out the range of revision numbers over which the eclipse.org JDT Core release $relTag was brought into svn. To help you figure this out, click on the "Show Log" button. You can see that v_827 was brought in via a single commit resulting in revision 495. Hence in the Merge dialog you would enter 494 and 495 as the From and To revisions respectively. 
    * Click "Merge" 
  * Resolve merge conflicts and delete temporary merge files if a merge conflict was reported. 
    * The SVN Console shows a summary of the merge process, in particular, there is one line per file that was merged. A red line starting with a "C" denotes a conflict. Since the file names are given as hyperlinks, you can click on the file name to open the file that has conflicts. 
    * After you have resolved merge conflicts for a file F, ensure that you delete the temporary files left over from the merge process. These temporary files will be in the same directory as F and will be named F.suffix (where suffix is something like .merge-left, .merge-right and.working-copy. 
  * If org.eclipse.jdt.core/grammar/java.g has changed, then [regenerate the parser](JML4%20HowTo%20Build%20the%20Parser). 
  * Ensure that no problems are reported **Problems** tab. 
    * Merging in a vendor release often causes the test projects (e.g. org.eclipse.jdt.core.tests.builder) to break. Hence you may need to update the version of the test projects (e.g. from v_826 to v_827). To do this select the test projects (often you an select all at the same time), then Team &gt;&gt; Switch to Another Branch or Version. 
  * Edit jml4-utils/misc/jml4+jdttests.psf replacing old revision tags, if any, (e.g. v_826) with the new one (e.g. v_827). 
  * Sync svn projects with the repository. 
  * In the Team Sync perspective: 
    * Review the list of all files that are outgoing. In particular, **ensure that you are not about to commit temporary merge files**! 
    * Look at a diff of org.eclipse.jdt.core/batch/org/eclipse/jdt/internal/compiler/batch/messages.properties. You should see your new $relTag as a difference. 
  * In the Synchronize tab: Click on "Commit All Outgoing Changes" (i.e. the []=&gt; icon). In the Commit to dialog that opens: 
    * Carefully review the list of resources to be committed. Note that sometimes, new files are not checked off. (In particular the temporary merge files are not checked off -- which is a good thing. If you see temporary merge files, cancel this dialog and delete the files). 
    * Provide a **commit message** of the form (replace the underlined text with the values that you used) 

> &gt;&gt; **Merge -r535:536, i.e. eclipse.org IMPORT org.eclipse.jdt.core v_838. Also updated jml4+jdttests.psf.**

  * **IMPORTANT: your commit message must correctly specify the range of revisions used in the merge.** Such information cannot be recovered by inspection of the repository. 
  * Commit**.**
  * Update (since a commit causes directory revision numbers to be updated). 
