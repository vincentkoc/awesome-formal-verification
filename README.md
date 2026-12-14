# Awesome Formal Verification [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources for **formal verification**: model checkers, SAT and SMT solvers, deductive verifiers, smart contract and hardware verification, and how industry uses them.

It also tracks AI work that helps write specifications, proofs, and verified code.

## Contents

- [Model Checkers](#model-checkers)
- [SAT and SMT Solvers](#sat-and-smt-solvers)
- [Deductive Verifiers](#deductive-verifiers)
- [Neural Network Verification](#neural-network-verification)
- [Smart Contract Verification](#smart-contract-verification)
- [Hardware Verification](#hardware-verification)
- [Industry Use](#industry-use)
- [AI for Verification](#ai-for-verification)
- [Learning Resources](#learning-resources)
- [Conferences and Workshops](#conferences-and-workshops)

## Model Checkers

- [Alloy](https://alloytools.org/) - Declarative modeling language and analyzer based on relational logic.
- [Apalache](https://apalache-mc.org/) - Symbolic model checker for TLA+ that uses SMT solving.
- [CBMC](https://www.cprover.org/cbmc/) - Bounded model checker for C and C++ programs.
- [CPAchecker](https://cpachecker.sosy-lab.org/) - Configurable software verification framework for C programs.
- [ESBMC](https://esbmc.org/) - Efficient SMT-based bounded model checker for C, C++, Python, Solidity, and more.
- [mCRL2](https://www.mcrl2.org/) - Process algebra toolset for specifying and verifying concurrent systems.
- [NuSMV](https://nusmv.fbk.eu/) - Symbolic model checker for finite-state systems.
- [nuXmv](https://nuxmv.fbk.eu/) - Extension of NuSMV for infinite-state systems with SMT-based verification.
- [P](https://p-org.github.io/P/) - Language and tools for formally modeling and checking distributed systems.
- [PRISM](https://www.prismmodelchecker.org/) - Probabilistic model checker for systems with random or stochastic behavior.
- [Quint](https://quint-lang.org/) - Modern specification language and tooling based on the temporal logic of actions.
- [SPIN](https://spinroot.com/) - Model checker for verifying multithreaded and distributed software described in Promela.
- [Stateright](https://www.stateright.rs/) - Rust model checker and actor framework for distributed systems.
- [TLA+](https://lamport.azurewebsites.net/tla/tla.html) - Leslie Lamport's formal specification language and tools for designing concurrent and distributed systems.
- [TLA+ Examples](https://github.com/tlaplus/Examples) - Community-maintained collection of TLA+ specifications.
- [TLA+ Foundation](https://foundation.tlapl.us/) - Foundation stewarding the TLA+ language, TLC model checker, and community tools.
- [TLA+ Tools](https://github.com/tlaplus/tlaplus) - Source for the TLC model checker, the SANY parser, and the TLA+ Toolbox.
- [Ultimate](https://github.com/ultimate-pa/ultimate) - Program analysis and verification framework with automata-based software model checking.
- [UPPAAL](https://uppaal.org/) - Tool suite for modeling and verifying real-time systems as timed automata.

## SAT and SMT Solvers

- [Alt-Ergo](https://alt-ergo.ocamlpro.com/) - SMT solver designed for program verification and used by Why3 and Frama-C.
- [Bitwuzla](https://bitwuzla.github.io/) - SMT solver for bit-vectors, floating point, arrays, and uninterpreted functions.
- [CaDiCaL](https://github.com/arminbiere/cadical) - Conflict-driven clause learning SAT solver.
- [cvc5](https://cvc5.github.io/) - Open-source SMT solver with proof production, SyGuS support, and several theories.
- [Kissat](https://github.com/arminbiere/kissat) - Performance-oriented SAT solver derived from CaDiCaL.
- [Rosette](https://emina.github.io/rosette/) - Solver-aided programming language that extends Racket with verification and synthesis.
- [SAT Competition](https://satcompetition.github.io/) - Annual competition of SAT solvers.
- [SMT-COMP](https://smt-comp.github.io/) - Annual competition of SMT solvers.
- [SMT-LIB](https://smt-lib.org/) - Standard input language and benchmark library for SMT solvers.
- [Yices](https://yices.csl.sri.com/) - SMT solver developed at SRI International.
- [Z3](https://github.com/Z3Prover/z3) - SMT solver from Microsoft Research.
- [Z3 Guide](https://microsoft.github.io/z3guide/) - Interactive guide to the Z3 solver and its APIs.

## Deductive Verifiers

- [Aeneas](https://github.com/AeneasVerif/aeneas) - Toolchain that translates safe Rust to pure models for proof in Lean, Rocq, F*, and HOL4.
- [Boogie](https://github.com/boogie-org/boogie) - Intermediate verification language and verifier used by Dafny and other tools.
- [Creusot](https://github.com/creusot-rs/creusot) - Deductive verifier for Rust code based on Why3.
- [Dafny](https://dafny.org/) - Verification-aware programming language with built-in specifications and an automated prover.
- [Flux](https://github.com/flux-rs/flux) - Refinement type checker for Rust.
- [Frama-C](https://frama-c.com/) - Extensible analysis platform for C code with the ACSL specification language.
- [Gobra](https://github.com/viperproject/gobra) - Deductive verifier for Go programs built on Viper.
- [Kani](https://github.com/model-checking/kani) - Bit-precise model checker for Rust built on CBMC.
- [KeY](https://www.key-project.org/) - Interactive deductive verification system for Java programs annotated with JML.
- [Liquid Haskell](https://ucsd-progsys.github.io/liquidhaskell/) - Refinement types for Haskell checked with SMT solvers.
- [Nagini](https://github.com/marcoeilers/nagini) - Static verifier for statically typed Python programs built on Viper.
- [OpenJML](https://www.openjml.org/) - Tool for checking Java programs annotated with the Java Modeling Language.
- [Prusti](https://github.com/viperproject/prusti-dev) - Deductive verifier for Rust built on Viper.
- [SAW](https://tools.galois.com/saw) - Galois's Software Analysis Workbench for verifying LLVM, JVM, and Rust code against specifications.
- [SPARK](https://www.adacore.com/languages/spark) - Formally verifiable subset of Ada with a proof toolset from AdaCore.
- [Stainless](https://github.com/epfl-lara/stainless) - Verification framework for a subset of Scala.
- [VeriFast](https://github.com/verifast/verifast) - Separation-logic-based verifier for C, Java, and Rust programs.
- [Verus](https://github.com/verus-lang/verus) - Tool for verifying the correctness of Rust code using SMT solving.
- [Viper](https://www.pm.inf.ethz.ch/research/viper.html) - Verification infrastructure from ETH Zurich based on permission-based reasoning.
- [Why3](https://www.why3.org/) - Platform for deductive program verification that dispatches to many provers.

## Neural Network Verification

- [alpha-beta-CROWN](https://github.com/Verified-Intelligence/alpha-beta-CROWN) - GPU-accelerated neural network verifier that has won multiple VNN-COMP competitions.
- [Marabou](https://github.com/NeuralNetworkVerification/Marabou) - Framework for verifying properties of deep neural networks.

## Smart Contract Verification

- [Certora Documentation](https://docs.certora.com/) - Documentation for writing and running Certora specifications.
- [Certora Prover](https://github.com/Certora/CertoraProver) - Formal verification tool for smart contracts using the Certora Verification Language.
- [evm-dafny](https://github.com/Consensys/evm-dafny) - Formal specification of the Ethereum Virtual Machine in Dafny.
- [Halmos](https://github.com/a16z/halmos) - Symbolic testing tool for EVM bytecode that reuses Foundry tests.
- [hevm](https://github.com/argotorg/hevm) - Symbolic execution engine and equivalence checker for EVM bytecode.
- [K Framework](https://kframework.org/) - Rewrite-based semantic framework used to define languages and verify programs, including the KEVM semantics.
- [Kontrol](https://github.com/runtimeverification/kontrol) - Formal verification tool for EVM smart contracts integrated with Foundry.
- [Solidity SMTChecker](https://docs.soliditylang.org/en/latest/smtchecker.html) - Solidity's built-in formal verification module based on SMT and Horn solving.

## Hardware Verification

- [ABC](https://github.com/berkeley-abc/abc) - System for sequential logic synthesis and formal verification from UC Berkeley.
- [EBMC](https://www.cprover.org/ebmc/) - Bounded and unbounded model checker for Verilog and SystemVerilog hardware designs.
- [HWMCC](https://hwmcc.github.io/) - Hardware Model Checking Competition.
- [JasperGold](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-gold-verification-platform.html) - Cadence's commercial formal verification platform for hardware.
- [Kôika](https://github.com/mit-plv/koika) - Coq-based hardware design language with verified compilation to circuits.
- [riscv-formal](https://github.com/YosysHQ/riscv-formal) - Formal verification framework for RISC-V processor cores.
- [Sail](https://github.com/rems-project/sail) - Language for describing instruction set architecture semantics.
- [Sail RISC-V](https://github.com/riscv/sail-riscv) - Formal model of the RISC-V ISA written in Sail.
- [SymbiYosys](https://github.com/YosysHQ/sby) - Front end for Yosys-based formal hardware verification flows.
- [Yosys](https://yosyshq.net/yosys/) - Open synthesis framework that also supports formal verification of RTL designs.

## Industry Use

- [Amazon Science Automated Reasoning](https://www.amazon.science/research-areas/automated-reasoning) - Research and publications on automated reasoning at Amazon.
- [Automated Reasoning at AWS](https://aws.amazon.com/what-is/automated-reasoning/) - Overview of how AWS applies automated reasoning across security and cloud services.
- [Cedar](https://cedarpolicy.com/) - Open-source authorization policy language with a verification-guided development process.
- [cedar-policy](https://github.com/cedar-policy/cedar) - Rust implementation of the Cedar authorization policy language.
- [How We Built Cedar](https://arxiv.org/abs/2403.04651) - Paper on building Cedar with verification-guided development.
- [Rust Verification Tools](https://alastairreid.github.io/rust-verification-tools/) - Alastair Reid's survey and notes on tools for verifying Rust programs.
- [Use of Formal Methods at Amazon Web Services](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) - Report on how AWS engineers used TLA+ to find subtle bugs in distributed systems.
- [Verified zkEVM](https://verified-zkevm.org/) - Ethereum Foundation project to formally verify zkEVM implementations.
- [Verify Rust Std](https://model-checking.github.io/verify-rust-std/) - Effort to verify the Rust standard library, with public challenges and tools.

## AI for Verification

- [AI Will Make Formal Verification Go Mainstream](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html) - Martin Kleppmann's essay on LLMs lowering the cost of proof-writing.
- [AlphaVerus](https://arxiv.org/abs/2412.06176) - Paper on bootstrapping formally verified code generation through self-improving translation and treefinement.
- [Automated Reasoning Checks](https://aws.amazon.com/blogs/aws/prevent-factual-errors-from-llm-hallucinations-with-mathematically-sound-automated-reasoning-checks-preview/) - Amazon Bedrock Guardrails feature that validates LLM output against logical rules using automated reasoning.
- [AutoVerus](https://github.com/microsoft/verus-proof-synthesis) - Language-model-driven proof synthesis for Rust programs verified with Verus.
- [CLEVER](https://github.com/trishullab/clever) - Curated Lean benchmark for verified code generation.
- [DafnyBench](https://github.com/sun-wendy/DafnyBench) - Benchmark for formal software verification with language models in Dafny.
- [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) - DeepMind-curated collection of formalized conjectures in Lean.
- [Lean LSP MCP](https://github.com/oOo0oOo/lean-lsp-mcp) - MCP server that lets agents work with Lean through the language server.
- [Safeguarded AI](https://www.aria.org.uk/programme-safeguarded-ai/) - ARIA programme on AI systems with quantitative safety guarantees backed by formal proofs.
- [Towards Guaranteed Safe AI](https://arxiv.org/abs/2405.06624) - Framework paper on safety guarantees for AI systems using world models, safety specifications, and verifiers.
- [Verina](https://github.com/sunblaze-ucb/verina) - Benchmark for verifiable code generation in Lean covering code, specifications, and proofs.

## Learning Resources

- [Alloy Documentation](https://alloy.readthedocs.io/) - Language reference and tutorials for Alloy.
- [Dafny Documentation](https://dafny.org/latest/) - Reference manual, tutorials, and guides for Dafny.
- [Hillel Wayne](https://www.hillelwayne.com/) - Blog and talks on TLA+, Alloy, and practical formal methods.
- [Learn SPARK](https://learn.adacore.com/courses/intro-to-spark/index.html) - AdaCore's interactive introduction to SPARK.
- [Learn TLA+](https://learntla.com/) - Tutorial for learning TLA+ and PlusCal.
- [Logical Foundations](https://softwarefoundations.cis.upenn.edu/lf-current/index.html) - First volume of Software Foundations covering functional programming, logic, and proof.
- [Program Proofs](https://program-proofs.com/) - Book by K. Rustan M. Leino on reasoning about programs and writing verified code in Dafny.
- [SAT/SMT by Example](https://smt.st/) - Introduction to SAT and SMT solving through worked examples.
- [Software Foundations](https://softwarefoundations.cis.upenn.edu/) - Rocq-based series on logic, programming languages, and verified software.
- [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) - Leslie Lamport's book on TLA+, available free online.
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) - Introductory book on proof and dependent type theory in Lean 4.
- [TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html) - Video lectures by Leslie Lamport on TLA+.
- [Verus Guide](https://verus-lang.github.io/verus/guide/) - Tutorial and reference for verifying Rust code with Verus.

## Conferences and Workshops

- [CAV](http://i-cav.org/) - International Conference on Computer Aided Verification.
- [CPP](https://sigplan.org/Conferences/CPP/) - ACM SIGPLAN conference on Certified Programs and Proofs.
- [FMCAD](https://www.fmcad.org/) - Formal Methods in Computer-Aided Design conference.
- [ITP](https://itp-conference.github.io/) - International Conference on Interactive Theorem Proving.
- [SAT](http://www.satisfiability.org/) - International Conference on Theory and Applications of Satisfiability Testing.
- [TACAS](https://etaps.org/) - Tools and Algorithms for the Construction and Analysis of Systems, part of ETAPS.

## Related Lists

- [awesome-formal-verification by ElNiak](https://github.com/ElNiak/awesome-formal-verification) - Resources on formal verification techniques and tools.
- [awesome-formal-verification by hohieuai](https://github.com/hohieuai/awesome-formal-verification) - Theorem provers, SMT and SAT solvers, program verifiers, model checkers, and learning resources.
- [awesome-provable](https://github.com/awesomo4000/awesome-provable) - Links on formal methods for provable code.
- [awesome-web3-formal-verification](https://github.com/johnsonstephan/awesome-web3-formal-verification) - Tools, tutorials, and articles on Web3 formal verification.
- [awesome-proof-engineering](https://github.com/vincentkoc/awesome-proof-engineering) - Sibling list covering proof assistants, proof automation, and verified projects.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. This list is released under the [MIT License](LICENSE).
