This page present a version of the JML grammar. Adapting to the JikesPG LALR parser generator has been more challenging than we had expected. 

### A.5 Type Specifications
    
    jml-declaration ::= modifiers jml-type-invariant
            | modifiers history-constraint
            | modifiers represents-decl
            | modifiers initially-clause
            | modifiers monitors-for-clause
            | modifiers readable-if-clause
            | modifiers writable-if-clause
            | axiom-clause
    jml-type-invariant ::= invariant-keyword predicate ;
    invariant-keyword ::= 'invariant' | 'invariant_redundantly'
    history-constraint ::= constraint-keyword predicate [ for constrained-list ] ;
    constraint-keyword ::= constraint | constraint_redundantly
    constrained-list ::= method-name-list | \everything
    method-name-list ::= method-name [ , method-name ] …
    method-name ::= method-ref [ ( [ param-disambig-list ] ) ] | method-ref-start . *
    method-ref ::= method-ref-start [ . method-ref-rest ] …
            | new reference-type
    method-ref-start ::=  super | this | ident
    method-ref-rest ::=  this | ident
    param-disambig-list ::= param-disambig [ , param-disambig ] …
    param-disambig ::= type-spec [ ident [ dims ] ]
    represents-decl ::= represents-keyword store-ref-expression
                        l-arrow-or-eq spec-expression ;
            | represents-keyword store-ref-expression \such_that
              predicate ;
    represents-keyword ::= represents | represents_redundantly
    l-arrow-or-eq ::= <- | =
    initially-clause ::= initially predicate ;
    axiom-clause ::= axiom predicate ;
    readable-if-clause ::= readable ident if predicate ;
    writable-if-clause ::= writable ident if predicate ;
    monitors-for-clause ::= monitors_for ident
                            l-arrow-or-eq spec-expression-list ;
    

### A.6 Method Specifications (JML4 Proposal)

Some non-terminals from the original [JML Reference Manual Grammar](http://www.eecs.ucf.edu/%7Eleavens/JML/jmlrefman/jmlrefman_toc.html) are used as defined there: 

  * [jml-compound-statement](http://www.eecs.ucf.edu/%7Eleavens/JML/jmlrefman/jmlrefman_21.html#jml-compound-statement). 
  * [redundant-spec](http://www.eecs.ucf.edu/%7Eleavens/JML/jmlrefman/jmlrefman_21.html#redundant-spec%7Credundant-spec). 
    
    method-specification ::= ['also'] ( spec-case-seq [ method-spec-redundant-part ] | method-spec-redundant-part )
    spec-case-seq ::= spec-case [ 'also' spec-case ] ...
    spec-case ::= lightweight-spec-case | heavyweight-spec-case | model-program
    lightweight-spec-case ::= spec-case-body
    spec-case-body ::= [ forall-var-decls ] ( spec-case-header [ spec-case-rest ] | spec-case-rest )
    spec-case-header ::= ( old-var-declarator | requires-clause ) ...
    spec-case-rest ::= spec-case-rest-clause ... | spec-case-block
    spec-case-block ::= '{|' spec-case-body [ 'also' spec-case-body ] ... '|}'
    spec-case-rest-clause ::= assignable-clause | captures-clause | diverges-clause
            | duration-clause | ensures-clause | signals-only-clause | signals-clause
            | when-clause | working-space-clause
    heavyweight-spec-case ::= [ java-visibility-keyword ] [ 'code' ] behavior-keyword spec-case-body
    model-program ::= [ java-visibility-keyword ] [ 'code' ] 'model_program' jml-compound-statement
    
    requires-clause ::= requires-keyword ( predicate | '\not_specified' | '\same' ) ';'
    ensures-clause ::= ensures-keyword ( predicate | '\not_specified' ) ';'
    signals-clause ::= signals-keyword '(' reference-type [ ident ] ')' [ predicate | '\not_specified' ] ';'
    signals-only-clause ::= signals-only-keyword ( '\nothing' | reference-type [ ',' reference-type ] ... ) ';'
    diverges-clause ::= diverges-keyword ( predicate | '\not_specified' ) ';'
    when-clause ::= when-keyword ( predicate | '\not_specified' ) ';'
    assignable-clause ::= assignable-keyword store-ref-list ';'
    accessible-clause ::= accessible-keyword store-ref-list ';'
    callable-clause ::= callable-keyword callable-methods-list ';'
    callable-methods-list ::= method-name-list | store-ref-keyword
    measured-clause ::= measured-by-keyword '\not_specified' ';' | measured-by-keyword spec-expression [ 'if' predicate ] ';'
    captures-clause ::= captures-keyword store-ref-list ';'
    working-space-clause ::= working-space-keyword '\not_specified' ';' | working-space-keyword spec-expression [ 'if' predicate ] ';'
    duration-clause ::= duration-keyword '\not_specified' ';' | duration-keyword spec-expression [ 'if' predicate ] ';'
    
    method-spec-redundant-part ::= (* see definition of redundant-spec in the JML Reference Manual *)
    
    forall-var-decls ::= forall-var-declarator [ forall-var-declarator ] ...
    forall-var-declarator ::= 'forall' [ bound-var-modifiers ] quantified-var-declarator ;
    old-var-decls ::= old-var-declarator [ old-var-declarator ] ...
    old-var-declarator ::= 'old' [ bound-var-modifiers ] type-spec spec-variable-declarators ;
    
    ### Keywords
    behavior-keyword ::= 'behavior' | 'normal_behavior' | 'exceptional_behavior' | 'behaviour' | 'normal_behaviour' | 'exceptional_behaviour'
    java-visibility-keyword ::= 'public' | 'protected' | 'private'
    requires-keyword ::= 'requires' | 'pre' | 'requires_redundantly' | 'pre_redundantly'
    ensures-keyword ::= 'ensures' | 'post' | 'ensures_redundantly' | 'post_redundantly'
    signals-keyword ::= 'signals' | 'signals_redundantly' | 'exsures' | 'exsures_redundantly'
    signals-only-keyword ::= 'signals_only' | 'signals_only_redundantly'
    diverges-keyword ::= 'diverges' | 'diverges_redundantly'
    when-keyword ::= 'when' | 'when_redundantly'
    assignable-keyword ::= 'assignable' | 'assignable_redundantly'
             | 'modifiable' | 'modifiable_redundantly'
             | 'modifies' | 'modifies_redundantly'
    accessible-keyword ::= 'accessible' | 'accessible_redundantly'
    callable-keyword ::= 'callable' | 'callable_redundantly'
    measured-by-keyword ::= 'measured_by' | 'measured_by_redundantly'
    captures-keyword ::= 'captures' | 'captures_redundantly'
    working-space-keyword ::= 'working_space' | 'working_space_redundantly'
    duration-keyword ::= 'duration' | 'duration_redundantly'
    

### A.8 Predicates and Specification Expressions
    
    predicate ::= jml-expression
    jml-expression ::= (* a Java expression or one of the JML-specific expressions *)
    
