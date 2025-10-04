# Static Analysis for Rust

## Pointer Analysis for Rust

- https://github.com/rustanlys/rupta

# Static Analysis for LLVM

- [PhASAR](https://github.com/secure-software-engineering/phasar)

# C

## The C Preprocessor

- [HN article on "Scandalous Weird Old Things About The C Preprocessor"](https://news.ycombinator.com/item?id=14445015)
- [Semantic Analysis of Macro Usage for Portability (ICSE 2024)](https://dl.acm.org/doi/pdf/10.1145/3597503.3623323)
  - https://github.com/appleseedlab/merc
  - https://github.com/appleseedlab/cpp2c
  - https://github.com/appleseedlab/maki
- [Macroification: Refactoring by Reverse Macro Expansion (ESOP 2016)](https://users.soe.ucsc.edu/~cormac/papers/16esop.pdf)
- [Challenges of refactoring C programs (IWPSE 2002)](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=85d0bcfe728b60674ed9eaa22f95f383262fa8fd)
- [Global Analysis and Transformations in Preprocessed Languages (ToSE 2003)](https://www.spinellis.gr/pubs/jrnl/2003-TSE-Refactor/html/Spi03r.pdf) - basis for [CScout](https://www.spinellis.gr/cscout/doc.html), builds token equivalence classes

## Parsing C + cpp
- [ASTEC: A New Approach to Refactoring C (ESEC-FSE 20025)](https://www.researchgate.net/profile/Eric-Brewer/publication/221560119_ASTEC_a_new_approach_to_refactoring_C/links/02bfe50d125014d5e6000000/ASTEC-a-new-approach-to-refactoring-C.pdf)
- [Parsing C/C++ code without pre-processing (CC 2009)](https://link.springer.com/chapter/10.1007/978-3-642-00722-4_9)
- [SuperC: Parsing all of C by taming the preprocessor (PLDI 2012)](https://dl.acm.org/doi/abs/10.1145/2345156.2254103)
  * Contributes "a configuration-preserving preprocessor [that] resolves includes and macros yet leaves static conditionals intact" and "a configuration-preserving parser [that] generates a well-formed AST with static choice nodes for conditionals"
- [Embracing the C preprocessor during refactoring (JSEP 2013)](https://ri.conicet.gov.ar/bitstream/handle/11336/23403/CONICET_Digital_Nro.e56c0d47-77b2-4960-a71f-24ca730a62b5_A.pdf) and [Program Refactoring in the Presence of Preprocessor Directives (Garrido dissertation 2005)](https://www.ideals.illinois.edu/items/11103)
- [A Foundation for Refactoring C with Macros (FSE 2014)](http://jeff.over.bz/papers/2014/fse2014.pdf) - mostly about the dangers of refactoring un-preprocessed code
- [SugarC: Scalable Desugaring of Real-World Preprocessor Usage into Pure C (ICSE 2022)](https://dl.acm.org/doi/pdf/10.1145/3510003.3512763)
- [Static data-flow analysis for software product lines in C: Revoking the preprocessor’s special role (ASE 2022)](https://link.springer.com/article/10.1007/s10515-022-00333-1) - transforms static preprocessor conditionals into runtime C conditionals (!)

## Empirical Aspects of the C Preprocessor

- [An Empirical Analysis of C Preprocessor Use (ToSE 2002)](https://badros.com/greg/papers/empirical-preprocessor-tosem.pdf)
- [Analyzing the Discipline of Preprocessor Annotations in 30 Million Lines of C Code (AOSD 2011)](https://www.cs.cmu.edu/afs/cs.cmu.edu/Web/People/ckaestne/pdf/AOSD11.pdf)
- [Discipline Matters: Refactoring of Preprocessor Directives in the #ifdef Hell (ToSE 2017)](https://ieeexplore.ieee.org/abstract/document/7888579)

## C Source-to-Source

- [Source-to-Source Refactoring and Elimination of Global Variables in C Programs](https://kuscholarworks.ku.edu/server/api/core/bitstreams/e8070b9c-8815-4ad2-87ac-751b38c318b8/content) (JSEA 2013)
- [Challenges and Opportunities in C/C++ Source-To-Source Compilation](https://drops.dagstuhl.de/storage/01oasics/oasics-vol107-parma-ditam2023/OASIcs.PARMA-DITAM.2023.2/OASIcs.PARMA-DITAM.2023.2.pdf) [(PARMA-DITAM 2023)](https://drops.dagstuhl.de/entities/volume/OASIcs-volume-107)
- [A C Subset for Ergonomic Source-to-Source Analyses and Transformations](https://dl.acm.org/doi/10.1145/3642921.3642922) (RAPIDO 2024)
- [A Correct Refactoring Operation to Rename Global Variables in C Programs](https://hal.science/hal-01248121/document)


# Translation via LLM

### 2025

- [RustMap](https://arxiv.org/pdf/2503.17741) - translate function SCCs, then reassemble to match original program structure. Uses LLMs for preparatory refactoring. Inserts logging to validate equivalence of observable program states, and does binary search to locate divergence points. Was able to translate ~7k LoC `bzip2`. [github repo](https://github.com/Cxm211/RustMap)

# Fuzzing

### 2025

- [deepSURF](https://arxiv.org/pdf/2506.15648) - targets unsafe Rust code to find memory safety vulnerabilities. Combines static analysis with LLM augmentation (generation & modification) of fuzzing harnesses.

### pre-2025

- [RPG](https://wcventure.github.io/pdf/ICSE2024_RPG.pdf) - synthesizes fuzz targets for Rust libraries with support for generics, prioritizing unsafe code


# Mitigating Unsafe Rust

- [SBD](https://www.sciencedirect.com/science/article/pii/S0167642325000206) - modifies Rust compiler/runtime to use two-heap mimalloc with HW-enforced lightweight page protection, to revoke write access to the safe heap while executing unsafe blocks.