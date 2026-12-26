# Results by chapter <small>Proofmark</small>

The results of Proofmark: Lean Verification, AI Stamps and the Business of Trust that are new in the book, that come from the authors' own papers, or that correct one of those papers, as the book states them: 12 entries (8 proved, 4 counterexample). Results of other authors that the book presents are credited in the [chapter summaries](https://github.com/VadimSokolov/proofmark_book/tree/main/summaries).

Status: proved; conditional (proved assuming the named statements, which the book does not prove); open (stated as an open question); counterexample (a proved counterexample); withdrawn (found wrong after release; the entry says what was wrong and which version corrects it).

## Chapter 0. Prologue: Where Is the Money?

<a id="price_guarantee_blind_to_spread"></a>

### A price guarantee says nothing about the spread

Theorem guarantee_blind_to_spread, page 3 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. A drug claim $c$ has a list price $\mathrm{awp}(c)$ (the average wholesale price), an amount $\mathrm{billed}(c)$ charged to the health plan and an amount $\mathrm{paid}(c)$ that the pharmacy receives, all rational numbers. A list of claims meets the guarantee with discount $d\in\mathbb{Q}$ when $\sum_c \mathrm{billed}(c)\le (1-d)\sum_c \mathrm{awp}(c)$. If two lists of claims have the same billed amounts and the same list prices, claim by claim, then for every $d$ the first list meets the guarantee if and only if the second does. Nothing is assumed about the amounts $\mathrm{paid}(c)$. The Lean proof is printed in full.

Source: [`source/prologue.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/prologue.tex), label `res:guarantee_blind_to_spread`.

<a id="pass_through_fixes_margin"></a>

### Pass through pricing fixes the margin at the fee

Theorem passThrough_caps_margin, page 4 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. Let $f\in\mathbb{Q}$ and let every claim $c$ in a list of $n$ claims satisfy $\mathrm{billed}(c)=\mathrm{paid}(c)+f$, where $\mathrm{billed}(c)$ is the amount charged to the health plan and $\mathrm{paid}(c)$ the amount that the pharmacy receives. Then the total spread $\sum_c(\mathrm{billed}(c)-\mathrm{paid}(c))$ equals $f\,n$. The proof, by induction on the list, was compiled with Lean 4.25.0 and is not printed.

Source: [`source/prologue.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/prologue.tex), label `res:passThrough_caps_margin`.

## Chapter 4. Economics, Law and Argument in Lean

<a id="volume_price_claim_fails"></a>

### A volume discount under which a larger order costs less

Theorem claim_printed_fails, page 41 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: counterexample, proved.

Statement. Let a unit cost 10 dollars in an order of fewer than 100 units and 8 dollars in an order of 100 units or more, and let $T(q)$ be the total price of $q$ units. It is not true that $T(a)\le T(b)$ for all natural numbers $a\le b$; for example $T(99)=990$ and $T(100)=800$. The Lean proof was compiled with Lean 4.25.0 and is not printed.

Source: [`source/x_formalecon.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_formalecon.tex), label `res:claim_printed_fails`.

<a id="volume_price_claim_within_tier"></a>

### Below the volume tier a larger order never costs less

Theorem claim_within_tier, page 41 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. Let a unit cost 10 dollars in an order of fewer than 100 units and 8 dollars in an order of 100 units or more, and let $T(q)$ be the total price of $q$ units. For natural numbers $a\le b$ with $b<100$, $T(a)\le T(b)$. The Lean proof was compiled with Lean 4.25.0 and is not printed.

Source: [`source/x_formalecon.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_formalecon.tex), label `res:claim_within_tier`.

## Chapter 5. Where Stamps Fit: Industries and Worked Examples

<a id="reconciliation_missing_line"></a>

### A reconciliation with a line left out does not add up

Theorem missing_line_fails, page 66 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. Say that an adjusted figure $y$ reconciles with a reported figure $x$ through a list of adjustments when $x$ plus the sum of the adjustments equals $y$. The adjusted figure 145 does not reconcile with the reported figure 96 through the adjustments 18 and 22. The figures, in millions of dollars, are those of an invented company whose third adjustment, of 9, was left out of the table. The Lean proof is printed in full.

