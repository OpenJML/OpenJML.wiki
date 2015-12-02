# Preserve Semantics

Should Specification Refactorings preserve the semantics of the specification? 

## Definition of Refactoring

Refactoring (noun): a change made to the internal structure of software to make it easier to understand and cheaper to modify without changing its observable behavior. _(Fowler)_

## Goals of Refactoring _(Fowler)_

  * Improve the design of software 
  * Make software easier to understand 
  * Help you find bugs 
  * Help You program faster 

## When to Refactor _(Fowler)_

  * To add function 
    * Refactor the code to make it more understandable 
    * Refactor the design to make it easier to extend for the added function 
  * To fix a bug 
    * Refactor the code to make it more understandable 
  * As part of a code review 

## Question

Is the goal of refactoring specifications simply to changing the way they are expressed or are we changing the design of the system as a whole? Do specifications describe external behavior or can they describe internal behavior? 

## How far are semantics preserved?

> As noted above, saying that refactorings are behavior preserving is more than saying that they produce legal programs. The versions of the program before and after a refactoring must also produce semantically equivalent references and operations. Semantic equivalence is de ned here as follows: let the external interface to the program be via the function main. If the function main is called twice (once before and once after a refactoring) with the same set of inputs, the resulting set of output values must be the same. 

> This de nition of semantic equivalence allows changes throughout the program, as long as this mapping of input to output values remains the same. Imagine that a circle is drawn around the parts of a program a ected by a refactoring. The behavior as viewed from outside the circle does not change. For some refactorings, the circle surrounds most or all of the program. For example, if a variable is referenced throughout a program, the refactoring that changes its name will a ect much of the program. For other refactorings, the circle covers a much smaller area; for example, only part of one function body is e ected when a particular function call contained in it is inline expanded. In both cases, the key idea is that the results (including side e ects) of operations invoked and references made from outside the circle do not change, as viewed from outside the circle. 

_(Opdyke)_

This seems to suggest that the semantics preserved by refactoring are defined by the external behavior of the system. 

## Two different semantics

Are the semantics as described in formal specifications different to the semantics that are preserved by refactorings? The semantics in formal specifications describe the behavior of individual classes and methods. The semantics that are preserved by a refactoring operation are the set of behaviors outside the circle of influence of the refactoring operation. 

Is there an impedance mismatch here? Is the requirement for preserving semantics when refactoring formal specifications carried from Opdyke's work or is there a more more work in this area that I have missed? 

## Design by Contract and Emergent Design

How do Design by Contract and Emergent Design interact with each other? 

## Contract by Design

Is the argument for preserving formal semantics stronger for Contract by Design than for Design by Contract? Is there a case for this to be a feature of the refactoring operations if possible? 

## Misc Points

These are here temporarily to be included in proper discussion above once digested. 

  * When refactoring "...you only change tests when you absolutely need to in order to cope with a change in an interface." _(Fowler)_
    * How do specifications compare to tests in this regard. 
  * 
