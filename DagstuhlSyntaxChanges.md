# Syntax Changes Proposed at the 2009 Dagstuhl Seminar

## Represents Clause Separator

This proposal, originally from Patrice Chalin, is to deprecate the syntax: 

_represents-clause_ ::= _represents-keyword_ _store-ref-expression_ &lt;\- _spec-expression_ ; 

and to instead only support the syntax that uses the equals sign: 

_represents-clause_ ::= _represents-keyword_ _store-ref-expression_ = _spec-expression_ ; 

(This change has already been recorded in the JML Reference Manual.) 

## Lock Ordering Operators

This proposal, from David Cok, is to replace the old lock ordering operators, &lt; and &lt;=, with new syntax, namely &lt;# and &lt;#=. The reason for this is that the &lt; and &lt;= operators become ambiguous in the presence of autounboxing in current versions of Java (5 and up). 

(This change has already been recorded in the JML Reference Manual.) 
