# Requests to the PI

What the executor needs from the PI, in one place, so that nothing is forgotten (Q37). The executor updates this file in
every turn that opens, changes or closes a request; `ROADMAP.md` says which step each request unblocks, and `NOTES.md`
§3.2 keeps the details of every source (D1–D13).

**How to hand things over.**
- **Secrets**, such as a password: as an environment variable of the session's environment, never in a message.
- **Papers**: none behind a paywall is needed (Q36). An open text the executor cannot reach needs only its host allowed.
- **Third-party data**: in a private GitHub repository the session can attach read-only, or attached to a message; never
  in this public repository (Q27).
- **Hosts**: allowed in the environment's network settings, on request; the list below is what the PI has allowed.

## Open

The PI asked for a more solid engineering side before some steps are actioned (Q37). The engineering steps E1(b), E2 and
E3 of `ROADMAP.md` are done, and so is the overview H1 (2026-10-10): a reader now has a library to compute with, a
report to check, a case to rerun in a minute, and about fifteen pages to start from. Which of these requests come first
is the PI's call.

| # | What | Unblocks | Why | Asked |
|---|---|---|---|---|
| R1 | two readers who are people: one reruns W1's report end to end from `STANDARD.md`, the case folder, its pinned `requirements.txt` and the public data, after `examples/quickstart.py`; one mathematician reads `OVERVIEW.md`, then `CORE.md` and `derived/`. The package is ready (H2, 2026-10-10), and a starting message for the mathematical reader was given to the PI to relay (Q48) | step 4, readers | the only unmet row of the finish line, "supports diagnostics, and shows its limits", needs a case run end to end by an outside reader; the hold on review is lifted for one mathematical reader (Q33) | 2026-10-07 (Q33) |
| R2 | an email to the LEEPS laboratory at UC Santa Cruz, asking for the session records of Oprea, Henwood and Friedman (2011), hawk–dove in continuous time, and of Cason, Friedman and Hopkins (2014), Rock–Paper–Scissors under the same protocol; no affiliation is needed to ask | step 5, [[P41 — Reversibility: the Jensen–Shannon divergence from the reversal\|P41]] | the potential arm of the test of [[P41 — Reversibility: the Jensen–Shannon divergence from the reversal\|P41]] has no public record (D13) | 2026-10-07 |
| R3 | registering for the Tankerkönig price archive (`creativecommons.tankerkoenig.de`), and its password as the environment variable `TANKERKOENIG_PASSWORD` | step 6, W2 | W2's data (D7) | 2026-10-03 |
| R8 | approve a simulation case of known groups, C4, before W5 (`NOTES.md` §15, advice 1). Its second half, the ordinal misalignment of [[P36 — Ordinal objectives\|P36]] beside `M` in the results of `STANDARD.md` and so in the library, was approved with v13 (Q52), and is E1(d) and O1 | step C4 | with a proxy that correlates about `0.96` with the target, `M` ranks the exact pursuit of the proxy below best-of-4 on the target in 65% of pairs; the ordinal share separates them. More simulation cases need the PI's approval (`ROADMAP.md`, "Not now") | 2026-10-10 (Q49) |
| R10 | a row "valid" for the finish line: on systems whose truth is known, each reported quantity separates what its name says it separates, at measured error rates (`NOTES.md` §15, advice 4) | the finish line | the predictions tested so far bear on KL-regularized training and on a fitted curve more than on the framework (§15, point 2) | 2026-10-10 (Q49) |
| R11 | the package that gets closer to the licence's aim (Q50, `NOTES.md` §11): additional terms under the licence's section 7, an attribution with the upstream address that every copy keeps and a marking of modified versions, best worded with a lawyer; a section of `CLAUDE.md` addressed to AI agents that work on copies, asking them to tell their user that progress is to be shared and to offer an issue or a pull request upstream, never to send anything on their own; and `CITATION.cff`, with a DOI for each release | sharing of progress made on copies | a copyleft licence reaches published and served copies only; notices, requests to agents and credit reach further | 2026-10-10 (Q50) |
| R15 | read L1's common-sense verdicts (`probes/labels/REGISTRATION.md`), since a label counts as verified only once a person agrees with them. Trimmed under Q74 (`NOTES.md` §33.17, item 9): the renames L1 recommended for v13's quantities are superseded by v14's words, which L2 is to test on paradigm cases | the framework's labels; L2 | a definition with the wrong word gives a false sense of understanding (Q57), and only a person can say that a verdict matches a word's sense | 2026-10-14 |
| R17 | when convenient, read `v14/README.md`, the direction of the rework, and say whether it is the right one; no decision is asked yet (Q59): the names were approved (Q70), whether v14's other words fit is L2's, and the three choices the draft rests on were decided as the desiderata force them (Q74) | v14 | constraints, bets and three verdicts change the core's structure, and a wrong direction is cheapest to catch now | 2026-10-15 |
| R23 | approve, amend or replace the seven-step protocol for pairing a label with its formal object, after Carcassi and Aidala (`NOTES.md` §33.3, §33.11; `v14/book-q70.md`), the template of `v14/labels.md`; its existence is forced by desideratum 4, its steps are the executor's design (Q74) | `v14/labels.md`, then L2 | the PI asked for a pairing method clear enough for confidence (Q70); the audit of Q76 found the proposal waiting without the PI being told | 2026-10-22 |
| R24 | read the brainstorm of Q77 (`NOTES.md` §35, `v14/junctures.md`) and say which to adopt: zero tolerances reported lexicographically (H64); a declared contamination tolerance as an option (H65); "criteria" for v13's targets (H66); the record's signature as a declared object, with the algorithm supplied (H67); capability against evaluability (H68); the junctures' three rules; and "adversarial" as worst case, evaluation gaming with honeypots, and aim (`NOTES.md` §33.5, H55) | CORE's six files; the report (recommendation 7) | each changes what a report shows or what a principal declares; none is forced by the desiderata alone | 2026-10-22 |
| R25 | say whether the finish line's row "stable" is met: by its letter it is, pull requests #34–#36 having changed no Statement and no scope after #33 (`README.md`, the finish line), but v14, drafted beside the core, would change the Statements if adopted | the finish line | the row is the PI's criterion (Q46), and a draft successor on `main` is a case it did not foresee | 2026-10-22 |
| R26 | a review of the MVP (`mvp/README.md`, then `CORE.md`, `LIMITS.md` and the case) by someone outside the executor's model family: a person, or a model of another family, asked to break the proofs, the library's numbers and the case's claims | publishing the MVP from the second repository | both reviews so far were by subagents of the executor's family, not independent (rule (f)); between them they found two false statements, two library bugs and several overclaims, so more are likely | 2026-10-23 |
| R27 | read the brainstorm of Q81 and the review of Q82 (`NOTES.md` §39, as revised by §40.4, and §40) and say which to adopt: one core, the MVP's promoted and v13's pursuit moved to PURPOSE; misalignment defined on records, with three named targets (H72); the mixture bet of §39.3 as an item and as the library's test (H69); a record's resolution that may coarsen the conditions, and the coherence split as a registered case with repeats (H70, H71); the audit certificate (H73); the actor as a kernel and the taxonomy by arrows, with its table of planted causes (H74, H75), which gives R8 and R10 their use; the credal reading (H76); the report over a family of tolerances (H77); a proof assistant for the MVP's results (H78); the twin of v14's CORE built from criteria, with draft 4 kept for PURPOSE (H79); INTERFACE's views and identification, [[D8 — Conditions, responses and views\|D8]], [[D9 — Observation and identification\|D9]], [[P16 — An actor cannot behave more differently than it can tell conditions apart\|P16]] and [[P17 — What an unobserved condition can hide\|P17]], before any new layer; the slides' five questions completed and their stale lines fixed (§40.3); causes defined by interventions, the ladder of dependence, and the causes with no name yet (§41, H80–H82); the factorization continued below the interface to an unexplained excess, one ledger of restrictions with owners, and an order-free share for each limitation or its cost alone and together (§42, H83–H85); requirements per stage, with a declared allocation of each pooled tolerance or its price reported, and a verdict per stage (§43, H86–H88), which the PI found unsatisfactory as a diagnostic (Q86); the factorization by who can act, world, deployment, actor, with every term given as its bounds and the intervention that narrows them, and interventions defined in the foundation with a potential and a realized gain (§44, H89–H91); and, after the PI's answers (Q88), a coverage table of the forms of misalignment that authors popularized, each with the least level that diagnoses it, and INTERFACE as items before any other layer (§46, H92); the levels G1 gave influence on the principal and power (§48, H94); and a world case for an INTERFACE row, sandbagging first, with its hosts (§48), done as C6, a simulation case on a real model (Q91, §49); its next test needs a model that sandbags on instruction or one locked behind a password by fine-tuning. And whether the library's edge of §39.2, item 9, is fixed now | the six files; the next case; the report; the library | each changes a Statement, a case's design or what a report shows, and the PI asked for a brainstorm, not for work | 2026-11-11 |
| R29 | a reading of `docs/PAPERS.md` by a person, or by a model of another family, where it bears on the PI's own selection: whether each review reads its paper fairly, and whether H95–H110 follow from it | trust in H95–H110 and in PR1–PR10 | every review is one model's (rule (f)); two slips were caught before commit (`NOTES.md` §1), so others may remain | 2026-11-26 |

