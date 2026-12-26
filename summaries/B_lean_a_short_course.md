# Appendix B. Lean: A Short Course

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), appendix B. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

What does a reader need to know about the Lean theorem prover to read a machine checked rule, and what must that reader trust? This appendix is a short course in Lean 4 for readers without programming experience: values, types, definitions, structures, lists, propositions, tactics, decidable rules and the placeholder sorry. It then describes the trusted computing base of a proof: the kernel, the axioms, the compiler and hardware, and the statement itself. It covers the axiom audit with print axioms, the risk of native_decide, independent proof checkers and Comparator, cryptographic hashes of rules and data, and version pinning. It states four ways a stamp could still be wrong, the two main ones being a misread source and false or incomplete data. Twenty patterns for writing business rules follow, each with a short Lean sketch: thresholds, caps, rolling windows, deadlines, effective dates, quantifiers, required and prohibited content, separation of duties, totals and rounding. The sketches are not compiled theorems. The last section explains dependent type theory and the Curry Howard correspondence: propositions as types, inductive types, universes, proof irrelevance, definitional equality and the three standard axioms. Stamps and the company policies around them are a proposal.

## From the literature

The de Bruijn criterion; the Curry Howard correspondence, noticed by Curry in the 1930s and made precise by Howard (1969); Carneiro's consistency proof for the type theory of Lean 3 relative to ZFC with inaccessible cardinals (master's thesis, 2019); Carneiro's Lean4Lean reimplementation of the Lean kernel; Diaconescu's theorem on the law of the excluded middle; the simply typed lambda calculus and natural deduction; the Google DeepMind formal conjectures and formal papers projects; a 2026 framework for proof carrying certificates.

## New results

<!-- results:begin -->
No new results of this appendix are catalogued.
<!-- results:end -->

## Key terms

Lean 4 tutorial, Mathlib, proof assistant, interactive theorem prover, type checker, trusted computing base, kernel, propext, Quot.sound, Classical.choice, sorryAx, axiom audit, native_decide, independent checker, nanoda, con-leche, Lean Kernel Arena, Comparator, reproducibility, hashing, salt, version pinning, dependent types, propositions as types, decidability, formalizing rules, rules as code, statement fidelity
