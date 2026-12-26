# Chapter 10. The Website and the Technology

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 10. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

What would the product behind a verification stamp look like, and who would answer for its rules? The chapter is a design, written in the present tense, for a service of which there is at most a prototype. It proposes a public website with one click verification, a workspace, and a registry of stamp pages showing the verdict, the rules, data fingerprints, an evidence ledger, exceptions, what was not checked, proof replay and history. An imagined first week follows a benefits manager auditing a pharmacy contract: clause inventory, definitions written in Lean, column mapping, results marked holds, fails, not checkable or ambiguous, an assumption record, and a report with proposed replacement clauses. The technical design has five layers, with open source rule libraries under a checker service and registry. It sets out statement fidelity and graded expert signoff from A to D, what a signer attests, how a wrong rule would be corrected and dependent stamps revoked, validation against court cases, survey findings and audits, and data privacy, including running the checker inside the customer's environment.

## From the literature

Lean 4, Mathlib and lean-us-law; Comparator, a public Lean replay tool; Lean4Lean, a second implementation of the Lean kernel; dated parameters as in lawlib; the faithfulness audit of formal-mathfin and the fidelity artifacts of EconCSLib, from which the graded signoff is adapted; the assumption record format of FormalEcon; the validation of a tax model in the Lexifina project; Mark Cuban's advice to have AI inventory a contract.

## New results

<!-- results:begin -->
No new results of this chapter are catalogued.
<!-- results:end -->

## Key terms

verification registry, stamp page, QR code verification, one click verification, proof replay, product architecture, rule libraries, statement fidelity, faithfulness audit, autoformalization review, expert signoff, assumption record, pharmacy benefit manager contract audit, PBM, claims audit, business associate agreement, data privacy, web accessibility, rules as code, legal tech
