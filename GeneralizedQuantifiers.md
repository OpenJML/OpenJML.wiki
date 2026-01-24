---
A NOTE ON THE SEMANTICS OF GENERALIZED QUANTIFIERS
---
(unknown author)

The syntax of quantified expressions in JML [found in section 12.4.24
of the JML Reference Manual] is:

spec-quantified-expr ::= ( quantifier quantified-var-decls ;
                           [ [ predicate ] ; ]
                           spec-expression )
quantifier ::= \forall | \exists
        | \max | \min | \num_of | \product | \sum
quantified-var-decls ::= [ bound-var-modifiers ] type-spec quantified-var-declarator
                         [ , quantified-var-declarator ] ...
quantified-var-declarator ::= ident [ dims ]
spec-variable-declarators ::= spec-variable-declarator
                          [ , spec-variable-declarator ] ...
spec-variable-declarator ::= ident [ dims ]
                             [ = spec-initializer ]
spec-array-initializer ::= { [ spec-initializer
             [ , spec-initializer ] ... [ , ] ] }
spec-initializer ::= spec-expression
        | spec-array-initializer
bound-var-modifiers ::= non_null | nullable

In this note I am discussing the semantics of the quantifiers \max,
\min, \num_of, \product, and \sum, which will be referred to as
"generalized quantifiers" below.


GOALS

We have the following goals for this semantics:

(G1) There should be a precise definition of when a
spec-quantified-expr that uses a generalized quantifier is
well-defined (and ill-defined). This definition should correspond
to RAC in the sense that if the expression is well-defined, then there
would be no (reachable/reasonable) execution context in which RAC
would throw a Runtime exception.

(G2) Determining the meaning of a spec-quantified-expr that uses a generalized
quantifier should not involve solving any difficult computational
problems or proofs.  For example, it should not be expected that a
tool will be able to manipulate the order of addition or
multiplication to show that a result has a particular value.


SEMANTICS

[We seem to have reached a decision that specification expressions
involving numeric types are to be computed using infinite precision
mathematical arithmetic (i.e., with \bigint or \real).  So let us
adapt the semantics from the JML Reference Manual, section 12.4.24.2
(Generalized Quantifiers) as follows.]

Well-definedness

Each expression has rules for when it is well-defined [these should be
listed somewhere and a cross-reference put here]. Assuming that an
expression type checks, then if it is not well-defined it is
ill-defined. Ill-defined expressions should generate warnings (or
errors) in static verification and should either not be compiled or
should throw runtime exceptions during RAC.

In a spec-quantified expression of the form (Q T x; R(x); P(x)),
where Q is a quantifier, R(x) is the range predicate, and P(x) is the
spec-expression that constitutes the expression's body, R(x) must be
well-defined for all possible x of type T and whenever R(x) holds,
then P(x) must be well-defined.

Max, Min, Product, and Sum

The quantifiers \max, \min, \product, and \sum, are generalized
quantifiers that return the maximum, minimum, product, or sum of the
values of the expressions given, where the variables satisfy the given
range. The expression in the body must be of a numeric type,
such as int or double; the type of the quantified expression as a
whole is the type of its body. For example, the following equations
are all true (see chapter 3 of [Cohen90]): 
 	
  (\sum int i; 0 <= i && i < 5; i) == 0 + 1 + 2 + 3 + 4
  (\product int i; 0 < i && i < 5; i) == 1 * 2 * 3 * 4
  (\max int i; 0 <= i && i < 5; i) == 4
  (\min int i; 0 <= i && i < 5; i-1) == -1

For computing the value of a sum or product, mathematical (\bigint or
\real) arithmetic is used. The value of the expression as a whole is
then coerced to the type of the expression's body using the arithmetic
mode in force. For example, in Java, floating point numbers use the
IEEE 754 standard, and thus when an overflow occurs, the body type's
positive or negative infinity is returned.  For example the following is true:

  (\product int i; 2 <= i && i < 100; i * 1.0e38f)
    == Float.POSITIVE_INFINITY

However, Java integers wrap on overflow, thus the following is true:
 	
  (\sum int i; i == Integer.MAX_VALUE || i == 1; i)
    == Integer.MAX_VALUE + 1
    == Integer.MIN_VALUE

Thus if Java math mode is in effect, Integer.MIN_VALUE will be the
result. However, if safe math mode is in effect, then the expression
is ill-defined.

When the range predicate is not satisfiable, the sum is 0 and the
product is 1; for example: 
 	
  (\sum long i; false; i) == 0L
  (\product double d; false; d*d) == 1.0

For \max and \min whose body type is float or double, if the range
predicate is not satisfiable, then the result is the type's negative
infinity for \max and the type's positive infinity for min.
If the range predicate is not satisfiable and the body has an integer
type (byte, int, or long), then the result is undefined (so the whole
expression is ill-defined).

Numerical Quantifier

The numerical quantifier, \num_of, returns the number of values for
its variables for which the range and the expression in its body are
true. The body must have type boolean, and the entire quantified
expression has type long. The meaning of this quantifier is defined by
the following equation (see p. 57 of [Cohen90]). 
 	
  (\num_of T x; R(x); P(x)) == (\sum T x; R(x) && P(x); 1L)

Thus, the \num_of expression is well-defined (or ill-defined)
precisely when the corresponding \sum expression is well-defined (or
ill-defined). 
