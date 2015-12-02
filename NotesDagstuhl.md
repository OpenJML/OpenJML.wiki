## Summary of discussion on semantic and syntactic issues for JML Dagstuhl, July 14, 2009

In []-brackets it is said what is decided, or who is responsible for incorporating the necessary changes, and/or to take the necessary   
actions. 

As a follow-up, Gary will assign responsibilities to issues that we have agreed upon and have not been documented, and to complete missing   
parts in the reference manual   
_[Gary]_

\- Objects should have a ghost field 'created', quantification ranges over all objects, also those that are not-yet-created. For immutable   
objects (e.g. Integer objects) it is unnatural to restrict only to created objects. If one wishes to exclude non-created objects from the   
quantification, this can be done explicitly by specifying a range for the quantification.   
Some issues remain, e.g. what happens if an object is created in a specification -- for example: `new Integer(5).value == 5 & (\exists Integer o; o.value == 5)`.   
_[Richard and Mattias will write a white paper discussing these issues.]_ See [ObjectCreated], for the details. 

\- What should be returned by \elemtype(null) and \elemtype(nonArray). In fact, arguments of \elemtype should be type,   
not expression.   
_[David will study the possibilities - in combination with \TYPE, see below]_

\- Privacy restrictions on specifications, cf. paper by Leavens and Mueller, 2007.   
_[All should study the paper]_ See the paper at <http://dx.doi.org/10.1109/ICSE.2007.44> or <ftp://ftp.cs.iastate.edu/pub/techreports/TR06-28/TR.pdf> for the preprint. 

\- Use relevant semantics for framing and invariants   
_[Peter Muller]_ See <http://dx.doi.org/10.1016/j.scico.2006.03.001> for a paper that summarizes this, and <ftp://ftp.cs.iastate.edu/pub/techreports/TR06-28/TR.pdf> for a preprint of it. 

\- User-visible JML syntax   
Starting point: classic JML   
Modifiers like pure will be replaced with annotations, available in the class file. The old modifiers will be deprecated by the tools. (Some discussion followed whether this would be a problem for 1.4 or JavaCard, but there should be workarounds).   
_[The OpenJML implementors]_

\- Suggestion to replace model and represents clauses with methods   
_[On hold]_

\- Replace keywords \oper with JML.$oper()   
_[On hold for now, Patrice might look into this]_

\- General method for adding tool-specific extensions   
Proposal to use the following syntax `//-ESC@` ... means annotation in by default, but ignored for ESC   
-ESC-RAC@ ... in by default, but ignored by ESC/RAC 

`//+ESC@` ... annotation out by default, but used by ESC 

etc. 

A similar mechanism can be used to tag tool-specific hints.   
_[David will propose a detailed description]_

But creates lots of discussion   
Bernhard asks whether a precondition should always be checked for any method call (in KeY, the user can also choose to inline the code). 

Dave Naumann points out that there is a difference between 'correctness' and 'modular correctness'. Modular correctness requires the precondition always to be verified, but is it always necessary to target modular correctness. _[This discussion should probably be followed up upon]_

\- Prohibit using pre-state values of instance fields of object in object's constructor in its specification.   
_[Gary]_ See [ConstructorPreconditions] for details 

\- Loosen rules for \sum and \product to allow expressions of type   
\bigint and \real._   
_[Dan will make a proposal]_ See [QuantifierChanges] for the details. _

\- Loosen rules for \min and \max for general comparable operator   
_[Dan will make a proposal]_ See [QuantifierChanges] for the details. 

\- \TYPE should not be equal to java.lang.Class (this is incorrect when using generic)   
_[David will make a proposal, together with the \elemtype issue]_

\- Should \TYPE, \bigint and \real be primitive types? And should we have autoboxing for them? Another possibility is to make them reference types, but allow special infix operators like +. But then what about equality ==?   
Patrice says that \bigint and \real should be considered as primitive types.   
See the paper: P. Chalin, “[JML Support for Primitive Arbitrary Precision Numeric Types: Definition and Semantics](http://www.jot.fm/issues/issue_2004_06/article3.pdf)”, Journal of Object Technology, 3(6):57-79, 2004. 

### Decisions, But Perhaps Not Recorded in the Reference Manual

\- Method call must satisfy precondition of receiver's static type (to make dynamic checking closer to static checking)   
_[Decided]_

\- Simplify set of suffixes   
Only .java/.class and .jml suffix supported.   
.jml-files contain specifications for library classes   
The refine and refines keywords and their associated clauses to be removed from JML.   
.java/.class and .jml file are combined   
Multiple X.jml files are considered an error.   
_[Decided]_ See [SimplifyingRefinesAndSuffixes](LanguageChangeProposal2009SimplifyingRefinesAndSuffixes) for the details. 

\- Let-declarations added to the language as a level 2 construct   
Syntax: (\let declarators; spec-expr)   
_[Decided, thanks to Curtis Clifton]_ See [LetExpressions], for the details. 

### Decided and Recorded in the Reference Manual

\- Functional represents clause only can be written with =, &lt;\- is deprecated.   
_[Decided, thanks to Patrice, and recorded in the Reference Manual]_ See [DagstuhlSyntaxChanges] for the details. 

\- Syntax for lock ordering changed to &lt;# and &lt;#=.   
_[Decided, thanks to David, and recorded in the Reference Manual]_ See [DagstuhlSyntaxChanges] for the details. 

\- Set comprehensions can use both contains() and has()   
_[Decided: decision recoreded by Dan]_ This has already been recorded in section 11.5 of the JML Reference Manual. 

### Decided to Make No Changes

\- Replace method specifications with @JML("...") and generally use Java 5 annotations   
_[Decision: we will not do this - at least for now]_

\- Should we allow specification expressions inside the body of model methods. It is unclear whether this is needed, because this can be   
written in the specification of the model method.   
_[Decision: Do not allow this for now]_

\- Should invariant be enforced for a method call in the constructor?   
_[Decision: this is what we want, do not change this]_   
If an invariant does not hold yet, when invoking a method from the constructor, you can always specify this explicitly by using a ghost   
field "dented". 

James is concerned about name spaces, but most people think this will   
not be a problem. 
