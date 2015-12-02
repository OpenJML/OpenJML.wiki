# JML Intermediate Representation (JIR)

The JML Intermediate Representation offers a means of: 

  * Decoupling JML tooling back-ends (which are active subjects of research), from JML tooling front-ends (which are a lot of work to develop and maintain and unrelated to verification research). 
  * Embedding JML specifications into class files using standard Java language features. 

JIR related papers include: 

  * Patrice Chalin, Robby, P. R. James, J. Lee, and G. Karabotsos, ** “[Towards an Industrial Grade IVE for Java and Next Generation Research Platform for JML](http://goo.gl/2EAKjf)” **, _Int. J. on Software Tools for Technology Transfer_ (STTT), 12(6): 429-446, 2010 ([Preprint](http://people.cis.ksu.edu/~chalin/paper/ChalinEtAl10-STTT-v7j2.pdf) last updated: January, 2010). [Springer page](http://link.springer.com/article/10.1007%2Fs10009-010-0164-8). 
  * Robby and P. Chalin, “[Preliminary Design of a Unified JML Representation and Software Infrastructure](http://jmleclipse.projects.cis.ksu.edu/sites/jmleclipse.projects.cis.ksu.edu/files/SAnToS-TR2009-04-01.pdf)”. Proceedings of the 11th Workshop on Formal Techniques for Java-like Programs (FTfJP'09), Genova, Italy, July, 2009. 

Tools currently supporting JIR: 

  * [OpenJir]. 
    * A [tutorial](http://jmleclipse.projects.cis.ksu.edu/sites/jmleclipse.projects.cis.ksu.edu/files/JIR_tutorial.pdf) on using OpenJIR. 
  * [JmlEclipse]. 

Backends currently making use of JIR: 

  * [Sireum/Kiasan for Java](http://www.sireum.org/?q=node/21), [Robby](http://people.cis.ksu.edu/~robby/Home.html) ([SAnToS](http://santos.cis.ksu.edu/)). 
