# Proofmark <small>Lean Verification, AI Stamps and the Business of Trust</small>

By Nick Polson and [Vadim Sokolov](https://orcid.org/0000-0002-6618-2965).

[PDF](https://github.com/VadimSokolov/proofmark_book/releases/download/v1.0.0/proofmark_book.pdf), [source on GitHub](https://github.com/VadimSokolov/proofmark_book/tree/v1.0.0), [paperback on amazon.com](https://www.amazon.com/dp/B0HXMJXPLD) [![DOI 10.5281/zenodo.25646105](https://zenodo.org/badge/DOI/10.5281/zenodo.25646105.svg)](https://doi.org/10.5281/zenodo.25646105)

## Description

Artificial intelligence has had some of its greatest successes in code and in mathematics, where a machine can check the answer by tests and formal proofs. This book asks how such checks could be built for ordinary business. Its proposal is a stamp that says what was checked, against which records, and what was not. The rules behind a stamp are written in Lean, a proof assistant whose small kernel checks every step of a proof, and beside them stands a ledger of evidence for the facts that no proof can settle.

The book starts with Mark Cuban's advice to paste a health plan contract into an AI model, and shows, for an invented employer, how such a reading can become exact figures, proved loopholes and stronger clauses. The authors prove that a common price guarantee says nothing about the spread kept by the pharmacy benefit manager, and that a replacement clause fixes that spread at a set fee per claim. A chapter on clinical trials has small theorems checked by Lean: two pages of an invented protocol contradict each other, a rule for raising the dose never does so before at least three people have been watched to the end, a company procedure for reporting harm that sets two time limits always keeps the two legal ones, and a simple recoding of the data swaps the treatment groups. Other chapters treat supplier contracts, senior living, leases and deposits, hospitals, corporate reports, shipping and a children's picture book.

The appendices hold a gallery of examples, fifteen contract clauses worked as negotiations, a short course in Lean, the mathematics of evidence, search and errors, and a guide to public Lean repositories. The company in the book has not been founded, its customers are invented and no stamp has been issued.

## How to cite

Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105.

```bibtex
@book{polsonsokolov2026proofmark_book,
  author = {Polson, Nick and Sokolov, Vadim},
  title = {{Proofmark: Lean Verification, AI Stamps and the Business of Trust}},
  year = {2026},
  publisher = {Independently published},
  doi = {10.5281/zenodo.25646105},
  url = {https://github.com/VadimSokolov/proofmark_book}
}
```

## Main results

- [A price guarantee says nothing about the spread](results.html#price_guarantee_blind_to_spread) (Theorem guarantee_blind_to_spread, page 3): Change what the pharmacies are paid in any way, and a guarantee on the average discount from the list price is met exactly as before, so the guarantee puts no limit on the spread that a pharmacy benefit manager keeps.
- [Pass through pricing fixes the margin at the fee](results.html#pass_through_fixes_margin) (Theorem passThrough_caps_margin, page 4): If the plan is billed what the pharmacy was paid plus a fixed fee per claim, the total spread is exactly the fee times the number of claims, whatever the drugs cost.
- [Two pages of a trial protocol that contradict each other](results.html#protocol_schedule_conflict) (Theorem schedule_conflict, page 84): One page of an invented protocol allows a test on any of the 28 days before the first dose, another asks for a result at most 14 days old, and a test on day -21 satisfies the first page and violates the second. Status: counterexample, proved.
- [The dose goes up only when it has been earned](results.html#dose_increase_is_earned) (Theorem up_is_earned, page 86): Whenever the book's rule for raising the dose in a trial allows the next dose, at least three people have been treated at the present dose, all of them have been watched to the end, and fewer than two had a limiting side effect.
- [A reporting procedure with two limits always keeps the rule](results.html#reporting_two_limits_suffice) (Theorem procedure2_is_enough, page 89): If a sponsor decides within two days whether a case must be reported and sends the report within five more, both legal limits are kept, whatever the dates are.

All 12 results of the book (8 proved, 4 counterexample) are on the page [Results by chapter](results.html), each with its statement, status and number.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/proofmark_book/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/proofmark_book/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
