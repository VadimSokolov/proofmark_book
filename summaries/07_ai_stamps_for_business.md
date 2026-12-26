# Chapter 7. AI Stamps for Business

<!-- cite:begin -->
From *Proofmark: Lean Verification, AI Stamps and the Business of Trust* by Nick Polson and Vadim Sokolov (2026), chapter 7. Cite as Polson and Sokolov (2026), *Proofmark: Lean Verification, AI Stamps and the Business of Trust*, edition 1, https://doi.org/10.5281/zenodo.25646105. Source: https://github.com/VadimSokolov/proofmark_book.
<!-- cite:end -->

How can a business trust what an AI agent does? The chapter describes a proposed AI stamp: each output or action that matters is checked in Lean against the company's own policy before it takes effect, and the model, from any vendor, is treated as an untrusted oracle. The stamp certifies only that a specific output satisfies a specific rule on declared inputs on a given date, not that the model is accurate or safe in general. Six kinds are described: action, calculation, grounding, document policy, data handling and change stamps. A trust boundary separates the model from the deterministic checker: the output is parsed into a typed record, facts such as budgets and approvals come from the business's own systems, and uncertain facts go into a ledger. A purchasing policy with separation of duties, sketched in Lean and not compiled, and four invented scenarios (purchasing, insurance claims, contract drafting, finance close) show integration through an API call, versioned policies and illustrative volume pricing. The limits are stated: no certification of judgment, of unwritten rules, of true inputs or of a faithful translation of policy. No such service from Proofmark is on sale.

## From the literature

Rashie and Rashi on type checked compliance, which treats each proposed agent action as a conjecture to be proved in Lean (2026); Koomullil on proof carrying certificates for large language model pipelines, with its trust boundary, axiom audit and universal assurance card (2026); Amazon's SampCert, a verified differential privacy sampler written in Lean; Harmonic's Aristotle, used in the work of Rashie and Rashi to translate institutional policies into Lean.

## New results

<!-- results:begin -->
No new results of this chapter are catalogued.
<!-- results:end -->

## Key terms

AI stamps, AI agents, agentic AI, guardrails, AI governance, policy enforcement, runtime verification, proof carrying certificates, trust boundary, untrusted oracle, hallucination, grounding, citation checking, separation of duties, differential privacy, regression testing of prompts and models, model agnostic, large language models, LLM, Lean 4, AI compliance, audit trail
