As was mentioned above, here is an approximate log/script of how I set things up in the first place (FYI): 
    
    # Setup log
    
    export jmlsvn=https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs
    export jml4wksp=~/jml4wksp
    cd $jml4wksp
    
    mkdir wksp; cd wksp
    
    #
    # JML4:
    #
    mkdir jml4/{,trunk,branches,tags}
    svn import -m "jml4: initial import of empty directory structure" jml4 $jmlsvn/jml4
    
    cd jml4/trunk
    cvs -d /thesis/c/chalin/dsrg/jml4cvsrep/ export -r HEAD jml4 org.jmlspecs.eclipse.jdt.core.tests.nonnull org.jmlspecs.eclipse.jdt.ui
    
    export proj=jml4-utils
    svn import -m "jml4/$proj: initial import" $proj $jmlsvn/jml4/trunk/$proj
    export proj=org.jmlspecs.eclipse.jdt.core.tests.nonnull
    svn import -m "jml4/$proj: initial import" $proj $jmlsvn/jml4/trunk/$proj
    export proj=org.jmlspecs.eclipse.jdt.ui
    svn import -m "jml4/$proj: initial import" $proj $jmlsvn/jml4/trunk/$proj
    
    #
    # Eclipse.org
    #
    mkdir eclipse.org/{,trunk,branches,tags}
    
    export proj=eclipse.org
    svn import -m "Project 'eclipse.org' project used to hold (unmodified), source from Eclipse.org: initial directory structure" $proj $jmlsvn/$proj
    
    cd eclipse.org/trunk
    cvs -d:pserver:anonymous@dev.eclipse.org:/cvsroot/eclipse export -r R3_3 org.eclipse.jdt.core
    
    export proj=org.eclipse.jdt.core
    svn import -m "eclipse.org $proj R3_3" $proj $jmlsvn/eclipse.org/trunk/$proj
    
    svn copy eclipse.org/trunk eclipse.org/tags/3.3
    commit -m "Tagging eclipse.org/trunk as 3.3"
    # svn copy eclipse.org/trunk eclipse.org/branches/3.3
    svn copy $jmlsvn/eclipse.org/trunk $jmlsvn/eclipse.org/branches/3.3 -m "Branch 3.3 for eclipse.org created"
    
    #
    # Link Eclipse.org to jml4
    #
    export proj=org.eclipse.jdt.core
    export msg="jml4/$proj base set to eclipse.org 3.3 version"
    svn copy $jmlsvn/eclipse.org/branches/3.3/$proj  $jmlsvn/jml4/trunk/$proj -m "$msg"
    
    cd to some other dir
    cvs -d /thesis/c/chalin/dsrg/jml4cvsrep export -r HEAD $proj
    
    # clobber the R3_3 version with ours
    cp -R <other-dir>/org.eclipse.jdt.core $jmlsvn/jml4/trunk
    # Check things out ...
    svn status
    # Add files that need to be added ...
    svn add jml4/trunk/org.eclipse.jdt.core/grammar/Jml.g
    svn add jml4/trunk/org.eclipse.jdt.core/compiler/org/jmlspecs
    
    svn commit -m "..."
    
    export msg="Tagging jml4/trunk as 3.3"
    svn copy $jmlsvn/jml4/trunk $jmlsvn/jml4/tags/3.3 -m "$msg"
    export msg="Branch 3.3 for jml4"
    svn copy $jmlsvn/jml4/trunk $jmlsvn/jml4/branches/3.3 -m "$msg"
    
    # ... then moved on to merge in v_772_R33x
    
