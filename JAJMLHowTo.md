# JAJML How To

## Before You Start

Before you get started with programming and adding features to [JAJML](http://www.jastadd.org) you need to acquaint yourself with JastADD. JastADD is a compiler compiler system that is built on top of the Java programming language. I would suggest reading over the reference manual: <http://jastadd.org/jastadd-reference-manual>. 

Make sure to read the following pages carefully: 

  * <http://jastadd.org/jastadd-reference-manual/abstract-syntax>
  * <http://jastadd.org/jastadd-reference-manual/aspects>
  * <http://jastadd.org/jastadd-reference-manual/attributes>

It's probably a good idea to keep those open while looking into the examples of JastADD. Try and look at them a little bit and try to understand what's going on. 

You will also need to familiarize yourself with lex and yacc type compiler tools. 

JAJML makes use of [jflex](http://jflex.de/manual.html) and [beaver](http://beaver.sourceforge.net/index.html) for the parser generator tools. Knowing lex/yacc style syntax is crucial to making any successful addition to JAJML. 

## Getting Started

Throughout this tutorial I will make references to the addition of the debug statement feature in JML. It's a feature where if you put "//@ debug" at the beginning of a line, that line will online be executed when running with a JML interpreter. It's useful in such cases as printing out debug statements when running with JML, but having them appear as comments to the normal Java compiler. 

When you start your addition to JAJML, the first step is to create some files that will be necessary. These should be created in the root or top level folder of the project. 

For the debug statement these include: 

  * [debug_statement.flex](https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/JAJML/trunk/JAJML/debug_statement.flex)
  * [debug_statement.parser](https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/JAJML/trunk/JAJML/debug_statement.parser)
  * [debug_statement.ast](https://jmlspecs.svn.sourceforge.net/svnroot/jmlspecs/JAJML/trunk/JAJML/debug_statement.ast)

## Flex File

The flex file for the debug statement is fairly simple. 

This is all that's present in the file. It just needs a new token for parsing the debug statements. 
    
    <JMLSINGLE,JMLMULTILINE,JMLDOCCOMMENTSPEC> {
        "debug"                            { enterPredicate(); return sym(Terminals.JMLdebug); }
    }
    

The build.xml file needs to be updated to find this file. Look for where the other .flex files are getting parsed, and add your new one to the list of files. 

## Parser File

While the flex file is pretty straight forward if you're not familiar with a yacc style parser file, this part may be more confusing. 

Here is the example for the debug statement [debug_statment.parser](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs/JAJML/trunk/JAJML/debug_statement.parser?view=markup): 
    
    Stmt statement_without_trailing_substatement = debug_statement.e {: return e; :};
    
    JmlDebugStmt debug_statement = JMLdebug statement_expression.e SEMICOLON {: return new JmlDebugStmt(e); :};
    

The letter after the . is just an identifier to use inside the curly braces. I used e, but if you look at the [Java1.4Frontend](http://svn.jastadd.org/projects/trunk/JastAddJ/Java1.4Frontend/) there are other letters used at times too. statement_without_trailing_substatement was found in the Java 1.4 front end parser. After you create all the rules for your statement, it needs to be added to the parse tree in some location. Because the debug statements are supposed to be one line, statement_without_trailing_substatement seemed like a good place to add it to. The place to add it to will mostly be found by looking at the parser for the Java 1.4 front end. There really isn't a good way to get around going into the Java 1.4 front end. 

When looking at the second line of the statement, JMLdebug is the terminal that was defined in the flex file. After the JMLdebug has been satisfied, it will look for a statement_expression. The statement_expression, again, was found by looking through the Java 1.4 front end. By adding a feature to JAJML, you will become familiar with the JastADD parser for Java 1.4. SEMICOLON is a terminal used for a semicolon declared in the Java front end. Now, you see it returning a class JmlDebugStmt, this class is defined in the *ast file. By returning a JmlDebugStmt instead of an already built-in Java Stmt or something similar that would fit, we are able to add more functionality to it if necessary. This is done through *.jrag files. 

The build.xml file is setup to find all the *.parser files in the main directory. 

## AST File

While the parser runs over the input, it creates an Abstract Syntax Tree (AST). This is a tree containing all the elements of the syntax for the language. For example, an if statement has an expression to evaluate to true or false in Java, and then a block of code is associated with it. The block will be executed if it is evaluated to true, and not if it's evaluated to false. The *.ast file defines the classes present in the AST, and it defines what they contain. 

The JastADD website does a decent job of explaining them, but it also helps to look at the examples in the tutorial and the existing examples in JAJML. <http://jastadd.org/jastadd-reference-manual/abstract-syntax>

Here is the ast file for the debug statement: 
    
    JmlDebugStmt:Stmt ::= Stmt;
    

That's the entire file. This defines the JmlDebugStmt class, and makes it a subclass of the Stmt class. It also says that it contains a Stmt as a child. This was done this way to allow for the "new JmlDebugStmt(e)" to work in the parser file. 

## JRAG Files

The jrag files define functions that will be places on objects in the Abstract Syntax Tree. For small feature additions it's fairly simple to write the jrag files. When it comes to larger additions, they can become much more complex. They can be used to rewrite portions of the AST. While the syntax looks similar to Java they have both different and more keywords than Java. 

These two pages go into all the specifics of jrag files in general. 

  * <http://jastadd.org/jastadd-reference-manual/aspects>
  * <http://jastadd.org/jastadd-reference-manual/attributes>

For JAJML, the first thing to do is implement a toString(StringBuffer s) method. This function should output the command as it would look as if it were 'pretty printed' meaning that it should be properly indented and have proper spacing. This is also needed for the visual AST viewer that is included with JAJML. 

Here is an example of the toString method for the JmlDebugStmt: 
    
    public void ASTNode.singleLine(String keyword, StringBuffer s) {
      String indent = indent();
      s.append(indent);
      s.append("//@ ");
      s.append(keyword);
      s.append(" ");
      if (getNumChild() > 0)
      {
        s.append(getChild(0).toString());
      }
    }
    
    public void JmlDebugStmt.toString(StringBuffer s){
      singleLine("debug", s);
    }
    

## Error Checking

There are several built-in methods for error checking in JAJML. These are inherited from Java 1.4. 

These are the names of the functions that are called on every ASTNode after it's done being parsed. 

  * nameCheck(); 
  * typeCheck(); 
  * accessControl(); 
  * exceptionHandling(); 
  * checkUnreachableStmt(); 
  * definiteAssignment(); 
  * checkModifiers(); 

These are all called in the [ErrorCheck.jrag](http://svn.jastadd.org/projects/trunk/JastAddJ/Java1.4Frontend/ErrorCheck.jrag) file in the [Java1.4Frontend](http://svn.jastadd.org/projects/trunk/JastAddJ/Java1.4Frontend/) project. 

JastADD automatically calls these functions on every ASTNode; you don't have to write calls to subtrees of the AST, that recursion is also done automatically. Now, that doesn't mean that they all need to be implemented. The ASTNode has default implementations for all of these that do nothing. They are there if you want to use them though. For example, if you need to do some type checking, you could implement the typeCheck() function in the appropriate jrag file. 

In the ErrorCheck.jrag file there are also error(String) and warning(String) functions. They both take a string, and will report the current line the ASTNode corresponds to, as well as reporting the error or warning. They are there for convenient error and warning reporting. 

## AST Viewer GUI

There is a GUI tool that will allow you to see the Abstract Syntax Tree in a tree viewer. In the default package there is a class JMLCheckerGUI. This tool will allow you to see the AST by passing the .java (or .jml) file into the class as a commandline parameter. 

## Pretty Print

The pretty print functionality currently has a few odd things about it. 

  * Since it uses the AST to pretty print, everything in the AST does (or doesn't) show up. 
    * The default constructor shows up even if not present 
    * Blank lines are removed 
    * Comments are removed (other than JML statements) 

### Running Pretty Print

Running the Pretty Print capability is as easy getting the AST Viewer GUI up and running. There is a class in the default package called JAJMLPrettyPrint. Run this command the file you want to pretty print as a command line parameter. 

### Adding to the Capability

The main pretty print file is JmlPrettyPrint.jadd. This is where all the toString(StringBuffer sb) functions are located. 

Before writing new toString() functions take a look at [PrettyPrint.jadd](http://svn.jastadd.org/projects/trunk/JastAddJ/Java1.4Frontend/PrettyPrint.jadd) in the JastAdd project. Take a look at the indent() function in particular. The indent function gets called to set the appropriate indent level during the pretty print output. This can cause problems in some cases in the JML Pretty Print capability because Java statements can be used inside of some JML statements that would increase the indentation. 

There are some ways to work around this behavior. If you use the toString() method that doesn't take a StringBuffer as a parameter trim() is called on the output. There are a few other ways that this has been worked around in the JmlPrettyPrint.jadd file. There is a function present on the ASTNode addsIndentationLevel(). If this is set to true, it will cause the indent function to go one level deeper. It may need to be set to false for various Jml constructs. 
    
    eq JmlLightweightSpec.addsIndentationLevel() = false;
    

It may also be required to update the AST in order to parse the Jml in a way to pretty print it. Sometimes Java constructs are used to store Jml statements. For example, before setting up pretty print, JML modifiers such as ghost or model were stored as Java Modifiers in the AST. They needed to be printed out using a different format, so a JmlModifier was added to the AST. This allowed for the necessary change in behavior. Just keep that in mind while looking into pretty print, that the AST may need to be changed. 

### Adding Pretty Print Test Cases

Adding test cases for the pretty print capability was kept as simple as possible. All that it requires is adding a .java and .java-expected file to this directory: JAJML/testFramework/testFiles/pretty_print 

The .java file is a Java source file with JML annotations. The .java-expected file is a properly formatted file with the JML annotations. It is the expected output of the pretty print capability. 
