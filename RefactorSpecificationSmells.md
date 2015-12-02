# Specification Smells

Refactoring as described by Fowler is usually driven by code smells. What drives Specification Refactorings? 

  * Specification Smells in JML code, e.g. duplication. The specification is refactored because the specification could be expressed more clearly. 
  * Design/Code smells in Java Code. Before _(or could this be after?)_ the Java code is refactored the specifications must be changed to support the new structure/design. 
  * Design change to support future changes. Refactor the system before making a change, it to make the change easier; again specifications must be changed to support to the new structure/design. 

In JML a when specifications become big, models are introduced to abstract some of the details. From a refactoring/smell point of view models can be regarded as code, they can suffer similar smells (eg Feature Envy, Speculative Generality, Inappropriate Intimacy etc.) However this don't seem appropriate for simple specifications like preconditions, postconditions and invariants. _Can anyone comment on this??_

The list of Specification Smells smells I see are: 

  * Duplication in Specifications 
  * Specifications that break Liskov Substitution Principle 
  *   * _Are there more??_

## How/Why Specifications are written

There are two reasons to write specifications 

  * Design by Contract: where the specifications are used to design and verify a new system. 
  * Contract by Design: where specifications are added to existing code to enable it to be reused for Design by Contract. 

### Design by Contract

In design by contract the engineer has more freedom. They can write the code to satisfy the specifications. Likewise if the specification is hard to write (a sign of a design smell) they can adjust the design to make them easier to write. This is similar to how Test Driven Development influences both the code and the design of a system, while the code influence the tests. 

  * Design smells and extension are the main driver for refactoring, but specification smells are also possible. 
  * Specification refactoring has more freedom to modify design so more freedom to modify the semantics. See [RefactorPreserveSemantics]. 
  *   * _Are there more differences??_

### Contract by Design

In contract by design the engineer is more restricted. They cannot modify the code, so must adjust the specifications to match the code/documentation. Since the code cannot change this can lead to more complicated specifications as the specifications didn't influence the design. 

  * Specification smells are the main driver for refactoring, design smells and extension have no bearing as the design is fixed. 
  * Specification refactoring has no freedom to modify design so normally cannot modify the semantics. _Can refactoring be used to move the semantics of the specification closer to the design? Is it correct to call this refactoring or is it just automated editing?_ See [RefactorPreserveSemantics]. 
  *   * _Are there more differences??_

## Duplication in Specifications

For example two methods have long specifications that share some common clauses. 

### Possible refactorings

  * The common clauses can be extracted to a model method 
  * If the clauses are preconditions for parameters, a new class can be introduced to wrap the parameter and ensure its consistency. 
  * If the methods are two implementations of the same method defined in a super class or an interface the clauses could be pulled up to that super class or interface, see [RefactoringDuplicateSpecUseCase]. This is most likely for postconditions where they can easily be applied to all implementations. Another option would be to introduce a new intermediate interface to represent the common methods and clauses, then the duplicate clauses could be pulled up to this interface. 

## Breaking Liskov

A class method adds a precondition not defined in the super class's method. (This could be required to support a subsystem used in the method, see [RefactoringAdapterUseCase]). The addition of the precondition breaks the Liskov Subsitution Principle. This case was one of the drivers for choosing to implement the pull-up refactoring. 

### Possible refactorings

  * To preserve Liskov the precondition is pulled up. 