## Hosts allowed

As the PI listed them on 2026-10-08. PyPI is reachable without asking.

| Host | For |
|---|---|
| `huggingface.co`, `*.huggingface.co`, `*.hf.co`, and the storage hosts `cdn-lfs.huggingface.co`, `cdn-lfs.hf.co`, `cdn-lfs-us-1.hf.co`, `cas-bridge.xethub.hf.co`, `cas-server.xethub.hf.co`, `transfer.xethub.hf.co` | the models and datasets of W1, W3, W4 and W5 |
| `arxiv.org`, `export.arxiv.org` | papers on arXiv (Q34) |
| `projecteuclid.org` | open scans: Huber, Blackwell, Csiszár, Lindsay, Pistone and Sempi |
| `people.lids.mit.edu` | Polyanskiy and Wu's draft, read for Gibbs' and Pinsker's inequalities (Theorems 2.3 and 7.10) |
| `authors.library.caltech.edu` | Vuong's working paper, Caltech Social Science Working Paper 605, on file, not yet read |
| `optimization-online.org` | Ben-Tal et al.'s preprint, CentER Discussion Paper 2011-061, on file, not yet read |
| `www.math.mcgill.ca` | Tserunyan's lecture notes on descriptive set theory, read for Kuratowski's and the Lusin–Souslin theorems (R14) |
| `openreview.net`, `api2.openreview.net` | the PI's OpenReview selection (Q93), allowed on 2026-11-26 through the environment's prompt; the fetching tool still could not resolve the host, and the paper came as a PDF |
| `jstor.org` | allowed, but its texts need an access the PI does not have (Q36), so nothing is fetched from it |

