# SRnS2: Dealing with specs in both _T_`.java` and _T_`.jml`

This page offers a detailed discussion of **SRnS2** which was presented [here](LanguageChangeProposal2009SimplifyingRefinesAndSuffixes). We reproduce the main statement of SRnS2 next: 

> For any given type _T_, JML specification elements be found in both _T_`.java` and _T_`.jml`. What should be done in this case? I propose the following two options:  
  
1\. Let _T_`.jml` take precedence, making it the only source of specification elements for _T_.  
2\. Merge the specification elements in _T_`.java` and _T_`.jml`.  
  
**Definition: Effective Specification.** In either case, let us call the resulting specification the **effective specification** for _T_. 

Point 1 is essentially an alternative to refinement (aka specification merging). Refinement was added to JML fairly early on as an experimental feature and I believe that the community generally agrees that this is a very seldomly used feature. While I do believe in Correctness-by-construction (CbC) and refinement, I do not think that it should be supported as a base feature in a BISL like JML. 

## Points in favor of 1

  * Simplifies JML both from the point of view of end-users and tooling (and this is a good thing! as there are enough complexities for Java developers to deal with in the semantics of Java and the rest of JML). 
    * Side note. Do any of you actually know the details of the mering/refinement rules of JML? E.g. can a model method be refined by giving it a body in the `.jml` file? What happens if a model method is given a body in both the `.java` and the `.jml`? Dropping the idea of refinement will allow us to do away with all these special cases. 

## Points in favor of 2

  * The only advantage I see for 2 is: if ever we are in a situation where there is a `.java` file containing specification elements and we do not want to edit the `.java` file, then we can create a `.jml` file with _only the extra specification elements_ that are needed. That this is true only if there are no errors in the specification elements in the `.java` file. If there are errors, then you're stuck. 

## Discussions

### Spring 2011

Having heard no comments for over a year now, I think we can decide to go with option 1, which it seems is the general agreement. 

### Fall 2009

#### (Superseded by the new proposal 1 above) Proposal 1: Let _T_`.jml` take precedence

A tool would search the spec path, then the source path and finally the class path. If T`.jml` is found first, then this will be used as the sole source of JML for T. If T`.java` is found first, then it will be assumed that any JML associated with T will be contained in T`.java` and no further searching will be performed. 

(This approach is consistent with the philosophy of JIR which can be used to embed JML specification elements into a .class file. The search order would thus be: .class, `.jml` and then `.java`.) 

##### Proposal 1A: Delineating Specifications for Different Java Versions in `.jml` Files

[Zimmerman] Under proposal 1, we would need to do one of three things: 

  1. Have a separate, complete set of spec files for every version of the Java class library. 
  2. Have a base set of spec files for (for instance) Java 1.4, augmented by new, complete spec files for every class that changes in every subsequent Java version. Example: the set of spec files for Java 5 would include spec files for (among other new classes) the `java.util.concurrent` classes and also for every existing class that changed in Java 5. 
  3. Have a single spec file for each class that encompasses the specs for that class as it existed in all versions of the Java class library (or at least, all versions we will support). 

Option 1 seems unmanageable, because of the burden of keeping several versions of each spec file consistent (if an error is discovered in one, it must be changed in all). Option 2, while potentially workable, still requires the duplication of lots of specifications (the Java 1.6 spec of a changed class will likely be a superset of the Java 1.5 spec, and in the absence of some sort of file merging/refinement must contain the entirety of the older spec) and thus has a similar consistency problem, and also requires some sort of spec path search mechanism to allow the compiler to always find "the right spec". 

