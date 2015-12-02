# Dropping Informal Descriptions

## Current Situation

The [JML Reference Manual](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman.html) [grammar](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_21.html) has: 

> [informal-description](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_21.html#informal-description) ::= (* non-stars-close [ non-stars-close ] ... *) 

According to the reference manual, these can be used both as primary-expressions [Informal Predicates (11.4.15)](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_11.html#SEC142) and in store-refs (in assignable clauses) [Store Refs (11.7)](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_11.html#SEC164), so they are not well named. 

The motivation is that informal predicate allow one to escape from formality and to progressively refine predicates: e.g., 

> requires (* x at least 5 and prime *); 

which could be refined to, say: 

> requires x &gt;= 5 &amp;&amp; (* x is prime *); 

## Problem

The JML Reference Manual states that informal predicates are a [Level 0 feature](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_2.html#SEC18). Really? I what way are they core to DbC? 

Gary's reply to the above question: we made informal predicates a level 0 feature because they could be used by beginning JML specifiers (e.g., in introductory classes) as a way to show how specifications are structured without going into detail. The advantage of this is that it allows the use of structured English specifications, which is also the disadvantage of it. 

Do we really need two semantically different kinds of comments? In which way do informal descriptions help users perform program verification? They are just an extra trouble to deal with in RAC and static verification (where different tools treat them differently). 

Gary's reply to this: It's a good point. Informal descriptions don't help in verification at all, although I don't see why they are difficult to deal with in static verification. 

## Suggestion

Patrice Chalin suggested that we have a boolean-valued model method named "informal" that takes a string argument. 

> //@ public model boolean informal(String desc) { returns true; } 

This could then be used to write: 

> requires informal("x is at least 5 and prime"); 

or 

> requires x &gt;= 5 &amp;&amp; informal("x is prime); 

## Discussion

Gary is happy with the suggestion of a model method, but thinks that maybe "informally" is a better name for it. He agrees that the simplification would be useful for tool writers. 

So Gary proposes that the method in question be defined in org.jmlspecs.lang.Informal and that the method be named "informally": 

> package org.jmlspecs.lang; public abstract class Informal { 
>
>> public abstract static boolean informally(String description); 
> 
> } 

We would consider this to be implicitly model imported into all compilation units in JML. 

As to the ability to use informal descriptions in assignable clauses, one can escape from formality there by using datagroups. 
