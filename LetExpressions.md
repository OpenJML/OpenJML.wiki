# Let Expressions

_This is a proposed extension to JML, tentatively approved at the July 2009 Dagstuhl Seminar, and (Nov. 20, 2009) considered passed._

Let expressions provide a convenient way to declare local constants, which can make expressions in specifications more concise and easier to read. Let expressions are a level 2 feature of JML. 

## Syntax:

_jml-primary_ `::=` _// ... existing jml expressions ..._

> `| (\let` _let-var-decls_ `;` _spec-expression_`)`

_let-var-decls_ `::=` _let-var-decl_ `[ ,` _let-var-decl_ `]` ... 

_let-var-decl_ `::=` `[` _bound-var-modifiers_ `]` _type-spec ident_ `[` _dims_ `]` `=` _initializer_

## Example:

`(\let int sqr = \result * \result; sqr <= n < sqr + 1)`

## Semantics:

Initializers are evaluated in order, left-to-right. 

Declared variable names follow the usual Java rules for shadowing for local variables. That is variables declared in a `\let` expression may shadow fields but may not shadow parameters or other local variables. 

Also like Java, declared variables are in scope for their initializer, all subsequent initializers, and the "body" spec-expression. Like Java, the use of a variable in its own initializer is not well formed (because it runs afoul of Java's definite assignment analysis). This rules out recursive definitions. That is, it is an error to write: 

`(\let double d = d / 2 ; ...)`

One can, however, write expressions like 

`(\let int x = 2, int y = x * 3; x < y)`

where `x` appears in the initializer of `y`. 

The initializer expressions must be side-effect free. 

The type of a \let declaration is just the type of its body spec-expression. 
