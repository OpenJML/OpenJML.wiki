JML4 requires a slightly customized version of the JikesPG. Here are the instructions for getting, customizing and building it: 

  * [Get the JikesPG parser generator source](http://www.eclipse.org/jdt/core/howto/generate%20parser/generateParser.html). 
  * Unzip. 
  * Open src/common.h. 
  * Find these source lines: 
        
        #ifdef DOS
        #define IOBUFFER_SIZE 8192
        #else
        #define IOBUFFER_SIZE 65536
        #endif
        

  * And change the lines to: 
        
        #ifdef DOS
        #define IOBUFFER_SIZE 6553600
        #else
        #define IOBUFFER_SIZE 6553600
        #endif
        

  * Save. 
  * Build using: make. 
  * Ensure that you have jikespg (or jikespg.exe under Windows) in your PATH. 
