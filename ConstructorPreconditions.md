# Specification of Preconditions for Constructors

Currently, in JML preconditions of constructors can mention all fields. In Java all fields are given initial values, so the values of Java fields are actually well-defined, even before the constructor has run. 

However, JML model fields may not have well-defined values until the instance's invariant has been established. Currently, there is nothing to prevent JML specifications of constructors from mentioning such model fields in their precondiditions (or in \old()) withing postconditions. 

The proposal is thus to prohibit mentioning the pre-state values of fields in a constructor's precondition or within \old(). 
