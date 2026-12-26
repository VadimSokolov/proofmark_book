# Chapter 4. Economics, Law and Argument in Lean

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 4. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

Can Lean check reasoning written in prose, in economic theory, law, contracts and everyday disputes? The chapter reports FormalEcon (December 2026), in which AI agents formalized 110 published results in economic theory: 83 were proved as printed, 25 were refuted as read, usually for want of an unstated condition, and 2 were left unproved. It takes up three ideas: an assumption record that quotes the source for each hypothesis, separation of roles between agents, and printed versus companion statements. A price list with a volume discount gives an invented example, with two compiled theorems whose proofs are not printed: the claim that a larger order never costs less fails, and it holds below the discount tier. A pricing memo on elasticity of demand, not written in Lean, follows the same pattern. The chapter then treats law as code: how definitions, conditions, deadlines, exceptions and amounts in statutes and contracts become Lean rules, with day counting, defeasible reasoning, vague terms, amendments and checks for conflicts and loopholes. It draws a line between precise rules and legal judgment. It ends with arguments between people, where formalizing premises can locate the crux, and with the limits of what Lean can settle.

## From the literature

FormalEcon by Song, Li, Fang, Lu, Yang and Bergemann (2026), which checks results from Rubinstein's Lecture Notes in Microeconomic Theory, Kahneman and Tversky on prospect theory (1979), Holmström on moral hazard (1979), Kamenica and Gentzkow on Bayesian persuasion (2011) and Richter and Rubinstein on convex preferences (2019); Sergot, Kowalski and colleagues' British Nationality Act in Prolog (1980s); New Zealand's Better Rules program (2010s); the Catala language from Inria; Lexifina's Lean formalization of US law and income tax; Aumann's agreement theorem (1976) and Axiom Math's Lean formalization of it (2026); Coase on transaction costs.

## New results

<!-- results:begin -->
- [A volume discount under which a larger order costs less](../RESULTS.md#volume_price_claim_fails) (Theorem claim_printed_fails, page 41; counterexample, proved): The sales claim that a larger order never costs less in total fails for a price list with a volume tier, because 99 units cost 990 dollars and 100 units cost 800. New in this book.
- [Below the volume tier a larger order never costs less](../RESULTS.md#volume_price_claim_within_tier) (Theorem claim_within_tier, page 41; proved): With a price of 10 dollars a unit below 100 units and 8 dollars from 100 units on, a larger order never costs less in total as long as it stays below 100 units. New in this book.
<!-- results:end -->

## Key terms

machine checked economics, formalized microeconomic theory, assumption record, statement fidelity, counterexample, volume discount, tiered pricing, price elasticity, law as code, rules as code, computational law, statutory interpretation, defeasible logic, exceptions, deadline computation, contract formalization, loophole search, unauthorized practice of law, argument mapping, crux, common knowledge, agreeing to disagree