Source: [`source/x_reporting.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_reporting.tex), label `res:missing_line_fails`.

## Chapter 6. Clinical Trials, from Protocol to Results

<a id="protocol_schedule_conflict"></a>

### Two pages of a trial protocol that contradict each other

Theorem schedule_conflict, page 84 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: counterexample, proved.

Statement. Study days are integers without a day 0, and day 1 is the day of the first dose, so from a day $t<0$ to day 1 there are $-t$ days. One page of an invented protocol allows a test on every day $t$ with $-28\le t\le -1$. Another page asks that on day 1 the result be at most 14 days old. There is a day that the first page allows and for which the second page fails, namely $t=-21$. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:schedule_conflict`.

<a id="protocol_schedule_repaired"></a>

### A screening period of 14 days repairs the protocol

Theorem conflict_repaired, page 84 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. Study days are integers without a day 0, and day 1 is the day of the first dose, so from a day $t<0$ to day 1 there are $-t$ days. A test on any day $t$ with $-14\le t\le -1$ gives a result that is at most 14 days old on day 1. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:conflict_repaired`.

<a id="dose_increase_is_earned"></a>

### The dose goes up only when it has been earned

Theorem up_is_earned, page 86 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. At one dose of a trial let $t$ people be treated, $w$ of them watched to the end of the observation period, and $l$ of them have a side effect that counts, with $t,w,l$ natural numbers. The rule has four answers, namely stop (go no higher), wait, up (go to the next dose) and more (treat more people at this dose). It answers stop if $l\ge 2$; otherwise wait if $w<t$; otherwise up if $t\ge 6$, or if $t\ge 3$ and $l=0$; otherwise more. Whenever the rule answers up, $t\ge 3$, $w\ge t$ and $l<2$. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:up_is_earned`.

<a id="reporting_one_clock_fails"></a>

### A reporting procedure with one clock can break the rule

Theorem procedure1_is_not_enough, page 89 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: counterexample, proved.

Statement. A case has three dates, counted in days, namely $r$ when the sponsor first has the information, $q$ when the sponsor finds that the case must be reported, and $s$ when the report goes to the FDA. The regulation for an unexpected event that is fatal or life threatening, as the book writes it, asks for $s\le r+7$ and $s\le q+15$. The procedure $s\le q+7$ does not guarantee it, since $r=4$, $q=9$, $s=14$ satisfies the procedure and violates the regulation. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:procedure1_is_not_enough`.

<a id="reporting_two_limits_suffice"></a>

### A reporting procedure with two limits always keeps the rule

Theorem procedure2_is_enough, page 89 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. A case has three dates, counted in days, namely $r$ when the sponsor first has the information, $q$ when the sponsor finds that the case must be reported, and $s$ when the report goes to the FDA. If $q\le r+2$ and $s\le q+5$, then $s\le r+7$ and $s\le q+15$, which are the two limits that the book writes down for an unexpected event that is fatal or life threatening. The words "as soon as possible" of the regulation are not part of the model. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:procedure2_is_enough`.

<a id="recoding_subtract_one_swaps"></a>

### Subtracting one swaps the treatment groups

Theorem subtract_one_swaps, page 90 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: counterexample, proved.

Statement. A random list writes the treated group as 1 and the control group as 2, and the analysis expects 1 for treated and 0 for control. Call a map of natural numbers faithful when it sends the code of each group on the list to the code that the analysis expects for the same group. The map $n\mapsto n-1$ is not faithful. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:subtract_one_swaps`.

<a id="recoding_faithful"></a>

### A recoding that keeps the treatment groups

Theorem right_recoding, page 90 of Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1. New in this book.

Status: proved.

Statement. A random list writes the treated group as 1 and the control group as 2, and the analysis expects 1 for treated and 0 for control. Call a map of natural numbers faithful when it sends the code of each group on the list to the code that the analysis expects for the same group. The map that sends 1 to 1 and every other natural number to 0 is faithful. The Lean proof is printed in full.

Source: [`source/x_trials.tex`](https://github.com/VadimSokolov/proofmark_book/blob/v1.0.0/source/x_trials.tex), label `res:right_recoding`.

***

<small>License: Text, figures and PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](https://opensource.org/license/mit).</small>

<small>This page is generated from the book's repository ([main](https://github.com/VadimSokolov/proofmark_book/tree/main)). The numbers and pages are those of the PDF, [version 1.0.0](https://github.com/VadimSokolov/proofmark_book/releases/tag/v1.0.0).</small>

<!-- Generated by bookrepo.py from book.yaml and results.yaml. Edit those files, not this one. -->
