# Current Status of JML4

The table below, from Patrice Chalin's group at Concordia, records the current status of the JML4 effort. If you'd like to contribute, please add your initials to the table in the "Lead Dev" column for the row (feature) you wish to work on. An "x" in the box means it's done already. 

**Abbreviations in the header**: _LA_: lexical analysis; _Pa_: parsing; _TR_: type resolution; _SA_: static analysis ("analyze code" in JDT terminology); _Lead Dev_: initials of developer currently working on adding/extending the features. 

**Language Feature Group**
**Feature Group Non-terminal**
**LA**
**Pa**
**AST**
**TR**
**SA**
**RAC**
**Lead Dev**
**Notes**

Modifiers 

nullity modifiers 
x 
x 
x 
x 
x 
x 

ownership modifiers 
x 
x 
x 

visibility mod. 
x 
x 
* 

math mode modifiers 
x 
x 
{code,spec}_{bigint,java,safe}_math 

uninitialized 

model imports 

JmlStatement 

JmlAssertStatement 
x 
x 
x 
x 
x 
* 
* RAC implemented with java assert 

assume-statement 
x 
x 
x 
x 
x 
* 
* RAC implemented with java assert 

set-statement 
x 
x 
x 
x 
[Jlee] 

JmlPrimary 

\result 
x 
x 
x 
x 
x 
x 
RAC needs to be redone 

informal-description 
x 
x 
x 
x 
x 
x 

\fresh() 
x 
x 
x 
resolveType is not complete 

\type() 
x 
x 
x 
x 
[Jlee] 

\old() 
x 
x 
x 
x 
x 
[Jlee] 

quantifiers 
x 
x 
x 
x 
x 
[DMZ] 

unary expressions 

informal description 
x 

others 

JmlUnaryExpression 
\nonnullelements \pre 

\elemtype 
x 
x 
x 
x 
[Jlee] 

\typeof 
x 
x 
x 
x 
[Jlee] 

set comprehensions 
x 
x 
x 
x 
x 
[DMZ] 

EquivalenceExpression 
x 
x 
x 
x 
x 
x 
should be factored out of BinaryExpression into JmlBinaryExpression 

subtypeOperator 
x 
x 
x 
x 
x 
x 
[DMZ] 

TypeBodyDeclaration 

invariant 
x 
x 
x 
x 
x 
x 
static invariants unsupported 

constraint 
x 
x 
x 
[Jlee] constraint_redundantly and constrained-list unimplemented 

represents-decl 
x 
x 
x 
[Chalin] 

initially-clause 
x 
x 
x 
x 
x 
x 
RAC implementation will likely need changing [DMZ] 

axiom-clause 

data groups 
x 
x 
x 

InClause 

MapsIntoClause 
x 
x 
x 

loop annotations 

possibly-annotated-loop 
x 
x 
x 
x 
x 
* 
rac implemented for while loop, not for for and do-while loops 

loop-invariant 
x 
x 
x 
x 
x 
* 

maintaining-keyword 
x 
x 
x 
x 
x 
* 

variant-function 
x 
x 
x 
x 
x 
* 

decreasing-keyword 
x 
x 
x 
x 
x 
* 

class-initializer-decl 

MethodSpecification 

LightweightSpecCase 
x 
x 
x 
x 
x 
x 
see SpecCaseBody group 

Heavyweight 
x 
x 
x 
x 
x 
x 
see SpecCaseBody group. missing visibility check 

SpecCaseBody stuff 
spec-var-decls 

forall-var-decls 

old-var-decls 

redundant-spec 
x 
x 
x 
* 
* 
[Chalin], * I think TR and SA work (has not been tested). 

examples 

RequiresClauseSeq 
x 
x 
x 
x 
x 
x 

EnsuresClause 
x 
x 
x 
x 
x 
x 

AssignableClause 
x 
x 
x 
x 
n/a 
[Jlee] 
adding binding information [Jlee]. revisit analyseCode 

SignalsOnlyClause 
x 
x 
x 
x 
n/a 

SignalsClause 
x 
x 
x 
x 
x 
n/a 

DivergesClause 
x 
x 
x 
x 
x 
[Chalin] 
