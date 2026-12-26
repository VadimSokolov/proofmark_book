# Chapter 2. Verification, AI and Why Now

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 2. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

Why can business rules be machine checked now, and what does a proof leave open? The chapter compares three ways to trust a claim (trust the person, check the evidence, trust a procedure) and follows proof checking from Euclid through formal logic to proof assistants and Lean 4. The history yields two dangers, hidden assumptions and inconsistent rules, and one economic distinction: finding a proof is hard, while checking it is usually cheap. A Lean proof certifies that a proposition follows from the definitions and axioms. It does not certify that the formal rule says what the source means (statement fidelity), or that the data are true. The chapter surveys AI theorem proving and autoformalization from 2024 to 2026, including AlphaProof, Aristotle, AxiomProver, Gauss on sphere packing, the verified compression library lean-zip and the formal-papers repository of Google DeepMind. It describes a planned five step workflow in which Claude drafts a rule, a fresh session attacks it and an expert signs it off. It closes with reasons the window is open: law being written in Lean, the cost of regulatory compliance, questions about compliance audit reports such as SOC 2 and venture capital in verification companies.

## From the literature

Euclid's Elements (around 300 BCE); Hilbert's Foundations of Geometry (1899); Leibniz's universal formal language and calculus of reasoning (1670s); Frege's Begriffsschrift (1879); Russell's paradox (1902); Whitehead and Russell's theory of types in Principia Mathematica; Gödel's incompleteness theorem (1931); Turing on the halting problem (1936); Turing and Good's weight of evidence in bans and decibans; de Bruijn's Automath and the de Bruijn criterion (from 1967); Appel and Haken's Four Color Theorem proof (1976) and its formal proof by Gonthier and Werner (2005); Gonthier's team on the Feit Thompson odd order theorem (2012); Hales's Flyspeck proof of the Kepler conjecture (2014); Scholze's challenge and the Liquid Tensor Experiment (2020); Tao's formalization of the polynomial Freiman Ruzsa conjecture (2023); AlphaProof at the International Mathematical Olympiad (2024); Leroy's verified CompCert compiler; Regehr's group on compiler bugs (Yang, Chen, Eide and Regehr, 2011); Morrison's lean-zip (2026); Crain and Crain on the cost of federal regulation (2023); the American Hospital Association on regulatory burden (2017).

## New results

<!-- results:begin -->
No new results of this chapter are catalogued.
<!-- results:end -->

## Key terms

formal verification, proof assistant, interactive theorem prover, Lean 4, Mathlib, trusted kernel, type theory, AI theorem proving, large language models, autoformalization, statement fidelity, adversarial review, verified software, seL4, Cedar, cost of compliance, title insurance, proof carrying certificates
