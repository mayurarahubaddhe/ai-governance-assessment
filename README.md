# AI Responsible Product Assessment

A tool that assesses an AI-powered system against defined Responsible AI, governance, and regulatory controls, identifies evidence-backed gaps, and recommends remediation.

**This is not an "is this AI ethical?" tool.** "Ethical" isn't measurable, and a tool that outputs an ethics score manufactures false confidence. This tool instead evaluates whether specific, named controls (drawn from NIST AI RMF and the EU AI Act) are actually documented and evidenced for a given system. It leads with a checklist of what to fix, not a number. It's explicit about what could not be verified, and it never treats missing evidence as a pass.

## What it does

1. **Intake**: a short set of questions establishes what the system does, who it affects, and what data it uses. If a system does several things, run a separate assessment for each use. An optional last question adds extra regulatory packs.
2. **Risk & EU AI Act classification**: a fully deterministic rules engine (no AI judgment involved) computes a risk tier and EU AI Act status, including a hard block for Article 5 prohibited practices. A regulatory snapshot shows the dates that apply.
3. **Evidence review**: mark each applicable governance criterion as Pass, Partial, Fail, Unable to assess, or Not applicable.
4. **Report**: opens with **what to fix, most serious first**, a checklist of specific gaps and the evidence needed to close each one. Supporting scores sit below it: verdict, readiness, confidence, findings by severity, and a domain scorecard, plus a "How this was scored" panel that lists the weights and thresholds. Downloadable.

## Regulatory coverage

- **Core:** the EU AI Act (as amended by the Digital Omnibus: Annex III high-risk obligations apply from 2 December 2027, Annex I products from 2 August 2028) and the NIST AI RMF.
- **Optional packs:** ISO/IEC 42001, US state and federal rules, and financial services (SR 26-2, DORA, GDPR Art. 22). Each pack adds a few criteria that become mandatory once you select it.
- **Dates carry a "checked" stamp**, and some items are marked as not re-verified. This area changes fast, so confirm any date against the official source before relying on it.

## Before you try it: this version is manually assessed

**There is no auto-fill.** You can upload supporting documents (PDF, Word, text), but in this shared version they're stored for your own reference only. The tool does not read them or populate answers. Depending on the system's risk tier, roughly 15 to 74 core criteria will apply, plus a few more for each optional pack you select, and **you mark the status of each one yourself**, based on your own review of the evidence.

This is a deliberate, disclosed limitation. An AI-assisted evidence-mapping step exists in the underlying design (see the guide, Section 8), where a model proposes a status per criterion for a human to accept or reject. That step needs a live model connection this standalone page doesn't have, so it's switched off here in favor of full manual review. Expect a real assessment to take some hands-on time, not a few seconds.

## Try it

**[Open the live tool](https://mayurarahubaddhe.github.io/ai-governance-assessment/)**: runs directly in your browser, no install, no account, no download.

Two demo scenarios are preloaded (a high-risk credit engine and a low-risk internal summarizer) so you can see the full report without working through every criterion by hand first.

*Nothing you enter or upload leaves your browser. Everything runs client-side.*

## Documentation

📄 **[Framework & User Guide (PDF)](./AI-Governance-Assessment-Guide.pdf)** covers:
- Why "is this AI ethical?" is the wrong question, and what this tool measures instead
- The 18-domain assessment framework, and how criteria are built around evidence, not assertions
- How the risk & context engine decides which controls apply to a given system
- How the EU AI Act, NIST AI RMF and the optional packs are incorporated, with the current dates
- How scoring works in plain terms: readiness, confidence, and verdict
- The role of AI in the tool (it proposes evidence mappings and never sets the final score)
- A step-by-step usage guide

## Current scope

- **Evidence-based assessment only.** You supply the documentation and evidence. The tool doesn't yet assess a system from its public web presence alone (planned).
- **No persistence.** Assessments live only in your browser session and are lost on refresh. Download your report before closing the tab.
- **A representative set of criteria**, not yet the full eventual library. The pack criteria are small, early sets.
- **Not a legal compliance certification.** Regulatory mapping is a traceability aid, not legal advice.

## Feedback

Issues and discussion are welcome via GitHub Issues, particularly on the framework structure, the scoring weights and thresholds, and any regulatory date that looks out of date.

---

*Built by Mayura Rahubaddhe.*
