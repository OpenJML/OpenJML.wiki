# Notes from the JML birds of a feather session at ECOOP, July 29, 2007

Present were Julien Charles, Clement Hurlin, Erik van Wyk, Werner   
Dietl, Peter Mueller, and Gary T. Leavens. (Patrice Chalin was unable   
to make it because the airline lost his luggage.) Thanks to Stephan   
Hermann for providing the room at ECOOP. 

## Tools discussion

We started with an explanation of the various toolsets in use for [JML](http://www.jmlspecs.org/),   
especially discussing the front and techniques used. These include 

JML2 - the common JML tools built on MultiJava,   
JML3 - a port of JML2 to Eclipse, by David Cok, building on public   
interfaces, incomplete,   
JML4 - tools effort from Patrice Chalin's group, building on   
the Eclipse JDT, but not limited to public interfaces, still   
incomplete.   
JML5 - set of Java annotation classes, from Kristina Boysin (Gary's   
student) and Johannes Rieken, part of an experiment at   
determining how well Java 5 annotations could be used for   
JML's syntax   
ESC/Java2 - the extended static checker for Java, which is built on   
its own front-end   
KeY - which supports JML and theorem proving using dynamic logic   
BML - a variant of JML specialized to specifying Java byte code, from INRIA 

A news item is that Werner has done more work on generics in JML2 and   
will be committing soon. The basic remaining thing that does not work   
is lower bounds and wildcards for generics. And parsing generic   
information from byte code files does not work either. He also has   
some sort of eclipse plug-in he will make available soon. He has   
already built facilities to add information to the comment section in   
the Java byte code, which is used for the Universe type system. 

Another news item is that, according to Julien and Clement, Mobius is   
willing to change their front end technology in one or two years. 

Overall the basic goal/requirement is how to make common front-end for   
various JML tools, including scanning, parsing, abstract syntax trees,   
and type checking. An important goal for the JML revitalization   
project is to make this front-end extensible by a different research   
groups for small variants of JML. Ideally, we would also like to be   
able to decouple the JML front end from the underlying Java compiler   
and the IDE. Various possibilities for fulfilling these goals were   
discussed. The main ones were the following. 

JML2. Improving the existing JML2 tools was thought to be a bad   
idea, as the software seems to be too brittle and hard to   
understand. Another problem is that no one is currently maintaining   
the MultiJava compiler that it is based on. 

AspectJ compiler, or ABC. There would be some advantages to using a   
compiler for AspectJ, because AspectJ is a Java extension and its   
compilers already have facilities for before and after advice, which   
would be useful for pre-and post-condition evaluation, and byte code   
editing. This could also give us a way to separate runtime checking   
code from compiled classes, by putting all (or most of) our checking   
code in aspects, separate from compiled interfaces and classes. In   
addition, the ABC compiler is based on Polyglot, which is another   
possibility for extension. It would have research possibilities as   
well. 

Eclipse Java compiler (JDT), which is what is used in JML4. This   
would help us integrate with the Eclipse development environment,   
and has the advantage of being a well maintained up-to-date Java   
compiler. One of the main concerns is that it is evolving very   
quickly. 

Polyglot. Polygon is a source to source translator that can easily   
produce Java put and is designed for language extension. We believe   
that this has already been adapted to Java 1.5, all of this has to   
be confirmed. 

Extensible compiler tools based on attribute grammars. There are   
two of these, one from Erik van Wyk's group in Minnesota (the MELT   
system, <http://www.cs.umn.edu/melt/>) and another from Gorel Hedin's   
group in Sweden (the JastAdd system, <http://jastadd.cs.lth.se/web/>).   
Erik's tool has the advantage that it is designed to produce   
composable extensions that can be combined by end-users (thus a   
system built with it would enable extensions by users after we   
develop JML with it). Erik says the parsing technology is in good   
shape as is the basic entry grammar system, but the support for Java   
is still under development and is only goes through Java 1.4. Some   
error checking (such as definite assignment) is not yet implemented.   
Another problem is that the system outputs Haskell code, although he   
thinks that a simple way to output Java code would not be difficult   
to produce. 

Open JDK, should be seriously considered, according to a separate   
e-mail from David Cok. In a previous conversation Hridesh Rajan had   
said that it was difficult to build, but at this meeting Werner said   
it was easy to build just a compiler in the open JDK. One advantage   
of this is that it is more stable than Eclipse. 

Java COP relies on Java 5 annotations, and is thus not really a   
candidate for the existing JML syntax. Comments were made that Java   
5 annotations are difficult to extend and not easy for users to work   
with. However it may be that some users would like to use them as a   
very lightweight JML syntax, as in Jass. Kristina Boysen's efforts   
will make it possible to evaluate this option more fully. 

A problem is that several tools already rely on the JML2 abstract   
syntax trees (including Jive and KeY), so some way to make it easy to   
migrate to new ASTs would be helpful. We thought a glue layer might   
help with this. 

It was mentioned that Jive has focused on making sure specifications   
are well-defined, but there is no work going on on its verification   
back end at the moment. Arnd has one student working on Jive (but   
mostly writing up results) and Peter Mueller's student Adam Darvas is   
supervising a student working on well-definedness checking. 

Also Peter Mueller has a student translating JML to Boogie PL. Another   
student is working on implementation of ownership transfer as in their   
OOPSLA paper. That work also ensures universe annotations for local   
variable declarations. 

(In later conversations with Patrice Chalin at ECOOP, he described a   
bit more about the JML4 effort (which is also available as a paper).   
Patrice's group has only modified about 10-20 classes in the Eclipse   
JDT. They have not done any work on user interface, but have solely   
concentrated on the core (non-UI) parts. They have already integrated   
ESC/Java2 and are rebuilding the JML RAC (jmlc) in the same framework,   
sharing the same front end. They are not reusing code from JML2 but   
are using the Eclipse JDT ASTs (the internal ones, not the public   
ones). They have built the non-null type system reported at ECOOP   
2007\. Patrice and his group are committed to this approach as their   
way forward. He would be okay with having JML4 hosted on   
sourceforge.net, but wants some control over the architecture and who   
can commit (especially at first), but he's okay with not necessarily   
doing the control himself.) 

(One question is if there is a way to evolve from JML4 to more   
user-extensible architectures, such as using and attribute grammar   
system and the Eclipse IMP instead of the interal JDT structures and   
internal Eclipse JDT UI support.) 

## Examples

A suite of more extensive examples are needed for evaluating testing   
methods, and language designs. (In later discussions at ECOOP with   
people working on static analysis, they have also noted that they   
would need such examples.) 

We thought a version of all known examples should be kept someplace,   
perhaps on the wiki. 

We thought that examples might be encouraged as part of the   
educational efforts and perhaps can be developed as larger class   
projects, or as thesis projects. 

In order to develop larger examples, it's important to have good   
tools. 

(Later, Ralph Johnson suggested that we run a workshop or conference   
where people would be able to publish example specifications   
and nothing else. This could also help with specification of the   
Java Libraries. Perhaps the Grand Challenge repository would be a   
place for this, but a workshop seems possible.) 

## Consortium

We described the JML revitalization effort and its idea of having a   
"JML Consortium" to help manage the language design and coordinate   
tool efforts. In particular, it was mentioned that the Consortium   
could decide when some features are no longer considered to be   
experimental and to what language layers new or formerly experimental   
feature should go into. 

Several names were mentioned for the initial Consortium board. These   
include Gary Leavens, Robby, Yoonsik Cheon, David Naumann, Erik Poll,   
Peter Mueller, Patrice Chalin, Joe Kiniry, Gilles Barthe and/or   
Marieke Huismann, and Arnd Poetzsch-Heffter. After the meeting   
Clement suggested that we should get some industrial members as well   
(and perhaps industrial support for developing JML). 

## Specifying the Java Libraries

An important effort for users is to specify more of the JDK. 

A problem is that the specification of many JDK types seems to be   
roughly duplicated between what works for ESC/Java and what works for   
the JML runtime assertion checker. 

The Mobius project also needs specifications of the Java libraries at   
the BML level. However, they are not doing much for the specification   
of the Java libraries at the moment. 

We didn't come to any agreement on how to deal with the duplication of   
specification text. 

Another problem, pointed out by Patrice Chalin after the BoF, is   
whether to "continue support (or not) of Java 1.4 API specs (which in   
some cases are incompatible with 1.5 API specs)." 

## Modeling Types

Modeling types are types that are used for model fields. Examples are   
the ones in org.jmlspecs.models, such as sets, sequences, bags, and   
relations. Curt commented, and others agreed, that these types are   
critical for JML's approach to specification. 

The basic problem here has been discussed in the specification   
challenges paper by Leavens, Leino, and Mueller. Briefly put, the   
problem is how to specify these types in a way that is useful for   
theorem provers. 

Julien Charles had a FTfJP paper on this. We should look at how   
Krakatoa handles this; it uses axioms to connecto to provers. 

Peter has a paper in SAVCBS 2007 about this that uses methods with   
"maps to" clauses. 

A comment was made that it's fine to keep JML ahead of the verifiers   
in this area. 

## Goals

Everyone agreed with the goal of making extensions to the basic JML   
language and tools easy for researchers. 

One suggestion was that an overall goal should be to get the majority   
of software engineers using formal methods. This depends on having a   
robust tools. 

## Documentation

We need good documentation, both for users and developers. 

Documentation for users should be at several levels, including an   
introductory tutorial, and the reference manual. 

Peter commented that he is never sure where to look things up,   
especially examples of how to specify various things in JML. We   
should look into making sure the reference manual has a complete set   
of examples for all features, especially the ones most commonly used. 

Perhaps the Reference Manual should be on a Wiki, as with the PhP   
manual, where users can add commentary to the basic text but can't   
edit the basic text. 

Jive has the semantics of JML's level 0 in an informal technical   
report. This text could possibly be incorporated into the reference   
manual as more precise documentation for features. (Peter will look   
into that.) 

Documentation for developers (in the JML2 tools) seems to be missing a   
tool architecture overview. One could also use a "how to" document.   
The Java docs are helpful as are the JML specifications. 

## Language Design and Semantic Issues

For concurrency, the Mobius project is doing active work. Their   
starting point was the Rodriguez et al. paper on atomicity support for   
JML from ECOOP 2005. They have since developed extensions of JML for   
a permission system, which would be in addition to the atomicity   
support from that paper. They want to do verification condition   
generation and to have an expressive lanuage. Clement noted that   
Boogie PL has no support for concurrency. 

We also heard about a few other people working on concurrency   
including Wladimir de Lara Araujo Filho and a student working for   
Susan Eisenbach, who is doing a concurrent version of the Universe   
type system. 

For finite state machine specifications and temporal logic several   
people have made extensions to JML. This includes the Auto JML work   
from Erik Poll and others (available from the JML download page), work   
of Yoonsik Cheon and Ashaveena Perumandla, and work of Marieke Huisman   
and others. There is also an unpublished adaption of Kevin Bierhoff   
and Jonathan Aldrich's work on typestates to JML. Gary's student   
Faraz Hussain is also looking into adapting temporal logic   
specifications to JML, and at the ECOOP conference workshops, Suad   
Alagic indicated he would be interested in working on this topic. 

For security, the Mobius group is interested in several things. They   
are looking at resource property guarantees, and especially at secure   
information flow properties. This work is being done at INRIA and   
Darmstadt. Gary pointed out the connection of information flow   
analysis to the nascent "query" proposal to allow observationally pure   
methods (a la Barnett and Naumann's work). 

For invariants, Peter has been working on a translation from Spec# to   
JML and back with respect to the semantics used for invariants. It   
turns out that Spec# is less powerful than the original papers about   
the Boogie methodology, and is commonly used as in JML. In particular   
local expose is similar to JML. Peter still feels there is a growing   
convergence between the two methodologies. 

For the Universe type system, Werner reported that the remaining   
problems in turning Universes on by default in JML are: the Java API   
specifications that would be needed and the need for generic   
Universes. It was suggested that the necessary API specifications   
could be more quickly discovered by actually making the Universe type   
system be turned on by default and seeing what complaints the system   
gives for examples. 

Once the Universe type system is the default in JML, the relevant   
invariants semantics (from the paper by Mueller et al.) can be adopted   
officially. The JML2 checker however, would still need code for   
checking that semantics, including the admissibility and visibility   
conditions. There is a student project at ETH to check visibility. 

We discussed several language extensions (but omitted those that were   
too technical). 

"Let" expressions would allow local definitions within assertions and   
specification expressions. Besides convenience and abbreviation, the   
main use case for this would be refering to array elements, where the   
array itself is in the pre-state, but the index expression should be   
evaluated in the post-state. (That is, \old(a)[i] won't do what   
let j = i in \old(a[j]) does, since the former gets the post-state value of   
a[i], whereas let j = i in \old(a[j]) gets the pre-state value of   
a[j], where j is the post-state value of i.) Curt and others   
suggested we should look at whether a "deep copy" version of \old   
would work, or whether using the forall clause would work. 

The "query" modifier for observational equivalence is parsed in JML2,   
but not implemented. It's use for observationally pure methods   
sounded good to the participants. 

The "refining" and "extract" keywords and the corresponding semantics   
from the forthcoming OOPSLA 2007 paper by Shaner, Leavens, and Naumann   
was okay with the participants. 

An older proposal for allowing specification expressions inside the   
bodies of model methods was thought to be perhaps not needed. The   
thought was that model methods could perhaps be compiled in a way so   
that just their specifications could be used. 

An older proposal for putting all fields in the data group objectState   
by default (if not otherwise put in a datagroup when declared) seemed   
sensible to te participants. Peter noted that if this proposal were   
adopted, then all fields would ultimately be in the objectState data   
group. This also seemed okay, but it made people wonder whether we   
should investigate use cases more closely. 

An older proposal to add \invariant(E) to JML was thought to be   
useful, for example in loops. 

An older proposal to specify the maximum space taken up by an object   
of a given class was thought to be similar to something that Claude   
Marche and Gilles Barthe did on maximum space utilization and relates   
to ownership. 

A proposal to declare immutability by Erik Poll and others sounded   
good to the participants, but Peter wondered if it needs ownership as   
well. 

Julien Charles pointed out that the void pure methods could still have   
control effects, and might therefore be useful for assertions. He   
wondered if JML needed something more than debug statements for   
verification and refinement. This was left unresolved. 
