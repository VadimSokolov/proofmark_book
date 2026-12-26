# Chapter 5. Where Stamps Fit: Industries and Worked Examples

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 5. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

Where would formal verification of business rules be worth paying for? The chapter scores six markets and proposes an order of entry: senior living and business procurement first, then property, healthcare, education and finance. For each it lists proposed Lean stamps, buyers, illustrative prices and obstacles. It treats healthcare at length: which rules are precise, evidenced or matters of clinical judgment; employer pharmacy contracts, prior authorization deadlines, claim denials and HIPAA privacy. A proposed decision stamp would record the model version, the rule in force and the time before a decision drafted by AI takes effect, chained and anchored so that later changes can be detected. Further examples cover price transparency, nurse staffing ratios, controlled substance counts and medication reconciliation. A section on corporate reporting shows which claims in an earnings release can be proved (statements and segments that tie, non GAAP reconciliations, covenant ratios). One compiled theorem, printed in full, shows that an invented reconciliation with a line left out fails; three others were compiled but are not printed. Ten worked examples run from Chicago security deposits and invoice matching to chain of title, lien priority and course credentials. Their Lean sketches are not compiled, and the stamps and counterexamples are invented.

## From the literature

National Post acute and Long term Care Study (2025) counts of residential care communities; the CMS count of certified nursing facilities (2025); the estimate of federal compliance cost made for the National Association of Manufacturers (2023); the American Hospital Association figure for administrative compliance cost (2017); Rashie and Rashi on type checked compliance (2026); the CMS interoperability and prior authorization rule, with deadlines applying from 2026; the No Surprises Act; the Financial Times Alphaville column on reading annual reports (2026); the SEC proposal on semiannual reporting (May 2026); the SEC Chief Accountant's statement on AI in financial reporting (3 December 2026), as summarized by Debevoise & Plimpton; PCAOB staff guidance on auditing companies that use AI (17 December 2026); a Workiva survey of institutional investors (2026); the lean-us-law repository of encoded statutes.

## New results

<!-- results:begin -->
- [A reconciliation with a line left out does not add up](../RESULTS.md#reconciliation_missing_line) (Theorem missing_line_fails, page 66; proved): In an invented earnings release, reported income of 96 and the two listed adjustments of 18 and 22 do not give the adjusted figure of 145, because a third adjustment of 9 was left out of the table. New in this book.
<!-- results:end -->

## Key terms

compliance automation, rules as code, compliance as code, RegTech, senior living, assisted living, nursing home survey readiness, procurement, invoice matching, rebates, property law, landlord tenant ordinance, security deposit, title insurance, healthcare compliance, prior authorization, utilization management, claim denials, AI decision audit trail, time stamp, hash chain, pharmacy benefit manager, financial reporting, non GAAP measures, debt covenants, tie out, formal verification, theorem proving, Lean 4
