# Refactor Condition Checking

The tests that have to be performed to validate a refactoring. Initially these are based on the Pull Up Invariant refactoring. 

## Initial Conditions

  * Source compilation unit is not binary 
  * Source compilation unit has no compilation errors 
  * Source type has some non-binary super-types 
  * Axillary operations: 
    * Build initial list of candidate super types 
    * Create Map of child nodes for tree view. 

## Final Conditions

  * Invariant method is selected 
  * Destination type is a super type of source type 
  * Destination compilation unit is not binary 
  * Destination compilation unit has no compilation errors 
  * Ensure that source and destination type are in the same project (eventually this condition will be removed) 
  * Invariant only references logic available to the destination type (this is where introduce model field/method will come in) 

## Rewriting

  * Have to add imports to refactored methods 

## Other Refactorings, ramblings

  * Push down, ensure that any code that depends on the pushed item is only accessed by or through the destination type. 
