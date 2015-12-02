[TOC]

## Simplifying Refines and Suffixes ([#42](/ticket/42))

### Current JML behavior we are proposing to deprecate

It is currently possible in JML to specify a refinement chain for a given type _T_ consisting of two or more files making use of the following file suffixes: 

> .refines-java, .refines-spec, .refines-jml, .java, .spec, .jml, .java-refined, .spec-refined, .jml-refined. 

Refinement chains allow specifications to be spread across any number of files. A "refine" (aka "refines") statement could be used to establish links between files in the refinement chain. Here is what the JML2 checker had to say about an attempt at using these numerous file suffixes in an inappropriate order: 
    
    File suffixes in refinement sequences are grouped into the following levels:
      Level 8-- .jml-refined,
      Level 7-- .spec-refined,
      Level 6-- .java-refined,
      Level 5-- .jml,
      Level 4-- .spec,
      Level 3-- .java,
      Level 2-- .refines-jml,
      Level 1-- .refines-spec,
      Level 0-- .refines-java.
    A file with a suffix at a higher level cannot refine one at a lower level if it is the most refined declaration (otherwise the class will not load properly)
    

### Proposal: Simplification of refinement chains and suffixes

This proposal has three independent parts named **SRnS1**, **SRnS2** and **SRnS3** (SRnS is short for _Simplifying Refines and Suffixes_), which can likely be discussed and approved independently. 

#### SRnS1: Only two suffixes

We propose that only two suffixes be supported, namely 

> `.java` and   
`.jml`

Files with `.jml` extensions allow developers to 

  * provide interface specifications for a Java type whose source is: 
    * unavailable or 
    * should not be modified; 
  * keep interface specifications separate from production code. 

[Leavens] We had essentially agreed to limit ourselves to 2 suffixes, .java and .jml, at Dagstuhl in 2009. 

#### SRnS2: Dealing with specs in both _T_`.java` and _T_`.jml`

For any given type _T_, JML specification elements be found in both _T_`.java` and _T_`.jml`. What should be done in this case? I propose the following two options: 

  1. Let _T_`.jml` take precedence, making it the only source of specification elements for _T_. 
  2. Merge the specification elements in _T_`.java` and _T_`.jml`. 

**Definition: Effective Specification.** In either case, let us call the resulting specification the **effective specification** for _T_. 

These options are further discussed [here](LanguageChangeProposal2009NoSpecMerging). Regardless of which of these options is adopted, we can entertain **SRnS3**. 

[Leavens] We have put more about this issue in [the page about this issue](LanguageChangeProposal2009NoSpecMerging). [Leavens] As of January 2011, I think it's clear that we should decide in favor of this proposal (in particular [option 1 in the details](LanguageChangeProposal2009NoSpecMerging)), and I will be recording that in the JML Reference Manual. 

#### SRnS3: JIR is assumed (and always made) to reflect a type's _effective specification_

Techniques like BML and [JIR] allow the embedding of JML specifications into `.class` files. This gives rise to yet a third location where specification elements for a given type _T_ can be found. Regardless of the outcome of **SRnS2**, we propose that the specification elements contained in a class file always be a reflection of the class' effective specification as determined by **SRnS2**. In particular this rules out any consideration of doing specification merging between specifications from source files and embedded class file specifications. I.e., the availability of specification elements in a class file can be seen a convenient means of encoding, and making accessible, the effective specification of a type. 

The rules for determining whether the specification elements in a `.class` file are stale, are compatible with the rules used by a normal Java compiler to determine of a `.class` is stale w.r.t. its `.java` file. I.e., if _T_`.jml` or _T_`.java` have a time stamp that is newer than the time stamp of _T_`.class`, then the _T_`.class` (with embedded JIR) will be regenerated. 

A similar rule is to apply to `.jml` files for 3rd party binary-only types. If _T_`.class` is older than _T_`.jml` then the new _T_`.jml` will be embedded in _T_`.class`, if such a feature is enabled. 

[Leavens] I think this part, SRnS3, is sensible, and it seems independent of the other parts. 