Option 3, which I personally believe to be the most workable, is to have a single spec file for a given Java class. Inside the spec file would be specification statements, method/field declarations, and modifiers that could be individually tagged if they are only applicable to one, or a subset, of the Java class library versions; this could use the same mechanism as the tagging that has been proposed (and, if I recall correctly, approved) to designate specs as "good for ESC", "good for RAC", "bad for ESC", etc.: a + followed by a comma-separated list of tags. Consider the following annotated example (the full version of the example is attached to this page) for class `java.lang.Math`, which had an incompatible class change and several methods added in the bump from Java 1.4 to Java 5, and several more methods added in the bump to Java 6: 
    
    /*@ nullable_by_default @*/
    // the strictfp modifier was removed in the change to Java 5
    public /*@+Java4 strictfp @*/ final class Math {
      // an axiom that is useful for static checking
      //@+ESC axiom 0.0 < E;
      
      // methods left out
    
      // this method has been there since the beginning
      /*@ public normal_behavior
        @   ensures Double.isNaN(angdeg) <==> Double.isNaN(\result);
        @*/
      public static /*@ pure @*/ double toRadians(double angdeg);
    
       // methods left out
    
       // this method was added in Java 5
       /*@+Java5,NewerJava
         @ public normal_behavior
         @ {|
         @   requires Double.isNaN(d);
         @   ensures Double.isNaN(\result);
         @ also
         @   requires d == 0.0;
         @   ensures \result == d;
         @ also
         @   requires d < 0.0;
         @   ensures \result == -1.0;
         @ also
         @   requires 0.0 < d;
         @   ensures \result == 1.0;
         @ |}
         @*/
      public static /*@ pure @*/ double signum(double d);
    
      // methods left out
    }
    

The exact form of the annotations (for example, is something like "Java5,NewerJava" reasonable to deal with, or do we need a "Java5OrLater" tag, or do we explicitly list "Java5,Java6,Java7" and change the list when new Java comes out) can, of course, be different from what is shown here. 

Doing it this way has the advantage of allowing us to maintain exactly one spec file per class in the Java class library; it may require some acrobatics to deal with conditional Java (rather than JML) syntax such as the `/*@+Java4 strictfp @*/` above, but hopefully that will not be too difficult to handle. 

#### Proposal 2: Specification Merging

If _T_`.jml` and _T_`.java` both contain JML specification elements, then the effective specification of _T_ will be the result of merging the _T_`.java` and _T_`.jml` specification elements, with the _T_`.java` elements assumed to be occurring first. This is best illustrated by an example. 

(What happens in this case once .class files embed specification elements? Would specification merging still occur?) 

##### Example of spec merging of _T_`.java` and _T_`.jml`

Assume that we have the following _T_`.java` and _T_`.jml` files 
    
    T.java:
      public class T {
        //@ invariant I;
    
        //@ requires P;
        //@ ensures Q;
        void m() { ... }
        ...
      }
    
    T.jml:
      public class T {
        //@ invariant I';
    
        /*@ also
          @ requires P';
          @ ensures Q';
          @*/
        void m() { ... }
      }
    

The effective specification of T is: 
    
    T.java:
      public class Tnn {
        //@ invariant I;
        //@ invariant I';
    
        /*@ requires P;
          @ ensures Q;
          @ also
          @ requires P';
          @ ensures Q';
          @*/
        void m() { ... }
        ...
      }
    

  * [Chalin] Personally, I am in favor of proposal 1 because it is much simpler both for the tools to manage and for users to understand because there is a single place to look for the specification of any given type. 

Comments? 

  * [Gary Leavens] I used to be in favor of merging any specifications found in both files, since I thought that would gives us backwards compatibility with the old tool behavior, and merging of specifications seemed to be needed for specification inheritance. However, in thinking about it more carefully, I think that the old tool behavior required us to have a chain of refinements, with an ordering established by "refines" clauses, and that would allow actual refinement, knowing which file's specifications were added to the others (similar to knowing which type is a subtype in inheritance). However, if we don't have the refines clause, we either have to pick a given order to be backwards compatible, or we should just allow specifications in only one of the files. It seems much simpler then to just have specifications in one of the two files, so that means I'm in favor of only taking the specifications from the .jml file in such cases. In other words, I've come around to supporting option/proposal 1 above. 
  * [Gary Leavens] I'm getting ready to record option 1 in the JML reference manual. 
