# Chapter 6. Clinical Trials, from Protocol to Results

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 6. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

Can machine checked rules catch errors in clinical trials? The chapter reviews four things somebody has to verify (protocol, data, procedures and software), the evidence on what goes wrong and what has been tried. It then proposes writing trial rules in Lean, drafting each twice, testing each on invented participants and having a person sign. Seven compiled theorems, printed in full, treat invented or simplified cases: two protocol pages on a kidney test that contradict each other and a repair; a dose escalation rule that says up only when at least three people have been treated, all watched to the end, with fewer than two limiting side effects; a safety reporting procedure with one clock that can break the legal time limit and one with two limits that keeps it; and two recodings of treatment groups, one that swaps them and one that keeps them. It also discusses checking records against the protocol version in force, consent, audit trails and an invented trial stamp. A proof cannot show that a drug works or that records are true. None of the proposal has been tried on a real trial.

## From the literature

The TGN1412 trial and the Expert Scientific Group report (2006); Getz et al. on protocol amendments (2016, 2024); Ross, Tu, Carini and Sim on eligibility criteria (2010); the French inspection report on the Rennes trial (2016); Yelland et al. on recruitment and randomization errors (2018); Garza et al. on data error rates (2025); Sheetz et al. on source data verification (2014); Carlisle on false patient data (2021); Aboumatar et al. on a trial with swapped groups (2018, replaced 2019); Baggerly and Coombes on forensic bioinformatics (2009); ten Teije et al. on formal methods for medical protocols (2006); Connors, Muñoz, Schnur and Siminiceanu on spacecraft procedures (2009); StatClaim by Manathunga, AdaptCert by Yang, Jiang, Wang and Ding, MedLean by Tang, Li and Zhao, ClinLean by Smith, and Do, Kim and Kim on Lean clinical decision rules (all 2026); ICH E6(R3) (2025) and ICH M11 (2025).

## New results

<!-- results:begin -->
- [Two pages of a trial protocol that contradict each other](../RESULTS.md#protocol_schedule_conflict) (Theorem schedule_conflict, page 84; counterexample, proved): One page of an invented protocol allows a test on any of the 28 days before the first dose, another asks for a result at most 14 days old, and a test on day -21 satisfies the first page and violates the second. New in this book.
- [A screening period of 14 days repairs the protocol](../RESULTS.md#protocol_schedule_repaired) (Theorem conflict_repaired, page 84; proved): If the test is made in the 14 days before the first dose, its result is never too old on the day of the dose. New in this book.
- [The dose goes up only when it has been earned](../RESULTS.md#dose_increase_is_earned) (Theorem up_is_earned, page 86; proved): Whenever the book's rule for raising the dose in a trial allows the next dose, at least three people have been treated at the present dose, all of them have been watched to the end, and fewer than two had a limiting side effect. New in this book.
- [A reporting procedure with one clock can break the rule](../RESULTS.md#reporting_one_clock_fails) (Theorem procedure1_is_not_enough, page 89; counterexample, proved): A company procedure that allows seven days from the finding that a case must be reported does not guarantee the legal limit of seven days from the first information. New in this book.
- [A reporting procedure with two limits always keeps the rule](../RESULTS.md#reporting_two_limits_suffice) (Theorem procedure2_is_enough, page 89; proved): If a sponsor decides within two days whether a case must be reported and sends the report within five more, both legal limits are kept, whatever the dates are. New in this book.
- [Subtracting one swaps the treatment groups](../RESULTS.md#recoding_subtract_one_swaps) (Theorem subtract_one_swaps, page 90; counterexample, proved): A recoding that turns the codes 1 and 2 into 0 and 1 looks right and gives the groups of the trial the wrong codes. New in this book.
- [A recoding that keeps the treatment groups](../RESULTS.md#recoding_faithful) (Theorem right_recoding, page 90; proved): The recoding that keeps 1 and sends every other code to 0 gives each group of the list the code that the analysis expects, although it would also count a mistyped code as control. New in this book.
<!-- results:end -->

## Key terms

clinical trial protocol, protocol amendment, protocol deviation, good clinical practice, GCP, eligibility criteria, inclusion and exclusion criteria, informed consent, dose escalation, 3+3 design, phase I, safety reporting, serious adverse event, standard operating procedures, SOP, source data verification, risk based monitoring, data integrity, randomization, statistical analysis plan, formal verification of clinical guidelines, Lean 4, LLM autoformalization
