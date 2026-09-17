# Static Analysis for Rust

## Pointer Analysis for Rust

- https://github.com/rustanlys/rupta

## Algorithmic Idiomatic Translation

- [Forcrat: Automatic I/O API Translation from C to Rust via Origin and Capability Analysis](https://arxiv.org/pdf/2506.01427)
- [Don’t Write, but Return: Replacing Output Parameters with Algebraic Data Types in C-to-Rust Translation](https://dl.acm.org/doi/pdf/10.1145/3656406) (PLDI 2024)
- {tymcrat} [Type-migrating C-to-Rust translation using a large language model](https://link.springer.com/article/10.1007/s10664-024-10573-2) (ESE 2025)
- [To Tag, or Not to Tag: Translating C's Unions to Rust's Tagged Unions](https://dl.acm.org/doi/10.1145/3691620.3694985) (ASE 2024)

# Static Analysis for LLVM

- [PhASAR](https://github.com/secure-software-engineering/phasar) - C++ framework for building static analyses on LLVM IR. Provides call graphs, points-to analyses, etc. Has mostly migrated to opaque pointers & LLVM 15 (when LLVM 21 has been released, & Tenjin is using 18).
- [cclyzer++](https://www.galois.com/articles/cclyzer-scalable-and-precise-pointer-analysis-for-llvm) - pointer analysis, works by translating LLVM IR to Datalog relations, which are processed by rules written in Souffle and compiled to (parallel) C++
  - original [cclyzer](https://yanniss.github.io/cclyzer-sas16.pdf) paper (SAS 2016), has some nice discussion of interplay between language design and static analysis
- [KELP](https://www.usenix.org/system/files/sec23winter-prepub-350-cai.pdf) - KELP uses def-use chains to reduce the analysis burden for indirect calls. Has a nice pragmatic overview of pointer analysis .
- [PIP: ...](https://www.sjalander.com/research/pdf/sjalander-cgo2026-pip.pdf) - CGO 2026; not LLVM specific, focuses on tracking external accessibility of pointers and implicit representation of externally accessible memory locations. Boasts 15x speedup over oracular explicit representation.
- {CORAL} [A Cocktail Approach to Practical Call Graph Construction](https://dl.acm.org/doi/pdf/10.1145/3622833) - OOPSLA 2023 - combines several cheap methods to reduce the cost of resolving indirect pointers in C codebases. For example, when a call indirects through a global, the global is immutable after initialization (*aka* **stationary**), which implies that flow-sensitivity is unnecessary for those calls. Whereas context sensitivity is usually necessary for calls to function parameters. A key focus is on efficient handling of *stationary pointers of non-global objects*. Eagerly computing which objects/fields are stationary is untenable because it (in general) requires flow- and context-sensitive data flow analysis. Their key lazy-enabling insight is that "if an indirect call through a stationary function pointer is precisely resolved, the inferred callees should be a set of functions initially assigned to the pointer. Specifically, it means that the accessed objects at the indirect call should have the same initial values being referenced by them"
- [SVF](https://svf-tools.github.io/SVF/) - Static Value-Flow Analysis Framework - provides pointer analysis, an inter-procedural call graph, and a framework for writing custom static analyses in C++. AGPLv3 licensed. Provides Python bindings. Version 3.1 supports LLVM 16.
- [Redefining Indirect Call Analysis with KallGraph](https://manu.sridharan.net/files/oakland25_indirect_call.pdf) - SP 2025 - [repo](https://github.com/seclab-ucr/KallGraph), uses LLVM 14 & SVF 2.5 - identifies deficiencies in type-based call graph construction, proposes a hybrid pointer/type based analysis. Achieves 60-70x parallelization on 80 cores (!).
- [TypeCopilot](https://dl.acm.org/doi/pdf/10.1145/3728974) ([repo](https://github.com/ZJU-SEC/TypeCopilot)) (ISSTA 2025) - Infers (multiple) types for opaque pointers in LLVM IR. "TypeCopilot achieves 98.57% accuracy with 94.98% coverage, allowing existing analysis tools to retain their effectiveness despite the adoption of opaque pointers. "

# Other C-to-Rust Papers

- [Towards a Rust-Like Borrow Checker for C](https://dl.acm.org/doi/pdf/10.1145/3702229) (2024) - pg 7 has some simplification rules that might be useful. See also [Foundations for a Rust-Like Borrow Checker for C](https://dl.acm.org/doi/pdf/10.1145/3652032.3657579) (LCTES 2024)
- [Towards Macro-Aware C-to-Rust Transpilation (WIP)](https://antonio.paolillo.be/publications/conferences/lctes25_macros_paper.pdf) (LCTES 2025, [video](https://www.youtube.com/watch?v=1eRzOio8WRI)) - only handles expr macros. Injects type parameters in macro invocations (possibly many! see [8:15](https://youtu.be/1eRzOio8WRI?t=495))
- {MerC} [Translation Tag Team: Formal Rules and LLMs Translate More Macros Together Than Apart](https://arxiv.org/pdf/2608.06705) - Builds on Maki. Translates C macros to plain C constructs, not to Rust macros. Also provides a benchmark suite, MacroBench. Unclear how many translated macros were object-style (reliably handled by c2rust already) vs function-creating. LLM translation with o1 preview had an 8% failure rate and was 146x slower than MerC (but translated more macros).
  - "Although we prompted LLMs to report their confidence in the
translation, they almost always reported a high confidence level, even for incorrect translations."
  - In their whole-program translation results (see [artifact](https://zenodo.org/records/21798007)), out of 100,711 macro definitions (obj+fn), MerC could produce only 479+27 = 506 C function definitions. (It's unclear how many of the macro definitions were fn macros to begin with).
    - From a manual review of `rcs-5.10`, it looks like 2/3 of the macro definitions are fn-form; of the 264 invoked macro defs, MerC produced 3 non-void + 1 void fn defn.
- [From C 2 Rust: Evaluating the Feasibility of Translating C to a Memory-Safe Programming Language at Ericsson](https://lup.lub.lu.se/luur/download?func=downloadFile&recordOId=9202181&fileOId=9202187) (MS thesis 2025) [replication on zenodo](https://zenodo.org/records/15754034)
- [Translating C To Rust: Lessons from a User Study](https://www.ndss-symposium.org/wp-content/uploads/2025-1407-paper.pdf) (NDSS 2025) - (1) human rewrites aren't 100% behavior preserving; (2) it's relatively rare in idiomatic translation to have directly matching functions; (3) desired level of functional equivalence is a *policy* decision
- [Scylla: Translating an Applicative Subset of C to Safe Rust](https://dl.acm.org/doi/pdf/10.1145/3798229) (OOPSLA 2026) ([repo](https://github.com/AeneasVerif/scylla)) - contributes a novel static analysis based on “split trees”, mutable borrow analysis, and ownership-aware pointer type compilation strategy. May require small C-side refactorings (§4.2), such as moving variable declarations closer to use sites. HACL* output was 14k LoC; compression in bzip2 was 3k LoC; EverParse's generated CBOR-DET parser was 4.7k LoC. It needed annotations to reconstruct tagged unions as Rust ADTs, and some default initializations for variables.
- [A Pointer-Ownership Model for C Inspired by Rust](https://dl.acm.org/doi/pdf/10.1145/3814943.3816182) **TODO**
- [Finding a Crab in the C: Assured Translation via Comparative Symbolic Execution](https://arxiv.org/pdf/2605.12731) - "we have developed cozy, a comparative binary
analysis tool that simultaneously analyzes a binary compiled from
“unsafe” source code and a binary compiled from a translation
of the source code to a memory safe language. cozy walks
the developer through differences in the behavior of the two
binaries, presenting each difference and asking the user to assess
whether the difference is intentional (good) or erroneous. Outside
of the flagged differences, the binaries are formally verified
to be equivalent. Consequently, the review process guarantees
equivalence modulo changes approved by the developer"

## pre-2025

- [Translating C to Safer Rust](https://hardekbc.github.io/files/oopsla21-extended.pdf) - (OOPSLA 2021) ([artifact](https://zenodo.org/records/5442253)) - enumerates causes of unsafety, uses `rustc` as an oracle when turning a subset of raw pointers into references
- {Laertes} [Aliasing Limits on Translating C to Safe Rust](https://dl.acm.org/doi/pdf/10.1145/3586046) (OOPSLA 2023) ([artifact](https://zenodo.org/records/7714175)) - sections 7 & 8 discuss insertion of `.as_ptr()` casts to limit spread/impact of `unsafe`.
- {CROWN} [Ownership guided C to Rust translation](https://mengwangoxf.github.io/Papers/CAV23.pdf) (CAV 2023) ([artifact](https://zenodo.org/records/7966511)) - novel pointer ownership analysis. Collects ownership constraints and solves via SMT. Henny pointed out that they claim Brotli has 537k LoC which is an order of magnitude too high.
- [CRAM: C++ to Rust Assisted Migration](https://www.grammatech.com/publication/cram-c-to-rust-assisted-migration/) ([repo](https://gitlab.com/cpp-rust-assisted-migration/source/)) - semi-automated; assumes "well-designed" input C++; "solicit[s] assistance from the user in cases where the extraction of intent from the C++ code is ambiguous." Initial preparatory ("pre-migration") refactoring stage, followed by idiom mapping (e.g. loops over data containers).

# C

## The C Preprocessor

- [HN article on "Scandalous Weird Old Things About The C Preprocessor"](https://news.ycombinator.com/item?id=14445015)
- {Maki} [Semantic Analysis of Macro Usage for Portability (ICSE 2024)](https://dl.acm.org/doi/pdf/10.1145/3597503.3623323)
  - https://github.com/appleseedlab/merc
  - https://github.com/appleseedlab/cpp2c
  - https://github.com/appleseedlab/maki
- [Macroification: Refactoring by Reverse Macro Expansion (ESOP 2016)](https://users.soe.ucsc.edu/~cormac/papers/16esop.pdf)
- [Challenges of refactoring C programs (IWPSE 2002)](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=85d0bcfe728b60674ed9eaa22f95f383262fa8fd)
- [Global Analysis and Transformations in Preprocessed Languages (ToSE 2003)](https://www.spinellis.gr/pubs/jrnl/2003-TSE-Refactor/html/Spi03r.pdf) - basis for [CScout](https://www.spinellis.gr/cscout/doc.html), builds token equivalence classes
- [c-xrefactory](https://github.com/thoni56/c-xrefactory) - emacs refactoring tool, [blog post](https://www.responsive.se/thomas/2020/05/14/refactoring-macros-to-functions/)
- [unifdef](https://man.openbsd.org/unifdef)
- [Morpheus](https://www.se.cs.uni-saarland.de/publications/docs/LiJaGa+15.pdf) ([repo](https://github.com/joliebig/Morpheus)) - variability-aware identifier renaming, implementation builds on TypeChef

## Parsing C + cpp
- [ASTEC: A New Approach to Refactoring C (ESEC-FSE 20025)](https://www.researchgate.net/profile/Eric-Brewer/publication/221560119_ASTEC_a_new_approach_to_refactoring_C/links/02bfe50d125014d5e6000000/ASTEC-a-new-approach-to-refactoring-C.pdf)
- [Parsing C/C++ code without pre-processing (CC 2009)](https://link.springer.com/chapter/10.1007/978-3-642-00722-4_9)
- [SuperC: Parsing all of C by taming the preprocessor (PLDI 2012)](https://dl.acm.org/doi/abs/10.1145/2345156.2254103)
  * Contributes "a configuration-preserving preprocessor [that] resolves includes and macros yet leaves static conditionals intact" and "a configuration-preserving parser [that] generates a well-formed AST with static choice nodes for conditionals"
- [Embracing the C preprocessor during refactoring (JSEP 2013)](https://ri.conicet.gov.ar/bitstream/handle/11336/23403/CONICET_Digital_Nro.e56c0d47-77b2-4960-a71f-24ca730a62b5_A.pdf) and [Program Refactoring in the Presence of Preprocessor Directives (Garrido dissertation 2005)](https://www.ideals.illinois.edu/items/11103) - describes CRefactory
- [A Foundation for Refactoring C with Macros (FSE 2014)](http://jeff.over.bz/papers/2014/fse2014.pdf) - mostly about the dangers of refactoring un-preprocessed code
- [SugarC: Scalable Desugaring of Real-World Preprocessor Usage into Pure C (ICSE 2022)](https://dl.acm.org/doi/pdf/10.1145/3510003.3512763)
- [Static data-flow analysis for software product lines in C: Revoking the preprocessor’s special role (ASE 2022)](https://link.springer.com/article/10.1007/s10515-022-00333-1) - transforms static preprocessor conditionals into runtime C conditionals (!)
- [How to parse macros themselves, getting an ast where possible?](https://stackoverflow.com/questions/10920809/clang-how-to-parse-macros-themselves-getting-an-ast-where-possible) (StackOverflow) - note Ira Baxter's examples in comments
- [TypeChef](https://ckaestne.github.io/TypeChef/) - "a research project with the goal of analyzing ifdef variability [...] in large-scale real-world systems, such as the Linux kernel [...]. Instead of analyzing each variant for each feature combination in isolation, TypeChef parses the entire source code containing all variability in a variability-aware fashion without preprocessing. The resulting abstract syntax tree contains the variability in form of choice nodes." - [oopsla12](https://www.cs.cmu.edu/~ckaestne/pdf/oopsla12.pdf), [fse13](https://www.cs.cmu.edu/~ckaestne/pdf/fse13.pdf), [giarrusso thesis](https://www.informatik.uni-marburg.de/~pgiarrusso/TypeChef/Thesis-TypeChef.pdf)

## Empirical Aspects of the C Preprocessor

- [An Empirical Analysis of C Preprocessor Use (ToSE 2002)](https://badros.com/greg/papers/empirical-preprocessor-tosem.pdf)
- [Analyzing the Discipline of Preprocessor Annotations in 30 Million Lines of C Code (AOSD 2011)](https://www.cs.cmu.edu/afs/cs.cmu.edu/Web/People/ckaestne/pdf/AOSD11.pdf) - "In C, annotations on one or a sequence of entire functions and type definitions (e.g., struct) are disciplined. Furthermore, annotations on one or a sequence of entire statements and annotations on elements inside type definitions are disciplined. All other annotations are undisciplined."
- [Discipline Matters: Refactoring of Preprocessor Directives in the #ifdef Hell (ToSE 2017)](https://ieeexplore.ieee.org/abstract/document/7888579)

## C Source-to-Source

- [Source-to-Source Refactoring and Elimination of Global Variables in C Programs](https://kuscholarworks.ku.edu/server/api/core/bitstreams/e8070b9c-8815-4ad2-87ac-751b38c318b8/content) (JSEA 2013) ([Masters Thesis](https://www.ittc.ku.edu/~kulkarni/CARS/thesis/Hema_thesis.pdf))
- [Challenges and Opportunities in C/C++ Source-To-Source Compilation](https://drops.dagstuhl.de/storage/01oasics/oasics-vol107-parma-ditam2023/OASIcs.PARMA-DITAM.2023.2/OASIcs.PARMA-DITAM.2023.2.pdf) [(PARMA-DITAM 2023)](https://drops.dagstuhl.de/entities/volume/OASIcs-volume-107)
- [A C Subset for Ergonomic Source-to-Source Analyses and Transformations](https://dl.acm.org/doi/10.1145/3642921.3642922) (RAPIDO 2024) - this is mostly focused in an analysis/optimization context, rather than refactoring for human consumption. Would be interesting to compare their subset to CIL's AST.
- [A Correct Refactoring Operation to Rename Global Variables in C Programs](https://hal.science/hal-01248121/document)
- [Un-preprocessing: Extended CPP that works with your tools](https://research-information.bris.ac.uk/ws/portalfiles/portal/142141947/a3_cheng.pdf) (Internetware 2017) - C preprocessor/macro refolding

# Translation via LLM

### 2026

- {DepTrans} [Dependency-Guided Repository-Level C-to-Rust Translation with Reinforcement Alignment](https://arxiv.org/pdf/2604.02852) - FSE 2026 ([repo](https://github.com/2726fj/C2RustRep)) - topological translation of slices, iterate with compiler feedback. Evaluates the impact of fine-tuning & RL for C2R translation. Evaluated on 15 of Huawei's industrial-scale projects, only 7 reached a buildable state.
- [ReCodeAgent: A Multi-Agent Workflow for Language-agnostic Translation and Validation of Large-scale Repositories](https://arxiv.org/pdf/2604.07341) - uses four specialized agents: Analyzer drafts a high-level translation design and maps third-party library choices; Planning agent seeds a project skeleton and plan; Translator; and Validator, which executes tests (and may generate new ones). Evaluation with Claude 4.5 Sonnet; on the CRUST benchmark suite (avg LoC/project ~ 1k), achieves 89% compilation success and 88% test pass rate (0.89 * 0.88 = 78% overall) on a subset of those.
- {Oxidation} [An Empirical Study of C to Rust Translation using Local Large-Language Models](https://pure.royalholloway.ac.uk/ws/portalfiles/portal/71513373/llm4code26.pdf) - LLM4Code 2026 ([artifact](https://doi.org/10.5281/zenodo.18341645)) - explores techniques for boosting performance of small models, especially working around context size limits. Adds annotations to source code (e.g. CFG, aliasing results), topo sorts dep graphs. Generates Rust from summaries of original code. Uses a REPL to incrementally validate new translated snippets. Things that help small models can degrade bigger/thinking models!
- [LLM4C2Rust](https://arxiv.org/pdf/2604.15485)
- [PR2: Peephole Raw Pointer Rewriting](https://arxiv.org/pdf/2505.04852) - [repo](https://github.com/bhcsayx/PR2) - has LLM analyze pointer ownership, shape, and constness, with the results feeding an in-prompt decision tree. Used gpt-4o-mini, with comparisons against Claude-3.5-Sonnet and Deepseed-v3.2. {*Possibly some/much of their infrastructure would be unnecessary with a 2026+ SOTA model?*}
- [ORBIT: Guided Agentic Orchestration for Autonomous C-to-Rust Transpilation](https://arxiv.org/abs/2604.12048) - " ORBIT constructs a dependency-aware translation graph, generates Rust interfaces, maps C functions to Rust counterparts, and coordinates multiple specialized agents. "
- [Validated Code Translation for Projects with External Libraries](https://arxiv.org/pdf/2602.18534) - "Our approach combines (i) a retrieval mechanism that maps Go library APIs to Rust APIs, and (ii) a cross-language validation pipeline that establishes language interoperability in the presence of opaque library types by synthesising adapters exclusively from public library APIs, prior to validating I/O equivalence."
- [ENCRUST: Encapsulated Substitution and Agentic Refinement on a Live Scaffold for Safe C-to-Rust Translation](https://arxiv.org/pdf/2604.04527) - per-function phase 1 with ABI wrappers, whole-program phase 2 with a custom agent scaffold. For their coreutils benchmark only 314 out of 1210 functions are exercised by their test suite. Translates mutable global variables to `OnceLock<T>`, `Atomic_T_`, or `OnceLock<Mutex<T>>`. "Encrust is the only system achieving both unsafe-construct reduction and 100% test correctness across the full Coreutils benchmark." "Encrust reduces unsafe lines of code by 37.8% over the C2Rust baseline". Used GPT-4o (which was obsolete by August 7, 2025).
- {C2RustXW} [C2RustXW: Program-Structure-Aware C-to-Rust Translation via Program Analysis and LLM](https://arxiv.org/pdf/2603.28686) - "average semantic correctness of 78.87%"
- {REBOOT} [Mostly Automatic Translation of Language Interpreters from C to Safe Rust](https://arxiv.org/pdf/2606.27122) - The core idea: "*feature reduction* decomposes the translation by program features, creating a sequence of milestones where each is a complete, testable program; the translation starts from the simplest version and incrementally restores features, with each milestone validated before proceeding." Needs a test suite as input.
  - "our translations achieve 62%–92% pass rates on these unseen tests. Each translation takes 28 to 90 hours of wall-clock time, costs $460 to $1,780,  and requires only 1 to 11 user interventions, each taking roughly 5 minutes."
  - "Prior work typically decomposes by syntactic units such as functions; however, interpreter
features like exception handling or closures are cross-cutting—they span multiple functions and
files across the codebase, which motivates decomposing by features instead."
  - ablation shows *feature reduction* boosts pass rates by 6-20% on unseen tests
- {RustPrint} [Documentation-Guided Agentic Codebase Migration from C to Rust](https://arxiv.org/pdf/2605.14634)
  - "RustPrint first converts the source repository into architecture-aware documentation and treats it as a migration blueprint
capturing module structure, data flow, APIs, and design rationale. Coding agents
then use this blueprint to plan crates, implement modules, check compilability,
reduce unsafe code, and iteratively refine the translated repository."
  - Evaluated codebases were almost all 10k - 20k LoC.
  - With GPT-5.4, test pass rates varied from 93% to 100%, with average safety rates of 98.5%.
  - Total costs per project were roughly $200 for GPT-5.4 at API pricing (Kimi K2 was 10-20x cheaper but test pass rates suffered).

### 2025

Notable repo-level results:

- [RustMap: Towards Project-Scale C-to-Rust Migration via Program Analysis and LLM](https://arxiv.org/pdf/2503.17741) - translate function SCCs, then reassemble to match original program structure. Uses LLMs for preparatory refactoring. Inserts logging to validate equivalence of observable program states, and does binary search to locate divergence points. Was able to translate ~7k LoC `bzip2`. [github repo](https://github.com/Cxm211/RustMap)
- [Syzygy: Dual Code-Test C to (safe) Rust Translation using LLMs and Dynamic Analysis](https://arxiv.org/pdf/2412.14234) (ICSE 2025) ([project page](https://syzygy-project.github.io/)) - Was able to [translate](https://github.com/syzygy-project/Syzygy_Zopfli) ~3k LoC `zopfli` (in 15 hours, at a cost of $2500). Does not handle cyclic data nor type punning. Backtracking may be required to redo type mapping decisions. Dynamic analysis collects info about aliasing, nullability, & array sizes, plus an input-output corpus for each executed function. Assumes (requires?) end to end tests for the C code.

Full list:

- {IRENE} [Integrating Rules and Semantics for LLM-Based C-to-Rust Translation](https://arxiv.org/pdf/2508.06926) ([anon repo](https://anonymous.4open.science/r/IRENE-2E0E/README.md)) - prompt includes related translation snippets and a (separately LLM-generated) summary. Many details left unclear. Note that [their static rules](https://anonymous.4open.science/r/IRENE-2E0E/Rules.jsonl) are not necessarily correct! (e.g. the scanf rule in Table 1 is not generally behavior preserving).
- [EvoC2Rust: A Skeleton-guided Framework for Project-Level C-to-Rust Translation](https://arxiv.org/pdf/2508.04295) ([repo](https://github.com/bbzswcf/EvoC2rust)) - starts with a "skeleton", a program where all functions have a body of `unimplemented!()`. This step is done algorithmically; all subsequent translation is done by LLM. Translation prompt includes patterns and example translation pairs. Defines a compatibility layer of types and traits (`Ptr`, `Array`, `.cast()`) to allow simpler translations to succeed. Provides a [`Global<T>` type and associated macro](https://github.com/bbzswcf/EvoC2rust/blob/main/data/project_template/safelevel-0/src/translation_utils/types/global.rs). Using DeepSeek-V3, achieves test pass rates of 86-93% on codebases from 300 to 4k lines.
- [Optimizing Type Migration for LLM-Based C-to-Rust Translation: A Data Flow Graph Approach](https://dl.acm.org/doi/pdf/10.1145/3735544.3735582) (SOAP 2025) ([repo](https://github.com/KITKATXU/DFG-C2Rust)) - note their "DFG" is just a textual listing of use sites of variables. Observes that statements must sometimes be reordered to satisfy the borrow checker. To avoid multiple borrows of globals within a state struct, they pass enums corresponding to which field to manipulate, for globals which are accessed mutably. Their [hybrid translation of gzip](https://github.com/KITKATXU/gzip-rust) passes 64 out of 69 tests.
- [AlphaTrans: A Neuro-Symbolic Compositional Approach for Repository-Level Code Translation and Validation](https://alirezai.cs.illinois.edu/assets/pdf/alphatrans.pdf) (FSE 2025) - focuses on Java-to-Python, not C-to-Rust. Generates a report for failed translation fragments to accelerate manual fixes. Manual fixup time was "20.1 hours on average" versus "weeks if not months" for an unassisted translation.
- {Oxidizer} [Scalable, Validated Code Translation of Entire Projects using Large Language Models](https://assets.amazon.science/0e/ab/c10459dd4013a7c02f09b8c96f3f/scalable-validated-code-translation-of-entire-projects-using-large-language-models.pdf) (PLDI 2025) - Go-to-Rust. Gives LLM guidance on rules to use for particular tricky/subtle fragments, and statically verifies compliance. Collects execution snapshots and checks that LLM-mapped types can represent all observed values (e.g. `nil` value of a Go slice cannot be represented with Rust `Vec`). Observes that statements must sometimes be reordered to satisfy the borrow checker.
- [C2SAFERRUST: Transforming C Projects into Safer Rust with NeuroSymbolic Techniques](https://arxiv.org/pdf/2501.14257) ([repo](https://github.com/vikramnitin9/c2saferrust)) - runs `c2rust` first, then tries to make slices of the output safer (while preserving semantics) via LLM. Unsafe lines reduced approx 25% on a subset of coreutils.
- {SACTOR} [LLM-Driven Multi-step Translation from C to Rust using Static Analysis](https://arxiv.org/pdf/2503.12511) - uses `c2rust` for data types only, relies on LLM for globals and functions. [Uses CROWN](https://github.com/qsdrqs/sactor/blob/main/sactor/thirdparty/crown.py)'s static analysis for pointer mutability, fatness, and ownership. Largest codebases translated were 0.5 kLoC.
- [SafeTrans: LLM-assisted Transpilation from C to Rust](https://arxiv.org/pdf/2505.10708)
- [C2RustTV: An LLM-based Framework for C to Rust Translation and Validation](https://ieeexplore.ieee.org/document/11126570)
- [Type-migrating C-to-Rust translation using a large language model](https://link.springer.com/article/10.1007/s10664-024-10573-2) (ESE 2025) ([repo](https://github.com/kaist-plrg/simcrat)) - has an interesting list of most commonly introduced "idiomatic" types.
- {LAC2R} [Large Language Model-Powered Agent for C to Rust Code Translation](https://arxiv.org/pdf/2505.15858)
- {PtrMapper} [Project-Level C-to-Rust Translation via Synergistic Integration of Knowledge Graphs and Large Language Models](https://arxiv.org/pdf/2510.10956) - provides static analysis (Pointer Knowledge Graph: points-to flows, struct usage notes. Plus annotations for ownership, mutability, nullability, and lifetimes) results to LLMs. Achieves 29.3% higher functional correctness than fuzzing-enhanced LLM methods (e.g. FLOURINE). Evaluated on projects from 0.15 to 14.83 kLoC. P.K.G. computed by SVF version 2.9. LLM used was ChatGPT-4o. On `urlparser` mistranslation of a single function reduces test equivalence from 94.7% to 36.8%. Pointer knowledge improves overall equivalence from 59.5% to 81.6%. No report of correct translation of any codebase over 2k lines.
- [Rustify: Towards Repository-Level C to Safer Rust via Workflow-Guided Multi-Agent Transpiler](https://openreview.net/pdf?id=tjZHVvgmZt) - [repo](https://github.com/rustify712/Rustify) - combines separate agents for repository analysis, task planning, core translation, and error resolution (the latter two leveraging past translation/repair "experience", i.e. distilled examples and strategies). Using GPT-4o, achieves 22% pass rate on `libtree`, 48% pass rate on `json.h`. Only achieved 100% test pass rate on real-world codebases under 0.6 KLoC.
- {Rustine} [Translating Large-Scale C Repositories to Idiomatic Rust](https://arxiv.org/pdf/2511.20617) - performs preparatory refactoring for unary operators and pointer arithmetic. Splits large functions, constructs dependence graphs. Provides bindgen outputs for identified FFI calls. Translation uses in-context learning & adaptively switches to reasoning models. Uses DeepSeek V3/R1. Paper has some interesting case studies. Dollar costs are ~2 OoM lower than Syzygy. Achieves ~87% test pass rates via LLM on average. For larger codebases, `tulipindicator` and `lodepng`, of approx 13 KLoC each, assertion pass rates after up to 10 hours of human effort were 94% and 76%, respectively.
- [RustAssure: Differential Symbolic Testing for LLM-Transpiled C-to-Rust Code](https://arxiv.org/pdf/2510.07604) - (ASE 2025) ([repo](https://github.com/davsec-lab/rustassure)) - Uses symbolic execution to identify divergences not covered by unit tests; future work is to use SMT solvers for better precision. Symbolic execution times for all variants ended up being ~16 core-hrs per 100 LoC (!!). Instead of giving LLMs raw C source or whole `.i` files, constructs a minimal slice of the `.i` file as input. Avoids translating shared constructs (like structs) N times (and getting varying results). Provides field usages to help LLMs translate types appropriately. Approximately 64% of individual functions (0.898 * 0.72) compiled and passed symbolic equivalence checks. Best LLM used was GPT-4o.

### pre-2025

- [Using GPT-4 to Assist in C to Rust Translation](https://www.galois.com/articles/using-gpt-4-to-assist-in-c-to-rust-translation) - uses LLMs to construct Rust macros to match C macro definitions. Can use compiler IR as ground truth of whether macro definitions are semantics preserving.
- [RustRepoTrans: Repository-level Code Translation Benchmark Targeting Rust](https://arxiv.org/abs/2411.13990) - ([repo](https://github.com/SYSUSELab/RustRepoTrans/), [dataset](https://huggingface.co/datasets/SYSUSELab/RustRepoTrans/blob/main/README.md)) - a benchmark for translation from C, Java, and Python. Translation tasks are individual functions, not actual repositories. Did not evaluate frontier models as of 2025.


# Fuzzing

### 2025-2026

- [deepSURF](https://arxiv.org/pdf/2506.15648) - targets unsafe Rust code to find memory safety vulnerabilities. Combines static analysis with LLM augmentation (generation & modification) of fuzzing harnesses.
- [Agentic Concolic Execution](https://abhikrc.com/pdf/SP26.pdf) (SP 2026) - achieves ~2-3x higher coverage than KLEE using a suite of LLM tools, backed by runtime instrumentation and an SMT solver, running in a concolic executor.
- [It’s Not You, It’s Me: Reevaluating the Relationship between Concolic Execution and Fuzzing](https://nebelwelt.net/files/26EuroSP.pdf) - "SYMCTS introduces a novel coverage metric, edgedependence coverage, and scheduling algorithm that prioritizes under-explored regions of code. These design choices
enable SYMCTS to efficiently explore complex program behaviors independently without relying on an accompanying
fuzzer."
- [FrameShift: Resizing Fuzzer Inputs Without Breaking Them](https://squareslab.github.io/materials/green2026frameshift.pdf) - "FrameShift improves the performance of the fuzzer in
each configuration, sometimes increasing coverage by more than
50%."

### pre-2025

- [RPG](https://wcventure.github.io/pdf/ICSE2024_RPG.pdf) - synthesizes fuzz targets for Rust libraries with support for generics, prioritizing unsafe code


# Coverage Maximization

- [CoverUp: Effective High Coverage Test Generation for Python](https://dl.acm.org/doi/10.1145/3729398)
- {OGHARN} [No Harness, No Problem: Oracle-guided Harnessing for Auto-generating C API Fuzzing Harnesses](https://ieeexplore.ieee.org/document/11029825) - "we leverage information from API headers to mutationally stitch-together candidate harnesses; and evaluate their validity via a set of Correctness Oracles: compilation, execution, and changes in coverage".
- [ConCovUp: Effective Agent-Based Test Driver Generation for Concurrency Testing](https://arxiv.org/pdf/2605.09573v1) - "a novel multi-agent framework that combines LLMs with program analysis. ConCovUp grounds test generation in static analysis to extract shared memory accesses and their calling contexts. To trigger hard-to-reach accesses, it introduces an LLM-driven backward tracing approach, leveraging the model’s semantic reasoning to deduce concrete inputs that satisfy complex path constraints, and iteratively refines the generated tests via dynamic execution feedback"
- [BOSQTGEN: Breaking the Sound Barrier in Test Generation](https://arxiv.org/pdf/2510.19777) **TODO**

# LLMs for Test Generation

- [Effective LLM-Driven Code Generation with PYTHONESS](https://arxiv.org/pdf/2501.02138) - TODO - [[repo]](https://github.com/plasma-umass/pythoness)
- [Do LLMs Generate Useful Test Oracles? An Empirical Study with an Unbiased Dataset](https://www.lucadigrazia.com/papers/ase2025.pdf) (ASE 2025) - "In our experiments, LLMs generated oracles with average mutation score of 43% — similar to the 45% score of human designed test oracles."

# Mitigating Unsafe Rust

- [SBD](https://www.sciencedirect.com/science/article/pii/S0167642325000206) - modifies Rust compiler/runtime to use two-heap mimalloc with HW-enforced lightweight page protection, to revoke write access to the safe heap while executing unsafe blocks. Has a good overview of related work.
- [RustSan: Retrofitting AddressSanitizer for Efficient Sanitization of Rust](https://www.usenix.org/conference/usenixsecurity24/presentation/cho-kyuwon) (USENIX Security 2024) - faster than ASan, roughly 1.53x overhead vs 2.40x.
- [Building Bridges: Safe Interactions with Foreign Languages through Omniglot](https://www.usenix.org/conference/osdi25/presentation/schuermann) (OSDI 2025)
- [A Tale of Two Case Studies: A Unified Exploration of Rust Verification with SEABMC](https://repositum.tuwien.at/bitstream/20.500.12708/219563/1/Tafese-2025-A%20Tale%20of%20Two%20Case%20Studies%20A%20Unified%20Exploration%20of%20Rust%20Veri...-vor.pdf) - bit-precise bounded model checker for Rust. Can generate executable counterexamples.

### pre-2025

- [SafeNet: Towards mitigating replaceable unsafe Rust code via a recommendation-based approach](https://onlinelibrary.wiley.com/doi/abs/10.1002/stvr.1875) ([repo](https://github.com/artisan-archived-projects/SafeNet))

# Others

- [Clog: A Declarative Language for C Static Code Checkers](https://dl.acm.org/doi/10.1145/3640537.3641579) - CC 2024 - [clog repo](https://github.com/lu-cs-sde/clog) - focuses on syntactic pattern matching instead of exposing concrete AST structure. [diss](https://lucris.lub.lu.se/ws/portalfiles/portal/217740677/thesis.pdf)
- [A Precise Framework for Source-Level Control-Flow Analysis](https://creichen.net/papers/intraj.pdf) - [SCAM](https://ieeexplore.ieee.org/xpl/conhome/9610157/proceeding) 2021
- [Modeling the Effects of Global Variables in Data-Flow Analysis for C/C++](https://it-schubert.com/wp-content/uploads/2021/09/ssshb-21-globals.pdf) - SCAM 2021
- [Type systems for safe strategic rewriting](https://era.ed.ac.uk/handle/1842/41900)
- [Towards Verified Code Reasoning by LLMs](https://arxiv.org/pdf/2509.26546) - extracts claims from LLM reasoning trace, represents them in Datalog, checks whether the claims imply the verification condition that the agent is evaluating.
- [​​A Pipeline Approach to Language Migrations](https://www.infoq.com/articles/pipeline-language-migrations/) - InfoQ article on large scale source to source translations. "Key Takeaway[ 3]: Migration pipelines can — and should — be tailored to the specific goals, needs, and preferences of the organization rather than following a one-size-fits-all process."
- [An example of preparatory refactoring](https://martinfowler.com/articles/preparatory-refactoring-example.html) - Prior usage of the term "preparatory refactoring" for the same basic (but not C-to-Rust-translation-specific) purpose.
- [Repairing Leaks in Resource Wrappers](https://arxiv.org/html/2510.03461v1) - the Field Containment Analysis might be of interest
- [An Empirical Security Evaluation of LLM-Generated Cryptographic Rust Code](https://arxiv.org/pdf/2604.27001) - Analyzing code generated by Gemini 2.5 Pro, GPT-4o, and DeepSeek Coder: "CodeQL produced only two false positives, while our rule-based crypto-specific analyzer  identified vulnerabilities in 57% of the compiled samples with zero false positives."

## Type Mapping / Data Structure Substitution

- {tymcrat} linked above
- [Complexity-Guided Container Replacement Synthesis](https://chengpeng-wang.github.io/publications/OOPSLA2022.pdf) - OOPSLA 2022

## C-to-Rust Translation Writeups

- [tmux-rs](https://richardscollin.github.io/tmux-rs/) ([HN discussion](https://news.ycombinator.com/item?id=44455787))
- [ladybird LibJS](https://ladybird.org/posts/adopting-rust/) ([HN discussion](https://news.ycombinator.com/item?id=47120899))
- [$174 for 28K Lines of Rust](https://dev.to/mariusmomeu/i-spent-174-transpiling-12-open-source-c-projects-28k-lines-to-rust-heres-what-happened-3g9i) - Opus 4.5. Generated unit tests and validated FFI equivalence. Funded by TRACTOR!
- [notes on experimental zig-to-rust effort on Bun](https://lobste.rs/s/otxkjw/bun_js_runtime_is_being_vibe_ported_from#c_xnhdrb) - "The docs/PORTING.md file I've linked to contains a set of ~300 rules for the port [...] Also, they're splitting the port into two phases: A -> crudely port each file in isolation, expect compilation to be broken; B -> wire everything up so it compiles." - [~pscanf](https://lobste.rs/~pscanf)
- [grit](https://blog.gitbutler.com/true-grit) - 360k LoC port/rewrite to safe Rust, over "a few hours a day" x 2-3 weeks and at an estimated cost of ~$15k. Quotes/notes:
  - "What I didn't want was a pure port of C Git in Rust. In fact, the more I dug into this, I'm not even sure I should have replicated every decision that has ever been made in Git, but that's something we can work on now that the original goal is accomplished."
  - "There is essentially one module (date/time) that must talk to C via FFI glue, plus one TTY check. (Apparently, there's no pure-Rust equivalent for localtime_r / strftime / mktime honoring the TZ environment, so it seems that FFI for that is unavoidable.)"
    - [tz-rs](https://github.com/x-hgg-x/tz-rs) addresses this, identifying the issue as implicit writes to TZ from the libc impls
  - API prices for Claude (Sonnet/Opus 4.6) were ~$1.5k/day initially.
- [WOFF2 (C++) to Rust](https://www.youtube.com/watch?v=kcMAiTg5j1w) - literal/mechanical translation was 12 days @ 600 LoC/day, then 8 days of refactoring. Video published in 2022, so no LLM assistance. Manual translation introduced 20 bugs (!), include 2 BorrowMutError and one indexing panic.
- [Flow’s OCaml to Rust Port](https://medium.com/flow-type/flows-ocaml-to-rust-port-78b95bcf49e9)
  - favored behavioral preservation over idiomatic Rust in all but one subsystem.
  - "The approach we took [...] sometimes results in just writing OCaml in Rust syntax with `Rc` and `RefCell` everywhere."
  - "We decided to defer all such potential [idiomaticity] improvements after the completion of Rust port: it’s always easier to do one thing at a time."
- [pgrust](https://malisper.me/postgres-in-rust-regression-suite/)
  1.  Porting feature-by-feature instead of file-by-file scuttled the first attempted port.
  2.  Trying to make c2rust output (5.3 M lines!) incrementally more idiomatic proved too slow/expensive to be feasible.
  3.  Claude's dynamic workflows allowed Opus to mostly port crate-at-a-time, but inconsistent translation of types scuttled integration.
  4.  Finally, redoing the crate-by-crate approach with instructions to eagerly detect cross-crate inconsistencies produced a working version (but one that's 8x slower than the C codebase).
- [Craft](https://www.incredibuild.com/blog/the-fun-part-was-free-proving-it-worked-cost-1-96) - no artifact provided, just a claim of 5.3 KLoC ported for 0.49 B tokens.