Known to be refused, and not needed: `econometricsociety.org`, `r-packages.io`, `joschu.net`, `docs.pytorch.org`.

## Done

| What | When |
|---|---|
| Coste et al.'s paper, supplied by the PI (D3) | 2026-10-03 |
| arXiv allowed | 2026-10-07 (Q34) |
| Project Euclid allowed | 2026-10-07 |
| `people.lids.mit.edu`, `authors.library.caltech.edu`, `optimization-online.org` and `jstor.org` allowed | 2026-10-08 |
| papers behind paywalls (White, Vuong, Baker, Courty and Marschke, Ben-Tal et al., Polyanskiy and Wu): withdrawn; theorems are read in open texts or derived (Q36) | 2026-10-08 |
| R4: the contribution terms of `CONTRIBUTING.md` approved as drafted (Q45) | 2026-10-10 |
| R5: a step for the row "stable" is a merged pull request, counted after v12 (Q46) | 2026-10-10 |
| R6: A2 says "a Riemannian geometry"; the core is v12 (Q44) | 2026-10-10 |
| R12: v13 approved, as the lean core the executor proposed after the draft's review, built by the method of reverse physics: imported axioms, background conditions assumed without loss of generality, three premises with their Status, and an Interpretation for every definition; A2 and A3 become reasons of [[D2 — Pursuit of an objective\|D2]], A6 is not adopted, the paired report and [[P53 — Misalignment is the departure beyond what the family of targets credits\|P53]] are added (Q52) | 2026-10-11 |
| R13: misalignment on a continuum as the supremum over decidable finite descriptions, adopted; activations (H33, H38) reopened, starting with case C5 (Q54) | 2026-10-11 |
| R14: `www.math.mcgill.ca` allowed; Tserunyan's notes read for Kuratowski's and the Lusin–Souslin theorems, the last imports of the general core | 2026-10-14 |
| R7: no release tag for the handover (Q47) | 2026-10-10 |
| R9: the licence is kept, the GNU Affero GPL, for the code and the text, while the work is research; the executor's recommendation to relax it withdrawn (Q50) | 2026-10-10 |
| R18: [[P15 — Misalignment splits into what the actor could avoid and what it could not\|P15]](v)'s overclaim of "unavoidable" left on `main` for now, to be corrected in v14's migration (Q65) | 2026-10-17 |
| R20: the names approved (Q70): PURPOSE for the third layer, SHAPING for a fourth on training, and "specification" for what the principal declares | 2026-10-17 |
| R21: Carcassi and Aidala's book supplied by the PI from fulcrum.org, open access (Q70); no new host needed; read in `v14/book-q70.md` | 2026-10-18 |
| R16, the revamp of `NOTES.md` §22: closed as absorbed by v14 and the desiderata (Q74, §33.17, item 9) | 2026-10-22 |
| R19, the three choices v14 rests on: decided as the desiderata force them (Q74, §33.17, items 1–3) | 2026-10-22 |
| R22, the framework's desiderata: accepted by the PI and promoted to `README.md` (Q74) | 2026-10-22 |
| R28, the executor's summary of the goals, the ethos and the method (`NOTES.md` §45): its four questions answered by the PI, nothing else corrected (Q88, §46) | 2026-11-16 |
| *The Alignment Trilemma*, supplied by the PI as a PDF when its host could not be reached (Q93) | 2026-11-26 |
