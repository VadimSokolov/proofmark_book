# Chapter 0. Prologue: Where Is the Money?

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 0. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

How can an employer turn an AI reading of a health insurance or pharmacy benefit manager (PBM) contract into something it can prove, fix and enforce? The Prologue starts from Mark Cuban's advice of 2026 to have Claude summarize such contracts, and notes what a summary lacks: a number, certainty, a counteroffer and enforcement. The method is to write the contract's terms as Lean definitions, which an AI drafts and a benefits lawyer confirms, and to check what follows with the Lean kernel. An invented employer with 90,000 drug claims shows how spread pricing, retained rebates and specialty drug reclassification would add up to a figure traceable claim by claim. Two compiled theorems treat the pricing clauses. A guarantee on the discount from average wholesale price (AWP) says nothing about what the pharmacy was paid, so it puts no limit on the spread; its proof is printed. Under pass through pricing with a fixed fee per claim, the total spread equals the fees; its proof is not printed. The chapter also lists five ways in which verification can improve a negotiation, discusses missing data, public benchmarks such as the National Average Drug Acquisition Cost (NADAC) and a Bayes ledger for evidence, and introduces the proposed Proofmark stamp.

## From the literature

Mark Cuban's advice to have AI read health insurance and PBM contracts (2026); Claude's summary of the city of Denver's PBM contract, as Cuban reported it (2026); the National Average Drug Acquisition Cost, a federal survey based benchmark of what retail pharmacies pay for drugs.

## New results

<!-- results:begin -->
- [A price guarantee says nothing about the spread](../RESULTS.md#price_guarantee_blind_to_spread) (Theorem guarantee_blind_to_spread, page 3; proved): Change what the pharmacies are paid in any way, and a guarantee on the average discount from the list price is met exactly as before, so the guarantee puts no limit on the spread that a pharmacy benefit manager keeps. New in this book.
- [Pass through pricing fixes the margin at the fee](../RESULTS.md#pass_through_fixes_margin) (Theorem passThrough_caps_margin, page 4; proved): If the plan is billed what the pharmacy was paid plus a fixed fee per claim, the total spread is exactly the fee times the number of claims, whatever the drugs cost. New in this book.
<!-- results:end -->

## Key terms

pharmacy benefit manager, PBM, spread pricing, drug rebates, specialty drug reclassification, pass through pricing, transparent PBM, average wholesale price, AWP, discount guarantee, self insured employer health plan, contract review with AI, claims audit, NADAC, Lean theorem prover, formal verification of contracts, Mark Cuban, Cost Plus Drugs
