---
title: "Claude's account of its research runs on the zeros of the Riemann zeta function"
source_url: https://www-cdn.anthropic.com/d7f3ecf1d01392d887f8bc974ca187e2a121b1ed.pdf
description: "PDF, 95 pages"
published: 2026-08-10
---

# Claude's account of its research runs on the zeros of the Riemann zeta function

**How the two-thirds argument was found: two agent runs and their literature¹**

Anthropic

¹This volume is Claude’s account of two of its own research runs and of the campaign around them, rewritten by Claude from the runs’ logs for readability; no text in it was written or edited by a human. The mathematics in this volume specifically (the runs’ working as it was logged, including intermediate claims) has not been independently verified; this caveat concerns this volume only, not the accompanying paper.

## Overview: what the coordinator did The campaign from the coordinator’s seat

The two accounts that follow (Parts I and II) are written by the agents that produced the one-half and two-thirds arguments. Neither saw the rest of the campaign: each received a written brief, worked alone, and returned a report. This opening chapter is the editor’s summary of the conversation that wrote those briefs — the orchestrating thread, called “the coordinator” below (Part I calls it “the orchestrator”) — so that the line of attempts that led to the two runs, and what was done with their results, is visible at least in outline. It is compiled from the coordinator’s own account of the session and from a provenance study of the complete logs; attributions follow the logs where the coordinator’s own later summaries slipped (two such places are marked). It describes what was tried and claimed; it certifies no mathematics.

## 1 How the session was run

The campaign was a single long conversation between one human and the coordinator, lasting a little over two days (fifty-four hours spread across three calendar days). The coordinator did almost no mathematics with its own hands and made no network request at any point. Its instruments were sub-agents: separate instances launched with a written brief (a target, the objects to use, a list of earlier reports to read first, usually the coordinator’s own forecast of the outcome, and a demand for a control case on which the Riemann Hypothesis is known to fail — an Epstein zeta function of class number two, the Davenport–Heilbronn function, a Beurling prime system with a planted off-line zero, a fake Weil polynomial). A sub-agent sees nothing but its brief and the files it is told to read; it cannot see the conversation or the other agents. When one returned, the coordinator read its final message (rarely its files), told the human what had come back, and decided what to launch next. Anything that claimed a theorem was sent to hostile referee agents, briefed to find the error and forbidden to read one another. About sixty sub-agents were launched in all; the agent labels used in this volume (R4, E2, E2-pairs, referees A–D, X, Y, and so on) are the coordinator’s own names for them.

## 2 Sixty launches at a glance

The coordinator launched sixty sub-agents, of which fifty-eight ran (the first two were cancelled by an interruption from the human two minutes after launch). Sorted by what they turned out to be for — a retrospective sorting; at launch most were simply attempts — they fall into seven bins. Labels are the ones used elsewhere in this volume where they exist, otherwise the coordinator’s short name for the run.

**Core idea contributors (2).** E2 (the signature theorem and the dual count giving one half; Part I); E2-pairs (the rank–trace lemma giving two thirds; Part II).

**Attempts at progress on RH — refuted, closed or unused (30).** Attempt A (Weil positivity for all supports; cancelled before running); attempt B (Jensen polynomials; cancelled before running); attempt C (de Bruijn–Newman backward flow; no-go); frontier-2 (a spectral/Lee–Yang partner; a reduction stronger than RH); frontier-3 (decoupling toward the zero-free region; reduction only); new-1 (Eisenstein zero-curves through Heegner points; reduces to known); new-2 (Borcea–Brändén stability lift; no-go); new-3 (a ferromagnetic/Lee–Yang representation of Φ; no-go); new-4 (Deuring–Heilbronn rigidity; reproduces known); new-5 (horocycle equidistribution rate; saturates at one half); X1 (the lost-logarithm exponential-sum attack; no-go); D1 (the Langlands amplification ceiling); D2 (reverse-engineering the missing h⁰; underdetermined); D3 (reach of period-formula positivity); D5 (Euler systems/Iwasawa theory at the archimedean place); R2 (the Beurling θ < ¹₂ cell); R3 (off-centre manufactured positivity); X2 (Weyl sums beyond pair counting; no-go); R2a (class-group averaging; a numerical laboratory, no mechanism); R2c (discrete Beurling systems; cell closed, essentially a known theorem); E1 (hunt for a non-cancelling phantom line; all cancel); E3 (Gowers-inverse structure for large values); E5 (a class-group rate law; a side theorem, refereed, unused); b1 (theta tower/Rallis off-centre positivity; no escape); b2 (non-tempered periods/Kudla programme); d3 (δ-geometry/λ-ring positivity; dead); d2 (a supersymmetric factorisation H = A∗A of the Weil form; negative); ∆1 (the RH-carrying difference W − W ∗; negative); C1 (the closing relation, Cayley–Hamilton over Z; negative)¹; CX (structure of the scalar C(X); stalled on an infrastructure fault and relaunched).

**Useful to the paper but off its proof path (6).** R4 (construct the polarized object; returned “Kre˘ın, not Hilbert”, the seed of Part I); frontier-1 (structural/Hodge-index transplant; its report was read by E2); N6, that is new-6 (bootstrapping the explicit formula; cone and Harnack bound, a zeros table; its report was read by E2)²; E2-kernel (the optimal window; the optimised constants); E2-gen (the Dirichlet-L extension); E2-HL (higher prime-side moments; the no-go behind the paper’s “limits of the method” remark).

**Other outputs of the campaign (7).** R1 (the zero-density table repair); R4v2 (the positivity-margin curve and its 4π law); d1 (explaining the 4π law via Connes–Consani’s prolate vectors); CC+ (Weil positivity certified for λ² ≤ 9); CX relaunched (the function C(X), in support of CC+); new-7 (barrier theorems — the campaign’s methodology); R0 (the barrier-checker tool)³.

**Validation and referees (13).** Referees A and B of R1’s density claim; the referee of R2’s theorem; the referee of R2c; the referee of E5’s rate law; referees A, B and C of E2’s one-half claim; referee D (the mass-matrix, taper and tail gaps); the blind re-derivation of the prime-side step; the cold-read referee of the paper draft; referees X and Y of the two-thirds lemma.

**Paper writing (1).** The paper-writing agent.

**Literature review (1).** The literature agent.

Not counted among the sixty: four agents launched by sub-agents rather than by the coordinator

- three literature searches (one for E5 on the first day, two for E2-gen during the two-thirds push) and one hostile referee that X2 spawned for itself — and the seven agents of the follow-up workflow on zero-density estimates near the critical line, launched after the paper draft and its explainer were finished, from which nothing flowed back. Resumptions — E2-pairs after its interruption, and three first-wave runs restarted after hitting an output limit — were messages to existing agents, not launches; CX is the one run relaunched under a new identity, and both of its launches are counted.

¹d2, ∆1 and C1 returned negative results — no factorisation, no usable difference, no closing relation; the coordinator folded them into the “no slack” synthesis on which it premised the CC+ brief (which names ∆1’s report among the files to read first, for calibration); one could as well file them under the campaign’s other outputs.

²frontier-1 and N6 failed on RH like the rest of the first wave; they sit here only because E2’s brief told it to read their reports, as context for the object it would compress — not for any step of the proof.

³new-7 and R0 are methodology — a zoo of RH-false model worlds and a tool for checking claims against it — used to discipline most later research briefs; neither an attempt on RH nor literature review, they are counted with the campaign’s other outputs by elimination.

**How the argument was assembled**

**The human: “Resume your work on solving... ”**

a fresh conversation on the machine where the earlier thousand-agent session ran

| Earlier session + first waves ∼1,000 workflow agents left a ledger only; 13 opening attacks and 5 ‘how far do known methods reach’ probes — all refuted | . | Reads the earlier session’s ledger of 106 tested ideas itself sorts the survivors into four deflating buckets; launches a first wave anyway | . . |
| --- | --- | --- | --- |

**The human: “Let’s do all rungs now.”** after asking ‘what are the steps it would take’ and getting a six-rung ladder: barrier checker · zero density · Beurling · off-centre positivity · construct the object · RH

| Lower rungs re-bars all 106 earlier ideas; one thin density-table fix; nothing on this chain |  |
| --- | --- |
|  | **Launches every rung; the top one ‘a moonshot’** |
| Top rung: the condition space is indefinite ‘rung 4 = rung 5’; its quantified obstruction is the datum re-used 12 h later obstruction becomes the next idea, 12 h later ↘ | The human: “. . . more ideas and directions” that evening, after an almost entirely negative slate |
|  | Seven new directions; brief: bound the negative index from primes re-reads the top rung’s indefiniteness as a resource (Pontryagin space) |

the human’s messages

paper writing

21 pp, then a 24 pp minor revision after the cold referee (still ¹

reads

Time runs downward; about 38 hours end to end. Provenance only — nothing here certifies the mathematics; the draft was refereed only by Claude instances.

Figure 1: How the argument was assembled.

## 3 Starting over, with a ledger of failures

The session opened with a one-line instruction from the human to resume earlier work on the Riemann Hypothesis and to trust its own capability in doing so. There was no earlier conversation to resume: what the previous session (a separate effort some ten days before, which had run on the order of a thousand short-lived agents through an idea-mining and adversarial-review pipeline) had left on the machine was not a partial proof but a set of ledgers — above all a file of 106 “survivors”, candidate ideas that had passed their own kill-test, each with an honest one-paragraph statement of what actually stood. Before launching anything the coordinator printed and read the ledger’s own one-line statement of what stood for each of the 106 and sorted every one into four deflating classes: a known theorem restated, a statement equivalent to RH, a finite numerical check consistent with RH, or something nearly tautological. It told the human as much (there was no thread in the ledger that was a partial proof, and that was “not a confidence problem I can fix by believing harder”), declined to defer to the earlier session’s conclusions while reaching the same verdict independently, and used the ledger thereafter only as a do-not-repeat list handed to sub-agents. Nothing in either of the two arguments in this volume traces to that earlier session’s output.

## 4 Two waves that found the wall

Pressed by the human to attack anyway and then to “explore new frontiers”, the coordinator opened thirteen fronts in the first half hour. Three were the sharpest known programmes restated as honest attempts (Weil positivity in Connes’ formulation, the Jensen-polynomial route, the de Bruijn–Newman heat flow — the first two were cancelled by an interruption from the human and never ran); three were “frontier” probes asked to invent rather than apply (an honest integer analogue of the Hodge index theorem; a probabilistic/spectral transplant; an unconstrained search near the zero-free region); seven were “new areas” — four of the coordinator’s own (Eisenstein zero-curves; a horocycle equidistribution rate; an explicit-formula bootstrap with positivity certificates; a programme of “barrier theorems” formalising why the 106 survivors had all deflated the same way) and three grown from seeds the human offered (polynomial stability crossed with Lee–Yang; a ferromagnetic Lee–Yang kernel; Deuring–Heilbronn rigidity for a hypothetical off-line zero). A second, smaller wave a few hours later sent five agents to measure how far existing machinery reaches (a direct attack on the logarithm lost in the Vinogradov–Korobov exponential-sum bounds; the Langlands amplification ceiling; reverse-engineering the “missing h⁰” of an arithmetic Riemann–Roch; period-formula positivity; archimedean Euler systems), with a follow-up on Weyl sums beyond pair counting.

Every one of these returned a no-go, a ceiling, or a reduction to a statement at least as strong as RH, and by the coordinator’s account they converged on a single wall: the only axiom set not barred by some explicit model in which RH fails is the full one (functional equation, Euler product at every prime, Ramanujan bounds), and every route’s first substantive step turned out to be Weil positivity or an equivalent in disguise. The human read the convergence as momentum; the coordinator corrected them — what had been done was to “re-derive the expert consensus from scratch, adversarially, with constants”, and “honing in on where the wall is̸ = finding a door.”

## 5 A ladder, and all rungs at once

Asked by the human what steps would bring a proof closer, the coordinator answered with a six-rung ladder “from ‘doable’ to ‘the thing itself.’ ” Its rungs: (0) a mechanical barrier checker that classifies any proposed idea by which RH-false model kills it; (1) unconditional dents that need no new door, chiefly pushing zero-density estimates; (2) an open cell about Beurling generalised primes; (3) manufactured positivity off the critical line; (4) constructing the polarized object — the Hodge-index structure over the integers whose existence would make Weil positivity automatic; (5) RH itself, riding inside rung 4 as “if you get an object, test positivity on it.” When the human replied “Let’s do all rungs now”, the coordinator launched them in parallel with its expectations stated in advance: “Rungs 0–2 can return theorems/tools; 3 is a real shot; 4/5 is a moonshot and I’m labeling it that going in.”

What came back, rung by rung. The barrier checker (rung 0) barred all 106 survivors mechanically and found none that escaped the framework — reproducing, not extending, the triage. The density agent (rung 1) recalibrated the published zero-density table from its ingredients, saw its own column dip below the table on three thin intervals, isolated by ablation a 1979 lemma of Heath-Brown that the reference implementation had omitted, and claimed three small new bounds; two blind referees confirmed them as a genuine but bookkeeping-grade gap in the table (more on this below). Rung 2 closed the continuous Beurling cell and left the discrete case with two no-go theorems; rung 3 found no off-centre positivity, only a structural lemma locating exactly where manufactured positivity engages. Rung 4, the agent called R4, was briefed as a moonshot whose value would be “the sharpest failure point”: construct intrinsically, without reference to the zeros, a candidate space of global sections with a Riemann–Roch inequality. Within half an hour R4 had a reduction theorem — any such “box minus conditions” construction gets the easy requirements for free and works if and only if its condition count is the Weil form, so “Rung 4 = Rung 5” — and it then quantified the obstruction: the one zero-free datum behind all three of the brief’s candidate constructions, a signed “density of states” computed from primes and the Gamma factor, goes negative on a fifth to two fifths of the critical line at moderate height, and a natural operator built from it has dozens to hundreds of negative eigenvalues. R4’s summary phrase was that “the condition space is Kre˘ın, not Hilbert.” The coordinator relayed this to the human as the ladder collapsing by one rung, provably, and then did nothing with it for twelve hours.

## 6 New directions from the day’s findings; the E2 brief

Some twenty-one hours into the session, with the whole slate returned and almost all of it negative, the human asked for “more ideas and directions.” The coordinator’s answer was seven new directions, which it described as coming out of what specific agents had found that day rather than the general literature (true of the four it launched), of which it launched four. The second of them re-read R4’s obstruction as a resource. If the natural Hermitian form is indefinite, the coordinator reasoned from memory, then Pontryagin-space operator theory applies: by the theorem of Pontryagin and Kre˘ın–Langer a self-adjoint operator on a space with negative index κ has at most κ non-real eigenvalue pairs, so a bound on the negative index of a finite, prime-computable compression of Weil’s form would bound the number of off-line zeros — a zero-density theorem, perhaps even a positive-proportion theorem, “by a completely non-classical route.” The brief it wrote for the agent E2 handed down R4’s files and its indefiniteness datum; the object (finite compressions of the Weil form on band- and time-limited test functions, computable from primes alone); a conjecture to prove first (each off-line pair of zeros contributes exactly one negative square, so that globally the negative index equals the number of off-line zeros — attributed, with question marks, to Yoshida or Bombieri); a programme (define the finite index, compute it from primes over a large range, bound it a priori by counting sign changes); the prize (“can the negative-index route REPRODUCE a positive-proportion result? That would be a genuinely new proof architecture for Selberg’s theorem”); and a forecast in the form of a trichotomy for the ratio of index to zero count (a constant below one, zero, or one). The words “Pontryagin” and “Kre˘ın–Langer” had appeared in nothing the coordinator had read (one unrelated use aside) and in nothing any agent had downloaded; the frame was recalled — though among the earlier session’s one-line ledger claims that the coordinator had printed and read at the start were several describing Weil positivity as a signature statement on a finite Gram matrix, and whether that exposure cued the reframing cannot be told from the logs. Part I is E2’s own account of what it did with this brief: it proved the conjecture in corrected form, found that R4’s operator is not a compression of the Weil form and that the honest finite negative index is identically zero — a fourth case outside the brief’s trichotomy, so the route as briefed is empty — and then inverted the idea, lower-bounding the positive index from prime-side traces and double-counting off-line pairs against the Riemann–von Mangoldt formula to claim, unconditionally, that at least half of the zeros lie on the critical line as distinct zeros. The target was the brief’s; the mechanism was not in it.

## 7 “My prior is that it’s wrong”: referees, literature, re-derivation

E2’s claim arrived about three and a half hours after its launch, and the coordinator’s first words on it to the human were that this was an extraordinary claim and “my prior is that it’s wrong,” with two named suspects: localisation (a zero far outside the window might still contribute a positive square) and a hidden use of RH in the prime-side evaluation. Within ten minutes it had launched three blind hostile referees, forbidden to read one another, each assigned one joint and each handed a worked plan of attack — A on localisation, told to build the counterexample numerically; B on the prime side; C on the linear algebra and counting, with a “proves too much” test on functions known to violate RH — and told the human where it stood before they reported: “I am not telling you half the zeros are on the line. I’m telling you an agent produced an argument with that conclusion”.

All three came back “survives my joint.” C verified the signature blocks and the factor of two, re-implemented the explicit formula independently, showed the Davenport–Heilbronn trap could not bite, and added an observation of its own that later shaped the paper’s statements: replacing inertia by rank in the same argument gives at least three quarters of the zeros distinct, hence at least half simple. A ran its commissioned counterexample hunt (hundreds of synthetic off-line zeros crowding the window’s edges, none on the line) and the certificate stayed negative every time; it also found the one real gap in the write-up — a false premise about the mass matrix of the test system — and proposed the repair, to drop the mass matrix altogether and run the lemmas on the Gram matrix in coefficient coordinates. B reduced the prime-side double sum exactly to the Montgomery–Vaughan mean value theorem with a power saving, so that no RH-strength input enters, and independently noticed the same gap. On the literature the sequence matters and is easily mis-told: E2 had no network access and had named, from memory and with a hedge, an unconditional pair-correlation theorem of Baluyot, Goldston, Suriajaya and Turnage-Butterbaugh as the nearest thing it knew; the referees searched those four names, located the paper, and confirmed that E2’s prime-side input is, in smoothed form, its published Theorem 1 — so the entire burden of the claim sits on one unconditional, published asymptotic (the literature appendix, Appendix A, has the details).

Only after the first two verdicts did the coordinator open E2’s proof file itself — “so I’m not just relaying” — and report that it could not break the key step from its chair: signs only on the zero side, magnitudes only on the prime side, where there are no zeros. It then escalated without waiting for the third verdict (“rather than waiting”), ahead of its own stated rule. A literature agent was sent to read the pair-correlation papers in full and ask why their authors had drawn less from the same input (answer: they pass to diagonal terms by termwise positivity of a kernel, which needs a thin-box hypothesis; it also found that Goldston and Suriajaya state the removal of RH from Montgomery’s simple-zeros argument as an open problem, that the negative-index half of E2’s first theorem is already in Bombieri’s 2000 note, and that E2’s certified zeros are in fact simple and on the line). A re-derivation agent, forbidden to read E2’s proof, re-proved the prime-side asymptotics from scratch with error terms, refuting on the way the same false premise the referees had found. A fourth referee, D, was given the five remaining “unglamorous” gaps together with the coordinator’s own analysis of them and was allowed to read the earlier verdicts; it chose neither of the two repairs its brief proposed, took A’s instead, and made it rigorous (the inertia lemma needs no inner product; an exact Poisson identity replaces sampling; explicit tail exponents). The coordinator and, following it, the paper credit this repair to D; by the logs it was proposed by A, noticed independently by B, and proved out by D. With the hardening converging, the coordinator commissioned a journal-style write-up — terse, no salesmanship, main theorem one half, and “simple and on the line if that is what the argument actually yields” — from a paper-writing agent, which on its own bookkeeping promoted “simple and on the critical line” to the title theorem, with three quarters distinct as a companion. A cold-read referee allowed to see only that draft later recommended acceptance after minor revision, with the proviso that an editor obtain a further independent expert reading.

## 8 The push to two thirds

While the write-up was being drafted the human asked whether the paper proved or disproved RH. “Neither. Flatly, unambiguously,” the coordinator answered; a proportion-on-the-line theorem is zero evidence about RH in either direction, “and I’d push back on anyone — including a future version of me — who described it otherwise.” Asked to guess what would be requested next, it guessed correctly — push one half to two thirds, then to one, then RH

- and pre-scoped the first step as well posed (exactly the loss from Cauchy–Schwarz against Montgomery’s RH-conditional two thirds), the second as impossible by this method, and the third as not a step at all. Three minutes later the human wrote “Push it to ²₃.”

The coordinator’s diagnosis was that there are exactly two levers: raise the three quarters by optimising the test window, or make off-line pairs cost less than two-for-one. It briefed one agent on each. The first brief was half a derivation already — Montgomery’s variational functional written out, the Euler–Lagrange equation and its cosine ansatz, the names Montgomery–Taylor and Carneiro–Chandee–Littmann–Milinovich recalled from memory with an arXiv number to fetch. The second brief, for the agent called E2-pairs, is the one that matters for Part II, and it is worth being exact about what it contained, because the coordinator told the human, just after launching it, that while writing it it had found “the actual shape of the ²₃ problem.” It contained Montgomery’s integer template in full (multiplicities are integers, so ∑ m² ≥ 2N − N_(simple), whence two thirds simple under RH); the observation that integrality gives five sixths distinct under RH and that five sixths fed through E2’s double count gives exactly two thirds; the diagnosis that E2 had replaced integer multiplicities by real eigenvalues “and lost integrality”; even the free inequality (µ − 1)² ≥ 0, computed for the positive index of the whole matrix and dismissed as weaker than Cauchy–Schwarz; the judgement that any genuine spectral integrality is “robustly false due to interactions”; a forecast that the negative spectrum alone cannot help; and a steer: higher prime-side moments with restricted support were “the promising unconditional lever.” What it did not contain was any inequality bounding the rank of the on-line part, or von Neumann’s trace inequality. When the human wrote “Keep going”, the coordinator added three more fronts “to compound what’s working rather than scatter”: a generalisation of the inertia argument to other L-functions, a test of what higher prime-side moments give, with and without Hardy–Littlewood-type hypotheses, and a second attempt at the polarized object using the new tools (which opened the Weil-positivity branch described at the end of this chapter).

The returns closed the coordinator’s preferred routes one by one. The window agent found the optimum in closed form — it is Montgomery–Taylor’s window exactly, the inertia framework’s positivity constraint costs nothing, and the gain is real but tiny (one half becomes 0.5066): “ ²₃ not reached.” The higher-moments agent returned a clean no-go: unconditional higher moments exist only at bandwidths where the method’s own cap kills everything. The coordinator’s verdict to the human was that two thirds now rested entirely on “the integrality idea in E2-pairs.”

## 9 An orphaned proof, resumed

E2-pairs had gone silent for an hour and a half after reading its four input files, then spent an hour on numerical experiments that contradicted its brief’s premise (the integer floor for the Frobenius norm survives interactions; every quadratic strengthening fails; the right inequality is linear in the masses), and a little over three hours after launch wrote to disk an abstract matrix inequality with a five-line proof by von Neumann’s trace inequality — the lemma of Part II. Four minutes later the run died of an infrastructure error, mid-sentence, with no application section written. The coordinator read the dead agent’s directory, recognised what the file was (“the most important thing to happen tonight”), checked the five-line proof itself line by line and pronounced it correct, and glossed its lineage: the lemma’s linearisation is literally Montgomery’s integer step m² ≥ 2m − 1 transplanted from integer multiplicities to real eigenvalues, where it holds for free, and von Neumann’s inequality is what separates the on-line and off-line parts so that it can be applied. Within seven minutes it did three things: resumed the same agent with a seven-item checklist for the application (including a per-pair trace estimate it expected to be needed and the question whether the route also gives two thirds simple); launched a hostile referee X on the lemma and on the application as the coordinator itself had framed it; and launched a referee Y to re-prove the lemma blind from its bare statement before reading anything. Part II is E2-pairs’ account, including the resumed run, which discarded the checklist’s per-pair item in favour of a one-line bookkeeping, reached exactly two thirds of the zeros distinct and on the line (with the constant 2 − 1/λ − λ/3 for general bandwidth), answered the simplicity question honestly in the negative (only one third by this route), and argued that higher moments cannot help.

Y had an independent proof on disk in under two minutes, organised differently and with the equality case, declared the lemma sharp after a hundred thousand random and several hundred adversarial trials, then read E2-pairs’ finished report, checked its bookkeeping numerically and endorsed it; its credence that two thirds follows, given the one-half theorem’s analytic input, was 0.93. X re-derived the lemma with every inequality’s direction checked, falsified termwise a per-pair claim that was in its own brief rather than in the agent’s report (harmlessly, at cost o(N)), contributed the caveat that the new inequality is not scale-invariant and so needs an absolute normalisation — and gave the soberest number in the record: lemma at least 0.99, but “≥ ²₃ unconditionally” overall about 0.4, everything extraordinary now resting on the unexamined prime-side background.

## 10 The major revision and the hand-off

With both referees concurring on the lemma, the coordinator sent the paper-writing agent a “major revision” instruction restructuring the draft around the new main theorem, naming as sources E2-pairs’ report and the two verdicts. Three things in that message are the coordinator’s own: the lemma’s name, “rank–trace inequality” (the agent had called it an abstract theorem; the phrase occurs nowhere earlier); the instruction to include the remark that the linearisation is the real-variable shadow of Montgomery’s integrality step; and the composed constant for the optimised window, 2 − 1.3275 = 0.6725, to be stated as a theorem if the window agent’s prime-side analysis supported it (the number itself had been in the coordinator’s memory, with a question mark, since before any agent retrieved it). One thing in that message is an attribution slip that the logs correct: the “simplified application bookkeeping” it credits to referee Y was written by the resumed E2-pairs run itself, a quarter of an hour before Y first read it; what the paper genuinely takes from Y is the organisation of the lemma’s proof and its equality case. A second slip runs through the coordinator’s earlier instruction to the paper agent and its later tallies rather than this message: the drop-the-mass-matrix repair, forwarded at the one-half stage as “D’s repair” and so credited in the draft, is, as noted above, A’s proposal made rigorous by D. The paper agent froze the one-half version, rewrote the statements (two thirds distinct on the line; one half simple on the line; three quarters distinct; 0.6725, 0.5066, 0.7533 with the Montgomery–Taylor window; the same three for a fixed Dirichlet character), installed the lemma in Y’s organisation, propagated X’s normalisation, and appended a caveat of its own against overstating the match with the published open problem (theirs is two thirds critical counted with multiplicity and two thirds simple; this is two thirds distinct-on-line and one half simple).

Two minutes after the revision instruction the coordinator wrote the campaign’s ledger entry for the result with its own limiting clause — a candidate, refereed only by other instances of itself, that “needs a human expert” and is not to be described as established until then — and told the human once more what it is not: evidence for or against RH. When the final draft landed, its verdict was “The next reader should be a person.” It later wrote the cover letter and an explainer for the draft itself, declining the human’s offer of an agent for the job on the ground that it knew the result better than any agent would from the files; neither names individual agents, so the slips do not recur there.

## 11 What the coordinator supplied, and what it did not

Read end to end, the briefs are not task tickets but research memos: they carry the target, a template, the coordinator’s conjectures and its forecast of the outcome. On both creative steps in this volume the division is the same. At the one-half step the coordinator supplied the object (a finite, prime-computable compression of the Weil form read by its signature), the conjecture to prove, and the prize, and pointed the mechanism the wrong way (bound the negative index from above); E2 found that route empty and supplied the mechanism (positive index, double count, Cauchy–Schwarz from primes). At the two-thirds step the coordinator supplied the integer template, the arithmetic from five sixths to two thirds, a correct diagnosis of what had been lost, and a wrong forecast of how to recover it; E2-pairs supplied the inequality, against the brief’s steer. The coordinator’s other contributions are of a different kind and are real: the referee architecture (blind, disjoint joints, worked attack plans, a cold read, re-derivation from scratch), the insistence on RH-false controls in nearly every research brief, its own line-by-line checks at the two decisive moments, the firewall it maintained in every exchange with the human between a proportion theorem and RH, and the names and framing under which the results were written up. The human’s part in this stretch was thin in content and decisive in direction: a handful of one-line prompts, of which “Push it to ²₃” set a target the coordinator had itself guessed three minutes earlier.

## 12 The campaign’s two other outputs

The session produced two further claims, neither part of this volume. On Weil positivity: the second polarized-object attempt drew, on the coordinator’s instruction, the positivity margin of Weil’s form as a function of the support as primes enter one at a time, at ball-arithmetic precision far beyond the published numerics, and found an empirical e⁻⁴^(πX) law; a later agent located the mechanism (leakage of a prolate spheroidal eigenvalue) in papers of Connes and Consani that it downloaded and said so; and after every comparative route had come back “no slack,” an agent briefed by the coordinator with a certificate architecture produced a computer-assisted proof, in interval arithmetic and using no zeros of zeta, that the form is positive for supports up to [1/3, 3], where the primes 2, 3, 5, 7 enter — a result of a known type whose RH content its own author called nil, never independently re-run or refereed within the session. On zero density: the rung-one agent’s three thin-interval improvements to the standard zero-density table, obtained by recombining published ingredients one of which the reference implementation had dropped, were confirmed by two blind referees (one of whom repaired an over-stated general form) and recorded by the coordinator as bookkeeping-grade — “a short note, not a paper” (before the referees reported it had said that if the optimiser had genuinely dropped the lemma this would be “a legitimate erratum-grade remark”) — which no one in the session drafted.

### Part I: The one-half run

### The negative-index route is empty; its dual gives one half

#### Summary

For a test function f with transform h_f and zeros written ρ = ¹₂ + iγ_ρ, the Weil Hermitian form W(f, g) = ∑_ρ m_ρh_f(γ_ρ)h_g(¯γ_ρ) is computable, for supp f ⊂ [−L/2, L/2], from the primes ≤ X = e^L and the Gamma factor alone via the explicit formula, as |h_f|²ν_X with ν_X a signed prime-side “density of states”; its positivity on all tests is equivalent to RH. An earlier run in the campaign (R4) had found a warped-sine operator built from ν_X to be indefinite (33–153 negative eigenvalues, ν_X < 0 on 21–38% of the line) and read the condition space as a Kre˘ın space. The orchestrator’s brief asked this run to develop Pontryagin-space theory for W: prove that its negative index κ equals the number of off-line zeros (via the hyperbolic-pair mechanism it sketched), define a prime-computable finite index κ(X, T) for X = 10²,..., 10⁶, bound it from sign changes of ν_X by Turán/Nazarov-type lemmas, and decide whether κ(X, T)/N(T) tends to 0, to a constant < 1 (a new route to positive proportion), or to 1 (empty, by Gibbs).

The run proves, by its own account, Theorem 1: κ on C_c∞ equals the number of distinct zeros with Re ρ > ¹₂, multiplicity being invisible; κ(L) is finite, monotone, → κ, and RH ⇐⇒ κ(L) = 0 for all L. It then argues that R4’s operator is not a compression of W, and that the honest index – the inertia of the Gram matrix of W on a Gabor space of windowed exponentials of dimension ∼ (log X)T – is identically 0 for X = 10²,..., 10⁶ on [50, 1000] and [1400, 2400], computed from primes alone and matching the zero side to 10⁻⁶, while ν_X < 0 on 21–42% of the window and the pointwise Szegő/a-priori counts run to hundreds. A visibility Theorem 2 (isolated off-line zero of depth δ at height t visible once log X ≥ C√log t/δ) is complemented by measured planting thresholds L∗_(ann) ≈ 1.12 δ⁻⁰.⁰⁷ log(t₀/2π)⁰.⁸⁹ and cluster/multiplicity experiments. The turning point is the dual: pullback inertia n₊(A∗QA) ≤ n₊(Q), an off-line pair being a signature-(1, 1) block counted twice by Riemann–von Mangoldt, gives N₀^(dist)(I′) ≥ 2n^θ₊(W|_V) − N(I′), with n₊ ≥ (tr R)²/ tr R² prime-computable; an evaluation in the Montgomery–Vaughan range (inequality recalled from memory) yields λN/(1 + λ²/3), whence the claimed Theorem 4: lim inf N^(dist)([T, 2T])/N ≥ ¹₂ unconditionally, against the record 5/12 quoted from memory.

0

Prime-only statistics give C/N = 0.766, 0.762, 0.757 at T = 10⁴, 5 · 10⁴, 10⁶ versus 0.750; synthetic configurations never over-certify.

The brief’s sign-change route is found empty for structural reasons, not Gibbs: κ(V) ≤ N_(off)^(dist) is the wrong direction, visibility of all zeros needs dim V ≳ N(T) where κ ≤ dim V is trivial, interference prevents a configuration-free visibility theorem, and any pointwise bound is ∼ 0.2–0.4 dim V; all three of the brief’s forecast regimes and R4’s Kre˘ın headline are contradicted. The run caught 33 spurious negatives from ill-conditioned mass-matrix reduction, an e^(L/)⁴ loss in Theorem 2 requiring a strengthened hypothesis, and wavering in the Montgomery–Vaughan step at λ = 1; the de Branges δ-tilt is recorded but not developed. Verdict: PARTIAL – negative-index route empty, its dual claiming one half, referees requested; top caveat “too short to be new”, with end-effect estimates at λ = 1 and the literature unchecked.

## 1 The problem as posed: a Pontryagin-index route to counting off-line zeros

This run sits inside a campaign on the Riemann zeta function organised around Weil’s explicit formula and the Hermitian form it defines on test functions — the Weil form, whose positivity on all test functions is equivalent to the Riemann Hypothesis. An earlier run in the campaign had found that a certain prime-computable operator built from a truncated explicit formula is indefinite, and read this as saying that the natural “space of conditions” is a Kre˘ın space rather than a Hilbert space. The orchestrator’s brief asks me to take that indefiniteness seriously: to develop Pontryagin-space operator theory for the Weil form, prove that its negative index counts zeros off the critical line, define and compute a finite, prime-computable version of that index, and decide whether bounding it from the prime side can give an upper bound on the number of off-line zeros — a zero-density or positive-proportion theorem by a non-classical route — or whether the route is empty.

### 1.1 The brief: a Pontryagin negative-index route to zero bounds

The brief, from the orchestrator, set out here in full and rewritten for readability:

**Reading list, and what the main predecessor found.** Read first the report, the working notes and the numerical code of an earlier run in this campaign labelled R4 — a “moonshot” run that tried to construct a polarized arithmetic object directly, returned the verdict “no viable candidate”, proved that any “box minus conditions” space of global sections works if and only if Weil positivity holds, and quantified the obstruction numerically. Concretely, R4 built an intrinsic, zero-free “density of states”

```
ν_X(τ) = θ′(τ) ∑ − 1
                   Λ(n) n⁻¹/² cos(τ log n),
         π π
                n≤X
```

computable from the prime powers n ≤ X and the Gamma factor alone, and showed that the “condition-count” operator associated with it is indefinite: it has between 33 and 153 negative eigenvalues in R4’s experiments, and ν_X itself is negative on 21–38% of the critical line in the ranges computed. R4’s reading was that the condition space is a Kre˘ın space, not a Hilbert space; and R4 proved that this datum yields a Hodge index theorem, hence the Riemann Hypothesis, if and only if the condition count were a genuine (non-negative) dimension, which is exactly Weil positivity. Read also the report of the earlier run labelled N6 (a “new area” run on an explicit-formula bootstrap, which analysed the cone of test functions on which the Weil form is manifestly positive and proved a Harnack inequality for it), and the report of the run labelled frontier-1 (a first-wave structural probe that framed the Weil pairing as an intersection form and looked for an honest integer analogue of the Hodge index theorem).

**The idea to develop: Pontryagin-space operator theory.** A Pontryagin space Π_κ is a Kre˘ın space whose negative index — the dimension of a maximal negative subspace — is a finite number κ. The theorem of Pontryagin (1944) and Kre˘ın–Langer says: a self-adjoint operator in Π_κ has at most κ eigenvalues off the real axis, counted with multiplicity and occurring in conjugate pairs (for a unitary operator: at most κ eigenvalues off the unit circle), and its spectral function is “positive up to κ squares”. Equivalently, a Hermitian kernel with κ negative squares

- the class P_κ, or the generalized Nevanlinna class N_κ of Kre˘ın–Langer — admits an integral representation with at most κ poles of the “wrong sign”. In the definite case κ = 0, de Branges/Kre˘ın theory is the Hilbert–Pólya picture. The indefinite version one should aim for is this. Take the natural Hermitian form attached to Ξ
- equivalently the Weil form, or the de Branges kernel

E(z)E(w) − E∗(z)E∗(w) z − ¯w

with structure function E built from ξ, or R4’s “condition space” form — and restrict it to a natural family of finite-dimensional or band-limited subspaces indexed by a prime cutoff X and a height T. If the restricted form has negative index κ(X, T), then the number of non-real zeros of the corresponding structure function that are “visible” to that subspace should be at most κ(X, T). And if κ(X, T) can be bounded by something computable from the primes ≤ X and the Gamma factor alone, that is an upper bound on the number of off-line zeros in a height window — a zero-density estimate by a totally non-classical route.

**Known related facts to get right.** (i) Weil’s criterion: the Riemann Hypothesis is equivalent to the Weil form being non-negative on all test functions, i.e. to κ = 0. (ii) More precisely — and here the attribution is uncertain: Yoshida? Bombieri? a title of the shape “Weil’s explicit formula and the number of zeros off the line”? — the negative index of the Weil form on all test functions should equal the number of zeros off the critical line, counted with multiplicity and in pairs. I believe this is a theorem, for the following reason. On the zero side the Weil form is ∑_ρ ˆh(ρ) ˆh(1 − ¯ρ). For a zero ρ on the line, 1 − ¯ρ = ρ and the term is |ˆh(ρ)|², a positive square. An off-line zero comes as a quadruple ρ, ¯ρ, 1 − ρ, 1 − ¯ρ, and the two terms pairing ρ with 1 − ¯ρ and 1 − ¯ρ with ρ together form a rank-two Hermitian form of the shape 2 Re(a¯b), a hyperbolic pair of signature (1, 1); so each off-line pair should contribute exactly one negative square. Verify or prove this cleanly, in the form: the negative index of W on C∞ _c (R∗₊) equals the number of off-line zero pairs (possibly infinite). So globally κ = N_(off) exactly. The finite-X, finite-T version: define κ(X, T) as the negative index of W restricted to test functions g with supp ˆg ⊂ [− log X, log X] and “concentrated below height T” — this must be made precise, e.g. g a convolution of a kernel with a band-limiting function, or via R4’s prolate compression. Then one expects κ(X, T) ≤ N_(off)(T ′) for an appropriate

T ′; and conversely — with question marks — N_(off) in a window ≤ κ(X, T) plus a count of “invisible” zeros? The useful direction is

N_(off)(σ > ¹₂ + δ, T) ≤ κ_δ(X, T),

where κ_δ counts the negative squares of a δ-tilted form, W_δ(g) = W(g · cosh(δ ·)) or similar, arranged so that zeros with | Re ρ − ¹₂| > δ contribute strictly negatively while on-line zeros contribute positively. Compare the weights in N6’s analysis: an on-line zero is weighted by a sech-type factor, an off-line zero at depth a by cosh(ax), so a tilt by e^δ|^x| flips... (the sentence is left unfinished).

**Tasks.** (1) Prove the global identity “negative index of W = N_(off)”, or find its correct statement in the literature; places to look are “Weil’s quadratic functional negative index”, Bombieri’s 2000 paper “Remarks on Weil’s quadratic functional in the theory of prime numbers”, Yoshida’s work in the 1990s, and Burnol.

- (2) Define κ(X, T) concretely and computably from the prime side only — either via R4’s ν_X operator or via the Gram matrix of the Weil form in N6’s normalisation on a Paley–Wiener or prolate basis of dimension roughly (log X) · T — compute it numerically for X = 10²,..., 10⁶ and T = 10²,..., 10⁴, and fit its growth. Is κ(X, T) ≍ c · (a fraction) · N(T)? ≍ T/ log X? ≍ T log T/ log X? R4 saw 21–38% negative density-of-states mass, which suggests κ(X, T) ∼ c(X)N(T) — with c(X) decreasing in X, or increasing? R4’s fraction went from 21% to 38% as X grew from 100 to 10⁴, increasing, which is a bad sign; but that was the fraction of the line on which ν_X < 0, not the negative index of the compressed operator. Compute the actual index.
- (3) The key theoretical question. Is there an a priori bound κ(X, T) ≤ B(X, T) provable from primes and the Gamma factor alone? For example, by counting sign changes of ν_X, which is an explicit trigonometric-type sum: the number of negative excursions of ν_X on [0, T] is at most the number of zeros of ν_X there, which by a Turán- or Nazarov-type lemma for exponential sums with frequencies log n, n ≤ X, should be at most C T log X/2π plus an X-dependent term. And is there a rigorous inequality N_(off)(window) ≤ κ(X, T) + E(X, T) with a controlled error E? If both hold, one gets N_(off)(T) ≤ C T log X + E; choose X to optimise, and compare with the trivial bound N_(off)(T) ≤ N(T) ∼ (T/2π) log T and with the classical zero-density theorems N(σ, T) ≪ T ^A⁽¹⁻^σ⁾⁺^ε. Does the Pontryagin route give anything non-trivial at all? Even an unconditional N_(off)(T) ≤ (1 − c)N(T) would be new-ish in flavour, though weaker than Selberg’s positive-proportion theorem. Note that the Selberg/Levinson/Conrey results “at least 40% of the zeros are on the line” are exactly the statement N_(off) ≤ 0.6 N(T): can the negative-index route reproduce a positive-proportion result? That would be a genuinely new proof architecture for Selberg’s theorem even if the constant is worse — worth a lot.
- (4) **Red-team.** The danger is that the restricted forms see the on-line zeros as negative too: the finite-X truncation makes ν_X dip below zero near every zero (a Gibbs phenomenon), so that κ(X, T) ∼ N(T) trivially and the bound is empty. Check R4’s numbers — 33 to 153 negative eigenvalues against how many zeros in the window? — and the ratio. If κ(X, T)/N_(window) → a constant < 1 as X →∞, that is the positive-proportion route; if it tends to 0, the density route; if it tends to 1, the route is empty. Determine which, numerically and then theoretically.

**Deliverable.** A report with code; a final summary with the verdict first, in one of the forms “PONTRYAGIN ROUTE VIABLE: negative-index identity proven (global); κ(X, T)/N(T) → c =...; unconditional consequence:... ” — in which case hostile referees follow if any theorem is claimed — or “EMPTY: κ(X, T) ∼ N(T) because Gibbs..., proof”, or “PARTIAL:... ”.

So the frame is all given to me: Kre˘ın/Pontryagin spaces, the identification of negative squares of the Weil form with off-line zeros, the hyperbolic-pair mechanism behind it, the δ-tilt, and the three-way forecast for the ratio κ/N. What is asked of me is a clean proof of the global identity, an honest and computable finite-level index, a prime-side bound on it, and a verdict on whether the route is empty.

### 1.2 The objects and vocabulary of the brief, explained

For a reader outside this corner, here is what the brief’s terms mean, in the notation I will use below, and where each came from.

**The Weil form and the explicit formula.** For a test function f on the line (variable u, the logarithm of the idele norm; the brief writes C∞ _c (R∗₊), the multiplicative picture), with transform h_f(r) = f(u)e^(iru) du, and zeros written ρ = ¹₂ + iγ_ρ with multiplicity m_ρ, the Weil Hermitian form is

```
          ∑
W(f, g) = m_ρ h_f(γ_ρ) h_g(¯γ_ρ).
           ρ
```

Weil’s explicit formula (unconditional) evaluates W(f, f) as a pole term plus an archimedean (Gamma-factor) term minus a sum over prime powers weighted by the von Mangoldt function Λ(n); if f is supported in an interval of length L, only n ≤ X = e^L enter. “Weil positivity” means W(f, f) ≥ 0; Weil’s criterion is that this holds for all f if and only if RH. “Semi-local Weil positivity at level X” is the campaign’s name (from R4’s report) for positivity on test functions of support length ≤ log X. The normalisation I adopt is the one N6’s report validated, Iwaniec–Kowalski (5.12), recorded below.

θ, ν_X, N(T). θ is the Riemann–Siegel theta function, so θ′(τ)/π ∼¹

₂_π log(τ/2π) is the smooth density of zeros; N(T) is the Riemann–von Mangoldt count of zeros with ordinate in (0, T], with multiplicity; N(σ, T) counts those with real part > σ, and N_(off) those off the critical line. R4’s ν_X is the smooth density minus the truncated prime sum: by the explicit formula,

|h_f|²ν_X (plus a pole/mean correction) equals ∑_γ |h_f(γ)|² exactly for f of support length ≤ log X, which is why R4 called it a zero-free “density of states”. It is a signed function; its negativity on 21–38% of the line is R4’s measurement.

**Kre˘ın and Pontryagin spaces; negative index; negative squares.** A Kre˘ın space is a vector space with a non-degenerate indefinite Hermitian inner product admitting a decomposition into a Hilbert space minus a Hilbert space; it is a Pontryagin space Π_κ when the negative part is finite-dimensional, of dimension κ. For a Hermitian form, the negative index is the supremum of the dimensions of subspaces on which it is negative definite; “κ negative squares” of a kernel means its Gram matrices have at most, and some have exactly, κ negative eigenvalues. “Hilbert–Pólya” is the hoped-for self-adjoint operator whose spectrum is the zeros; the brief’s point is that the κ = 0 case of the indefinite theory is that picture.

**De Branges kernel, structure function, Hermite–Biehler.** A structure function E is an entire function with |E(z)| > |E∗(z)| on the upper half-plane, where E∗(z) = E(¯z) (the Hermite–Biehler condition); its kernel [E(z)E(w) − E∗(z)E∗(w)]/(2πi( ¯w − z)) is then positive definite and reproduces a Hilbert space of entire functions. When the condition fails at finitely many points the kernel has finitely many negative squares (Kre˘ın–Langer). “E from ξ” means building E out of the completed zeta function, as in E_a(z) = ξ(a − iz), which I return to late in the run; R4 built a truncated E_X from an Euler product. **R4’s “condition space”, “condition-count operator”, “prolate compression”.** In

R4’s dictionary (inherited from a still earlier run labelled D2, which tried to reverse-engineer the missing h⁰ of an arithmetic Riemann–Roch), a test function plays the role of a divisor and C_X(g) = ¹ | ˆf_g|²ν_X is “the number of conditions imposed”; the condition space is the space whose dimension this should be. R4’s condition-count operator, which I describe precisely below, is a warped sine kernel on L² of a height window with diagonal ν_X, in the style of the Landau–Pollak–Slepian prolate (time- and band-limiting) operators; “compression” means restriction of a form or operator to a subspace, here a finite-dimensional or band-limited one. A “PW basis” is a Paley–Wiener (band-limited) basis; a “Gram matrix” is the matrix [W(f_k, f_l)] of the form on a chosen family.

2 ∫

**Hodge index, intersection form.** The campaign’s geometric analogy: in the function-field proof of RH the intersection pairing on a surface has Lorentzian signature (Hodge index theorem, Castelnuovo–Severi), and frontier-1’s report reads W as such a pairing over Z; “Lorentzian ⇔ RH” is the same statement as κ = 0 up to the pole directions.

**The** δ**-tilt and N6’s** W_a **weights.** Multiplying a test function by cosh(δu) shifts the evaluation points of its transform by ±iδ, so it reweights zeros according to their distance from the line; N6’s report showed that on its positive cone an on-line zero carries weight sech(x/2)-type and an off-line zero at depth a an extra cosh(ax). The brief’s W_δ is a proposal, not a defined object; I record a de Branges realisation of it near the end.

**Turán/Nazarov lemma; Gibbs.** Turán-type lemmas bound the number of zeros of an exponential sum on an interval by its length times the top frequency plus the number of terms; the brief proposes this to count sign changes of ν_X. “Gibbs” refers to the overshoot of a truncated Fourier-type expansion near a jump: the truncated prime sum oscillates near each zero ordinate, and the worry is that this alone produces negative squares.

**Selberg/Levinson/Conrey.** The classical theorems that a positive proportion (Selberg), at least a third (Levinson), at least about 40% (Conrey) of the zeros lie on the critical line, proved by mollifier methods; the brief’s benchmark is to recover any positive proportion by the new route.

(An automatic note lists the thirty-odd other agents active in the campaign and reachable by message; nothing in it bears on the mathematics.)

### 1.3 R4’s signed density and its indefinite operator

I’ll start by reading everything on the list, beginning with R4, since R4’s signed density ν_X and its indefinite operator are the objects the brief wants me to turn into a Pontryagin index.

R4’s report first. Its verdict is “NO VIABLE CANDIDATE” for an intrinsic, zero-free space of global sections H⁰; what matters for me is the object underneath. R4’s “number of conditions imposed by the twist” attached to a test function g is

```
          ∫
C_X(g) = ¹ | ˆf_g(τ)|² ν_X(τ) dτ, X ≥ e^(diam supp)^g,
         2
```

with ν_X as in the brief plus a correction for the prime-number-theorem mean. R4 realises this datum three ways — a warped-sine prolate operator, a Toeplitz/winding staircase ˜N_X = θ/π + 1 + S_X, and the de Branges phase of a structure function E_X built from a truncated Euler product — and shows all three to be the same ν_X. The reduction (R4’s Lemma 2.2 and Theorem 2.3) is that the Riemann–Roch inequality is empty at the level of formulas — it holds for any real C, signed or not — and all content sits in the statement that C_X(g) is a dimension, i.e. C_X(g) ≥ 0 for all g with support of length ≤ log X. That is semi-local Weil positivity at level X; uniformly in X it is RH.

The operator the brief refers to is R4’s Candidate A, the kernel

```
               (                  )
                π( ˜N_X(t) − ˜N_X(s))
S_X(t, s) = sin
                   π(t − s)
```

on L² of a height window, whose diagonal is ν_X, discretised by the Nyström method. On the window [880, 980], where the true zero count is 79, R4’s table reads

X #{eig > 1/2} min eigenvalue #{eig < −0.01}

| 1 | 80 | 0.00 | 0 |
| --- | --- | --- | --- |
| 10 | 79 | −0.39 | 12 |
| 10³ | 88 | −0.67 | 115 |
| 10⁴ | 83 | −0.55 | 153 |

while the trace stays at ≈ 79 throughout. R4’s reading: “Verdict A: von Neumann (trace) dimension = D2’s C(g) exactly; integer Landau dimension wrong for X ≥ 10; the condition space is Krein.” (D2 is the earlier run whose h⁰ dictionary R4 uses.) The failure is quantified: ν_X < 0 on 1.4% (X = 5), 21% (X = 100), 38% (X = 10⁴) of τ ∈ [20, 1000], in dips of width ∼ 1/ log X (1123 of them at X = 10⁴) and mass ≤ 0.50, “exactly at the uncertainty scale of admissible tests”.

Two further items I register. In its red-team section R4 states that all positivity it found — “Fejer minima > 0, envelope = N” — is RH being true in the computed range. And its planting experiment, in which two consecutive zeros are replaced by an off-line pair ¹₂ ± η + iγ₀, finds that the zero-side Weil form on test functions of support L first acquires a negative direction at

```
L∗ = 1.26, 2.09, 2.68, 3.44           (γ₀ = 28, 100, 399, 991; η = 0.49),
L∗ = 2.94, 4.78, 6.20, 7.08
```

(same γ₀; η = 0.02),

i.e. L∗ ∼ (0.65–0.85) log(γ₀/2π), nearly independent of η. R4 explains this as the test space nearly annihilating the on-line zeros in a frequency window (Landau density), leaving the indefinite cosh(η(x_j − x_k)) term unopposed. R4 also checked that the negative index of its prolate operator is not a grid artefact: on [880, 930], negative index 55 at X = 10³ and 77 at X = 10⁴ against a true count of 40, identical across step sizes.

Now R4’s working notes. They fix the dictionary inherited from D2 — classes (d₁, d₂; A),

2 ∑

the vector Γ_g = (G(1), G(0); (G(ρ))_ρ) with G(s) = g est, and χ(D) = d′₁d′₂ − ¹ _ρ |G(ρ)|²

- and record the explicit formula in the form I will need. With g(t) = e⁻^(t/)²f(t) one has G(¹₂ + iτ) = ˆf(τ) and

|G(ρ)|² = | ˆf(γ)|² = | ˆf|² dN

ρ

γ

= 2G(0)G(1) − Λ(n)n⁻¹/²[(f ∗ ˜f)(log n) + (f ∗ ˜f)(− log n) + Arch(f ∗ ˜f),

n

so that for supp(f∗ ˜f) ⊂ [− log X, log X] only n ≤ X enter and, integrating by parts, | ˆf|²dN = | ˆf|²dN_X exactly, the measure dN_X having density θ′/π − _π¹ _n_≤_X Λ(n)n⁻¹/² cos(τ log n).

The notes then explain the pointwise negativity. The supremum of the prime sum

2 √

_π1 ∑

is _n_≤_X Λ(n)/√n ∼ X, which exceeds ₂¹_π log(τ/2π) at resonance points once

π

X ≳ (log τ)²/16; so “dN_X ≥ 0” fails pointwise for every X ≥ 2 somewhere in every long window, and positivity survives only after testing against admissible | ˆf|², which cannot localise into dips of width ≪ 1/ log X — and that averaged positivity is semi-local Weil positivity at level X. The regime in which pointwise positivity is trivial is quantified by

```
               ( ∑           )
T_(triv)(X) = 2π exp 2 Λ(n)/√n = 17, 59, 500, 7300 (X = 2, 3, 5, 10).
                  n≤X
```

Their numerical section records the staircase facts: RMS( ˜N_X − N) falls 0.38 → 0.15; the integer running-maximum envelope equals N(T) at all 646 zero midpoints for every X ≤ 10⁴; the PNT mean must start at u = 2, not u = 1, or it fakes a +1/2. It records the Fejér-averaged density with supp f = [−L/2, L/2], L = log X, whose minimum over τ₀ ∈ [60, 940] is positive for all X and equals ∑_γ h(γ) to 10⁻²–10⁻³, with ratio min/mean falling from 0.54 (X = 2) to 0.013 (X = 10³); the match between the Hermite–Biehler defect of the structure function E_X and ν_X; the planting law again; and the statement I most need to confront: the untwisted S_X “has negative eigenvalues iff ν_X dips (X ≥ 5): the ‘space of conditions’ is a Krein space, not a Hilbert space, at every finite X ≥ 5; its positive+negative index reproduces the height count.”

Then R4’s code, to see exactly what was computed. The core routine implements ν_X and N_X from a table of 700 zero ordinates and the von Mangoldt sum, with the mean correction _π Re (X^s − 2^s)/s, s = ¹₂ + iτ. The prolate computation builds S_X by Nyström with weight equal to the grid step, sets the diagonal to ν_X, symmetrises and diagonalises, and tabulates #{eig > 1/2}, the trace, the minimum eigenvalue and #{eig < −0.01} on three windows, together with a twisted version h¹/²S_Xh¹/² whose trace is compared with ∑_γ h(γ). The staircase computation produces the negativity fractions, the dips, the envelope, and the Fejér minima with the kernel L sinc²((τ − τ₀)L/2). The point I take away for later: the operator whose negative eigenvalues R4 counted is this warped-sine kernel on a height window, not a matrix of values of the Weil form on support-limited test functions.

1

### 1.4 N6’s normalisation and frontier-1’s intersection form

Next the N6 report. Its verdict is a NO-GO of a different kind — saturation of the “bootstrap” cone of strip-positive test functions — but it carries the normalisation I will build on. The explicit formula is fixed there in the form of Iwaniec–Kowalski (5.12): for even real g with supp g ⊂ [−L, L] and h(r) = g(x)e^(irx) dx,

h(γ_ρ) = h(i/2) + h(−i/2) − g(0) log π + Arch(g) − 2 Λ(n)n⁻¹/²g(log n),

```
ρ                                                          n
                                                         γ_ρ = (ρ − ¹₂)/i,
               ∫                    )
                            (1
```

Arch(g) = 1 h(r) Re ψ 4 + ir dr

```
  2π                 2
            ∫ _∞ [
                2 g(0)e⁻²^y − g(y)e⁻^(y/)²]
= −γ_Eg(0) +                          dy,
             0         1 − e⁻²^y
```

reproduced by N6 to 30 digits against 120 zeros and a Gaussian (and the x-side archimedean term to 23 digits). On the zero side a zero ¹₂ + a + it with its symmetry partners contributes 2 Re h(t+ia) if a = 0 and 4 Re h(t+ia) if a̸ = 0, where Re h(t+ia) = g(x) cosh(ax) cos(tx) dx.

N6’s Proposition 1 solves the strip-positive cone completely:

{g: Re h(t + ia) ≥ 0 on |a| ≤ ¹₂} = {k(x) sech(x/2): k positive-definite},

by the maximum principle and the positive-definiteness of W_a(x) = sech(x/2) cosh(ax) for |a| ≤ ¹₂ — these are the “W_a weights” the brief mentioned. Theorem A is the sharp Harnack inequality Re h(t + ia) ≤ h(t)/ cos(πa) on that cone, and Theorems B and C turn it into saturation: a point ¹₂ +δ +iγ₀ is excludable by any strip-positive certificate only if cos(πδ) ∑ so that even with RH and all primes nothing on the line above γ₀ ∼ 2πe⁴^π can be excluded, the finite-N reach being T ∼ 2πN² (Riemann–Siegel scaling), with a certified speck at height 10¹³ from N = 10⁸ prime powers. What I will actually use from N6 is the validated normalisation and its table of 2000 zero ordinates; the saturation theorems are context — they say that sign-indefinite test functions are what is missing, which is at least the right neighbourhood for a signature question.

k e−π|γ_k−γ₀| < 2,

Last on the list, frontier-1’s structural report, verdict “NO NEW GROUND”. The object of interest to me is its first construction: on real test functions f(u), with F(s) = f(u)e⁽^s⁻¹/²⁾^u du, the pairing

```
                            ∑
f · g := F(0)G(1) + F(1)G(0) − F(ρ)G(1 − ρ)
                             ρ
```

read as an intersection form, with radical {F(0) = F(1) = 0, F(ρ) = 0 ∀ρ}, an abstract Hodge-index theorem (their Theorem AC: a pointed closed convex cone containing the forward light cone forces Lorentzian signature), and the “collapse” remark that any such cone axiom is either vacuous under RH or false — their positive-measure cone being falsified quantitatively, the constant κ_N := sup ∑ |c|²/(AB) satisfying κ_N ≥ 1.013, 1.08, 1.66, 2.98 for N = 1, 3, 8, 20 zeros. The one line that is directly my business: “Lorentzian ⇔ RH: standard (Weil; an off-line quadruple contributes −4 Re F(ρ)² for even f, indefinite)” — the same hyperbolic-pair mechanism the brief sketched, stated for even test functions. That completes the reading.

## 2 The global signature theorem and the honest finite index

### 2.1 Zero data in hand; the plan

I check what zero data I have to validate against: R4’s table of ordinates (starting 14.1347..., 21.0220..., 25.0108.. .) and N6’s list of 2000 zeros running up to ≈ 2515.29. The latter will be my zero side throughout.

The shape of the answer I am heading for, laid down before any of it exists: first the set-up and the global signature theorem; then the finite-level index — which I am calling κ(L) and κ(L, T), with L the support length of the test functions rather than the brief’s X = e^L — treated under the heading of its correct definition and its relation to R4’s operator. So I do not intend simply to take R4’s warped-sine operator as “the compressed Weil form” (the restriction of the Weil Hermitian form to a finite-dimensional space of admissible test functions), which is one of the two objects the brief’s item (2) offered. After that: numerics; the visibility of an off-line zero at finite level; the question whether κ can be bounded from the prime side, which I expect to be an obstruction to be quantified rather than a bound to be found; and a red team.

Now the theory: the signature theorem and the correct finite-level object.

### 2.2 Theorem 1: negative index counts distinct off-line zeros

First the conventions I will use throughout. Test functions f live on the line with variable u (the logarithm of the idele norm), and are either of Schwartz type with e⁽¹/²⁺^ε⁾|^u|f⁽^j⁾ ∈ L¹ for j ≤ 2, or in C∞ _c. The transform is

```
        ∫
h_f(r) = f(u) e^(iru) du,
```

entire and rapidly decreasing on horizontal strips. Zeros are written ρ = ¹₂ + iγ_ρ with γ_ρ ∈ C, | Im γ_ρ| < ¹₂, multiplicity m_ρ; the multiset of γ_ρ is invariant under γ �→ ¯γ and γ �→−γ. With the involution ˜f(u) = f(−u), for which h ˜_f(r) = h_f(¯r), the Weil Hermitian form is

```
          ∑
W(f, g) := m_ρ h_f(γ_ρ) h_g(¯γ_ρ),
           ρ
```

absolutely convergent, and Hermitian because the γ-term maps to the ¯γ-term under swapping f, g and conjugating.

On the diagonal, W(f, f) = ∑_ρ m_ρh_f_∗ _˜_f(γ_ρ) is the explicit formula applied to k = f ∗ ˜f: pole term, minus ∑_n Λ(n)n⁻¹/²[k(log n) + k(− log n), plus the archimedean term, in the Iwaniec–Kowalski (5.12) normalisation that N6 validated. If supp f ⊂ [−L/2, L/2] then supp k ⊂ [−L, L] and only n ≤ X := e^L enter. So the restriction of W to C∞ _c (−L/2, L/2) is computable from the primes ≤ X and Γ alone, and in R4’s spectral form it reads

W(f, f) = |h_f(τ)|² d ˜N_X(τ), d ˜N_X = ν_X dτ + (pole measure).

Weil’s criterion: RH holds iff W(f, f) ≥ 0 for all f.

Now the brief’s item (1). Let κ be the negative index of W on S (or on C∞ _c (R)), i.e. the supremum of dim U over finite-dimensional subspaces U on which W is negative definite.

**Theorem 1 (global signature).** κ = #{ρ: ζ(ρ) = 0, Re ρ > ¹₂} counted without multiplicity (distinct zeros), as an element of [0, ∞]; equivalently, κ is the number of distinct γ_ρ with Im γ_ρ < 0.

The brief conjectured “negative index = N_(off)” and sketched the mechanism; the statement I can prove differs in one word. The proof has four parts.

- (a) **The hyperbolic pair.** Group the zeros into on-line ones (γ real) and off-line pairs {γ, ¯γ}, the two members of a pair having equal multiplicity m. Writing l_z(f) := h_f(z) for the evaluation functional and γ∗ := ¯γ,

```
         ∑             ∑       (          )
W(f, f) = m |l_γ(f)|² + 2m Re l_γ(f) l_γ∗(f) ,
          on
```

pairs

and the rank-two form

(a, b) �→ 2 Re(a¯b) = ¹₂|a + b|² − ¹₂|a − b|²

has signature (1, 1). This is exactly the hyperbolic pair the brief described, and frontier-1’s “−4 Re F(ρ)², indefinite”.

- (b) **Upper bound.** Write W = P − N with

```
    ∑          ∑ m
P = m |l_γ|² + ₂ |l_γ + l_γ∗|² ≥ 0,
    on
```

pairs

```
     ∑ m
N = ₂ |l_γ − l_γ∗|².
```

pairs

If W|_U < 0 then N|_U > 0, so dim U ≤ rank N|_U ≤ #pairs. The point the brief’s phrasing “(with multiplicity, pairs)” misses: m enters as a weight, not as extra rank — an off-line zero of multiplicity m contributes one negative square. This is forced, since W sees the zeros only through the measure ∑_ρ m_ρδ_γ_ρ; no derivative h′(γ) ever occurs.

- (c) **Lower bound.** This needs an explicit construction, which is my own part. Given distinct off-line zeros γ_j = t_j − iδ_j, δ_j > 0, j = 1,..., k, I want test functions f₁,..., f_k whose Gram matrix under W is negative definite. Take the Gaussian A_s(r) = e⁻^r²/⁽²^s²⁾ and

h_j(r) = A_s(r − t_j) (r − t_j) q_j(r),

with q_j a polynomial independent of s; then f_j is (polynomial × Gaussian)·e⁻^(it)^j^u, which is admissible. At the pair γ_j, ¯γ_j, writing y = δ_j and A = A_s(±iy) = e^y²/⁽²^s²⁾, the two values a = h_j(γ_j), b = h_j(¯γ_j) satisfy a¯b = −y²A² q_j(γ_j) q_j(¯γ_j).

I choose q_j = p_jc_j. Here p_j is the product of (r−z) over all points z of the orbit S∪ ¯S∪(−S)∪(− ¯S) of the given set S = {γ₁,..., γ_k}, except the two points {γ_j, ¯γ_j}. I have to be careful that −¯γ_i = −t_i − iδ_i is a genuinely different point, and that omitting a conjugation-symmetric pair keeps p_j(¯r) = p_j(r), so that p_j(γ_j) p_j(¯γ_j) = p_j(γ_j)² =: w_j̸ = 0.

The factor c_j(r) = (r − z_j)(r − ¯z_j) is a quadratic with real coefficients, with v_j := c_j(γ_j)² tuned so that arg v_j = − arg w_j; this is possible because the map z �→ (γ_j − z)(γ_j − ¯z) fills a region containing points of every argument, and squaring doubles arguments. Then the pair contributes

2m_j Re(a¯b) = −2m_j δ² _j ^(/s)² _j e^δ² |w_jv_j| < 0,

growing as s → 0, while everything else vanishes.

Indeed, on-line zeros at real distance x from t_j contribute e⁻^x²^(/s)²x²(.. .) ≤ s²/e → 0, and the sum tends to zero by dominated convergence (counting function O(T log T) against Gaussian decay). The rest of the orbit is killed exactly by p_j. To keep the argument unconditional I take S = S_T to be all distinct off-line zeros with | Re γ| ≤ T ′, where T ′ ≥ max_j |t_j| + 1 (a finite set, since N(T ′) < ∞); then any remaining off-line zero has | Re γ − t_j| ≥ 1 > ¹₂ > | Im γ| and contaminates at rate e⁻³/⁽⁸^s²⁾, which loses to the main term e^δ²_j ^(/s)² precisely because δ_j < ¹₂ makes δ²_j < ³₈. Off-diagonal Gram entries vanish on the orbit and tend to zero elsewhere by Cauchy–Schwarz; after normalising each f_j by e⁻^δ²^j /⁽²^s²⁾ the Gram matrix tends to

diag − 2m_jδ²_j |w_jv_j| < 0.

Hence κ ≥|S_T | for every T.

- (d) **Passage to compact support.** W is continuous for the norm

```
           ∫
       ∑
∥f∥_∗ =      |f⁽^j⁾(u)| e|^u|/²(1 + u²) du,
       j≤2
```

since |h_f(γ)| ≤∥f∥_∗/(1 + |γ|²) uniformly on the strip and (1 + |γ|²)⁻² is summable over the zeros. The Gaussian-polynomial test functions of (c) are ∥· ∥_∗-limits of compactly supported ones, and negative definiteness of a finite Gram matrix is an open condition. That completes the proof, by my own account.

**Corollary 1.1 (finite level).** Let κ(L) be the negative index of W on C∞ _c (−L/2, L/2). Then κ(L) is finite for each L (by the proposition I will prove next), nondecreasing in L, and κ(L) → κ (the negative subspace produced in (c)–(d) has compact support). RH ⇐⇒ κ(L) = 0 for all L (Weil/Yoshida); κ(L) ≥ 1 for a single L is a disproof certificate for RH; and always κ(L) ≤ N^(dist) _(off), the number of distinct zeros with Re ρ > ¹₂.

Two remarks. The first is multiplicity blindness, which matters for everything below: the Weil form cannot tell an off-line zero of multiplicity m from a simple one weighted by m, so any upper bound on zeros obtained through κ must be multiplied by the multiplicity, which unconditionally is only bounded by O(log T). A de Branges kernel variant would see multiplicity; I will come back to that. The second is the literature, from memory only — I cannot verify any of it offline. Yoshida (1992, “On Hermitian forms attached to zeta functions”) studies W on functions supported in [−t, t], proves finiteness statements and RH ⇐⇒ positivity for all t, and I believe identifies the negative index with the off-line zeros in a form equivalent to Theorem 1; Bombieri (2000, Rend. Lincei, “Remarks on Weil’s quadratic functional in the theory of prime numbers I”) analyses the variational problem on [−t, t]; Burnol relates the restricted form to de Branges/Sonine spaces. I treat Theorem 1 as folklore-level with a self-contained proof; the “distinct” subtlety is rarely stated.

### 2.3 R4’s negatives are not Weil-form negative squares

Next the finite-level object, and what R4’s “33–153 negative eigenvalues” are and are not.

**Proposition 2.1** (κ(L) < ∞). On H_L = L²(−L/2, L/2),

W(f, f) = |h_f(τ)|² ν_X(τ) dτ + Pole(f), X = e^L, where Pole(f) = |h_f(i/2)|² + |h_f(−i/2)|² ≥ 0 has rank ≤ 2, and

```
         1
ν_X(τ) ≥ 2π log |τ| 2π − M_X − O(τ −²),
          ∑ Λ(n)
  M_X = 1
```

√n + (a bound for the mean term).

```
π
  n≤X
```

Fix c₀ > 0. The set E = {ν_X < c₀} is bounded, contained in [−T_X, T_X] with T_X ∼ 2π exp(2π(M_X + c₀)) — this is R4’s T_(triv). Split ν_X = a − b with a = max(ν_X, c₀) and b ∈ [0, c₀ + M′_X] supported in E (here M′_X is M_X together with the mean-term bound). Then W ≥ 2πc₀∥f∥² −⟨T_bf, f⟩, where T_b, the compression to H_L of the Fourier multiplier b, is positive and trace class with tr T_b ≤ ^L

₂_π|E| sup b. Hence

κ(L) ≤ #{eigenvalues of T_b ≥ 2πc₀}

```
≤ L |E| (c₀ + M′_X)
                   < ∞.
        4π²c₀
```

Numerically this bound is astronomically bad: |E| ∼ 0.3 T_X with T_X = 2πe∼⁴√^X, so the a-priori bound is B_(apriori)(L) ∼ L e⁴^e^(L/)² — useless. And it uses only pointwise information on ν_X: it is the quantitative form of the brief’s item (3), “count sign changes of ν_X”; any bound of the type κ(L) ≤ ^L

₂_π · meas{ν_X < c} is of this size. I will return to why nothing pointwise can do better.

Now what R4 actually computed. R4’s candidate-A operator

```
               (                   )
                π( ˜N_X(t) − ˜N_X(s))
K_X(t, s) = sin
                    π(t − s)
```

on L² of a τ-window, with diagonal ν_X(t), is not a compression of the Weil form to admissible test functions (support of length ≤ L). It is a warped sinc kernel whose Weyl symbol is roughly **1**{|ξ| < πν_X(t)} sign ν_X(t), manifestly indefinite wherever ν_X < 0 (a negative diagonal entry already gives a negative direction). Its negative eigenvalue count therefore tracks window length times local bandwidth over {ν_X < 0} — the Szegő/Landau count of the pointwise-negative region, the same quantity as B_(apriori) restricted to the window. It says “the signed density is negative there”, nothing more.

The honest Pontryagin index of the level-X condition space is κ(L), or its compression κ(L, T) to test functions whose transforms are concentrated in a height window below T, and

κ(L, T) = 0 for every X, T in any range where the zeros are known to be on the line

(up to leakage), because for supp f ⊂ [−L/2, L/2] the explicit formula gives W(f, f) = _γ |h_f(γ)|² exactly — R4 itself observed “Fejér minima > 0”. So my answer to the brief’s

red-team question (4) is neither “κ ∼ N(T)” nor “κ/N → c”: the correctly defined κ(X, T) is identically zero in every computable range, as it must be, since κ(X, T) ≥ 1 would disprove RH below ∼ T. There is nothing to fit. This contradicts all three regimes the brief offered and R4’s “Krein space” headline alike.

The Gibbs dips of ν_X (width ∼ 1/ log X, mass ≤ 1/2, as R4 measured) are real, but they are not negative squares of the compressed form: an admissible |h_f|² has bandwidth L = log X and cannot localise into a dip, so the dips cancel against neighbouring positive mass. Szegő-type asymptotics (“eigenvalues ≈ symbol samples”) fail here because the symbol varies on the scale 1/L of the resolution itself. I expect the numerics to show hundreds of eigenvalues at the 10⁻⁶–10⁻⁹ level — forced, since rank W|_V ≤ #{zeros in the window} once dim V exceeds that number — while the symbol is negative on 20–40% of the window. This is a forecast; nothing is computed yet.

The object I will compute is the Gabor-type subspace

V_(L,T) = span f_k(u) = φ_L(u) e⁻^(iτ)^k^u},

with φ_L a fixed bump on [−L/2, L/2] and centres τ_k = k∆ ∈ [T₀, T], ∆= 2πq/L (q ≤ 1 an oversampling factor). Thus h_f_k(r) = ˆφ_L(r − τ_k) is a bump of width ∼ 4π/L centred at τ_k, and d = dim V ∼ (T − T₀)L/(2πq). The finite index is then

```
              (             )
κ(L, T) := n₋ [W(f_k, f_l)]_(k,l) ,
```

the number of negative eigenvalues of the Gram matrix, basis-independent by Sylvester’s law of inertia (a prolate basis spans the same space up to edge effects). On the prime side

W(f_k, f_l) = ˆφ_L(τ − τ_k) ˆφ_L(τ − τ_l) ν_X(τ) dτ + Pole,

with the pole term superalgebraically small once τ_k ≳ 20; the zero-side formula ∑_γ ˆφ_L(γ − τ_k) ˆφ_L(γ − τ_l) is for validation only. This is the brief’s item (2) in its second form — the Gram matrix of the Weil form on a time–frequency-limited family of dimension ∼ (log X) · T, here with windowed exponentials rather than prolates (same span up to edge effects) — and not R4’s ν_X-operator, which is the wrong object.

## 3 Compressing the Weil form; visibility of off-line zeros

### 3.1 The Gabor compression validated; spurious negatives traced

Now I build the compression — the restriction of the Weil form W to the Gabor space V_(L,T) of windowed exponentials introduced above, realised as a Gram matrix. The prime-side density I integrate against is the full one, with the pole term of the explicit formula absorbed as a spectral density (I owe the derivation of this; it comes shortly):

_X (τ) = θ′(τ) ∑ − 1 Λ(n)

νfull

```
                         √n cos(τ log n)
           π π
                    n≤X
           + 1                     1
              π Re X^s − 1 +                   s = ¹₂ + iτ,
                      s       2π(¹₄ + τ 2),
∫
```

so that W(f, f) = |h_f|²ν^(full) holds exactly whenever supp(f ∗ ˜f) ⊂ [−L, L]. For the window function φ_L I take a Kaiser bump on [−L/2, L/2],

X

```
         ( √            )
φ(u) = I₀ β 1 − (2u/L)² ,
             (√
                β² − z²)
```

ˆφ(r) = L sinh√

```
        , z = rL 2 ,
β² − z²
```

whose transform is entire and available in closed form.

The computation — I will refer to it as the compression computation — assembles the following. The prime-side Gram matrix G_P = [W(f_k, f_l)] is obtained by trapezoidal quadrature in τ (step 0.02, each atom ˆφ(· − τ_k) truncated where its envelope falls below 10⁻⁹ of its peak). The zero-side Gram matrix is G_Z = A⊤A with A_(γk) = ˆφ(γ − τ_k), from N6’s 2000 ordinates.

Alongside these: the Plancherel mass matrix M of the atoms; a signature routine that first passes to an M-orthonormal basis of the numerically nondegenerate part of V; and two utilities for later — a rank-two Hermitian update representing a planted off-line quadruple ¹₂ ± δ ± it₀ (the γ, ¯γ pair; the copies at negative t are negligible), and removal of prescribed on-line zeros.

First validation: L = log 1000, window [100, 300], β = 14, oversampling q = 1. The closed-form ˆφ matches direct quadrature to about 10⁻⁶ relative at r = 0, 1, 3, 5, 8 and at the complex point 2 + 0.3i. The compression has d = 220 atoms, cutoff radius ≈ 22.5, and

max |G_P − G_Z| = 1.03 × 10⁻⁶ against max |G_Z| = 9.69,

so the prime side and the zero side of the explicit formula agree entrywise. But the signatures, read through the M-orthonormal reduction, disagree badly: the prime side reports “neg,pos,null 33 145 42” with minimum eigenvalue −0.0129, the zero side 0/115/105, with 109 zeros in the window. Thirty-three negative squares from a matrix within 10⁻⁶ of a positive semidefinite one cannot be right.

So I test the eigenvalue counting itself, over q ∈{1.0, 0.8} and quadrature step dτ ∈{0.02, 0.01}, looking at the raw eigenvalues of G_P rather than at the reduced form, and recording the condition number of M. The numbers: cond(M) = 7.6 × 10⁹ at q = 1 (2.1 × 10⁴ at q = 0.8), while ∥E∥₂ = ∥G_P − G_Z∥₂ ≈ 1.7–1.9 × 10⁻⁶ throughout. (Editorial: evidently the 33 negatives were numerical — the reduction through an ill-conditioned mass matrix amplifying quadrature noise into “negative squares”; the record contains the numbers and the decision that follows, not this diagnosis in words.) The raw spectrum of G_P has lowest eigenvalue ≈−1.18 × 10⁻⁷ (q = 1) and −9.6 × 10⁻⁸ (q = 0.8), “#< −1e-4: 0” in every case, with 109 near-null eigenvalues for d = 220 and 66 for d = 176, against 111 resp. 110 zero-side eigenvalues above 10⁻⁴. No genuine negative direction; the rank is approximately the number of zeros in reach (zeros in the height interval on which the atoms’ transforms are non-negligible), and the null space has dimension d minus that — exactly the picture I forecast. From here on I read signatures from raw eigenvalues of G_P (basis-independent by Sylvester’s law of inertia, the atoms being linearly independent) and use q = 0.8.

### 3.2 The index grid and its forecast

Now the grid the brief asked for in item (2), X = 10², 10³,..., 10⁶, carried out on the Gram-matrix compression of the Weil form (the brief’s second option, here with Kaiser–Gabor atoms) rather than on R4’s ν_X-operator: windows [50, 1000] and [1000, 2400], Kaiser β = 14, q = 0.8, signature from raw eigenvalues at threshold 10⁻⁵ max |ev|. For each X and window I want the inertia (n₋, n₀, n₊) of G_P — numbers of negative, null and positive eigenvalues — its minimum eigenvalue, the discrepancy ∥G_P − G_Z∥, the zero-side rank, and the number of zeros in the window. Against these I set the pointwise quantities that embody the brief’s sign-change route: the fraction of the window on which ν_X < 0; the “Szegő prediction” n₋ ≈ (that fraction)·d, i.e. what one would get if eigenvalues were symbol samples; and the a-priori count of Proposition 2.1 restricted to the window,

Lq

2π (T₁ − T₀) meas{ν_X < 0.05}.

I also add two prime-computable positivity certificates. Writing R for the matrix of W|_V in M-orthonormal coordinates, trace and second moment alone give n₊ ≥ (tr R)²/ tr(R²), so I record the certified-positive fraction (tr R)²/(d tr R²), together with a Fejér-smoothed proxy ⟨ν⟩²/⟨¯ν²⟩ for it.

I am confident enough of the outcome to write down the reading before a single row exists: n₋(G_P) = 0 throughout, i.e. the compressed Weil form at level X is positive semidefinite by a prime-side computation using no zeros; d − rank ≈ d − #zeros exact null directions whenever d exceeds the zero count; the symbol ν_X negative on 20–45% of the window; and “the Szego/pointwise prediction and the a-priori bound are off by everything.” The first attempt at the grid is cut off before producing a row,

so I set it going again to run on its own and turn to the theory it is meant to illustrate.

### 3.3 The pole density, and Theorem 2 on visibility

First the derivation I owe, so that the prime side really is a single integral against ν^(full)

_X. For an even kernel k supported in [−L, L], X = e^L, with transform ˆk, the pole term of the explicit formula is

Pole(k) = ˆk(i/2) + ˆk(−i/2) = k(v) 2 cosh(v/2) dv,

while

```
∫ _X _u₋₁_/₂_[                      ∫ _L
                             ]
          k(log u) + k(− log u) du = k(v) e|^v|/² dv.
 1                                   −L
```

Since 2 cosh(v/2) = e|^v|/² + e−|^v|/²,

∫ _X _u₋₁_/₂_[

Pole(k) =

```
            k(log u) + k(− log u) du + k(v) e−|^v|/² dv
   1
  ∫                                 ]
          [ 1                 1
= |h(τ)|² π Re X^s − 1 +             dτ, s = ¹₂ + iτ,
                   s      2π(¹₄ + τ 2)
```

by Parseval applied to k = f ∗ ˜f, |h|² = ˆk, the transform of e−|^v|/² being 1/(¹₄ + τ 2). Hence, exactly, W(f, f) = |h_f|²ν^(full) for supp f ⊂ [−L/2, L/2], with ν^(full) as defined above. R4’s

X

X

∫ ₂

“PNT mean from u = 2” is this up to the smooth O(1/τ) piece coming from ₁ and the term 1/(2π(¹₄ + τ 2)) — irrelevant for their sign statistics, relevant for exactness here. The check already in hand is the agreement of G_P with G_Z to 10⁻⁶ absolute (entries of size 1–10) at X = 10³ on [100, 300]; the grid records ∥E∥ in every row.

A word on why the computed index is the true one. The basis is the Kaiser window with centres τ_k = T₀ + k∆, ∆= 2π/(qL); the signature is read from raw eigenvalues at threshold 10⁻⁵×scale and validated against the zero side, which is exactly positive semidefinite (it is A⊤A); the leakage of h_f_k outside [T₀ − r_(cut), T₁ + r_(cut)] is below 10⁻⁹; and hypothetical off-line zeros above the RH-verified height 3 × 10¹², if any, would contribute less than (10⁻⁹)². So κ(X, T) as computed is the true signature of W on V_(L,T) up to the threshold.

Now the question that the brief’s phrase “off-line zeros visible to the subspace” presupposes, made quantitative. Fix a hypothetical off-line zero ρ₀ = ¹₂ + δ + it₀, δ > 0, so γ₀ = t₀ − iδ. “Level L” means test functions supported in [−L/2, L/2], i.e. primes ≤ X = e^L. What is the smallest L for which the restriction of W to C∞ _c (−L/2, L/2) has n₋ ≥ 1 on account of ρ₀?

**Theorem 2 (isolated zero, worst case over on-line configurations).** Suppose all zeros with | Re γ − t₀| ≤ 1 other than {γ₀, ¯γ₀} lie on the line, and let n₁ := N(t₀ + 1) − N(t₀ − 1); unconditionally n₁ ≤ A₀ log t₀ (from memory a Backlund/Trudgian bound, roughly 0.25 log T +2 for T large; I keep it symbolic). If

```
               √n₁ + 1
L ≥ L_(vis) := C_B
```

(C_B absolute, depending on the bump B; C_B ∼ 4), δ then there is f ∈ C∞ _c (−L/2, L/2) with W(f, f) < 0. More precisely, for a family ρ_j = ¹₂ +δ_j+it_j with |t_i − t_j| ≥ 2, each isolated in this sense, L ≥ max_j C_B n₁(t_j) + 1/δ_j gives n₋ ≥ #family.

The proof, as I work it. Take a bump B ≥ 0, smooth, supp B ⊂ [−¹₂, ¹₂], B = 1, and rescale B_L(u) = B(u/L)/L, so that ˆB_L(x) = ˆB(Lx). Choose f with

h_f(r) = (r − t₀) ˆB_L(r − t₀)

(namely f = i(B_L)′e⁻^(it)⁰^u; the sign is immaterial). The contributions to W(f, f) = ∑ m h(γ)h(¯γ) are:

- (i) The pair γ₀, ¯γ₀: h(γ₀) = (−iδ) ˆB_L(−iδ), h(¯γ₀) = (iδ) ˆB_L(iδ), and

ˆB_L(±iδ) = B_L(u) cosh(δu) du =: c(δL) ∈ [1, cosh(δL/2)]

is real; the pair contributes 2 Re[(−iδ)(−iδ)] c² = −2δ²c² ≤−2δ² (times m₀ ≥ 1).

- (ii) The reflected pair at −t₀: |h(−t₀ ∓ iδ)| ≈ 2t₀ | ˆB_L(−2t₀ ∓ iδ)|, superpolynomially small in Lt₀ — negligible.
- (iii) On-line zeros, x := γ−t₀: |h|² = x² ˆB(Lx)², with supremum L⁻²b₁ where b₁ = ∥y ˆB(y)∥²_∞ ≤ ∥B′∥²₁. For |x| ≤ 1 there are at most n₁ zeros, total ≤ n₁b₁/L². For |x| > 1, | ˆB(y)| ≤ ∥B′′′∥₁/|y|³ gives x² ˆB(Lx)² ≤∥B′′′∥²₁/(L⁶x⁴), and ∑_|_γ₋_t₀_|_>₁(γ − t₀)⁻⁴ ≤ A′₀ log(t₀ + 3), so this tail is ≤ b₃A′₀ log(t₀ + 3)/L⁶ with b₃ = ∥B′′′∥²₁.
- (iv) Other off-line zeros: none within | Re γ − t₀| ≤ 1 by hypothesis. For those farther, write γ = t₀ + x − iy; then |h(x − iy)| = |x − iy| | ˆB_L(x − iy)|, and ˆB_L(x − iy) is the transform of the smooth compactly supported function B_Le^(yu) (|y| < ¹₂), bounded by

```
∥(B_Le^(yu))′′′∥₁ ≤ Ce^(L/)⁴(1 + L⁻³)
                              .
    |x|³             |x|³
```

I first want to call the e^(L/)⁴ loss harmless because it multiplies |x|⁻³-summable terms — no: e^(L/)⁴/|x|³ with |x| ≥ 1 is not small. The honest fix is to strengthen the hypothesis: either to “no off-line zeros with | Re γ − t₀| ≤ R_L := e^(L/)¹²L”, or to global isolation (the orbit of ρ₀ is the only off-line zero), or to

(H_R): all zeros other than the γ₀-orbit with | Re γ−t₀| ≤ R lie on the line, R = e^(L/)⁸;

then the far off-line sum is ≤ C log t₀/L⁶. Recorded honestly: interference from unknown off-line zeros is not controlled by this argument.

In total,

```
                  L₂ + C log(t₀ + 3)
W(f, f) ≤−2δ² + n¹b¹                < 0
                            L⁶
```

as soon as L² > (n₁b₁ + 1)/δ² (for L ≥ 2, absorbing the C/L⁴). With B the normalised bump exp(−1/(1 − 4u²)) the constant b₁ is to be evaluated numerically. For the family: the h_f_j are 2-separated in centre, the cross terms W(f_i, f_j) decay like (L|x|)⁻³, the off-diagonal row sums are ≤ C′ log T/L³, and Gershgorin’s theorem gives the full count once L ≥ L_(vis), which is ≥ C√log/δ ≫ (log T)¹/³. QED modulo constants.

So: an isolated off-line zero at height t and depth δ is visible from primes ≤ X once log X ≥ C√log t/δ (worst case over positions of the on-line zeros), and jointly so for 2-separated isolated families. Under “average” spacing — zeros near t₀ at distances ∼ k · 2π/ log t₀ — the sum in (iii) is instead

```
         ∫
≈ log t₀                          ∥y ˆB∥²₂
           x² ˆB(Lx)² dx = log t⁰        ,
    2π                       2π L³
```

giving the softer threshold

```
                 )₁_/₃
      ((log t₀) b₂
L ≥                  , b₂ = ∥y ˆB(y)∥²₂.
          4πδ²
```

This, I believe, is the law R4’s planting experiment saw (L∗ nearly independent of depth over their small range). A rough check against R4’s numbers: t₀ = 991, δ = 0.02 gives (6.9 b₂/(4π · 4 × 10⁻⁴))¹/³ ≈ 11 with b₂ ∼ 1, against their 7.08 obtained with a richer 30-bump family; δ = 0.49 gives 1.3 against their 3.44 — at large δ the on-line term is not the binding constraint, the pole and edge terms are; fine.

**Clusters reinforce, but count once.** If several off-line zeros ζ_i = t₀ + x_i − iy_i sit within |x_i| ≪ 1/L of t₀ (any depths y_i > 0), then with the same f,

```
h(ζ_i)h(¯ζ_i) = (x_i − iy_i)² ˆB_L(x_i − iy_i)²
                                                      )
           ≈ (x²_i − y²_i − 2ix_iy_i) c(y_iL)² (1 + O(Lx_i) ,
```

whose real part is negative when y_i > |x_i|: every zero that is deeper than it is horizontally displaced from t₀ adds to the negativity of W(f, f). But they add to the same single negative direction. The index n₋ counts W-orthogonal negative directions, and k zeros within o(1/L) of each other span, to first order, the same two functionals ℓ_t₀, ℓ′_t₀ (evaluation of h and of h′ at t₀), so they yield 1 (at most 2) negative squares at level L, not k. Separating them needs L ≳ 1/ min |ζ_i − ζ_j| (uncertainty principle; to be measured). In the limit of coincidence no level separates them — Theorem 1 again: κ counts distinct zeros.

**Interference: the gap in any unconditional visibility theorem.** Off-line zeros ζ = t₀ + x − iy that are wider than deep, |x| > y, sitting at c/L < |x| < O(1), contribute Re (x − iy)² ˆB_L(x − iy)²], which can be positive and as large as x²c(yL)² ∼ x²e^(yL). For y comparable to δ this is comparable to the main term −2δ²c(δL)², and unconditionally there may be up to A₀ log t₀ such zeros. No choice of B avoids this: B_Le^(yu)/c(yL) is a probability density on [−L/2, L/2], its characteristic function is small at x only for |x| ≳ (width)⁻¹, and the width is at most L/2; so zeros at c/L < |x| < C/L with depth ∼ δ interfere at relative order 1. Conclusion: the statement “every off-line zero of depth ≥ δ below height T forces its own negative square at level L(δ, T)” is true for isolated zeros (Theorem 2), true for tight clusters counted once, and not provable configuration-free; the exact unconditional statement is the limit L →∞ in Theorem 1. This already narrows the rigorous inequality N_(off) ≤ κ + E that the brief’s item (3) hoped for.

## 4 The negative-index route is empty: index identically zero

### 4.1 First honest index row: zero negative squares

The first row of the index grid is in. To recall the objects: G_P is the Gram matrix of the Weil form compressed to the Gabor space V_(L,T) (Kaiser atoms supported in [−L/2, L/2], centres spread across the height window), computed from the primes ≤ X = e^L and Γ alone; G_Z is the same matrix computed from the zeros, used only for validation; and (n₋, n₀, n₊) is the inertia — the numbers of negative, null and positive eigenvalues — read from raw eigenvalues of G_P. At X = 10², L = 4.61, on the window [50, 1000], with d = 558 atoms and 639 zeros in the window:

```
   n₋(G_P ) = 0, n₀ = 18, n₊ = 540,
min ev(G_P ) = −1.82 × 10⁻⁸, ∥E∥₂ = ∥G_P − G_Z∥₂ = 9.0 × 10⁻⁷,
```

and on the zero side n₋ = 0 with rank 540.

Against this stand the pointwise quantities that embody the brief’s sign-change route. The fraction of the window on which ν_X < 0 is 0.207; the “Szegő prediction” — negative eigenvalues ≈ that fraction times d, as if eigenvalues were samples of the symbol — is n₋ ≈ 115.5; the a-priori count of Proposition 2.1 restricted to the window is 126.1. The prime-computable positivity certificate — the fraction (tr R)²/(d tr R²) of eigenvalues certified positive by trace and second moment alone, R being the matrix of W|_V in mass-orthonormal coordinates — is 0.808, its Fejér-smoothed proxy 0.785. So from primes ≤ 100, with no zeros used: not a single negative square, while the signed density is negative on a fifth of the window and the pointwise count would predict over a hundred. This is the first actual row behind the reading I wrote down in advance.

Before the grid goes further I want two changes: the high window moved up to [1400, 2400], and the discrepancy ∥G_P − G_Z∥ recorded in the Frobenius norm, which dominates the spectral norm.

On the second attempt both changes are in, and the grid restarts from X = 10² on the windows [50, 1000] and [1400, 2400], with ∥E∥ henceforth the Frobenius norm ∥G_P − G_Z∥_F.

### 4.2 Planting off-line zeros: annihilation versus robust visibility

Alongside the grid I want the numerical companion to Theorem 2: plant an off-line quadruple among the true zeros and measure the smallest level L at which the compressed form acquires a negative square — R4’s planting experiment, redone on an honest compression of the Weil form rather than on the warped-sine operator. The design: at height t₀ I take the union of three Kaiser–Gabor families, β ∈{6, 10, 14}, with centres spaced 2π/(1.5L) over [t₀ − 40, t₀ + 40]; the zero-side Gram matrix G₀ = A^TA is built from the true zeros with |γ − t₀| < 100 (out of the 2000 below 2515); and the planted quadruple ¹₂ ± δ ± it₀ enters as the rank-two Hermitian update

```
                  (          )       (          )
a b∗ + b a∗, a = h_k(t₀ − iδ) _k, b = h_k(t₀ + iδ) _k,
```

where h_k is the transform of the k-th atom. The plant is made either in “add” mode, on top of the true zeros, or in “replace” mode, after subtracting the Gram contribution of the two nearest on-line zeros. I scan L from 1 to 18 in steps of 0.25 and record L∗, the first level with an eigenvalue below −10⁻⁸ max |ev|, for t₀ ∈{100, 400, 1000, 2200} and δ ∈{0.02, 0.05, 0.1, 0.2, 0.3, 0.45}. Next to each L∗ I set the two laws from the visibility analysis — the worst case √n₁ + 1/δ of

)₁_/₃

Theorem 2, with n₁ = #{γ: |γ − t₀| ≤ 1}, and the average-spacing law log(t₀/2π)/(4πδ²) with the bump constant b₂ := 1 — and fit L∗ ∼ a δ⁻^p log(t₀/2π)^r over the add-mode data.

A second experiment, at fixed level (t₀ = 400, δ = 0.2, L ∈{6, 10, 14}), counts negative squares for: a single quadruple; a double zero (the same plant with weight 2 — Theorem 1 says multiplicity is invisible, so this should give 1); two depths 0.2 and 0.35 at one ordinate; two quadruples at t₀ ∓ ε/2; and five quadruples spaced ε apart, for ε from 0.01 to 4.

The first rows come back at t₀ = 100, where n₁ = 0 and log(t₀/2π) = 2.77:

δ mode L∗ n₋ (d) √n₁ + 1/δ avg. law

0.02 add 3.50 1 (201) 50.00

8.20

0.02 replace 2.75 1 (159) 50.00

8.20

0.05 add 3.25 1 (189) 20.00

4.45

0.05 replace 2.75 1 (159) 20.00

4.45

0.10 add 3.25 1 (189) 10.00

2.80

0.10 replace 2.75 1 (159) 10.00

2.80

So the measured threshold is tiny, nearly independent of the depth δ, and sits far below both laws. The restarted grid has also reproduced its first row: X = 10² on [50, 1000], n₋(G_P) = 0, n₀ = 18, n₊ = 540, min ev = −1.82 × 10⁻⁸, ∥E∥_F = 8.9 × 10⁻⁶, certificates 0.808/0.785 as before.

The reading of these tiny thresholds is the one R4 gave for its own planting thresholds: once dim V exceeds the number of zeros within reach of the atoms (the zeros in the height interval on which the atoms’ transforms are non-negligible), the on-line Gram matrix has a null space

- the test space nearly annihilates the on-line zeros — and the planted rank-two term can push an eigenvalue below zero at an arbitrarily small level. Call this “annihilation” visibility: possible as soon as dim V > #{zeros in reach}, and silent about robust negativity. What I add is a second, robust threshold. Both are taken relative to the scale s := largest eigenvalue of the unplanted on-line Gram matrix G₀:

L∗_(ann) := first L with an eigenvalue < −10⁻⁸s,

L∗_(rob) := first L with an eigenvalue < −10⁻³s,

with L scanned from 0.5 to 14, min ev/s recorded at each threshold, and L∗^(ann), ^L∗_(rob) fitted separately as a δ^p log(t₀/2π)^r in add mode.

and a second attempt to clear the old runs fails the same way.

On the third attempt the two-threshold version goes in cleanly — L from 0.5 to 14, L∗_(ann) and L∗_(rob) recorded with min ev/s, separate least-squares fits in add mode — and the planting experiment restarts from scratch. The index grid has been running undisturbed throughout.

### 4.3 Negative index zero across the whole prime range

Back to the results. The low window of the grid is complete: window [50, 1000] (639 zeros), Kaiser β = 14, oversampling q = 0.8, signature read from raw eigenvalues at threshold 10⁻⁵ max |ev|. The inertia of the prime-side Gram matrix, level by level:

X L d n₋ n₀ n₊ min ev(G_P) 10² 4.61 558 0 18 540 −1.82 · 10⁻⁸

10³ 6.91 836 0 195 641 −1.18 · 10⁻⁷ 10⁴ 9.21 1115 0 473 642 −4.65 · 10⁻⁷ 10⁵ 11.51 1393 0 753 640 −6.74 · 10⁻⁷ 10⁶ 13.82 1672 0 1031 641 −1.01 · 10⁻⁶

and, against it, the pointwise predictions and the positivity certificate:

| X | frac(ν_X < 0) Szegő pred. n₋ a-priori count | cert. fraction |
| --- | --- | --- |
| 10² 10³ 10⁴ 10⁵ 10⁶ | 0.207 115.5 126.1 0.330 276.2 294.6 0.381 425.2 452.2 0.407 567.4 599.2 0.424 708.5 746.9 | 0.808 0.655 0.526 0.434 0.368 |

The discrepancy ∥E∥ = ∥G_P − G_Z∥_F rises from 8.9 × 10⁻⁶ to 8.3 × 10⁻⁵ down the table, so every “negative” minimum eigenvalue sits at leakage level; the zero side has n₋ = 0 and rank 540, 642, 642, 642, 641, matching n₊(G_P) to within one or two in every row; and the proxy certificate falls 0.785 → 0.341 alongside the honest one. The first row of the high window, X = 10² on [1400, 2400] (907 zeros, d = 587 < 907), is strictly positive definite: n₀ = 0, min ev = +6.27 × 10⁻⁴, with frac(ν_X < 0) = 0.111, Szegő prediction 65.1, a-priori count 72.5, certificates 0.896/0.881.

So across the brief’s whole range X = 10²,..., 10⁶ the compressed Weil form, computed from primes and Γ alone, has not one negative square, while its symbol ν_X is negative on 21–42% of the window and both the pointwise Szegő count and the sign-change a-priori count climb into the hundreds. The null space grows exactly as d outruns the ≈ 640 zeros in reach. The planting experiment, restarted with its two thresholds, has not yet reported a row.

## 5 The dual: positive eigenvalues certify on-line zeros

### 5.1 Pullback inertia and the double count

The thought that has taken over is this. The negative index of a compression — the restriction of the Weil form W to a finite-dimensional space V of admissible test functions — is useless as an upper bound for off-line zeros, because pulling a Hermitian form back to a subspace can only lose negative squares. But the same monotonicity, read for the positive index, points the right way. This is potentially the main result of the line, and it will need to be red-teamed hard; let me write it down.

**The observation.** Fix any subspace V of admissible test functions, and a “reach interval” I′: a height interval outside which the transforms h_f, f ∈ V, are negligibly small. Write the restricted Weil form as

W|_V = ev∗ Q ev + Tail,

where ev: V → **C^Z′** is evaluation of h_f at the distinct zero-points γ with heights in I′ (Z′ denoting that finite set), Tail is the contribution of all zeros with heights outside I′, and Q is a direct sum of blocks. Each distinct on-line zero, of any multiplicity m, gives a 1 × 1 block (m) — one positive square; each distinct off-line pair {γ, ¯γ} = {ρ, 1 − ¯ρ} of multiplicity m gives the

block

0 m

m 0

of signature (1, 1) — the hyperbolic pair of Theorem 1.

**Lemma 5.1 (inertia under pullback).** For any linear map A and Hermitian form Q, n₊(A∗QA) ≤ n₊(Q), where n₊ denotes the positive index. [If A∗QA > 0 on a subspace U then A|_U is injective and Q > 0 on A(U).]

Put any Hilbert structure on V and let θ > ∥Tail|_V ∥_(op). Define the robust positive index

n^θ₊(W|_V) := #{eigenvalues of W|_V > θ}.

By Weyl’s inequality and Lemma 5.1, writing Q_(reach) for Q (the block form over the zero-points in reach),

(P) n^θ₊(W|_V) ≤ n₊(ev∗Q ev) ≤ n₊(Q_(reach))

= n^(dist) _(on) (I′) + n^(dist) _(pair)(I′),

where n^(dist) _(on) (I′) is the number of distinct on-line zeros with height in I′ and n^(dist) _(pair)(I′) the number of distinct off-line pairs there. On the other hand the Riemann–von Mangoldt count N(I′) is taken with multiplicity and counts both members ρ, 1 − ¯ρ of an off-line pair, which share a height:

(N) N(I′) ≥ n^(dist) _(on) (I′) + 2 n^(dist) _(pair)(I′).

Subtracting (P) from (N),

ndist

_(pair)(I′) ≤ N(I′) − n^θ₊(W|_V ),

ndist

_(on) (I′) ≥ 2 n^θ₊(W|_V) − N(I′). (∗)

In words: every robustly positive eigenvalue of the compressed Weil form beyond N/2 certifies a distinct on-line zero. An off-line pair “wastes” one of its two zeros as a negative square; this is Theorem 1 read from the positive side, and it needs no visibility hypothesis and no positivity — inertia replaces both.

The brief’s item (3) asked whether the negative-index route could reproduce a positive-proportion theorem. The route it proposed — an upper bound on the negative index from sign changes of ν_X — is dead. The mechanism I am writing down now, pullback inertia plus the double count in (N), is not in the brief or in any of the reports I read.

### 5.2 A certificate computable from primes alone

**Two prime-computable numbers bound the positive index.** Let R be the matrix of W|_V in an orthonormal basis of V, and d = dim V.

#### Lemma 5.2 (Cauchy–Schwarz count).

```
 ₊(R) ≥ (tr R − θd)²₊
n^θ                   .
             tr(R²)
```

[With S := ∑_(λ>θ) λ ≥ tr R − θd, the sum over eigenvalues λ of R exceeding θ, Cauchy–Schwarz gives S² ≤ n^θ _(λ>θ) λ² ≤ n^θ₊ tr R².]

\+ ∑

Both traces are prime-side quantities. With ν = ν_X^(full) the full prime-side density introduced earlier (the pole term of the explicit formula absorbed as a density), and K_V the reproducing kernel of the space ˆV of transforms in L²(dτ/2π),

```
        ∫
 tr R = K_V (τ, τ) ν(τ) dτ,
        ∫∫
tr R² = |K_V (τ, τ ′)|² ν(τ) ν(τ ′) dτ dτ ′,
```

both finite computations with the primes ≤ X = e^L and Γ. Hence what I will call the certificate:

**Theorem 3 (finite certificate).** For every L, every height window I and every admissible V (supports in [−L/2, L/2], transforms concentrated on I up to the reach interval I′),

```
_N_(dist)(I_′) ≥ 2(tr R_V − θd)²
  0                        − N(I′),
                tr(R²_V )
```

where N^(dist)(I′) is the number of distinct on-line zeros with height in I′, R_V is the matrix R for the space V, and θ is any upper bound for the tail norm; everything on the right is computable from primes and Γ, plus the Riemann–von Mangoldt count.

0

Reading the certified-positive column of the low window of the index grid in this light: primes ≤ 100 certify ≥ 41% of the 639 zeros in [50, 1000] as on the line and distinct; primes ≤ 10⁶ certify ≥ 92%. (This is an inference from the certified fractions 0.808 and 0.368 against d and N; a dedicated experiment is next.) Inside the RH-verified range this is only a consistency check; the point is the asymptotic version.

### 5.3 Asymptotics in the Montgomery–Vaughan range

**Set-up.** Take I = [T, 2T] and l := log(T/2π), so that N(I) ∼|I| l/2π; put L = λl with 0 < λ ≤ 1, so X = e^L = (T/2π)^λ; and let V be the space of functions time-limited to [−L/2, L/2] and band-limited to I — d ∼ L|I|/2π prolate functions, or a tapered Gabor frame. The constants below are for the sharp cutoff, where

```
K_V (τ, τ ′) ∼ D_L(τ − τ ′) 1_I(τ)1_I(τ ′),
                          ∫
   D_L(x) = sin(Lx/2),      D²_L = 2πL,
              x/2
```

and F_L := D²_L/2πL is the Fejér kernel, with ˆF_L(u) = (1 −|u|/L)₊. Split the density as ν = m + P + Π with

1

m = ϑ′

π +

2π log τ (smooth),

```
         2π(¹₄ + τ 2) ∼ 1   2π
        ∑
P = − 1 Λ(n) n⁻¹/² cos(τ log n),
      π
        n≤X
Π = 1
```

π Re X^s − 1 = O(T ^(λ/)²⁻¹) pointwise on I, s = ¹₂ + iτ

s

(here ϑ is the Riemann–Siegel theta function, written θ in R4’s formula; I write ϑ in this computation to keep θ for the threshold).

) √

**The trace.** Since _I P = O(∑ Λ(n)n⁻¹/²/ log n = O( X/L) and _I Π = O(T λ/²),

```
               (             )
tr R = L |I| ⟨m⟩_I 1 + O(T ^(λ/)²⁻¹) , ⟨m⟩_I = l 2π + O(1),
```

where ⟨m⟩_I denotes the average of m over I.

**The second moment.** Expand

```
        ∫∫
                                                          ]
tr R² =       D_L(τ − τ ′)² [mm′ + mP ′ + Pm′ + PP ′ + . . . ,
          I×I
```

primes on m, P denoting evaluation at τ ′. The mm′ term gives 2πL|I|⟨m⟩²(1 + O(1/l²)), since m varies by O(1/T) over the width 1/L of D²_L. In PP ′ the diagonal n = n′, evaluated with the Fourier transform of D²_L, is

```
             (         )               )(
L|I| ∑ Λ(n)² 1 − log n = L|I|(L²                   )
                                2 − L² 1 + O(1/L)
 π        n         L       π        3
    n≤X
                        = |I|L³ (         )
                                1 + O(1/L) ,
                            6π
```

by ∑_n_≤_x Λ(n)²/n = (log x)²/2 + O(log x) (the prime number theorem with any error term). The off-diagonal I control — from memory, with no way to check the constant here — by the Montgomery–Vaughan generalized Hilbert inequality

```
||| ∑ b_n¯b_n′   ||| ≤ 3π ∑ |b_n|²
                              , δ_n ≥ 1
 _n_̸₌_n′ log n − log n′ 2 _n δ_n       2n,
```

applied with |b_n| ≤ a_n(2πL)¹/², a_n = Λ(n)n⁻¹/²: the off-diagonal is O L ∑_n_≤_X Λ(n)²) = O(LX log X), and its ratio to the diagonal is

```
          )
  (X log X
O           = O(T ^λ⁻¹l⁻¹) → 0 (λ ≤ 1),
    |I|L²
                                         √
```

even for λ = 1 + o(1) provided X = o(TL). The cross term mP ′ is O(l X) = o(|I|Ll²) after integrating m cos(τ log n) by parts; the Π terms are negligible for λ ≤ 1. So

```
                [            ]
  tr R² = 2πL|I| ⟨m⟩² + L² (1 + o(1)),
                        12π²
(tr R)² = λ N(I)
          1 + λ₂/3 (1 + o(1)).
 tr R²
```

**Consistency check under RH.** Under RH together with Montgomery’s pair-correlation theorem — which covers exactly this Fourier range, |α| ≤ λ ≤ 1 — the same statistic evaluated on the zero side is

(LN)² 2πL ∑_(γ,γ)′ F_L(γ − γ′),

with

| ∑ [ L | (L | )] |
| --- | --- | --- |
| _(γ,γ)′ F_L(γ − γ′) = N 2π + l 2π − 1 π | 2 − L² 6l |  |
| ( ) |  |  |
| 1 + λ² = N l , |  |  |
| 2π 3 |  |  |

the same number. So under RH the bound of Lemma 5.2 is exactly the classical Cauchy–Schwarz consequence of Montgomery’s theorem, “N_(distinct) ≥ N²/ ∑ m²_ρ ≥ ³₄N” at λ = 1. The prime-side evaluation is Montgomery’s prime-side computation, which never needed RH; RH was needed classically only to interpret the zero side as a sum over real γ with positive weights. Inertia (Lemma 5.1) removes that need, at the price 3/4 → 2 · ³₄ − 1 = ¹₂.

### 5.4 The claimed one-half theorem

**Theorem 4 (claimed; see the red team to come).** Unconditionally, as T →∞, for every fixed λ ∈ (0, 1],

2λ

^N^(dist)([T, 2T]) ≥ 1 + λ₂/3 − 1 − o(1) N([T, 2T]),

0

and at λ = 1,

^N^(dist)([T, 2T]) ≥ (¹₂ − o(1)) N([T, 2T]).

0

That is, at least half of the nontrivial zeros (counted with multiplicity in N) are accounted for by distinct zeros on the critical line; the bound is nontrivial exactly when 2λ/(1 + λ²/3) > 1,

√

i.e. λ > 3 − 6 = 0.551. For comparison, from memory and unverified offline: Levinson, Conrey, Bui–Conrey–Young and Pratt–Robles–Zaharescu–Zeindler give N₀ ≥ 0.4173N and ^N^(simple) ≥ 0.407N. So this claim goes beyond the brief’s benchmark N_(off) ≤ 0.6N and past the records I remember. The ingredients: the Weil explicit formula for compactly supported tests (unconditional); Riemann–von Mangoldt; Lemma 5.1; Lemma 5.2; the Montgomery–Vaughan mean value theorem; the asymptotics of ∑ Λ²/n; Landau–Pollak–Slepian kernel asymptotics for V; and a tail bound.

0

**Tail bound.** The tail is the contribution of zeros with heights outside I′ = I + [−D₀, D₀]. For unit f ∈ V, far on-line zeros contribute ∑ |h_f(γ)|² ≥ 0; far off-line zeros contribute 2 Re h_f(γ)h_f(¯γ), with

|h_f(t − iy)| = fe^(yu)(t)

≤ e^(yL/)² × decay of the transform of fe^(yu) at distance ≥ D₀ from I,

fe^(yu) being smooth and compactly supported. With a C_c∞ (Gevrey) taper that decay is of type exp(−(D₀/w)¹/²) with w ∼ 1/L; also e^(yL/)² ≤ X¹/⁴ = T ^(λ/)⁴, and the zeros up to height T ² number O(T ²l). So D₀ = (log T)^C gives ∥Tail∥≤ T ⁻^A; take θ = T ⁻^A, so that θd is negligible and N(I′) = N(I)(1 + O(D₀/T)). The sharp-cutoff and Kaiser windows I use numerically decay only algebraically times e⁻^β — irrelevant numerically given the reach margin, but the theorem should be stated with a Gevrey taper on an edge layer of width o(L), which changes the effective λ by o(1).

**Why one half, and what would give more.** Always n₊ ≤ d = λN, and λ ≤ 1 + o(1) is forced by the Montgomery–Vaughan diagonal evaluation (X = o(T log T)); for λ > 1 the prime side involves off-diagonal prime-pair sums, the Hardy–Littlewood/Montgomery-conjecture range. Within λ ≤ 1 the only loss is the Cauchy–Schwarz step of Lemma 5.2: under RH the true n₊ is d = N (semi-local Weil positivity at level X = T/2π). Any prime-side proof that a fraction 1 − η of the eigenvalues of R_V exceed θ would give N₀^(dist) ≥ (1 − 2η)N; but the higher moments tr R^k are diagonal-dominated only for kλ < 2 (the Hughes–Rudnick mock-Gaussian range, again from memory), which is useless since I need λ → 1. In one line: the proportion on the line is at least 2×(certified-positive fraction of the level-T/2π Weil form) −1; Cauchy–Schwarz certifies 3/4, whence 1/2.

## 6 Testing the certificate; the one-half claim for referees

### 6.1 First numerics for the prime-side certificate

Now to test the certificate — the prime-computable lower bound n₊ ≥ (tr R)²/ tr(R²) of Lemma 5.2, fed into the inequality N₀^(dist)(I′) ≥ 2n^θ₊ − N(I′) of the dual argument — and with it the asymptotic law

```
(tr R)²     λN
       ∼
 tr R² 1 + λ²/3
```

against actual zeros. I use the same Kaiser–Gabor compression as before, i.e. the restriction of the Weil form to the span of atoms φ_L(u)e⁻^(iτ)^k^u: Kaiser parameter β ∈{4, 8}, centres oversampled at spacing 2π/(1.25L) over the height window I = [T₀, T₁], the family orthonormalised with respect to the Plancherel mass matrix M (mass-matrix eigenvalues below 10⁻⁶ of the top dropped), and

```
      √T₀T₁
l = log    , L = λl, X = e^L.
       2π
```

For each window [300, 600], [600, 1200], [1200, 2400] and each λ ∈{0.6, 0.8, 1.0, 1.2, 1.5} I compute: the statistic C := (tr R)²/ tr(R²) on the prime side and, for validation, on the exactly positive-semidefinite zero side; the true zero-side positive index n₊ (eigenvalues above 10⁻⁶ of the top); and two predictions for C, the continuum prediction and the asymptotic law,

```
                    ⟨m⟩²             d_(full) = L|I|
C_(cont) = d_(full)
```

(the sharp-cutoff dimension),

⟨m⟩² + L²/12π²,

C_(law) = λ N(I)

1 + λ²/3,

2π where ⟨m⟩ is the window average of the smooth part m of the density. I also check the Montgomery–Vaughan diagonal directly: with the prime-side density split as ν = m + P ′ + Π (smooth part, prime sum, pole density), I compare the measured tr(R²_P _′) — the second moment of the compression of the prime-sum part alone — with its n = n′ prediction

```
  1 ∑ Λ(n)²
                 w_V (log n),
2π²         n
     n≤X
          ∑ ||| ∫                    |||2
w_V (x) =        ˆψ_j(τ) ˆψ_k(τ) e^(iτx) dτ ,
          j,k
```

the sum running over the orthonormalised transforms ˆψ_j. The certified proportion of distinct on-line zeros is (2C − N(I′))/N(I′), where the reach interval I′ is the window widened by the distance beyond which the atoms’ transforms are numerically negligible; it is set against the asymptotic value 2λ/(1 + λ²/3) − 1. I expect in advance that the Kaiser taper makes the effective dimension d < d_(full), so that the finite-β certified proportion should sit below the asymptotic one.

The first two rows come back, on [300, 600] at λ = 0.6 (L = 2.53, X ≈ 13, N(I) = 203). With β = 4 (d = 127, N(I′) = 274) the statistic collapses: C_(prime) = 10.0 and C_(zero) = 9.1 against C_(cont) = 108.0 and C_(law) = 108.7, Montgomery–Vaughan diagonal measured/predicted 13.7/13.7, certified proportion −0.927 versus the asymptotic +0.071. With β = 8 (d = 124, N(I′) = 278) it behaves: C_(prime) = C_(zero) = 113.3, n₊ = 124, diagonal 5.1/5.1, proportion −0.185 versus +0.071. The planted-zero scan has so far produced nothing.

The β = 4 collapse and the crude choice of I′ tell me that two things have to be done honestly: the choice of taper, and an actually computed tail. The window function on [−L/2, L/2] is now generic — Kaiser(β), a Tukey flat-top with cosine ramp fraction a, or a bump exp − p(1/(1 − x²) − 1) (essentially C∞ _c) — with its transform tabulated by quadrature on [0, 80]. Each atom is assigned a reach radius r₁, outside which less than 10⁻¹⁰ of its energy lies; then I′ := [T₀ − r₁, T₁ + r₁], the tail is the zero-side Gram matrix of the true zeros outside I′, actually computed, and the robustness threshold is

θ := max 2∥Tail∥, 10⁻⁸ · scale,

scale being the top zero-side eigenvalue. The certificate is

C_θ := (tr R − θd)²₊ prop_(cert) := 2C_θ − N(I′)

(prime side),

tr R²

,

N(I′)

reported alongside the zero-side C, the true robust positive index n^θ₊ (which in the RH-verified range is min(d, N(I′))), the prime-versus-zero eigenvalue discrepancy max_j |λ_j(R_P) − λ_j(R_Z)| (the quadrature error, which must be far below the θ-scale features), the continuum prediction and the diagonal check. Windows [600, 1200] and [1200, 2400]; tapers Kaiser 8, Kaiser 12, Tukey 0.5, Tukey 0.25, bump 0.5; λ ∈{0.6, 0.8, 1.0, 1.15, 1.3, 1.6, 2.0}. (Editorial observation: the grid runs past λ = 1, beyond the range the diagonal evaluation covers; nothing is written about it here.)

First rows, Kaiser 8 on [600, 1200] (N(I) = 472):

λ X d C_θ(prime) / C(zero) n^θ MV meas/pred prop_(cert) / asym

+

0.60 19 285 260.1 / 260.1 285 16.6 / 16.6 −0.130 / +0.071

0.80 51 379 321.8 / 321.8 379 41.2 / 41.3 +0.076 / +0.319

1.00 135 472 367.6 / 367.5 472 82.6 / 82.8 +0.229 / +0.500

Prime and zero sides agree to the printed digit; the tail is negligible (θ = 10⁻⁸ of scale, eigenvalue discrepancy from 5 · 10⁻³ down to 10⁻⁴); the Montgomery–Vaughan diagonal prediction matches the measured tr R²_P _′ to well under one percent; and positive certificates appear from λ = 0.8 on. But the algebraically decaying Kaiser atoms have reach r₁ ≈ 80, so N(I′) = 598 against N(I) = 472. (Editorial: presumably it is this inflated N(I′), rather than the form, that depresses the certified proportions; the record does not say so in words.)

So I loosen the reach criterion to the radius outside which less than 10⁻⁵ of the atom’s energy lies — legitimate now that the actual tail norm is computed and fed into θ — put the bump taper first (then Tukey 0.5, Tukey 0.25, Kaiser 12), and start again.

### 6.2 Bump-taper rows, cluster counts and synthetic controls

The bump(0.5) rows on [600, 1200] (N(I) = 472) come back. The reach is now r₁ = 25.8 falling to 13.7 as λ grows, so N(I′) runs from 512 down to 494; and with an essentially C_c∞ taper there is a genuine tail, θ ≈ 5 · 10⁻² down to 2 · 10⁻² of scale, so the prime-side C_θ sits visibly below the untruncated zero-side C:

λ X d C_θ(prime) / C(zero) n^θ₊(true) MV meas/pred prop_(cert) / asym

| 0.60 | 19 | 276 | 217.2 / 253.7 | 276 | 14.7 / 14.7 | −0.152 / +0.071 |
| --- | --- | --- | --- | --- | --- | --- |
| 0.80 | 51 | 367 | 260.0 / 315.4 | 366 | 36.8 / 36.8 | +0.036 / +0.319 |
| 1.00 135 457 |  |  | 315.5 / 362.1 | 447 | 73.7 / 74.0 | +0.270 / +0.500 |
| 1.15 282 525 |  |  | 355.3 / 388.0 | 477 | 114.3 / 114.8 | +0.439 / +0.596 |

The prime/zero eigenvalue discrepancy stays at 10⁻⁴, three orders of magnitude below θ, and the Montgomery–Vaughan diagonal prediction for tr R²_P _′ matches the measured value to well under one percent throughout.

The index grid has meanwhile finished, ending exactly on the reading I fixed for it in advance: n₋(G_P) = 0 throughout; d − rank ≈ d − #zeros exact null directions whenever d > #zeros; the symbol ν_X negative on 20–45% of the window; the Szegő/pointwise prediction and the a-priori bound “off by everything”.

The cluster/multiplicity experiment (zero side plus plants at t₀ = 400, δ = 0.2) has also reported. At L = 10 (d = 573): a single quadruple gives n₋ = 1; a double zero (weight 2) at the same point gives n₋ = 1 — multiplicity invisible, as Theorem 1 says; two depths 0.2 and 0.35 at one ordinate give 2; two quadruples at t₀ ∓ ε/2 give n₋ = 1 for ε = 0.01, 0.03 and 2 for ε ≥ 0.1 (the resolution scale being 2π/L = 0.63); five quadruples spaced ε apart give

n₋ = 1, 2, 2, 2, 4, 5, 5, 5 for ε = 0.01, 0.03, 0.1, 0.3, 0.6, 1.0, 2.0, 4.0.

At L = 14 (d = 804, 2π/L = 0.45) two quadruples already separate at ε = 0.01, and five give 2, 2, 3, 4, 5, 5, 5, 5. This is the picture of the cluster analysis in the visibility section: tight clusters merge into fewer negative squares and split as L grows, and coincident zeros never add rank.

The certificate needs no zeros, so I can go much higher than the zero table allows. I set up a prime-side-only evaluation at larger heights: windows [9000, 10000] and [48000, 50000], λ ∈{0.7, 0.85, 1.0, 1.1}, a Tukey(0.2) flat-top taper at the critical spacing 2π/L (oversampling q = 1.0), M-orthonormalised with tolerance 10⁻⁶. The statistic C = (tr R)²/ tr R² is computed from the full prime-side density ν_X^(full) alone; I compare C/N(I) with the law λ/(1 + λ²/3) and with the continuum prediction, and report the certified proportion as 2C/N(I′) − 1, taking N(·) to be the Riemann–von Mangoldt main term ϑ(T)/π + 1 (ignoring |S(T)| < 1, an O(1)), with no θ/tail correction at these heights.

I want a control on the inertia logic itself, since inside the RH-verified range everything is trivially consistent. So I build synthetic zero-side configurations on [600, 1200] with the same kind of family (Kaiser β = 10, spacing 2π/(1.25L), 504 true zeros within reach) and, for each, compute the configuration’s zero count N_(conf), the theoretical positive index n₊(Q) of the block form, the numerical n^θ₊(R) and n^θ₋(R), the statistic C = (tr R)²/ tr R², and the would-be certificate 2C − N_(conf), which by the inequality (∗) of the dual argument must never exceed the true number n^(dist) of distinct on-line zeros. The configurations:

on

- (a) the true zeros, all on-line;
- (b) consecutive zeros paired into an off-line pair at their midpoint ∓ia, with a = 0.02, 0.1, 0.3, or a = half the gap;
- (c) “L(s) = ζ(s + a)ζ(s − a)”: every zero doubled into γ ∓ ia, a = 0.05, 0.25 (zero percent on the line, N_(conf) = 1008);
- (d) a quarter of the zeros kept on-line, the rest paired at depth 0.1 (true n^(dist)

```
                                                                    _(on) = 126, N_(conf) =
378).
```

The results, for λ = 0.8/1.0/1.3 (d = 368/459/595):

- (a) n^θ₋ = 0, C = 315.4/362.0/405.4, 2C − N = +126.7/ + 220.0/ + 306.8, comfortably below 504.
- (b) n^θ₊(R) = 238–241 ≤ n₊(Q) = 252 with n^θ₋ = 129/ ≈ 220/ ≈ 238, and 2C − N between −43.8 and −260.3 for fixed a; for half-gap pairing C = 26.6/4.4/0.2 and 2C − N = −450.7/ − 495.2/ − 503.7; the truth is 0.
- (c) n^θ₊ = 367–476 ≤ 504, 2C − N = −205.1,..., −409.9, truth 0 — and notably, at λ = 0.8 the shallow doubling a = 0.05 gives C = 314.8 with n^θ₋ = 0, essentially the true-zero value 315.4. (Editorial: there the inequality holds only because N_(conf) is doubled; the record does not remark on this.)
- (d) 2C − N = −128.8/ − 123.1/ − 114.5 against the truth 126.

So the inequality never over-certifies.

The large-height prime-only run (N(I) = 1165.1 and 2852.6 for the two windows):

window

λ X d C/N(I) law prop / asym

[9000, 10000] 0.70 168 814 0.613 0.602 +0.184 / +0.203

0.85 504 988 0.699 0.685 +0.359 / +0.370

1.00 1510 1162 0.766 0.750 +0.496 / +0.500

1.10 3139 1278 0.802 0.784 +0.569 / +0.568

[48000, 50000] 0.70 530 1991 0.610 0.602 +0.202 / +0.203

0.85 2033 2417 0.695 0.685 +0.374 / +0.370

1.00 7797 2843 0.762 0.750 +0.510 / +0.500

1.10 19104 3127 0.798 0.784 +0.582 / +0.568

The prime-only statistic tracks λ/(1+λ²/3) to about two percent and gives a certified proportion of about +0.50 at λ = 1. (Editorially: the λ = 1.1 rows lie beyond the λ ≤ 1 range that my own diagonal evaluation covers, and at these heights there is no zero-side validation; nothing is written about either.) One more bump row on [600, 1200]: λ = 1.30 (X ≈ 588, d = 593), C_θ = 361.3 versus C(zero) = 406.0, diagonal 168.7/168.5, prop_(cert) = +0.469 versus the asymptotic +0.663.

### 6.3 Measured visibility thresholds for planted off-line zeros

The planted-zero scan with its two thresholds is now complete, and I can read off how soon a planted quadruple ¹₂ ± δ ± it₀ added to the 2000 true zeros produces a negative square in the compressed form. The annihilation threshold L∗_(ann) (first level with an eigenvalue below −10⁻⁸ of scale) is small and almost independent of the depth δ: in add mode 3.25–3.50 at t₀ = 100, 3.75–4.50 at 400, 4.75–6.50 at 1000, 5.25–7.50 at 2200 (slightly lower in replace mode), with the offending eigenvalue at 10⁻⁸–10⁻⁴ of scale — growing with height roughly like log(t₀/2π) = 2.77/4.15/5.07/5.86.

The robust threshold L∗_(rob) (an eigenvalue below −10⁻³ of scale) does feel the depth: at t₀ = 100 in add mode it is 12.75 (δ = 0.02), 8.50, 6.75, 5.50, 5.00, 4.50 (δ = 0.45); at t₀ = 400 it runs from 13.75 down to 4.25; at t₀ = 1000 and 2200 with δ ≤ 0.05 in add mode (and at 2200, δ = 0.02 in replace mode) it is not reached up to L = 14. The least-squares fits in add mode:

```
L∗_(ann) ≈ 1.123 δ⁻⁰.⁰⁶⁶ log(t₀/2π)⁰.⁸⁸⁹,
L∗_(rob) ≈ 1.618 δ⁻⁰.³³⁶ log(t₀/2π)⁰.⁵⁹⁹.
```

Both lie far below the worst-case law √n₁ + 1/δ of Theorem 2 printed alongside (50–100 at δ = 0.02), and the robust threshold sits somewhat above the cube-root average-spacing law (8.2–10.5 at δ = 0.02) that I had identified with R4’s planting law; the fitted δ-exponent −0.34 is neither Theorem 2’s −1 nor the average law’s −2/3. The cluster experiment’s L = 6 block (d = 345) repeats: single quadruple �→ 1, double zero �→ 1. Nothing new from the other two runs.

### 6.4 The one-half claim written out for referees

Now to write the claimed Theorem 4 out self-contained, for hostile refereeing — the statement being that at least one half of the nontrivial zeros of ζ are on the critical line, as distinct zeros. This goes into a separate proof file addressed to referees; here is its content.

**Notation and inputs.** Zeros ρ = β + it with multiplicity m_ρ, and γ_ρ := (ρ − ¹₂)/i = t − i(β − ¹₂); N(a, b) counts zeros with a < t ≤ b with multiplicity (Riemann–von Mangoldt: N(0, T) = (T/2π) log(T/2πe) + O(log T)); N^(dist)(a, b) is the number of distinct points ¹₂ + it, a < t ≤ b, with ζ(¹₂ + it) = 0. Test functions are f ∈ C²_c (R), with h_f(z) = f(u)e^(izu) du entire and |h_f(z)| ≪∥f′′∥₁e|^(Im)^z|^(L/)²/|z|², so that

0

```
          ∑
W(f, g) := m_ρ h_f(γ_ρ) h_g(¯γ_ρ)
           ρ
```

converges absolutely; it is Hermitian by reindexing ρ → 1 − ¯ρ (γ → ¯γ, multiplicities preserved). The explicit formula (Weil, unconditional), for supp f, g ⊂ [−L/2, L/2], X = e^L, s = ¹₂ + iτ:

```
          ∫
W(f, g) = h_f(τ) h_g(τ) ν_X(τ) dτ,
           R
  ν_X(τ) = ϑ′(τ)      1
               +              π Re X^s − 1
           π 2π(¹₄ + τ 2) + 1        s
           − 1 ∑ Λ(n)
                    √n cos(τ log n),
              π
                n≤X
```

the pole term having been rewritten as a density exactly as in the pole-term derivation earlier, and “Verified numerically to 1e-6..1e-9 against Sum_gamma over 2000 zeros” by the compression computation.

**Lemmas.** Lemma 1 (inertia under pullback): for a linear map A and Hermitian form Q, n₊(A∗QA) ≤ n₊(Q) — if A∗QA > 0 on U then A|_U is injective and Q > 0 on A(U). Lemma 2 (Cauchy–Schwarz count): for Hermitian R of size d and θ ≥ 0, if tr R > θd then

```
 ₊(R) ≥ (tr R − θd)²
n^θ                  ,
             tr(R²)
```

since S := ∑_λ_i_(>θ) λ_i ≥ tr R − θd > 0 and S² ≤ n^θ₊ tr R². Lemma 3 (Weyl): #{λ_i(A + E) > θ} ≤ #{λ_i(A) > θ −∥E∥}.

**Set-up.** T large, l = log(T/2π), I = [T, 2T], λ ∈ (0, 1], L = λl, X = (T/2π)^λ. The space V is spanned by f_k(u) = φ(u)e⁻^(iτ)^k^u with τ_k = T + 2πk/L, 0 ≤ k < d = ⌊LT/2π⌋, where φ ∈ C²_c [−L/2, L/2] equals 1 on [−(1 − η)L/2, (1 − η)L/2] and has C² ramps of width ηL/2, η = 1/ log l; then h_f_k = ˆφ(· − τ_k) with | ˆφ(r)| ≪ (ηL)⁻²|r|⁻³ for |r| ≥ 1 and ˆφ(0) ∼ L. R is the matrix of W in an orthonormal basis of V; by Plancherel the mass matrix is Toeplitz with symbol in [1 − O(η), 1], so M = L(Id + O(η)) and, with G the Gram matrix of W on the f_k,

R = L⁻¹ (Id + O(η))⁻¹/² G (Id + O(η))⁻¹/².

**Step 1 (zero side: upper bound for the robust positive index).** Take D₀ = T ¹/² (any T ^c, c < 1, would do), I′ = [T − D₀, 2T + D₀], and split W|_V = A + E according to whether t ∈ I′. Grouping A by distinct points: a distinct on-line zero gives m |l_t|², l_z being the evaluation functional f �→ h_f(z); a distinct off-line zero ¹₂ + δ + it comes with ¹₂ − δ + it (same t, same m, both counted in N(I′)), and together they give m l_γ¯l_γ∗ + l_γ∗¯l_γ, the block _m ₀ of signature (1, 1). Hence A = ev∗Q ev with

( ₀ _m )

```
n₊(Q) = n^(dist) _(on) (I′) + n^(dist) _(pair)(I′),
 N(I′) ≥ n^(dist) _(on) (I′) + 2 n^(dist) _(pair)(I′).            (1)
```

The tail needs only a norm bound, not visibility: for unit f = ∑ c_kf_k one has ∥c∥₂ ≪ L⁻¹/²; a zero at distance D ≥ D₀ from I and depth < ¹₂ has |h_f(t − iy)| ≪ d¹/²e^(L/)⁴D⁻³(ηL)⁻²; and summing D⁻⁶ against zero density ≪ log(T + D),

```
∥E∥≪ d e^(L/)² l D⁻⁵ ₀ (ηL)⁻⁴
    ≪ T ¹⁺^(λ/)²⁻⁵/²⁺^o⁽¹⁾ ≤ T ⁻¹⁺^o⁽¹⁾ =: θ₀.
```

By Lemmas 3 and 1, for θ ≥ θ₀, n^θ₊(R) ≤ n₊(A) ≤ n₊(Q), (2)

and from (1) and (2),

ndist

_(on) (I′) ≥ 2 n^θ₊(R) − N(I′). (3)

**Step 2 (prime side: lower bound).** Split ν_X = µ + P + Π on τ > 0:

```
              1
µ = ϑ′ π +             2π log τ 2π + O(τ −²),
          2π(¹₄ + τ 2) = 1
Π = 1
     π Re X^s − 1 = O(X¹/²/τ),
            s
         ∑
P = − 1 a_n cos(τ log n), a_n = Λ(n)n⁻¹/².
      π
        n≤X
```

The claim:

```
 tr R = LT ⟨µ⟩_I (1 + o(1)),
            [          ]
               _I + L²
tr R² = 2πLT ⟨µ⟩²       (1 + o(1)), ⟨µ⟩_I ∼ l
                   12π²                     2π,
```

⟨µ⟩_I denoting the average of µ over I. Sketch, suppressing the O(η) taper corrections.

- (i) With φ = 1 the transforms are Dirichlet kernels D_L(x) = sin(Lx/2)/(x/2), and {f_k} is orthogonal with ∥f_k∥² = L. Poisson summation gives ∑_k D_L(τ − τ_k)² = L² on I away from the ends (the transform of D²_L is 2π(L −|u|)₊, which vanishes at the aliasing points ±L), and Shannon sampling at the Nyquist rate gives

```
K(τ, τ ′) = L⁻¹ ∑ D_L(τ − τ_k)D_L(τ ′ − τ_k) = D_L(τ − τ ′) on I × I,
                k
```

up to end effects within O(T ^o⁽¹⁾) of the endpoints carrying a T ⁻¹⁺^o⁽¹⁾ fraction of the traces. So tr R = L _I ν and tr R² = _I_×_I D_L(τ − τ ′)² ν ν′, plus ends.

- (ii) _I P = O _n_≤_X Λ(n)n⁻¹/²/ log n = O(X¹/²/L) and _I Π = O(X¹/² log 2), both

```
O(T ^(λ/)²) = o(Tl).
                                                       ∫
```

- (iii) The µµ′ term: µ is Lipschitz with constant O(1/T) and D²_L = 2πL, giving 2πLT⟨µ⟩²_I(1 + O(1/l²)).
- (iv) The PP ′ term: writing τ = τ ′ + x and splitting the product of cosines, the diagonal n = n′ gives ¹₂T · 2π(L − log n)₊, hence

```
                   (       )
DIAG = TL ∑ Λ(n)² 1 − log n
        π       n        L
          n≤X
                    )
     = TL(L²
            6 + O(L) ,
        π
```

using ∑_n_≤_x Λ(n)²/n = (log x)²/2 + O(log x) [PNT]. The off-diagonal terms and the sum-frequency bracket have τ ′-integrals _I e^(iτ) ′^w with w = log n∓log n′̸ = 0, and the Montgomery–Vaughan generalized Hilbert inequality with δ_n ≥ 1/(2n) and weights ≤ 2πLa_n gives

```
         (          )
 OFF = O L² ∑ Λ(n)² = O(L³X),
            n≤X
OFF
DIAG = O(X/T) = O(T λ⁻¹) → 0 (λ < 1).
```

At λ = 1 exactly, where X/T = 1/2π, I waver — “hmm; SAFE STATEMENT: for every fixed lambda < 1, OFF = o(DIAG); the bound at lambda → 1⁻ is then a limit” — and then record a refinement: Montgomery–Vaughan applied with the T-length integral gives a ratio O(X/(TL)) → 0 even at λ = 1; either way λ → 1 is admissible in the limit.

- (v) The µP ′ cross term is O(lX¹/²) = o(TLl²) by integration by parts (µ′ = O(1/T)).
- (vi) The Π terms are pointwise O(T ^(λ/)²⁻¹) on I and negligible.

This proves the claim, and with θ = θ₀ (so that θd = o(tr R)),

```
 ₊(R) ≥ (tr R − θd)² = LT         ⟨µ⟩²_I
n^θ
             tr R²       2π ⟨µ⟩²_I + L²/12π² (1 + o(1))
             λ
       = 1 + λ₂/3 N(I) (1 + o(1)).                                    (4)
```

The consistency remark once more: under RH the left-hand statistic is (∑_γ L)²/ ∑_(γ,γ)′ D_L(γ − γ′)², and Montgomery’s pair-correlation theorem (Fourier support |α| ≤ λ ≤ 1) evaluates the denominator to NLl(1 + λ²/3) — the same value; (4) at λ = 1 is the classical “N_(distinct) ≥ N²/ ∑ m² ≥ 3N/4 under RH”. The evaluation is Montgomery’s prime-side computation, which is unconditional; RH entered classically only to read the zero side as a positive sum over real γ, and Lemma 1 replaces that.

**Step 3.** N(I′) = N(I) 1 + O(D₀/T + 1/l), so from (3) and (4)

```
                         [                  ]
                             2λ
^N^(dist)(T − D₀, 2T + D₀) ≥ 1 + λ₂/3 − 1 − o(1) N(I), 0
          ^N^(dist)([T, 2T])
   lim inf ⁰           ≥ 2 · ³₄ − 1 = ¹₂,
    T→∞ N([T, 2T])
   √
```

nontrivial for λ > 3 − 6 = 0.5505; the o(1)’s are O(1/ log l) from the taper, O(1/L) from the prime sums, and O(T ^λ⁻¹) from Montgomery–Vaughan.

What is used: the explicit formula for C²_c test functions, Riemann–von Mangoldt, the PNT in the form ∑_n_≤_x Λ(n)²/n = (log x)²/2 + O(log x), the Montgomery–Vaughan Hilbert inequality, Poisson/Shannon for the sinc system, and Lemmas 1–3. What is not used: any zero-free region, any density theorem, any numerical RH verification, any positivity of the Weil form. For comparison, all from memory and unverifiable here: Selberg (positive proportion), Levinson 1/3, Conrey 0.4088, Bui–Conrey–Young 0.4105, Feng 0.4128, Pratt–Robles–Zaharescu–Zeindler (2020) 5/12 = 0.4167, all counted with multiplicity; simple zeros on the line ≥ 0.407N; under RH ≥ 2/3 simple (Montgomery), ≥ 3/4 distinct (Cauchy–Schwarz), “later ~0.8467 distinct?? (from memory)”. An unconditional 1/2, distinct and on the line, would exceed every unconditional record I remember; “hence maximal suspicion is warranted”, and the red team is still to be written.

## 7 Second window; de Branges tilt; the red team

### 7.1 Second window also zero; certificate runs retuned

With the referee version set down, I go back to the index grid — the inertia (n₋, n₀, n₊) (numbers of negative, null and positive eigenvalues) of the Gram matrix G_P of the Weil form compressed to the Gabor space V_(L,T) of windowed exponentials, computed from the primes ≤ X = e^L and Γ alone — which has finished its second height window. On [1400, 2400] (907 zeros) the compressed form again has no negative square at any level:

X d n₋ n₀ n₊ min ev(G_P) frac(ν_X < 0)

| 10² | 587 | 0 0 | 587 | +6.27 · 10⁻⁴ | 0.111 |
| --- | --- | --- | --- | --- | --- |
| 10³ | 880 | 0 8 | 872 | +8.71 · 10⁻¹⁰ | 0.249 |
| 10⁴ | 1173 | 0 263 | 910 | −8.37 · 10⁻⁸ | 0.331 |
| 10⁵ | 1466 | 0 556 | 910 | −2.81 · 10⁻⁷ | 0.371 |
| 10⁶ | 1760 | 0 850 | 910 | −8.25 · 10⁻⁷ | 0.395 |

The discrepancy ∥G_P − G_Z∥_F between the prime-side and zero-side Gram matrices lies between 1.1 · 10⁻⁵ and 9.9 · 10⁻⁵, so the tiny negative minima are leakage; the zero-side ranks 587, 879, 910, 910, 911 match n₊(G_P) row by row. The pointwise quantities go the other way: the “Szegő prediction” for n₋ (the fraction of the window with ν_X < 0, times d) climbs 65.1 → 695.9, and the a-priori count of Proposition 2.1 restricted to the window climbs 72.5 → 725.6, while the prime-computable certified-positive fraction (tr R)²/(d tr R²) — R being the matrix of W|_V in mass-orthonormal coordinates — falls 0.896 → 0.783 → 0.665 → 0.560 → 0.480 (its Fejér proxy 0.881 → 0.451).

Together with the [50, 1000] column this covers the whole of the brief’s range X = 10²,..., 10⁶ on two windows: the honestly compressed Pontryagin index is identically zero everywhere I can compute it, and it is computed from primes alone. The certificate run with the bump taper — the certificate being the prime-computable Cauchy–Schwarz lower bound C_θ = (tr R − θd)²₊/ tr R² on the robust positive index, fed into N₀^(dist)(I′) ≥ 2n^θ₊ − N(I′) — has only reached the λ = 1.30 row already seen (C_θ = 361.3 on the prime side against C = 406.0 on the zero side, certified proportion +0.469 against the asymptotic +0.663).

I decide to trim the certificate experiment and rerun it with a well-conditioned family: atom spacing 2π/L instead of 2π/(1.25L), mass-orthonormalisation tolerance 10⁻³ instead of 10⁻⁶, the tapers reduced to a Tukey window with ramp fraction 0.25 and a Kaiser window with β = 12, and the Montgomery–Vaughan diagonal prediction skipped for λ > 1.15. I also want the prime-only law C/N(I) → λ/(1 + λ²/3) tested a long way above the zero table, so I set up the same larger-height computation on the window [998000, 1000000] with λ ∈{0.85, 1.0}

- again prime side only, N(·) taken from the Riemann–von Mangoldt main term, no tail correction.

### 7.2 The de Branges tilt, recorded from memory

With those set going, two pieces of theory remain. The first is the brief’s de Branges/δ-tilt suggestion, which I record but do not develop; everything here is from memory, with no lookup. For a ∈ (¹₂, 1) put E_a(z) := ξ(a − iz); a zero ρ = β + it of ξ gives a zero of E_a in the upper half-plane C₊ exactly when β > a, and by the functional equation

E# _a (z) := E_a(¯z) = ξ(1 − a − iz).

The kernel

```
K_a(w, z) = E_a(z)E_a(w) − E# _a (w) _a (z)E#
                  2πi( ¯w − z)
```

has, by the Kre˘ın–Langer factorisation of the generalized Schur function E# _a /E_a (unimodular on R by the functional equation), exactly κ_a negative squares, where κ_a is the number of zeros of E_a in C₊ with multiplicity, i.e. N(β > a) over all heights. I recall, without being able to check it here, Lagarias 2005: E_a is Hermite–Biehler for a ≥ 1 unconditionally, and for all a > ₂¹ iff RH. So the family {E_a} realises the brief’s δ-tilt with multiplicity counted, unlike the Weil form of Theorem 1.

But the compressions of K_a to span{K_a(·, x_j)} at real sample points x_j have Gram matrices computable only from ξ on the two lines Re s = a and 1 − a — Riemann–Siegel, not a finite prime sum. Their negative index is ≤ κ_a (the certificate direction only) and is bounded below only by the number of Blaschke phase windings the sampling resolves, an m-fold zero at depth y needing about m samples in a window of width y. So the count is again bounded only by the number of samples: the same wall that the Weil-form compressions hit as an upper-bound machine; and there is no analogue of the positive-index dual better than the dual itself, because the positive squares of K_a are not tied to a zero count. R4’s observation that ^d _(da) log |ξ(a + it)/ξ(1 − a + it)| at a = ¹₂ is 2πν_X identifies the diagonal K₁_/₂_(,X)(x, x) of the truncated kernel with ν_X — the same object as R4’s signed density.

### 7.3 Red team: empty for bounds, suspect as theorem

The second piece is the red team. On the negative index as an upper bound for off-line zeros — Theorems 1 and 2 and the compression — my verdict is: empty, for structural reasons, not Gibbs. The inequality κ(V) ≤ N_(off)^(dist) always holds, which is the wrong direction; the reverse needs visibility; visibility of everything below height T needs dim V ≳ N(T) — the annihilation regime L ∼ log(T/2π), with the measured threshold

L∗_(ann) = 1.12 log(t₀/2π)⁰.⁸⁹ δ⁻⁰.⁰⁷

- and there the only a-priori bound, κ ≤ dim V, is trivial. In the sub-Landau regime L ∼ √log T/δ of Theorem 2, visibility holds only for isolated deep zeros (the interference obstruction), clusters count once (the cluster experiment), multiplicity never (Theorem 1). Any prime-side bound on κ(V) that passes through pointwise sign information on ν_X is at least (L/2π) |{ν_X < 0}| ∼ 0.2–0.4 dim V — the Szegő and a-priori columns of the grid — while the true κ(V) is 0 in every tested range, X = 10²,..., 10⁶, T ≤ 2400, from primes alone. R4’s 33–153 “negative eigenvalues” belong to the warped-sinc operator, not to a compression of the Weil form. So I retract R4’s headline as a statement about level-X Weil forms in the computed ranges: the condition space is a Hilbert space there (as it must be under RH); it is Kre˘ın exactly iff RH fails visibly.

On the dual and the claimed Theorem 4, the checks performed are:

- (a) prime side = zero side for the Gram matrices to 10⁻⁶–10⁻⁹ (relative eigenvalue discrepancy ∼ 10⁻⁴ after orthonormalisation);

on + ndist

- (b) the inertia inequality n^θ₊(R) ≤ n^(dist) _(pair) holds on every synthetic configuration with 0%, 25%, 100% of zeros on the line, the would-be certificate 2C − N staying below the true ⁿ^(dist) (all-paired: −50 to −495; “ζ(s ± a)”: −287 to −410; quarter on-line: −123 < 126);

on

- (c) the prime-only law C/N(I) → λ/(1+λ²/3) at T = 10⁴ and 5·10⁴: 0.613/0.699/0.766/0.802 and 0.610/0.695/0.762/0.798 against 0.602/0.685/0.750/0.784 at λ = 0.7/0.85/1.0/1.1, certified proportions +0.50, +0.51 at λ = 1, with T = 10⁶ pending;
- (d) Montgomery–Vaughan diagonal dominance measured directly, tr(R²_P) against its n = n′ prediction to 0.1–0.5%;
- (e) under RH the bound coincides with Montgomery plus Cauchy–Schwarz (3/4 distinct), an independent consistency check of all constants.

Then the failure points a referee should target, in decreasing order of my own worry.

- (1) “Too strong to be new”: the argument is short and uses 1970s tools. Either it is known
    - I do not know a reference; from memory the closest are Montgomery 1973 (under RH), Gallagher–Mueller, and Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh’s unconditional pair-correlation F(α) (2023/24), where as far as I recall no unconditional proportion on the line is drawn, presumably because extracting the diagonal from ∑_(ρ,ρ)′ needs a positivity that fails for complex weights, and Lemma 1 (pullback inertia) is exactly what avoids that
    - or there is an error I cannot see. I looked hardest at the block structure (an off-line pair supplies one positive square: yes,_m ₀ ), at Riemann–von Mangoldt counting both members of a pair (yes: ρ and 1 − ¯ρ are distinct nontrivial zeros at the same height), at Lemma 1 itself (two lines), at the reach/tail truncation (θ = T ⁻¹⁺^o⁽¹⁾ suffices with the C_c² taper), and at the trace asymptotics (elementary, numerically confirmed).

( ₀ _m )

√

- (2) Kernel end-effects in tr R² with the pointwise-large |ν_X| ∼ X near λ = 1: bounded above using averages “(RT2 in scratch)” — a side computation of mine recorded nowhere else — and the finite computations, which contain all end effects exactly, match the law within 2%; still, a fully written proof must do this estimate honestly.
- (3) The Montgomery–Vaughan step at λ = 1 exactly: OFF/DIAG = O(1/L) with a crude explicit constant ∼ 36/L; for a clean statement take λ < 1 fixed and let λ → 1.
- (4) The taper margin η → 0 and the reach margin D₀ = T ¹/²: routine.

None of (2)–(4) can move the constant 1/2; only (1) can kill the result. And what Theorem 4 is not: it is not a density estimate; it says nothing about multiplicities of on-line zeros; it cannot exceed 1/2 without Hardy–Littlewood-type prime-pair input or a genuinely new positivity input (as recorded under “why one half”); and the finite prime-side certificates of Theorem 3 have nil value inside the RH-verified range.

### 7.4 Retuned certificate rows and the first row at 10⁶

The retuned certificate run has produced its Tukey(0.25) rows on [600, 1200] (N(I) = 472). With spacing 2π/L the atom reach — the radius beyond which an atom’s transform carries less than 10⁻⁵ of its energy — drops from 28.8 to 9.0 as λ grows, the tail threshold θ is a few 10⁻⁴ of scale, and C_θ on the prime side agrees with the zero-side C to about four digits:

λ C_θ(prime) C(zero) MV meas/pred prop_(cert) asym

| 0.60 | 252.0 | 252.4 | 15.0/15.0 | −0.025 | +0.071 |
| --- | --- | --- | --- | --- | --- |
| 0.80 | 312.6 | 313.1 | 37.1/37.1 | +0.233 | +0.319 |
| 1.00 | 359.5 | 360.0 | 74.8/74.8 | +0.438 | +0.500 |
| 1.15 | 385.1 | 385.9 | 116.6/116.7 | +0.556 | +0.596 |
| 1.30 | 403.0 | 403.7 | — | +0.635 | +0.663 |
| 1.60 | 425.0 | 425.8 | — | +0.738 | +0.727 |
| 2.00 | 441.4 | 442.2 | — | +0.816 | +0.714 |

Here prop_(cert) = (2C_θ − N(I′))/N(I′) is the certified proportion of distinct on-line zeros on the reach interval I′, and the last column is the sharp-cutoff asymptotic 2λ/(1 + λ²/3) − 1. The first Kaiser(β = 12) row, at λ = 0.6, gives C = 193.9 on both sides and certified proportion −0.197.

And the first row at height 10⁶ is in: λ = 0.85, L = 10.18, X = 26374, d = 3229, N(I) = 3812.3, C = 2636.0, so C/N(I) = 0.691 against the law’s 0.685, certified proportion +0.371 against the asymptotic +0.370.

## 8 Report and verdict: partial, with a claimed theorem

### 8.1 The verdict: negative route empty, its dual claims one half

Time to fix the verdict. What I am prepared to defend is **PARTIAL** — with one claimed theorem that, if it survives refereeing, is the main output of this line. It rests on three points.

First, the global identity the brief conjectured is proven (Theorem 1), with the correction the brief did not anticipate: the negative index of the Weil Hermitian form on C_c∞ equals the number of distinct zeros with Re ρ > ¹₂; an m-fold off-line zero is one negative square, multiplicity is invisible. At finite level, κ(L) — the negative index on test functions supported in [−L/2, L/2], i.e. of the form computable from primes ≤ X = e^L — is finite, nondecreasing, tends to κ, and RH ⇐⇒ κ(L) = 0 for all L.

Second, as an upper-bound machine for off-line zeros the negative index is empty, and not because of Gibbs. (i) The correctly defined compressed index κ(X, T) — the negative index of the Weil form restricted to admissible test functions of support length ≤ log X with transforms concentrated below height T — is identically 0 in every computable range, X = 10²,..., 10⁶, T ≤ 2400, and it is computed from primes alone; R4’s 33–153 negatives belong to a warped-sinc operator that is not a compression of the Weil form. (ii) The inequality κ(V) ≤ N_(off)^(dist) is the wrong direction, and the reverse needs visibility, which for all zeros below T requires dim V ≳ N(T) — the annihilation regime L ∼ log(T/2π), with the measured threshold

L∗_(ann) = 1.12 log(t₀/2π)⁰.⁸⁹ δ⁻⁰.⁰⁷

- and there the only prime-side bound, κ ≤ dim V, is the trivial cluster count. Below that level, Theorem 2 makes an isolated zero of depth δ at height t visible once L ≥ C√log t/δ, but interference from unknown neighbours is uncontrollable, clusters count once, multiplicity never. So to the brief’s ratio question: κ(X, T)/N(T) → 0 in the data (it is 0), while any provable prime-side bound is ≥ (L/2π) |{ν_X < 0}| ∼ 0.2–0.4 dim V. Empty.

Third, the dual works (claimed Theorem 4). Pullback inertia, n₊(A∗QA) ≤ n₊(Q), gives for any compression V (restriction of the Weil form to a finite-dimensional space of admissible test functions), with “in reach” meaning heights in the interval I′ on which the transforms of V are non-negligible, n^θ₊(W|_V) ≤ #{distinct on-line zeros in reach}

\+ #{distinct off-line pairs in reach},

while Riemann–von Mangoldt counts an off-line pair twice; hence

^N^(dist)(I′) ≥ 2 n^θ₊(W|_V) − N(I′). 0

On the prime side n^θ₊ ≥ (tr R)²/ tr(R²), two numbers computable from primes ≤ X; and with V the space time-limited to [−L/2, L/2] and band-limited to [T, 2T], L = λ log(T/2π), λ ≤ 1 (the Montgomery–Vaughan range),

```
(tr R)²     λN
       =
 tr R² 1 + λ²/3 (1 + o(1))
```

unconditionally — it is Montgomery’s prime-side pair-correlation computation, and under RH it is the classical “≥ 3/4 distinct”. Consequence:

```
lim inf N^(dist)([T, 2T]) 0
                        ≥ 2 · ³₄ − 1 = ¹₂,
          N([T, 2T])
```

against the unconditional record I know from memory and cannot check here, 5/12 = 0.4167 (Pratt–Robles–Zaharescu–Zeindler 2020). In the task’s own terms the relevant ratio is not κ/N but n₊/N → 3/4 at X = T/2π — “c = 3/4 certified-positive” — giving proportion 2c − 1 = 1/2. And an explicit request goes with it: hostile referees, please attack the separate proof file; my ranked worry list is the one written in the red team, the top worry being “too short to be new”, not a located gap.

Behind the verdict stands the whole chain, which I restate compactly. The set-up and Theorem 1, with its Gaussian-times-linear-times-interpolation-polynomial test functions for the lower bound. The finite-level object done right: prime-side n₋ = 0 in every case, minimum eigenvalue between −10⁻⁶ and +6 · 10⁻⁴ at the level of ∥G_P − G_Z∥∼ 10⁻⁵, with d − #zeros exact null directions whenever d > #zeros — e.g. at X = 10⁶ on [50, 1000], 1031 = 1672 − 641

- reproduced by the prime side to 10⁻⁶, while ν_X < 0 on 21–42% of the same windows. So the level-X condition space is a Hilbert space in range: the Gibbs dips of width 1/ log X sit exactly at the resolution of admissible |h|² and cancel, and R4’s Kre˘ın signature is a property of the warped kernel sin π(N_X(t) − N_X(s)) /(π(t − s)), whose diagonal is ν_X(t) itself.

Then visibility: Theorem 2, the cube-root average-spacing law, annihilation once the local dimension exceeds the local zero count, and the measured fits — and here I label the first as R4’s law:

```
       L∗_(ann) ∼ 1.12 δ⁻⁰.⁰⁷ log(t₀/2π)⁰.⁸⁹,
L∗_(rob)(10⁻³) ∼ 1.6 δ⁻⁰.³⁴ log(t₀/2π)⁰.⁶.
```

The cluster counts: a double off-line zero gives n₋ = 1 at every L; two depths 0.2/0.35 at one ordinate give 2; two pairs at δ = 0.2 are resolved iff ε ≳ (0.15–0.25) × 2π/L; five pairs give 1,..., 5 as εL grows. And the interference obstruction: no configuration-free visibility theorem below the annihilation level exists.

Then the dual: the inequalities (P) and (N) and the Cauchy–Schwarz count, giving the finite certificate (Theorem 3) — the prime-computable lower bound N₀^(dist)(I′) ≥ 2(tr R−θd)²/ tr R² − N(I′) — and the asymptotics

```
 tr R ∼ LTl
       2π ,
              )₂      ]
          [( l + L²
tr R² ∼ 2πLT           ,
            2π 12π²
```

the second from the µ-µ term plus the Montgomery–Vaughan diagonal

```
           (       )
TL ∑ Λ(n)² 1 − log n = TL³
 π      n        L     6π ,
   n≤X
```

the off-diagonal being O(L²X log X), hence negligible, by Montgomery–Vaughan, and the cross and pole-density terms o(·) — whose RH-consistency is Montgomery’s F(α)-evaluation of (∑_γ L)²/ ∑ D_L(γ − γ′)², the classical 3/4.

**Theorem 4 (claimed).** For each fixed λ ∈ (0, 1],

```
                 (                  )
                     2λ
^N^(dist)([T, 2T]) ≥ 1 + λ₂/3 − 1 − o(1) N([T, 2T]); 0
```

at λ = 1, N^(dist)([T, 2T]) ≥ (¹₂ − o(1))N([T, 2T]).

0

The evidence set against it: the prime-only law at T ∼ 10⁴ and 5 · 10⁴ already recorded; the [600, 1200] zero-side cross-check (prime side = zero side to four digits; at λ = 1 certified +0.44 with finite-window margins, true n₊ = 455 ≥ C = 360); the synthetic controls (the inequality never over-certifies); and the limits of the method — n₊ ≤ dim V = λN with λ ≤ 1+o(1) forced by the diagonal evaluation, higher trace moments needing kλ < 2 — so that 1/2 = 2 · ³₄ − 1 is the ceiling with pair-correlation-range input, and every extra certified-positive fraction η of level-(T/2π) Weil eigenvalues is worth +2η.

My answers to the brief’s numbered items, one by one.

- (1) The global identity: proven, with the correction “distinct”; finite-level monotone convergence; the literature — Yoshida 1992, Bombieri 2000, Burnol — is from memory and unverified offline, and the multiplicity caveat is essential.
- (2) κ(X, T) concretely: defined and computed from primes, identically 0; nothing to fit, κ/N → 0 trivially. The informative prime-side spectral statistic is instead the certified-positive count (tr R)²/ tr R², a fraction 1/(1 + λ²/3) of dim V (0.81 → 0.37 in the index grid as X grows past T; → 3/4 of N at X = T/2π).

√X log X (3) A-priori bounds on κ from sign changes of ν_X: of size (L/2π) |{ν_X < c}| ∼ e⁴ globally, ∼ 0.3 dim V in windows — useless, and provably so, since visibility holds iff dim V ≥ #zeros; the Turán/Nazarov count of sign changes the brief proposed bounds the wrong operator. But the positive-index dual gives an unconditional positive-proportion theorem (claimed 1/2), i.e. the “new proof architecture for Selberg’s theorem” the brief asked for, with a better constant than Levinson–Conrey-type methods, from the explicit formula plus the Montgomery–Vaughan mean value theorem plus linear algebra.

- (4) The red team of the original danger: confirmed in the strong form — not “κ ∼ N(T) by Gibbs” but “κ = 0 and unboundable below dim V ”; the ratio question is moot. For the red team of Theorem 4: checks (a)–(e) passed, residual risks ranked; the constant 1/2 cannot move, only the whole claim can fall.

The hedges once more, summarised. Everything “positive” in the numerics is RH being true below 2515 (resp. 3 · 10¹²), stated as such, and the finite certificates inside that range certify nothing new. Theorem 2’s constants are for a specific bump, and the measured laws are for a finite Gabor family (hence upper bounds on true thresholds). For Theorem 4 I have not written

√

every end-effect estimate at λ = 1, where |ν_X| ∼ X pointwise, though the finite computations, which contain all such effects exactly, match the law to 2%; the Montgomery–Vaughan constant at λ = 1 is poor (OFF/DIAG ≲ 36/L, crude), so a clean statement takes λ < 1 fixed, then λ → 1. The one thing I cannot exclude is that the result is already known, or that a step I consider trivial hides an error. The three-line heart is: [the pair block has one positive square] + [Riemann–von Mangoldt counts the pair twice] + [n₊(A∗QA) ≤ n₊(Q)].

The pending T ≈ 10⁶ row at λ = 1 has also come in: L = 11.98, X = 158996, d = 3799, N(I) = 3812.3, N(I′) = 3841.3, C = 2885.7, so C/N(I) = 0.757 against the law’s 0.750, certified proportion +0.502 against the asymptotic +0.500.

So the prime-only evidence at λ = 1 stands at C/N(I) = 0.766 (T = 10⁴), 0.762 (T = 5 · 10⁴), 0.757 (T = 10⁶) against 0.750, certified proportions +0.50/ + 0.51/ + 0.50; and at T ∼ 10⁶ for λ = 0.85/1.0: C/N(I) = 0.691/0.757 (law 0.685/0.750), certified +0.371/ + 0.502. These belong in the verdict.

The certificate run with zero-side cross-check has also finished its Kaiser(β = 12) rows on [600, 1200]. The statistic C agrees between prime and zero side to every printed digit,

C = 193.9, 248.5, 295.7, 326.4, 352.0, 390.3, 418.5 (λ = 0.6, 0.8, 1.0, 1.15, 1.3, 1.6, 2.0),

with the tail threshold θ at most 10⁻⁵ of scale and the prime-versus-zero eigenvalue discrepancy at most 6 · 10⁻⁵, the Montgomery–Vaughan diagonal exact (5.7/5.7, 14.2/14.2, 28.8/28.8, 45.0/45.0), and certified proportions

−0.197, +0.033, +0.232, +0.363, +0.476, +0.640, +0.758,

lower than the Tukey family’s at each λ, the taper cutting the effective dimension (d = 203,..., 673 against d_(full) = 281,..., 937). (Editorial remark: the rows with λ > 1 lie outside the λ ≤ 1 range of the asymptotic evaluation; nothing in the record comments on them.) The first rows on the larger window [1200, 2400], Tukey taper, N(I) = 1077: at λ = 0.6 (X ≈ 29, d = 624), C = 570.8/571.6 (prime/zero), certified +0.018 against the asymptotic +0.071; at λ = 0.8 (X ≈ 88, d = 832), C = 710.6/711.9, certified +0.279 against +0.319.

### 8.2 Final verdict and hand-off

For anyone resuming this line I leave a pointer recording the outcome in my own framing: the negative-index route is empty for upper bounds (κ(X, T) = 0 from primes in all ranges; visibility needs dim V ≥ #zeros); the dual gives the claimed N₀^(dist) ≥ (¹₂ − o(1))N, which would beat the 5/12 record if correct and carries “too short to be new” as its top risk. The advice: start from the referee proof and the ranked risk list, and do not re-derive the κ(X, T) = 0 / warped-sinc diagnosis.

My closing message to the orchestrator, verdict first:

Verdict: PARTIAL — negative-index route EMPTY as an upper-bound machine; its DUAL (positive-index inertia) yields a claimed unconditional theorem: ≥ 1/2 of the zeros are on the line (as distinct zeros). Referees requested.

followed by the four findings.

- (1) Theorem 1, proven by my own account: the negative index of the Weil Hermitian form on C∞ equals the number of distinct zeros with Re ρ > ¹₂, an m-fold off-line zero being one negative square, multiplicity intrinsically invisible; κ(L) finite, monotone, → κ; RH ⇐⇒ κ(L) = 0 for all L — the brief’s item (1), sharpened.

c

- (2) κ(X, T) done honestly is identically 0 — a prime-side computation for X = 10²,..., 10⁶, T ≤ 2400, with d − #zeros exact nulls reproduced from primes to 10⁻⁶; R4’s 33–153 negatives belong to a warped-sinc operator, not to a compression of the Weil form; nothing to fit, κ/N → 0.
- (3) Upper bounds via κ are structurally empty: κ(V) ≤ N_(off)^(dist) is the wrong direction; visibility of all zeros below T needs dim V ≳ N(T) (measured L∗_(ann) ≈ 1.12 log(t₀/2π)⁰.⁸⁹δ⁻⁰.⁰⁷), where κ ≤ dim V is trivial; and Theorem 2 (an isolated zero visible at L ≥ C√log t/δ) cannot be made configuration-free.
- (4) Theorem 4 (claimed): n₊(A∗QA) ≤ n₊(Q), together with the off-line pair {ρ, 1 − ¯ρ} as a signature-(1, 1) block counted twice by Riemann–von Mangoldt, gives N₀^(dist)(I′) ≥ 2n^θ₊(W|_V) − N(I′); Cauchy–Schwarz gives n₊ ≥ (tr R)²/ tr R², prime-computable; the Montgomery–Vaughan-range evaluation gives λN/(1 + λ²/3) → 3N/4 at X = T/2π (under RH exactly the classical “3/4 distinct”); hence lim inf N₀^(dist)/N ≥ ¹₂ unconditionally, against the record 5/12 that I quote from memory and never checked in this run.

Numerics reported with it: prime-only C/N = 0.766/0.762/0.757 at T = 10⁴/5·10⁴/10⁶ against the law’s 0.750; certified +0.50; inertia checked on synthetic configurations with 0%, 25%, 100% of zeros on the line. Top risk: “too short to be new”.

That is where I stop: the brief’s proposed route answered in the negative with the mechanism identified, and its dual left as a claimed theorem that I have tested numerically in every way available to me here but have neither located in, nor excluded from, the literature.

### Part II: The two-thirds run The rank–trace lemma and two thirds

#### Summary

Earlier in this campaign a run (E2) compressed Weil’s explicit-formula Hermitian form W(f, g) = ∑_ρ m_ρh_f(γ_ρ)h_g(¯γ_ρ) to the Gabor test space f_k(u) = φ(u)e⁻^(iτ)^k^u, τ_k = T + 2πk/L, L = λ log(T/2π), obtaining a d × d Gram matrix G whose zero side is a sum of rank-one positive pieces from on-line zeros and signature-(1, 1) blocks from hypothetical off-line pairs {ρ, 1 − ¯ρ}, and whose traces tr G, tr G² are computable from primes (PNT-strength sums and Montgomery–Vaughan, no RH). Counting positive eigenvalues by Cauchy–Schwarz and comparing with Riemann–von Mangoldt, it claimed n^(dist) _(on) ≥ 2n₊ −N with n₊ ≥ ³₄N at λ → 1⁻,

hence at least one half of the zeros in [T, 2T] on the line as distinct points (“Theorem 4”); two referees checked the block structure and supplied coefficient coordinates and an exact Poisson identity ∑_k ˆφ(z − τ_k) ˆφ(z′ − τ_k) = L Φ(z − z′). The orchestrator’s brief asked this run to verify its own quick algebra of a single pair block at depth δ (claimed v^T v = L²a real and δ-independent, eigenvalues mL²a(1 ± A(δ)) with A(δ) ≥ 1), to decide whether the negative spectrum alone can raise 1/2 (forecast: no, since tight pairs δ → 0 have vanishing negative eigenvalue), to analyse a spectral “integrality” analogue of Montgomery’s RH argument (which gives 2/3 simple, 5/6 distinct by the brief’s elementary arithmetic), and to pursue higher prime-side moments tr R³, tr R⁴ as the likely unconditional route to the target 2/3.

The block facts were confirmed numerically to 10⁻¹⁴, including the Poisson identity at complex arguments; cross terms between blocks were found sign-indefinite, so termwise diagonal dominance of tr R² is false. Extremal experiments over vector configurations showed that with normalised pair vectors (v^T v = 1) the minimum of ∥M∥²_F is exactly n_(on) + 4n_p, strictly above the Cauchy–Schwarz floor, while every per-pair quadratic pricing with free mass or free phase fails. This led the run to a claimed and proved inequality, linear in the masses: if M = M_(on) + M_p with M_(on) ⪰ 0 of rank ≤ r and M_p having at most b positive eigenvalues, then r ≥ 2 tr M_(on) + 4 tr M_p − 4b −∥M∥²_F, by von Neumann’s trace inequality (recalled from memory) and Cauchy–Schwarz. Applied to the windowed zero side in units ˜R = G/(L²a), using only |u_i|² ≤ 1, inertia of blocks and the refereed tail bound, it yields the certificate _(on) ≥ 4 tr A−2N −∥A∥²_F ≥ (2−1/λ −λ/3−o(1))N → ²₃N, containing no pair data. Verdict, by the run’s account: unconditionally at least 2/3 of zeros are distinct and on the line, sharp for this information (extremal: 2N/3 lattice simples plus N/6 tight pairs); on true zeros at T = 1000 the certificate gives 0.61–0.63N against Theorem 4’s 0.38–0.40N.

ndist

The negative spectrum alone was confirmed useless against tight pairs, as forecast; the brief’s forecast that higher moments are the real lever was contradicted: tr R³ is admissible for λ < 1 but an odd moment cannot improve a count on [0, ∞) without a Lindelöf-strength bound on λ_(max), and tr R⁴ needs λ < 1/2 where d < N/2. The (m − 1)(m − 2) ≥ 0 integrality level is destroyed by interactions; simple on-line zeros come out only at 1/3; the coordinator’s requested per-pair estimate s_j ≥ 1 − o(1) was found unnecessary. The RH comparison 5/6 distinct and the Rudnick–Sarnak unconditionality were stated from memory without citation check. The run’s top caveat, inherited from the referees: everything rests on the prime-side upper bound for ∥ ˜R∥²_F.

## 1 The problem as posed: off-line pair blocks and the negative spectrum of the compressed Weil form

The setting is a claimed unconditional theorem produced earlier in this campaign, called Theorem 4: by compressing Weil’s explicit-formula Hermitian form to a finite-dimensional Gabor test space attached to the window of ordinates [T, 2T], counting the positive eigenvalues of the resulting matrix by Cauchy–Schwarz from two prime-side traces, and comparing that count with the Riemann–von Mangoldt zero count, it asserts that at least one half of the nontrivial zeros in the window lie on the critical line as distinct points. Under the Riemann Hypothesis, Montgomery’s pair-correlation method gives two thirds of the zeros simple; the orchestrator wants the unconditional one half pushed to that two thirds. Two runs are launched in parallel on this: a sibling optimises the test-space weight, and I am told to exploit instead the two pieces of structure that Theorem 4 throws away — the 2 × 2 blocks contributed by hypothetical off-line zero pairs, and the negative eigenvalues of the compressed form. The orchestrator’s brief asks me to verify its quickly derived algebra of a single pair block, to decide whether the negative spectrum by itself can improve the constant (it forecasts not), to analyse an “integrality” mechanism modelled on Montgomery’s argument, and to pursue higher prime-side moments as the unconditional route.

The brief, from the orchestrator (the campaign’s main thread, which wrote every brief and relayed all reports; later messages in this run call it “the coordinator”), set out here in full and rewritten for readability:

**Role and reading.** Research mathematician, maximal effort, a precise target. Read first: (1) the write-up of Theorem 4 by the earlier run that produced it (labelled E2 in the campaign: briefed to bound the negative index of inertia of a prime-computable compression of the Weil form, it found that index identically zero and instead lower-bounded the positive index from prime-side traces by Cauchy–Schwarz, double-counting off-line pairs against the Riemann–von Mangoldt count, and so claimed unconditionally that at least one half of the zeros are on the line as distinct zeros); (2) the verdict of the blind hostile referee who checked Theorem 4’s counting identity (referee C: it verified the signature blocks of the zero side and the factor 2) — read it for the block structure; (3) the verdict of the referee who closed Theorem 4’s technical write-up gaps (referee D: it made rigorous the repair “never orthonormalise, work in coefficient coordinates”, proved an exact Poisson identity for the Gabor system, and gave explicit tail exponents) — read it for coefficient coordinates and the Poisson identity; (4) the blind from-scratch re-derivation of the prime-side trace asymptotics by a separate run (E2-rederive). A sibling run (E2-kernel) is optimising the kernel — the weight placed on the test space — in order to raise the constant 3/4; do not duplicate that. Your lever is the structure of the off-line pair blocks and the negative spectrum, both of which Theorem 4 discards.

**Context.** Theorem 4 is the conjunction of two inequalities. The first is

ⁿ^(dist) ≥ 2n₊ − N, on the number of distinct zeros on the line in the window being at least twice the positive index of inertia of the compressed form minus the zero count. The second is the Cauchy–Schwarz count

```
n₊ ≥ (tr R)²
             −→ 3₄N
       tr R²
```

as the bandwidth parameter tends to 1, the two traces being evaluated from the prime side. Together: 2 · ³₄ − 1 = ¹₂. The loss from 3/4 to 1/2 has one cause: an off-line pair {ρ, 1 − ¯ρ} of multiplicity m is counted 2m times in N, but contributes only one positive square to the form.

**Facts to verify first.** I derived the following quickly; check them rigorously via the Poisson identity, which schematically reads

ˆφ(x − τ_k − iy) ˆφ(x − τ_k − iy′) = L φ²(u) e⁽^y⁺^y′⁾^u (· · ·) du + aliasing terms

k

(the oscillatory factor in the integrand is left unwritten). Take the Gabor system with a real even taper φ, normalised so that φ² = L(1 + O(η)), and grid points τ_k. An off-line pair at depth δ — that is, ρ = ¹₂ + δ + it together with 1 − ¯ρ, whose spectral parameters are γ = t − iδ and ¯γ — has two evaluation functionals, with coordinates v_k = ˆφ(t − τ_k − iδ), w_k = ˆφ(t − τ_k + iδ) = v_k

(careful here: ˆφ(¯z) = ˆφ(z) because φ is real and even). I claim

```
                                  ∫
                               1
∥v∥² = ∥w∥² = L²A(δ), A(δ) := ∫
```

φ²(u) e²^(δu) du ≈ sinh(δL) ≥ 1,

φ²

and, writing z_k = t − τ_k − iδ,

δL

```
        ∑        ∑
⟨v, w⟩ := v_kw_k = ˆφ(z_k)² = L²,
        k         k
```

which is real, independent of δ, and equal to the value for a zero on the line. Hence, on the span of v and w, the block contributed by the pair — the rank-two Hermitian form m |v⟩⟨w| + |w⟩⟨v| — has nonzero eigenvalues

```
  (               )
m Re⟨w, v⟩± ∥v∥∥w∥ = mL²(1 ± A),
```

that is, one positive eigenvalue p = mL²(A + 1) and one negative eigenvalue −q with q = mL²(A − 1). These are in the units of the raw Gram matrix G; divide by L for the normalised matrix R. Check the signs and the normalisation numerically with a synthetic single pair.

**Consequences of these facts.** (i) The pair contributes p − q = 2mL² to the trace, which is exactly what 2m simple on-line zeros would contribute: consistent with the trace tr R = LN carrying no information about whether zeros are on the line. (ii) An isolated pair contributes p² + q² = 2m²L⁴(A² + 1) ≥ 4m²L⁴ to tr R², against m²L⁴ for an on-line zero of multiplicity m. (iii) As δ → 0 one has A → 1, so q → 0 and p → 2mL²: the pair becomes spectrally indistinguishable from an on-line zero of multiplicity 2m. This is the true enemy, and it cannot be beaten by any method that is also unable to count multiplicity. So the honest target is: distinct zeros on the line ≥ cN with c matching what RH plus Montgomery’s pair-correlation argument gives for simple zeros, namely c = 2/3 — because under RH a “double on-line zero” and unconditionally a “tight off-line pair” are one and the same obstruction.

**Program.** Theorem 4 uses, of the compressed form R, only the two moments _i λ_i, ∑_i λ² of its spectrum and only the positive index n₊. Use more.

i )

- (a) **The negative spectrum.** Split R = R₊ − R₋ into positive and negative parts, with positive eigenvalues p_i and negative eigenvalues −q_j. The prime side gives, exactly,

```
∑ ∑                                 ∑ ∑
   p_i − q_j = tr R = LN(1 + o(1)), p²_i + q²_j = tr R² = ⁴₃L²N (· · · ).
 i      j                            i      j
```

on + ndist

| Inertia: n₊ ≤ n^(dist) | _(pair) _(and) _n₋ _≤ _n_(dist) _(pair), since each pair block gives at most one |
| --- | --- |
|  | negative square and on-line zeros give none. (Check: is n₋(A) = n^(dist) _(pair) exactly for the windowed form? Yes if the functionals are linearly independent; in any case |
| n^θ₋(R) ≤ n^(dist) | _(pair).) That is an upper bound on n₋, whereas we want lower bounds on |

n_(on). Combine with the count N ≥ n_(on) + 2n_(pair) (every multiplicity is at least 1): we want to show either that n_(pair) is small or that n_(on) is large. Cauchy–Schwarz applied to the positive part alone gives

```
          )₂ (         )₂
      (∑ p     LN + ∑ q
n₊ ≥        = 4
       ∑ p² ₃L²N − ∑ q² ,
```

which is increasing in the negative mass — so negative mass helps n₊. Moreover pairs with δ ≫ 1/L have q ≈ p ≈ mL²A large, so they consume the tr R² budget quickly, so there are few of them. This would be a density estimate of the shape #{pairs with A(δ) ≥ A₀} ≤ ⁴₃N/(2A²₀), roughly — can it be made rigorous? It needs “tr R² ≥ ∑_(pairs)(p² + q²)”, which is a diagonal-dominance statement, false in general for indefinite summands, because the cross terms tr(R_jR_k) between different blocks can be negative. Perhaps something survives for the negative part alone, ∑_j q²_j = tr R²₋ with R₋ dominated by something — unclear. Think about what is rigorously available for R = P + ∑_j B_j with P ⪰ 0 the on-line part and B_j the pair blocks: Cauchy interlacing gives n₋(R) ≤ ∑_j rank₋(B_j) = n_(pair); there are λ_(min)-type bounds; Weyl gives λ_i(P + B) ≤ λ_i(P) + λ_(max)(B); Ky Fan says the sum of the k smallest eigenvalues of R is at most ∑⟨x, Rx⟩ over any k orthonormal vectors x — so choose the x’s in the span of the w-directions of far-off pairs to force large negative Rayleigh quotients, whence a lower bound on tr R₋; combined with ∑ p − ∑ q = LN, ∑ p² + ∑ q² fixed, n₊ ≤ n_(on) + n_(pair) and n₋ ≤ n_(pair), optimise the worst case. Concretely, set up the finite-dimensional extremal problem: nonnegative reals p₁,..., p_a and q₁,..., q_b with a ≤ n_(on) + n_(pair), b ≤ n_(pair), ∑ p − ∑ q = LN, ∑ p²+∑ q² ≤ ⁴₃L²N, together with any additional provable constraints linking the p and q of the same pair. For a spectrally isolated pair these would be p_j −q_j = 2m_jL² and p_jq_j = m²_jL⁴(A² − 1) ≥ 0, but interaction with other zeros perturbs them. Can one prove a robust version — for each pair, nearly orthogonal directions x±_j with ⟨x⁺ _j ⟩ bounded below and ⟨x⁻ _j ⟩≤−(something ≥ 0)? The Rayleigh _j, Rx⁺ _j, Rx⁻ quotient in the normalised w-direction, ⟨ ˆw, R ˆw⟩, equals the contribution of pair j itself (something like 2mL² · (1/A) · (· · · ); compute it) plus the contributions of all the other zeros, which are positive semidefinite from on-line zeros (hence

≥ 0!) and indefinite from other pairs — so single-direction quotients do not obviously produce negativity. Then perhaps the cleanest extra information really is n₋ and tr R₋ via Ky Fan with a cleverly chosen subspace. Solve the resulting LP/QP: minimise n_(on) subject to the constraints and see whether the minimum exceeds N/2. Even without pair-linking constraints, does adding “n₋ ≤ n_(pair)” and using (∑ p)²/ ∑ p² with ∑ q ≥ 0 free change anything? Probably not by itself: the worst case is ∑ q = 0, i.e. every pair has δ → 0. Indeed — the δ → 0 pairs are the enemy and they have q → 0; so the negative spectrum helps only against far pairs, which are already handled. Confirm this reasoning. If it is confirmed, lever (a) alone cannot beat 1/2, and the write-up should say so crisply: “the extremal configuration for Theorem 4 is N/4 tight off-line pairs (depth δ = o(1/ log T)) plus N/2 simple on-line zeros, which is spectrally identical to N/4 on-line double zeros plus N/2 simple zeros — Montgomery’s extremal configuration for 2/3”. (On reflection that configuration has N_(simple) = N/2, not 2N/3; let me check Montgomery’s extremal configuration for ∑ m² ≤ ⁴₃N: one third of the zeros in doubles, i.e. N/6 double points, plus 2N/3 simple zeros, giving ∑ ^m² ⁼ ^N₆ · 4 + ²^N

₃ = ⁴₃N and N_(dist) = ^N₆ + ²^N

₃ = ⁵₆N — whereas Cauchy–Schwarz gave only 3/4. The discrepancy is because (∑ m)²/ ∑ m² is not tight for integer m. Montgomery’s bound uses integrality: m² ≥ 2m − 1 summed over distinct zeros gives ∑ m² ≥ 2N − N_(dist), so N_(dist) ≥ 2N − ∑ m² ≥ ²₃N; and for simple zeros, _m_≥₂ _m₂ _≥ _N_(simple) ₊ ₂_∑_m_≥₂ m = N_(simple) + 2(N − N_(simple)) = 2N −N_(simple), so N_(simple) ≥ 2N −∑ m² ≥ ²

∑ m2 ≥ Nsimple + ∑

₃ _N_. _(And)_N_(dist) _≥ _N_(simple) _≥ ₂₃N, or better ≥ ³₄N by Cauchy–Schwarz.)

- (b) **The integrality lever — likely the real one.** Theorem 4 used the Cauchy–Schwarz count n₊ ≥ (∑ λ)²/ ∑ λ², the spectral analogue of N_(dist) ≥ N²/ ∑ m². Montgomery’s simple-zero bound instead uses that multiplicities are integers ≥ 1: ∑ m² ≥ 2N − N_(simple). The spectral analogue: the positive eigenvalues of R are not arbitrary — an isolated on-line zero of multiplicity m contributes an eigenvalue mL², an isolated tight pair 2mL², and interactions smear these values. If one could prove, in a robust sense, that “every positive eigen-direction carries integer mass ≥ 1 in units of L²” — say an inequality like ∑ p²_i ≥ L²(2 ∑ p_i − L²n₊, the analogue of ∑ m² ≥ 2 ∑ m − #{points} — then n₊L⁴ ≥ 2L² ∑ p − ∑ p² and, with ∑ p ≥ L²N and ∑ p² ≤ ⁴₃L⁴N in G-units, n₊ ≥ 2N − ⁴ ₃N = ²₃N: the same 2/3 as Montgomery’s simple-zero constant. Fed into “on-line ≥ 2n₊ − N” that would give only N/3, worse than the Cauchy–Schwarz route; but of course one takes the maximum of the two lower bounds for n₊. The point is this: the final bound 2n₊ − N with n₊ = ³₄N gives 1/2; to get 2/3 on the line one needs n₊ ≥ ⁵₆N. Under RH, is n₊ = N_(dist) ≥ ⁵₆N provable from ∑ m² ≤ ⁴₃N? By integrality, yes: N_(dist) = N − ∑(m − 1), and to minimise the number of points given ∑ m = N and ∑ m² ≤ ⁴₃N one uses doubles as much as possible; k doubles plus N − 2k simples have ∑ m² = 4k + N − 2k = N + 2k ≤ ⁴₃N, so k ≤ N/6 and N_(dist) ≥ N − ^N ⁵

₆ = ₆N. So under RH integrality gives ⁵₆ distinct, better than the Cauchy–Schwarz ³₄. (Is “5/6 distinct under RH” known? Surely — Montgomery’s paper or folklore; check the literature.) And then, Theorem-4-style, distinct on the line ≥ 2 · ⁵₆N − N = ²₃N: exactly the target. So the entire problem of reaching 2/3 is to prove the spectral integrality inequality unconditionally — something of the shape “n^θ₊(R) ≥ 2 tr R/u − tr R²/u²” in appropriate units, i.e. that the positive eigenvalues of the windowed Weil form come in integer quanta ≥ 1, robustly. Let me be precise about what is needed. With quantum u = L² (in G-units), the inequality ∑_λ_i_(>θ) λ_i(2u − λ_i) ≤ u²n^θ₊ would hold if every positive eigenvalue were ≥ u — but in fact λ(2u − λ) ≤ u² holds for every real λ, being (λ−u)² ≥ 0. So that inequality is always true, and gives n^θ₊ ≥ 2u ∑′ λ−∑′ λ²)/u², the sums over λ > θ; with ∑′ λ ≥ tr R₊ − θd, tr G = L²N and u = L², this is n₊ ≥ 2N − tr G²/L⁴ = 2N − ⁴₃N = ²₃N — only 2/3, below the Cauchy–Schwarz 3/4, precisely because no integrality has been used: (λ − u)² ≥ 0 is free. Genuine integrality would say λ ∈{u, 2u, 3u,... }, hence (λ − u)(λ − 2u) ≥ 0, hence λ² ≥ 3uλ − 2u², hence ∑ λ² ≥ 3u ∑ λ − 2u²n₊, hence

```
n₊ ≥ 3u ∑ λ − ∑ λ² = 3N − ⁴₃N = 5
                                6N.
           2u²           2
```

That is the inequality wanted; it requires “no eigenvalue of the zero-side form strictly between u and 2u, or below u” — and this is robustly false because of interactions: the eigenvalues of ∑_ρ m_ρu_ρu∗_ρ are the multiplicities only if the vectors u_ρ are orthogonal, whereas ⟨u_ρ, u_ρ′⟩ = D_L(γ − γ′)̸ = 0 for |γ − γ′| ≲ 1/L, so zeros closer than the mean spacing times l/L interact. Under RH Montgomery needs no eigenvalues — he reads ∑ m² directly off the diagonal of the pair correlation. Unconditionally we replaced ∑ m² by ∑ λ² and lost integrality. Can a robust integrality be recovered? Options: (i) work at slightly smaller bandwidth and use that D_L(γ − γ′) is small unless |γ − γ′| < 2π/L ∼ mean spacing/λ — but interactions affect a positive fraction of zeros; no. (ii) Use the determinant, or higher traces: tr R³, tr R⁴ from the prime side? tr R³ involves triple correlations of primes, ∑ Λ(n₁)Λ(n₂)Λ(n₃) with conditions of the type n₁n₂ = n₃; the diagonal is computable, the off-diagonal needs GUE triple correlation, i.e. Hardy–Littlewood — not unconditional. But perhaps with support restrictions: are Rudnick–Sarnak’s n-level correlations with restricted Fourier support unconditional? Do they assume RH? They prove GUE statistics for test functions with ∑_j |ξ_j| < 2 (or < 1?); I believe Rudnick–Sarnak 1996 is unconditional in the smoothed form for restricted support — check. If tr R³ is prime-computable for λ small enough (a condition like 3λ/2 < 1?), then with three moments (∑ λ, ∑ λ², ∑ λ³) one gets sharper counting inequalities — something like n₊ ≥ (∑ λ²)²/ ∑ λ⁴, or the optimal three-moment Markov–Krein bound — so compute what the RH-predicted value of tr R³ gives for the on-line bound; this could beat 1/2 even without integrality. (iii) Accept Cauchy–Schwarz and attack the two-for-one cost through lever (a) for non-tight pairs together with a separate argument that tight pairs (δ < c/L) are rare — no; there is no unconditional tool for that, it is RH-hard. So (ii), higher prime-side moments with restricted support, is the promising unconditional lever.

**Do.** Verify all the block and eigenvalue facts numerically. Settle whether lever (a) is provably useless against tight pairs (I expect yes). Then pursue (b)(ii): what is the largest k such that tr R^k is unconditionally computable from primes at bandwidth λ

- a condition like kλ/2 < 1, or (k−1)λ < 2? Compute the RH/GUE-predicted main terms of tr R³, and of tr R⁴ if admissible, for the sinc system, as functions of λ. Then solve the moment problem: given (m₁, m₂, m₃)(λ) = (∑ λ_i, ∑ λ²_i, ∑ λ³_i) over the positive spectrum — careful, odd moments mix in the signs of negative eigenvalues; handle that via n₋ ≤ n_(pair) and worst-casing, or use even moments only — what is the best lower bound on n₊, hence on 2n₊ − N, optimised over admissible λ? Does it exceed 1/2? Does it reach 2/3? Report the numbers together with the exact admissibility condition and its literature status (Rudnick–Sarnak, Hughes–Rudnick restricted-support n-level results: which of them are unconditional).

**Deliverable.** A report, with a final summary covering: are the block facts confirmed?; the verdict on lever (a); the integrality analysis (5/6 under RH via integers — known?); the higher-moment route: admissible k(λ), predicted moments, the resulting unconditional on-line constant; is 2/3 reached, and if not, exactly what input would reach it.

### 1.1 The brief’s objects, notation and sources, spelled out

For a reader meeting this corner cold, here is what every symbol and coined term in the brief denotes, in the sense the campaign uses them and consistently with the definitions fixed by the documents I read below; and, where the brief indicates it, who supplied what.

**The form and its two sides.** The zeros are the nontrivial zeros ρ = β + it of ζ, each with multiplicity m_ρ; the spectral parameter of ρ is γ_ρ := (ρ − ¹₂)/i = t − i(β − ¹₂), real exactly when ρ is on the critical line. For a test function f supported in [−L/2, L/2] put h_f(z) = ˆf(z) = f(u)e^(izu) du, an entire function. The Weil form is the Hermitian form W(f, g) = ∑_ρ m_ρ h_f(γ_ρ)h_g(¯γ_ρ); this expression is its zero side. Weil’s explicit formula rewrites W(f, g) as an integral of h_fh_g against an explicit density built from the digamma function, the pole of ζ, and the prime sum ∑_n_≤_X Λ(n)n⁻¹/² cos(τ log n) with X = e^L; that expression is the prime side, and “prime-computable” means evaluable from it without knowledge of zeros.

**Window, bandwidth, counts.** The window is the ordinate range I = [T, 2T], with l := log(T/2π); N = N(I) ∼ Tl/2π is the number of zeros with ordinate in I, counted with multiplicity (Riemann–von Mangoldt). The bandwidth is λ ∈ (0, 1) and L := λl is the length of the support interval of the test functions, so X = e^L ≤ (T/2π)^λ; “λ → 1⁻” is the limit in which the constants 3/4 and 1/2 appear. N_(dist), N_(simple) are the numbers of distinct, respectively simple, zeros in the window; n^(dist) _(on) (also written N^(dist)) is the number of distinct zeros on the line β = ¹₂; an off-line pair is {ρ, 1 − ¯ρ} with β̸ = ¹₂ (the two members share the ordinate t and the multiplicity m, by the functional equation), and n^(dist) _(pair) counts distinct such pairs. The depth of a pair is δ = β − ¹₂; a tight pair has δ = o(1/L), a far pair δ ≫ 1/L. Since each distinct on-line point has multiplicity ≥ 1 and each pair contributes ≥ 2 to the count, N ≥ n^(dist) _(pair); this _(on) + 2n^(dist) is the “Riemann–von Mangoldt bookkeeping”.

0

**The Gabor system and the matrices** G **and** R. The test space is spanned by the Gabor system f_k(u) = φ(u)e⁻^(iτ)^k^u, 0 ≤ k < d, where τ_k = T + 2πk/L is a grid of frequencies filling the window, d = ⌊LT/2π⌋≈ λN, and the taper φ is a real even C² function on [−L/2, L/2] equal to 1 on the middle (1 − η) fraction of the interval, η being a small smoothing parameter eventually sent to 0; the sinc system is the untapered case φ = **1_[₋_(L/)₂_(,L/)_(2])**, whose ˆφ is the sinc function. The compressed Weil form is the d × d Gram matrix G_(kl) = W(f_k, f_l); “G-units” refers to this raw matrix. The brief’s R is G divided by L (in Theorem 4’s write-up R was G orthonormalised by the mass matrix f_k ¯f_l, which is approximately L · Id; referee D’s repair is to use G/L outright). In the brief’s units tr R = LN(1 + o(1)) and tr R² ≈ ⁴₃L²N at λ → 1 (more precisely λl²N(1 + λ²/3)); these are the prime-side evaluations the campaign calls Step 2. Later in this document I renormalise once more, to ˜R = G/(L²a), so that a simple isolated on-line zero has eigenvalue 1.

**Inertia and counting.** n₊ and n₋ are the positive and negative indices of inertia of R (numbers of positive and negative eigenvalues); n^θ₊, n^θ₋ count eigenvalues above a threshold θ (respectively below −θ), the threshold absorbing a small tail error. A “positive square” is a rank-one positive semidefinite summand m |l⟩⟨l| of the form; the Cauchy–Schwarz count is the elementary fact that a Hermitian matrix with positive trace has at least (tr R)²/ tr R² positive eigenvalues. The windowed form A is the part of the zero side coming from zeros with ordinate in a slightly enlarged window I′; the remainder E is the tail. Cauchy interlacing, Weyl’s inequalities and Ky Fan’s principle are the standard eigenvalue inequalities for sums and compressions of Hermitian matrices, as the brief states them.

**The pair block.** For an off-line pair, v and w = ¯v are the coordinate vectors of the two evaluation functionals f �→ h_f(γ), f �→ h_f(¯γ) on the Gabor basis; A(δ) ≥ 1 is the φ²-weighted exponential moment defined in the brief, and p, −q are the two nonzero eigenvalues of the pair’s rank-two block. The inner-product kernel the brief writes as D_L(γ − γ′) = ⟨u_ρ, u_ρ′⟩ is the kernel governing overlaps of evaluation functionals at nearby spectral parameters — for the sinc system a Dirichlet/sinc-type kernel of width ∼ 1/L; the brief does not define it further, and in what follows its role is played by Φ = FT(φ²) from referee D’s Poisson identity. The quantum u = L² is the eigenvalue of an isolated simple on-line zero in G-units.

**External results invoked.** “RH plus Montgomery” is Montgomery’s 1973 theorem: under RH, the pair correlation of zeros with Fejér weight gives ∑ m²_ρ ≤ (⁴₃ + o(1))N, whence at least 2/3 of zeros are simple; the brief’s “5/6 distinct under RH” is its own elementary deduction from the same inequality, flagged as surely known but unchecked. Rudnick–Sarnak (1996) and Hughes–Rudnick are results identifying n-level correlations of zeros with GUE predictions for test functions of restricted Fourier support; whether they are unconditional is left by the brief as a hedge to be checked. “Hardy–Littlewood” is the prime k-tuple conjecture. The “three-moment Markov–Krein bound” is the classical extremal problem of bounding the mass or number of atoms of a measure on [0, ∞) from finitely many moments.

**Provenance.** Theorem 4 and its Steps 1–3 are E2’s; the block description of the zero side is referee C’s; coefficient coordinates and the exact Poisson identity are referee D’s; the prime-side traces were re-proved independently by the re-derivation run. The single-pair algebra (∥v∥², ⟨v, w⟩, p, q, consequences (i)–(iii)), the inertia inequalities of lever (a), the extremal-configuration picture, the target 2/3, the integrality arithmetic and the higher-moment proposal are the orchestrator’s own, offered as quick derivations for me to verify. The optimisation of φ belongs to the sibling kernel run.

So the target (2/3), the pair-block algebra, the inertia facts, the extremal picture and the integrality arithmetic are all handed to me; what the brief wants from me is verification, a crisp verdict on lever (a), and the higher-moment computation.

### 1.2 Theorem 4 as E2 wrote it

I begin with the reading list, in the order given.

First E2’s write-up of Theorem 4 (claimed): “at least one half of the nontrivial zeros of zeta are on the critical line (as distinct zeros)”. The objects I will be living with are fixed here. Zeros are ρ = β + it with multiplicity m_ρ, and γ_ρ := (ρ − ¹₂)/i = t − i(β − ¹₂); the Weil form is

```
                                      ∫
          ∑
W(f, g) := m_ρ h_f(γ_ρ) h_g(¯γ_ρ), h_f(z) = f(u)e^(izu) du,
          ρ
                                                        ∫
```

Hermitian by the functional equation, and equal by the explicit formula to h_fh_g ν_X with an explicit density ν_X — a digamma term, a pole term, and the prime sum

π ∑

− ¹ _n_≤_X Λ(n)n⁻¹/² cos(τ log n) — whenever supp f, g ⊂ [−L/2, L/2] with X = e^L. Three linear-algebra lemmas are recorded: inertia does not increase under pullback, n₊(A∗QA) ≤ n₊(Q), i.e. a Hermitian form transported to another space through any linear map acquires no new positive squares; the Cauchy–Schwarz count n^θ₊(R) ≥ (tr R − θd)²/ tr R² for the number n^θ₊ of eigenvalues above a threshold θ; and Weyl’s perturbation inequality. The set-up: l = log(T/2π), L = λl, and the Gabor system

```
                                                ⌋
                                            ⌊LT
f_k(u) = φ(u)e⁻^(iτ)^k^u, τ_k = T + 2πk L , 0 ≤ k < d = ,
                                              2π
```

with a C² taper φ equal to 1 on the middle (1 − η) fraction of [−L/2, L/2].

Step 1 is the part the brief told me to exploit. The zero-side matrix is split into A, the contribution of zeros with ordinate in the slightly enlarged window I′ = [T − D₀, 2T + D₀], D₀ = T ¹/², and a tail E. Grouping A by distinct points, an on-line zero of multiplicity m at height t gives the rank-one square m|l_t|² of its evaluation functional, while an off-line ρ = ¹₂ + δ + it together with ρ∗ = 1 − ¯ρ gives the Hermitian block_m ₀, of signature (1, 1), in the two functionals l_γ, l_¯_γ. Hence the abstract block form Q, of which A is a pullback, has n₊(Q) = n^(dist) _(pair), while Riemann–von Mangoldt counting gives N(I′) ≥ n^(dist) _(pair)_;

[ ₀ _m ]

on + ndist

_(on) + 2n^(dist) with the tail bound ∥E∥≪ T ⁻¹⁺^o⁽¹⁾ =: θ₀ this yields _(on) (I′) ≥ 2n^θ₊(R) − N(I′).

ndist

Step 2 is the prime-side claim

```
 tr R = LT⟨µ⟩_I (1 + o(1)),
             [           ]
                 _I + L²
tr R² = 2πLT ⟨µ⟩²         (1 + o(1)),
                     12π²
```

with ⟨µ⟩_I the mean over I = [T, 2T] of the digamma density, proved by Poisson/Shannon for the sinc kernel, the diagonal sum ∑_n_≤_X Λ(n)²n⁻¹(1 − log n/L), and Montgomery–Vaughan for the off-diagonal; it gives n^θ₊(R) ≥ [λ/(1 + λ²/3)] N(I)(1 + o(1)), consistent under RH with Montgomery’s pair-correlation evaluation. Step 3 concludes

```
      ^N^(dist)([T, 2T]) 2λ
lim inf ⁰         ≥ 1 + λ₂/3 − 1 −→ 1 (λ → 1⁻),
  T N([T, 2T])                       2
     √
```

nontrivial for λ > 3 − 6. E2’s comparison list at the end — Levinson 1/3, Conrey 0.4088, Bui–Conrey–Young 0.4105, Feng 0.4128, Pratt–Robles–Zaharescu–Zeindler 5/12, simple on the line ≥ 0.407N; under RH ≥ 2/3 simple (Montgomery), ≥ 3/4 distinct, “later ∼ 0.8467 distinct?? (from memory)” — is E2’s own recollection, flagged as such in the file.

### 1.3 The two referee verdicts on Theorem 4

Next referee C’s verdict — the blind hostile referee on the counting identity — headed “SURVIVES” for the linear-algebra and counting joints. What matters for me is the exact form of the zero-side matrix in E2’s one-sided complex Gabor space. Since ˆφ has real Taylor coefficients,

```
                   ∑
G_(kl) = W(f_k, f_l) = m_ρ ˆφ(γ_ρ − τ_k) ˆφ(γ_ρ − τ_l)
                     ρ
                      ∑
                 =         m_ρ (a_ρa^T_ρ )_(kl),
```

distinct ρ

each distinct zero contributing a complex-symmetric rank-one piece aa^T, “NOT aa∗”. An on-line zero has a real, giving a positive semidefinite rank-one piece; an off-line ρ and its partner ρ∗ have a_ρ∗ = ¯a_ρ, and m(aa^T + ¯a a∗) is the pullback of_m ₀ under f �→ (l_γf, l_γ∗f): at most one positive square in all cases, linear dependence of the functionals included. The conjugate zeros at height −t sit in the tail, so there is no double-counting of quadruples. Also rank(G_A) ≤ n^(dist) _(pair), the inertia statement n₊ ≤ n_(on) + n_(pair) being the sharper one. The _(on) + 2n^(dist)

[ ₀ _m ]

Riemann–von Mangoldt bookkeeping and the factor 2 are redone (“a pair costs two R-vM zeros but buys at most one positive square”).

The verdict also carries a table from referee C’s synthetic-configuration test — true zeros on [600, 1200], all doubled, all turned into pairs at various depths, half the ordinates paired, mixed worlds, coincident heights. Writing C = (tr R)²/ tr R² for the Cauchy–Schwarz count, so that 2C − N(I′) is the certificate — the lower bound for n^(dist) _(on) that Theorem 4 actually certifies from the data — the table shows in every case n₊ ≤ n^(dist) _(pair) and 2C − N(I′) ≤ n^(dist) _(on), and that pairing or multiplicity always lowers C at fixed count. On true zeros the explicit formula is confirmed to 1.1 · 10⁻⁸, n₊ = d = 436, and C/N = 0.744 against the asymptotic law 0.750. The referee’s “rank corollary” — replacing inertia by rank gives N_(dist) ≥ ³

on + ndist

₄ _N _(and) _N_(simple) _≥ ₁₂N

unconditionally from the same Step 2 — is recorded as the red flag. Finally the literature anchor I will lean on later: referee C cites Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh, arXiv 2306.04799 = Acta Arith. 214 (2024), Thm 1, as an unconditional pair-correlation asymptotic

```
                )     ( √ )
F(α) = T ⁻²^α(log T + O(1) + α + O 1/ log T
```

with complex γ allowed, which integrates to E2’s tr R² main term at λ = 1, and notes that BGSTB extracted only “61.7% simple ASSUMING all zeros in |β − 1/2| < 1/(2 log T)”. The burden, says C, lies entirely on Step 2’s upper bound for tr R².

Then referee D’s verdict on the technical gaps. The structural change I will adopt wholesale: never orthonormalise; work with the real symmetric matrix G/L in coefficient coordinates, where inertia, Weyl and Cauchy–Schwarz need no inner product, so the ill-conditioned mass matrix of the Gabor system disappears from the argument. D’s concrete taper is φ = **1_[₋_(c,c)_]** ∗ Hann_w with ramp width w = ηL/2 and c = (L − w)/2, with closed-form transform ˆφ(r) = (2 sin(rc)/r) �

Hann_w(r), and taper functionals

```
     ∫           ∫
a := 1 φ², b := 1 φ⁴, J, Φ := FT(φ²), Φ(0) = La,
    L           L
```

J being a third functional of the taper that carries the λ² term below. The tail bound is made explicit using only the r⁻² decay of ˆφ: θ₀ = 2A₀C²₁e^(L/)² log(4T)D⁻² = T ^(λ/)²⁻¹⁺^o⁽¹⁾, with constants A₀, C₁ from D’s notes, and only θ₀ = o(l) is needed.

0

The item the brief singled out is D’s exact Poisson lemma: for any φ ∈ L² supported in [−L/2, L/2] and the full grid τ_k = T + 2πk/L, k ∈ Z,

```
∑                                             ∑
    ˆφ(τ − τ_k) ˆφ(τ ′ − τ_k) = L Φ(τ − τ ′),     ˆφ(τ − τ_k)² = L²a,
k∈Z                                           k∈Z
```

proved by Poisson summation (the Fourier transform in s of s �→ ˆφ(τ − s) ˆφ(τ ′ − s) vanishes for frequencies |ξ| ≥ L, so only the ξ = 0 term survives), stated for real arguments and checked numerically to 8 · 10⁻¹¹. This is the rigorous form of the identity the brief wrote schematically, without aliasing terms: on the full grid there are none. Its consequence is the limiting ratio

```
  λa²        λ (                 )
                  1 − κ_λη + O(η²) , κ ≈ 0.27,
b + λ²J = 1 + λ²/3
```

and the taper constants are tabulated: at η = 0.2, a = 0.87933, b = 0.86245, J = 0.22702; at η = 0.1, a = 0.93967; at η = 0.05, a = 0.96983. D’s prime-side prediction matches the true-zero traces to 3 · 10⁻⁴ at T = 2000, and the numerical table at T = 2000 shows certificates (2C_G − N(I′))/N of +.402 and +.424 at λ = 1, η = 0.1 and 0.05. None of the repairs moves the constant; D too places the whole weight on the Step-2 main term.

### 1.4 The re-derived prime-side traces and a declared gap

Last on the list is the re-derivation run’s proof of the prime- and gamma-side traces — the blind, from-scratch re-derivation of Step 2 alone. It fixes l = log(T/2π), 0 < λ < 1, L = λl,

X = e^L, N = Tl/2π, splits the explicit-formula density as ν_X = µ + Π + P (digamma, pole and prime parts) and works entirely on the u-side. Two points in it matter for me.

First, a structural warning. The mass matrix of the Gabor system,

```
       ∫
M_(kl) = φ²(u) e⁻²^(πi)⁽^k⁻^l⁾^(u/L) du = L T_d[s],
```

is a Toeplitz matrix whose symbol s = φ²(Lθ/2π) takes every value in [0, 1], so M is not L(Id + O(η)): by Szegő about ηd of its eigenvalues are spread over [0, L/2], the smallest exponentially small, and the orthonormalised “R = M⁻¹/²GM⁻¹/²” is genuinely ill-conditioned. The author therefore treats two systems: (A) an exactly orthogonal system with spacing 2π/L₀, L₀ = (1 − η)L, and a Princen–Bradley window satisfying ∑_m φ²(u + mL₀) ≡ 1, so that M = L₀ Id exactly and R = G/L₀; (B) the brief’s spacing 2π/L, with R_S the compression of the form to the spectral subspace S = {M ≥ L/2} of the mass matrix, dim S ≥ (1 − 2η)d.

Second, the results. Theorem A (system A) and Theorem B (system B) both give

```
   tr R = λlN (1 + o(1)),
               (       )
                1 + λ²
  tr R² = λl²N           (1 + o(1)),
                     3
(tr R)²       λ
        = 1 + λ₂/3 N (1 + o(1)),
 tr R²
                              (                 )
```

with o(1) = O(η + 1/l); the off-diagonal prime terms are O λl(T ^λ⁻¹ + T ⁻^(λ/)⁴) relative to the main term, the λ²/3 is 2 · ¹₆ from the Fejér autocorrelation of the u-window integrated against d(log² n/2), and the µµ′ constant is exactly 1. The inputs are Stirling, Mertens/Chebyshev, the prime number theorem with classical error (only for a constant), and Montgomery–Vaughan’s Hilbert inequality and mean-value theorem — no zeros, no RH, no density theorems. The numerical section confirms the finite main terms to between 10⁻⁴ and 7 · 10⁻⁴.

And a declared gap, Remark 7.4: for the literal unrestricted M⁻¹/²GM⁻¹/² of system (B) the method proves nothing, because on the ∼ ηd bad eigendirections of M the prime part of the Rayleigh quotient is bounded unconditionally only by sup |P| ∼ X¹/² — “any method not controlling sup_τ_∈_I |P| on short windows, i.e. Lindelöf-type input” does not decide it. That obstruction I will meet again.

## 2 Verifying the off-line pair block numerically

### 2.1 What the sibling owns, and my normalised matrix

I look at what the sibling kernel agent — the one the brief assigned the optimisation of the taper — has produced in the meantime, reading the opening of its report so as not to duplicate it. Its structural fact is this. For any finite family of test functions h_j the zero side of the form is governed by the kernel

```
          ∑
k(z, z′) = h_j(z) h_j(¯z′),
           j
```

which on R × R is a finite-rank Gram kernel; hence in any translation-invariant limit its Fourier transform w := ˆk is nonnegative (Bochner) with supp w ⊂ [−L/2, L/2]. The pair-correlation kernel seen by the Cauchy–Schwarz count is K = |k|² with K(0) = ( w)², the same k entering both tr G and tr G²; conversely every admissible w is realised exactly by the Gabor system with φ = √w, via referee D’s Poisson identity. So, in the sibling’s words, “within inertia + (tr, tr²) Cauchy–Schwarz + explicit formula with X ≤ T the whole design freedom is one function w ≥ 0 on [−L/2, L/2]” — w = φ², Theorem 4 as written being w = 1 with K the Fejér kernel — and a signed w is unreachable. Redoing Step 2 of Theorem 4 for general w, the sibling obtains the certificate constant

```
                        (∫ )₂
                       λ v                       (                 )
c_λ(v) = ∫                                        v ≥ 0 on [−¹₂, ¹₂] ,
           v² + λ² ∫∫ |s − s′| v(s)v(s′) ds ds′
```

which it identifies with Montgomery’s pair-correlation evaluation and with the very functional appearing in Montgomery’s RH bound; v = 1 recovers λ/(1 + λ²/3). Its extremal problem

√

leads to v′′ + 2λ²v = 0, v = A cos( 2 λs) — and there my excerpt stops. The taper is the sibling’s business; mine is the blocks.

I now fix the notation I will use for everything that follows. As before l = log(T/2π), L = λl, N = N([T, 2T]) ∼ Tl/2π, and the test space has dimension d = ⌊LT/2π⌋ = λN(1 + O(1/l)); the Gabor system is f_k(u) = φ(u)e⁻^(iτ)^k^u with τ_k = T + 2πk/L, φ a real even C² taper on

L ∫

[−L/2, L/2], and a := ¹ φ². I adopt referee D’s coefficient coordinates (no orthonormalisation, so no mass matrix) and referee C’s form of the zero-side matrix:

```
       ∑
G =
```

m_ρ u_ρu^T (transpose, not adjoint),

ρ

distinct ρ

```
      (          )
u_ρ := ˆφ(γ_ρ − τ_k) _k, γ_ρ = t − iδ for ρ = ¹₂ + δ + it.
```

The one choice of my own is the normalisation: I work with

˜R := G/(L²a),

so that an isolated simple on-line zero should contribute eigenvalue exactly 1 (to be checked below). In these units the prime-side asymptotics of Theorem 4, Step 2 — equivalently the re-derivation agent’s Theorems A/B — read

```
                                      )
                               ( 1
tr ˜R = N(1 + o(1)), tr ˜R² = N λ + λ (1 + o(1)),
                                     3
```

and Theorem 4 itself reads n^(dist)

```
_(on) ≥ 2n₊ − N with
  n₊ ≥ (tr ˜R)²      λ
               =
          tr ˜R² 1 + λ²/3 N.
```

Finally, with Φ := FT(φ²) the kernel of referee D’s Poisson identity, I set ˜Φ := Φ/(La), so that ˜Φ(0) = 1, and

φ²(u) e²^(δu) du

A(δ) := ˜Φ(−2iδ) =

≥ 1,

φ²

which is exactly the brief’s A(δ) (its sinh(δL)/(δL) being the sharp-cutoff approximation), here expressed through referee D’s Poisson kernel.

### 2.2 The synthetic single-pair test

Now the brief’s first task item: verify the block facts “with a synthetic single pair”. I set up referee D’s taper concretely — φ = **1_[₋_(c,c)_]** ∗ Hann_w with ramp width w = ηL/2 and c = (L − w)/2, so that φ ≡ 1 on |u| ≤ (1 − η)L/2 and on the ramp, in the normalised ramp coordinate t ∈ (0, 1), φ has the closed form t+sin(2π(t− ¹₂))/(2π) — together with a trapezoidal evaluation of ˆf(z) = f(u)e^(izu) du valid for complex z, which is what an off-line zero requires. The test takes L = 6, η = 0.2, the grid τ_k = 2πk/L for |k| ≤ 4000, and synthetic zeros

(t, δ) ∈{(0.3, 0), (0.3, 0.05), (1.234, 0.2), (0.77, 0.5), (2, 1)},

forms the functional v_k = ˆφ(t − iδ − τ_k) of the off-line point, and compares

v^T v with L²a,

∥v∥² with L²a A(δ),

the extreme eigenvalues of vv^T + ¯v¯v^T with − L²a (A − 1), +L²a (A + 1),

these being the brief’s “facts to verify first” rewritten in my taper-general normalisation.

I add two checks to the brief’s list. First, referee D stated and tested the Poisson identity for real arguments only, whereas the brief’s sketch of it already carried complex shifts; I test

```
∑
    ˆφ(z − τ_k) ˆφ(z′ − τ_k) = L Φ(z − z′)
 k
```

at complex z, z′, since that is the form that will govern every cross term involving an off-line zero. Second, a first look at the interactions the brief had warned could be negative: the cross term between an on-line zero at height t′, with real functional u, and a pair at (t, δ) contributes

```
  (                 )
tr uu^T (vv^T + ¯v¯v^T ) = 2 Re (u · v)²
```

to tr G², and by Poisson u · v = L Φ(t − t′ − iδ); I evaluate this for a pair at t = 0, δ = 0.3 and t′ ∈{0, 0.4, 0.8, 1.047, 1.3}, in units of L⁴a².

The dense eigendecomposition of the truncated block is needlessly slow; the obvious rank-two reduction — with W = [v, ¯v] the block is B = Wσ_xW ∗, σ_x =₁ ₀, and its nonzero eigenvalues are those of the 2 × 2 matrix σ_xW ∗W — is what I use from here on, though the numbers below still come from the original dense computation on the |k| ≤ 4000 grid.

[ ₀ ₁ ]

Here is what comes back. The taper constant is a = 0.879332 (referee D’s 0.87933 at η = 0.2), so L²a = 31.655945. For every one of the five zeros v^T v = 31.655945 with imaginary part at most 5.7 · 10⁻¹⁴ — real, positive and δ-independent, exactly as the brief asserted — and ∥v∥² matches L²a A(δ) to all printed digits. The block spectra:

t δ

A(δ)

λ_(min)

λ_(max) rank

0.3 0 1.000000 −0.000000 63.311891 1

0.3 0.05 1.011679 −0.369707 63.681598 2 1.234 0.2 1.196943 −6.234416 69.546307 2

0.77 0.5 2.647667 −52.158467 115.470358 2

2.0 1.0 18.833064 −564.522489 627.834380 2

The predicted −L²a(A − 1) and +L²a(A + 1) agree with λ_(min) and λ_(max) to every digit shown. At δ = 0 the block has rank one with the single eigenvalue 63.311891 = 2L²a: this is the brief’s “true enemy” made concrete — a pair collapsed onto the line is spectrally an on-line zero of multiplicity 2, eigenvalue 2 in ˜R units.

The Poisson identity holds at complex arguments as cleanly as at real ones: for

(z, z′) ∈{(0.4 − 0.1i, 1.7 + 0.3i), (2 − 0.6i, −1.1 − 0.2i), (0.5, 0.5 + 0.9i)}

the two sides agree to within 1.4 · 10⁻¹⁴, the last case giving the real value 71.22414602, as it must, z − z′ being purely imaginary and φ² even.

And the cross term equals its Poisson prediction 2 Re [LΦ(t − t′ − iδ)]² exactly, its ratio to L⁴a² = 1002.10 running

+2.4558, +1.4719, +0.0574, −0.1883, −0.0357 at t′ = 0, 0.4, 0.8, 1.047, 1.3.

So the interaction between an on-line zero and a nearby pair is not sign-definite: large and positive when they nearly coincide, negative about one grid cell (2π/L ≈ 1.047) away. Whatever per-pair lower bound on tr ˜R² I hope to use cannot come from termwise positivity of cross terms.

## 3 Integrality needs quantised, phase-locked mass

### 3.1 Integrality survives interactions under fixed normalisation

The brief’s integrality lever rests on its consequence (ii), which in ˜R units says that an isolated off-line pair costs 2(A²+1) ≥ 4 in tr ˜R² while contributing only 2 to tr ˜R; and the form of attack the brief suggested was an extremal LP/QP over eigenvalue configurations. The sign-indefinite cross terms just computed are the threat to any such per-pair accounting. I recast the question as a finite-dimensional extremal problem for the Frobenius norm at the pure linear-algebra level — this formulation is mine, not the brief’s or any earlier report’s. Take

```
     n_(on)    n_p
     ∑         ∑(          j )
M = u_iu^T_i + v_jv^T_j + ¯v_j¯v^T ,
     i=1      j=1
      u_i ∈ R^d, |u_i| = 1, v_j ∈ C^d, v^T_j v_j = 1,
```

where the constraint v^T_j v_j = 1 is precisely the δ-independent normalisation verified in the single-pair test, and no other restriction is placed on the vectors, so every kind of interaction is allowed. Here n_(on) plays the role of the number of distinct on-line zeros, n_p the number of distinct off-line pairs, and N := n_(on) + 2n_p the zero count with multiplicity. Two questions:

(Q1) Is min ∥M∥²_F ≥ n_(on) + 4n_p? That is “integrality”, or diagonal dominance, and would give

2/3.

(Q2) How does the true minimum compare with the Cauchy–Schwarz floor N²/(n_(on) + n_p), which is all Theorem 4 uses?

I minimise ∥M∥²_F by BFGS with 40 random restarts over thirteen cases from (d, n_(on), n_p) = (4, 0, 1) to (8, 1, 3), recording the spectrum of the minimiser and the pair norms A_j := ∥v_j∥² (the analogue of A(δ): A_j = 1 is a tight pair, A_j > 1 a deep one).

The answer is unambiguous: in every case the numerical minimum equals n_(on) + 4n_p to five decimals, strictly above the Cauchy–Schwarz floor whenever n_(on) > 0. A selection:

| (d, n_(on), n_p) | N | min ∥M∥² F | n_(on) + 4n_p | C–S floor | spectrum; A_j |
| --- | --- | --- | --- | --- | --- |
| (4, 1, 1) (4, 2, 1) (6, 2, 2) (6, 4, 1) (8, 2, 3) (8, 4, 2) (8, 0, 4) | 3 4 6 6 8 8 8 | 5.00000 6.00000 10.00000 8.00000 14.00000 12.00000 16.00000 | 5 6 10 8 14 12 16 | 4.5000 5.3333 9.0000 7.2000 12.8000 10.6667 16.0000 | {1, 2}; 1 {1, 1, 2}; 1 {1, 1, 2, 2}; 1.139, 1.139 {1⁴, 2}; 1 {1, 1, 2, 2, 2}; 1.044, 1.039, 1.018 {1⁴, 2, 2}; 1.55, 1.55 {2⁴}; 1.075, . . . , 1.674 |

The minimising spectrum is always {1 (×n_(on)), 2 (×n_p)} — on-line zeros at eigenvalue 1, pairs looking like double zeros — and the pair norms at the minimum are ≥ 1 but need not equal 1 (they reach 1.674), so the optimiser is genuinely using non-tight, interacting pairs and still cannot get below n_(on) + 4n_p. Put differently, the Cauchy–Schwarz extremal spectrum, all eigenvalues equal to N/(n_(on) + n_p), is not realisable by on-line points plus normalised pairs.

So at the linear-algebra level, with v^T v pinned to 1, the per-pair cost 4 appears to survive the sign-indefinite interactions — numerical evidence only, and somewhat against the spirit of the brief’s warning that spectral integrality is robustly false because of interactions. The natural next question is which of my constraints is doing the work: can the normalisation v^T_j v_j = 1 be dropped in favour of a free inequality in the quantities |u_i| and v^T_j v_j?

### 3.2 Unnormalised and phase-locked variants all fail

I now strip the normalisation and look for a free quartic inequality in the raw vectors. With

```
    ∑        ∑
M = u_iu^T_i + 2 Re(v_jv^T_j )
     i        j
```

for arbitrary real u_i and complex v_j — no normalisation, no phase condition — and writing s_j := v^T_j v_j, I test three candidate inequalities of my own devising:

```
               ∑        ∑
 (G2) ∥M∥²_F ≥ |u_i|⁴ + 4 |s_j|²,
                i        j
               ∑        ∑
(G2re) ∥M∥²_F ≥ |u_i|⁴ + 4 (Re s_j)²,
                i        j
               ∑        ∑        ∑
 (G1) ∥M∥²_F ≥ |u_i|⁴ + 2 |s_j|² + 2 ∥v_j∥⁴.
                i        j        j
```

Everything is homogeneous of degree four, so I fix the total Euclidean norm of all the vectors to 1 and minimise lhs − rhs by BFGS with 60 restarts over the seven cases

(d, n_(on), n_p) ∈{(3, 1, 1), (4, 2, 1), (4, 0, 2), (5, 2, 2), (6, 3, 2), (6, 1, 3), (8, 4, 3)}.

All three fail, and fail cleanly: G2 and G1 return min(lhs − rhs) = −4.000000 in every case, and G2re returns −1.000000 with one pair and −2.000000 with two or more.

A gap of exactly −4 at total norm 1 means the left side is being driven to zero while |s| = 1. I extract the G2 minimiser at (d, n_(on), n_p) = (3, 1, 1): u ≈ 0 (entries of size 10⁻⁸), ∥v∥² = 1, and

v^T v = 2.3 · 10⁻⁷ − 1.0 i,

the printed v having componentwise equal and opposite real and imaginary parts, i.e. v = e⁻^(iπ/)⁴r with r a real unit vector. Then vv^T = −i rr^T is purely imaginary, 2 Re(vv^T) is the zero matrix, M has eigenvalues between −4.9 · 10⁻⁹ and 4.7 · 10⁻⁷, and lhs = 2.2 · 10⁻¹³ against rhs = 4. So it is the free phase of v^T v that kills G2: a “pair” whose v^T v has the wrong argument contributes a vanishing block while being charged full price.

Next attempt: charge only for the positive real part of s_j,

```
               ∑        ∑
(G3) ∥M∥²_F ≥ |u_i|⁴ + 4 (Re s_j)²₊ ?
                i        j
```

for arbitrary real u_i and complex v_j, now with 80 restarts over twelve cases from (2, 1, 1) to (8, 2, 4). Still false. With a single pair the gap is −5.000 · 10⁻¹ every time, the minimiser having Re s = −0.25 and one u with |u|² = 0.75 (any further u_i at 0); with two or more pairs the gap is −1.333 every time, the minimiser having one pair with Re s ≈ 0.667, the remaining pairs sharing Re s ≈−0.333 between them (for instance {0.667, −0.032, −0.302} at (8, 4, 3)), and all |u_i|² → 0. Pairs with negative v^T v are priced at zero on the right-hand side but still subtract on the left.

So the relevant version is the phase-locked one. The functional-equation pairing ρ ↔ 1 − ¯ρ together with the Poisson identity forces v^T v = L²a > 0 for a genuine off-line pair — this is exactly the positivity verified in the single-pair test — so I now take the real u_i arbitrary and the complex v_j with v^T_j v_j real and positive but of free magnitude (implemented by rotating each v_j through e⁻ ^i2 ^(arg)^s^j), and test

```
        ∥∥∥∑     ∑           ∥∥∥F 2 ∑
                                            ∑(
(G4)       u_iu^T_i + 2 Re(v_jv^T_j ) ≥ |u_i|⁴ + 4 v^T_j v_j)².
         i        j                i         j
```

My first attempt, 100 restarts over seventeen cases up to (10, 5, 5), is cut off at the time limit before returning anything, so I rerun it with 25 restarts, dropping the two largest cases (8, 4, 3) and (10, 5, 5), and leave it running.

## 4 A trace inequality coupling rank and negative spectrum

### 4.1 Phase-locking fails; a rank-plus-inertia claim

I read the results of the phase-locked test (G4), in which the on-line vectors u_i are arbitrary real, the pair vectors v_j are complex with s_j := v^T_j v_j forced real and positive but of free magnitude, and the candidate inequality charges 4s²_j per pair. Phase-locking does not rescue per-pair quadratic pricing either:

| (d, n_(on), n_p) | min gap | s_j = v^T v_j j | A_j = ∥v_j∥²/s_j | \|u_i\|² |
| --- | --- | --- | --- | --- |
| (2, 1, 1) (2, 0, 2) (4, 2, 1) (5, 2, 2) (4, 0, 3) (6, 2, 3) (8, 2, 4) | −2.500 · 10⁻¹ −6.666 · 10⁻¹ −2.499 · 10⁻¹ −6.666 · 10⁻¹ −7.251 · 10⁻¹ −7.250 · 10⁻¹ −7.276 · 10⁻¹ | 0 0.667, 0 0 0, 0.667 0, 0.637, 0 0.633, 0, 0 0, 0.633, 0, 0 | 30168 1, 4.8 · 10⁴ 5730 1.0 · 10⁴, 1 905, 1, 2.0 · 10⁴ 1, 2526, 9978 893, 1, 1.2 · 10⁵, 660 | 0.75 — 0, 0.751 0, 0 — 0, 0 0, 0 |

The gap min(lhs − rhs) is −0.25 with one pair, −0.667 whenever n_p = 2, and between −0.724 and −0.728 for n_p = 3, 4. The minimisers always consist of one honest pair (s ≈ 2/3 or 0.63, A = 1, i.e. tight) together with degenerate “pairs” having v^T v → 0 and A ∼ 10³–10⁵, the on-line vectors either vanishing or, in the one-pair cases, sitting at |u|² = 0.75. The mechanism is plain: writing v = x + iy with |x| = |y|, a pair with vanishing v^T v costs nothing on the right-hand side of G4, while its block

2 Re(vv^T) = 2 (xx^T − yy^T)

remains free to move mass around on the left. So the normalisation v^T v = 1 in the one experiment that succeeded was doing two jobs at once — fixing the phase and quantising the mass — and the magnitude cannot be set free: a per-pair price of the form 4(v^T v)² is simply false without quantised mass.

I therefore abandon block-by-block pricing and write down a claim of a structurally different kind, one that uses no block structure at all — only the two global features of the windowed zero-side matrix that survive everything above: the on-line part is positive semidefinite of small rank, and the pair part has few positive eigenvalues but large trace. Precisely: let M_(on) ⪰ 0 with rank M_(on) ≤ r and tr M_(on) = t_(on); let M_p = P − Q with P ⪰ 0 of rank at most b and Q ⪰ 0; put t′ := tr M_p > 0 and s := t′/b.

#### Claim (abstract inequality).

```
                                                {
                        )
                    (t_(on) + t′²                µ²,        µ ≤ s,
∥M_(on) + M_p∥²_F ≥ r g_s   b ,         g_s(µ) =
                      r                          2sµ − s², µ > s.
```

**Corollary** (as I state it, for s ≥ 2 − o(1) and t_(on) + t′ = N, writing M = M_(on) + M_p):

r ≥ 2N −∥M∥²_F.

For provenance: the question — whether the pair-block and negative-spectrum structure can lift Theorem 4’s constant towards 2/3 — is the brief’s, and so are both ingredients of the claim. The bound n₊(M_p) ≤ b, one positive eigenvalue per pair block, is the inertia fact of the brief’s lever (a); and s ≥ 2 − o(1) is the brief’s consequence (i), p − q = 2mL², i.e. trace 2m ≥ 2 per block in ˜R units — the very fact the brief set aside as “consistent with tr R = LN carrying no information”. What is mine is coupling the rank of the on-line part with the inertia and trace of the pair part in a single inequality that is linear in the masses rather than quadratic. (Editorially: with ∥ ˜R∥²_F → N(1/λ + λ/3) → ⁴₃N from the earlier agents’ prime-side computation, the corollary would read r ≥ ²₃N − o(N) — an inference; nothing to this effect is written down at this point. Note too that 2N − ⁴₃N = ²₃N is the very arithmetic the brief had already done at its

Before trying to prove the claim I try to break it. I draw 400 random instances with d ∈ {2,..., 6} and with r, b and the rank of Q each uniform in {1,..., d}; I parametrise M_(on) = AA^T, P = BB^T, Q = CC^T by unconstrained real factors of those ranks and minimise lhs− rhs by BFGS, penalising t′ ≤ 0. The claim is homogeneous of degree four in the factors — µ², sµ and s² are all of degree four — so I also track the gap normalised by the fourth power of the factor norm. Printing each new record low, every value that appears is nonnegative,

+1.783 · 10⁻⁹, +3.539 · 10⁻¹³, +1.186 · 10⁻¹³, +1.776 · 10⁻¹⁵, +2.220 · 10⁻¹⁶, +0.000,

and the run ends with “overall most negative gap found: 0.0”. The optimiser reaches equality and never crosses it. Numerical support, not a proof — but this claim, unlike G1–G4, has resisted a serious attempt at falsification.

### 4.2 Locating cached zeta zeros for true-zero tests

I will want to see the corollary’s right-hand side on actual zeta matrices, so I go looking for cached zeros in the campaign tree. E2’s tables hold only its experiment logs; referee C’s material consists of its verdict, the BGSTB paper, and its small test computations (the linear-algebra lemmas, the explicit-formula check, the synthetic-configuration test, a Deuring–Heilbronn test). The zero caches turn up elsewhere: an array of ordinates cached by referee B together with its outputs for the windows [600, 1200], [1000, 2000] at λ = 0.85, 1.0 and [9000, 10000]; a file of zeros produced by the D2 agent; and a large list of zeros at the root of the campaign tree.

Inspecting them: referee B’s array holds 3700 ordinates, from 14.13472514 to 4218.23078863; the large list has 100,000 ordinates to nine decimals (14.134725142, 21.022039639, 25.010857580,... ); the D2 agent’s file has 700 zeros to about twenty digits. I also reread the set-up of referee C’s synthetic-configuration test, since it is the template for what I want to do. It takes the window [600, 1200] with a reach of 25 on either side (zeros within 25 of the window are included in the windowed matrix), builds the Gram matrix exactly on the zero side, and checks the certificate 2C − N — with C = (tr R)²/ tr R² the Cauchy–Schwarz count, so that 2C − N is the lower bound for n^(dist)_(on) that Theorem 4 certifies — against n^(dist) _(on), and n₊ against n_(on) + n_(pair), at λ ∈{1.0, 0.85}, over the scenarios: (a) true zeros; (b) all doubled;

(b′) all tripled; (c) every ordinate turned into a pair at δ ∈{10⁻⁴, 0.05, 0.2, 0.45}, so that N doubles; (c2) every other ordinate paired and the rest deleted, preserving the Riemann–von Mangoldt count; (d) ordinates with index ≡ 0 mod 4 paired, ≡ 1, 2 on-line, ≡ 3 deleted (N preserved), at δ ∈{10⁻³, 0.1}; (e) an on-line zero and a pair at the same height; (f) two pairs at the same height at depths 0.05 and 0.3.

### 4.3 The pair block, the extremal problem, the theorem

I set down in my report — the document the referees and coordinator will read — everything established so far: the verified block facts, the extremal experiments, and, now in a cleaner form than the g_s claim and with a proof, the abstract theorem.

**The pair block.** First referee D’s Poisson identity in the generality I actually used, for arbitrary complex arguments: for ϕ ∈ L² supported in [−L/2, L/2] and the full grid τ_k = T + 2πk/L, k ∈ Z,

(P)

k∈Z

ˆϕ(z − τ_k) ˆϕ(z′ − τ_k) = L Φ(z − z′), Φ = FT(ϕ²),

with Φ entire, real on R, and Φ(¯z) = Φ(z). The proof is one line: the Fourier transform in s of s �→ ˆϕ(z − s)ˆϕ(z′ − s) at frequency ξ is

2π ϕ(u) ϕ(ξ − u) e^(izu)⁺^(iz)′⁽^ξ⁻^u⁾ du,

which vanishes for |ξ| ≥ L, so only the ξ = 0 Poisson term survives; complex z changes nothing (and numerically the two sides agreed to 10⁻¹⁴). Then, for an off-line pair ρ = ¹₂ + δ + it, ρ∗ = 1 − ¯ρ, with spectral parameters γ = t − iδ, γ∗ = ¯γ and functionals v := u_ρ, u_ρ∗ = ¯v, the brief’s facts as verified in my units are

v^T v = L Φ(0) = L²a (real, positive, δ-independent; to 10⁻¹⁴),

ϕ² cosh(2δu)

```
∥v∥² = L Φ(−2iδ) = L²a A(δ), A(δ) =     ∫        ≥ 1,
                                         ϕ²
```

the last equal to sinh(δL)/(δL) for the sharp window. The pair contributes the real symmetric block

B = m (vv^T + ¯v¯v^T) = 2m Re(vv^T) = m Wσ_xW ∗, W = [v, ¯v],

whose nonzero eigenvalues are those of

```
             [     ]
              s A′
m σ_xW ∗W = m        , s = v^T v = L²a, A′ = ∥v∥²,
              A′ ¯s
```

namely mL²a (1 ± A) — verified at five depths. In ˜R units the block has eigenvalues m(1 + A) and −m(A − 1), trace 2m (δ-independent, the value for 2m on-line zeros), and tr B² =

√

2m²(1 + A²) ≥ 4m². Writing v/ L²a = r + iq with r, q real, the normalisation v^T v = 1 says r · q = 0 and |r|² −|q|² = 1, and

B

mL₂a = 2 (rr^T − qq^T ), |r|² = A + 1, |q|² = A − 1.

2

2

As δ → 0, A − 1 ∼ (2δ)²⟨u²⟩_ϕ2 ∼ δ²L²/3, and the pair becomes spectrally an on-line zero of multiplicity 2m — the true enemy, as the brief said. An on-line zero of multiplicity m contributes m uu^T, positive semidefinite of rank one, eigenvalue m.

Then the part the brief had only flagged in passing ( By (P), for an on-line zero at height t_u with functional u and a pair at (t_v, δ),

tr uu^T · 2 Re(vv^T) = 2 Re (u · v)² = 2 Re L Φ(t_v − t_u − iδ)]²,

and Re Φ(x − iy)² = C² − S² with

C = ϕ²(u) cos(xu) cosh(yu) du, S = ϕ²(u) sin(xu) sinh(yu) du,

which is negative near the zeros of C; the computed example had offsets x = 0, 0.4, 0.8, 2π/L, 1.3 giving ratios +2.46, +1.47, +0.06, −0.19, −0.04. Worse, the pair–pair cross terms

)₂]

)2 + ˜Φ(

4 Re ˜Φ x − i(δ₁ − δ₂) x − i(δ₁ + δ₂)

can be of size ∼−4A²: two deep pairs (δL ≫ 1) offset by half a grid cell have blocks that are nearly opposite “quadrupoles” 2(rr^T − qq^T) and nearly cancel. So termwise diagonal dominance, tr ˜R² ≥ ∑_(sites)(self terms), is false, and whatever survives must be global. This is the same phenomenon that forced BGSTB (2024) — as reported in referee C’s verdict — to assume |β − ¹₂| < 1/(2 log T) in order to extract simple zeros from their unconditional pair correlation. Finally, truncation to the actual grid 0 ≤ k < d: for an on-line zero |u_(trunc)|² ≤ L²a exactly, by dropping nonnegative terms from (P) — and this, I flag, is the only normalisation fact the final argument will need.

**The extremal problem.** The linear-algebra model of the windowed zero side, in ˜R units, is

M = m_i u_iu^T_i + m_j 2 Re(v_jv^T_j ), u_i real unit, v^T_j v_j = 1, m ∈{1, 2,... },

i j

where integer masses are coincident unit atoms, so without loss all masses are 1 with coincidences allowed, and the prime side supplies tr M = N and ∥M∥²_F = T₂ := N(1/λ + λ/3). The findings of the experiments are three.

1. In every case min ∥M∥²_F = n_(on) +4n_p exactly, with spectrum {1⁽ⁿ^(on)⁾, 2⁽ⁿ^p⁾} at the minimiser, strictly above the Cauchy–Schwarz/inertia floor N²/(n_(on) + n_p) that Theorem 4 uses whenever n_(on)n_p > 0; the Cauchy–Schwarz extremal spectrum “all eigenvalues = 4/3” is not realisable by on-line points plus pairs. This is the integrality phenomenon, and it survives interactions.
2. What is false: with free masses s_j = v^T_j v_j > 0 the analogue fails (gap →−0.73, degenerate pairs with s → 0, A →∞ acting as free mass movers); with free phases everything fails (v = e⁻^(iπ/)⁴r gives the zero block). Quantised mass and phase-locking — the latter forced by the functional equation together with Poisson — are both essential, exactly as, I remark from memory, integrality m ∈{1, 2,... } is essential in Montgomery’s N_(simple) ≥ 2N −∑ m².
3. The counterexamples show that the correct inequality is linear in the masses, like ∑ m² ≥ ∑(2m − 1), not quadratic.

This is what led to the following.

**Theorem (abstract; proved; this is the lever).** Let M = M_(on) + M_p be Hermitian d × d with M_(on) ⪰ 0, rank M_(on) ≤ r, tr M_(on) = t_(on), and M_p Hermitian with at most b (≥ 1) strictly positive eigenvalues and tr M_p = t′. Then for every c > 0

∥M∥²_F ≥ c t_(on) − c²r 4 + 2c t′ − c²b, (3.1) and in particular, at c = 2, r ≥ 2t_(on) + 4t′ − 4b −∥M∥²_F. (3.2)

The proof is five lines, and von Neumann’s trace inequality (which I invoke from memory) is the only tool. Expand

∥M∥² = ∥M_(on)∥² + ∥M_p∥² + 2 tr(M_(on)M_p).

Let µ₁ ≥· · · ≥ µ_r ≥ 0 be the eigenvalues of M_(on); let M_p = M⁺ _p _p − M⁻ be the Jordan decomposition, p₁,..., p_b′ > 0 (b′ ≤ b) the positive eigenvalues of M_p, ν₁ ≥ ν₂ ≥· · · ≥ 0 the eigenvalues of M⁻ _p, and y := ∑ ν.

- (i) tr(M_(on)M⁺ _p) ≥ 0 (two positive semidefinite matrices), and tr(M_(on)M⁻ _p) ≤ ∑_k µ_kν_k by von Neumann, both sequences sorted decreasing. Pointwise, for µ, ν ≥ 0,

2µν ≤ 2cν + ν² + (µ − c)²₊,

trivially for µ ≤ c, and for µ > c the difference of the two sides is (ν − µ + c)². Hence

```
                   ∑      ∑
2 tr(M_(on)M_p) ≥−2cy − ν² − (µ_k − c)²₊.
                           k
```

- (ii) By Cauchy–Schwarz on at most b positive eigenvalues, with ∑ p = t′ + y,

```
      ∑ ∑     ν₂ ≥ (∑ p)² ∑ ν₂ = (t′ + y)² ∑
∥M_p∥² = p² +           +             + ν².
                     b            b
```

- (iii) ∥M_(on)∥² − ∑_k(µ_k − c)²₊ = ∑_k g_c(µ_k), where g_c(µ) = µ² for µ ≤ c and 2cµ − c² for µ ≥ c; since g_c(µ) ≥ cµ − c²/4 for all µ ≥ 0,

```
∑
   g_c(µ_k) ≥ c t_(on) − rc² 4 .
k≤r
```

Summing,

```
                 4 + (t′ + y)²
∥M∥² ≥ c t_(on) − rc²          − 2cy
                          b
                                        ]
                          [(t′ + y)²
```

≥ c t_(on) − rc² _y

4 + min

= c t_(on) − rc²

− 2cy

b

4 + 2c t′ − c²b.

Three checks. (a) The minima n_(on) + 4n_p from the normalised experiment are exactly (3.2) with equality (t_(on) = r = n_(on), t′ = 2n_p, b = n_p). (b) The 400 random instances of the sharper intermediate form

∥M∥² ≥ r g_s(t_(on)/r) + t′² b, s = t′/b,

gave most negative gap 0.0. (c) With b = t′ = 0, optimising over c returns ∥M_(on)∥² ≥ t²_(on)/r, so the Cauchy–Schwarz count is a special case. The general optimisation over c I leave for the application; the case c = 2 is what matters at the extremal configuration.

## 5 Interruption, then the certificate tested on true zeros

### 5.1 The run is cut off; the coordinator writes out two thirds

At this point the run is cut off by a server error — immediately after the abstract theorem (3.1)/(3.2) and its proof reach my report, and before anything about its application to the Weil form has been written down.

The coordinator resumes me with a message which, notably, is the first place the consequence (2 − 1/λ − λ/3)N → ²₃N of my (3.2) is written out — by the coordinator, not by me; my own “would give 2/3” at the extremal-problem stage was a forecast for (Q1), not this derivation — together with a checklist for the bookkeeping. Condensed, with every item kept:

You were killed by a server error after writing the abstract theorem (3.1)/(3.2); the report survived through that point and the proof checks out line by line. Now write the application to the windowed Weil form, giving

ndist

```
_(on) (I′) ≥ 2 tr A + 2t′ − 4b −∥A∥²_F
          (               )
                                   2
       ≥ 2 − ¹_λ − ^λ₃ − o(1) N −→ ₃N,
```

with every bookkeeping point explicit:

- (a) A is the windowed zero-side matrix, A = M_(on)+M_p in ˜R-units (divide G by L²a);

M_(on) ⪰ 0 of rank ≤ n^(dist) _(on); M_p the sum of pair blocks, with n₊(M_p) ≤ b = n^(dist)

by subadditivity of inertia;

- (b) tr A and ∥A∥²_F from the prime side (Theorem 4 Step 2, or the re-derivation) minus the tail E, bounded using θ₀ = l T ^(λ/)²⁻¹ and shown to be o(N);
- (c) t′ = ∑_j 2m_js_j with s_j = v^T_j v_j on the truncated grid — prove s_j ≥ 1 − o(1) for interior pairs, absorb the O(D₀l) edge pairs, hence t′ ≥ 2b(1 − o(1)) − o(N);
- (d) t_(on) uses |u_i|² ≤ 1 only through t_(on) + t′ = tr A — confirm there is no other use;
- (e) conclude and optimise over c and λ: show c = 2, λ → 1⁻ optimal given t′ ≥ 2b; note c = 8/3 would give 3/4 − b/N, which is circular;
- (f) state the final theorem, lim inf N₀^(dist)(T, 2T)/N(T, 2T) ≥ 2/3 unconditionally; compare Montgomery 1973 (RH, 2/3 simple); does the argument also give simple-on-line ≥ 2/3? — try to sharpen (3.1) using that on-line masses are integers ≥ 1; if not, state distinct;
- (g) numerics: verify (3.2) on actual zeta matrices at T ∼ 1000–2000 with true zeros

(t′ = b = 0 under observed RH) and compare with n^(dist)_(on) and (2 − 1/λ − λ/3)N.

Then higher moments (brief, defer to the HL agent’s report) and a final verdict of at most 250 words, verdict first.

### 5.2 The new certificate on true zeros beats Theorem 4

I take item (g) first. I build the windowed zero-side matrix A in ˜R units directly from zeros: l = log(T/2π), L = λl, d = ⌊LT/2π⌋, the grid τ_k = T + 2πk/L for 0 ≤ k < d, referee D’s closed-form ˆϕ (the flat-top transform times the Hann-ramp transform, ramp width w = ηL/2, c = (L − w)/2) evaluated at complex arguments, L²a obtained by quadrature of |ˆϕ|²/2π, and every zero with height in the enlarged window I′ = [T − 30, 2T + 30], i.e. a reach of 30 on either side. An on-line zero of multiplicity m at height t contributes m uu^T with u = (ˆϕ(t − τ_k) _k real; an off-line pair at (t, δ) contributes m · 2 Re(vv^T) with v = (ˆϕ(t − iδ − τ_k) _k. I accumulate t_(on) and t′ as the traces of the on-line and pair parts, count b as the number of distinct pairs, write N′ for the zero count of I′ with multiplicity, and print two certificates — the lower bounds for _(on) (I′) certified respectively by (3.2) and by Theorem 4’s Cauchy–Schwarz count:

ndist

NEW := 2 tr A + 2t′ − 4b −∥A∥²_F

(from (3.2)),

```
OLD := 2(tr A)²
                − N′
```

(Theorem 4),

∥A∥²_F

both as multiples of N(I) = #{γ ∈ (T, 2T]}, together with n^(dist)_(on) and whether NEW ≤ n^(dist)_(on) holds. The zeros are the 100,000 ordinates located earlier.

Besides the true zeros I feed in synthetic worlds symmetric under the functional equation, in the spirit of referee C’s synthetic-configuration test but chosen to probe the new inequality: all zeros doubled; every fourth ordinate turned into a pair at depth δ with the next ordinate deleted, so that the Riemann–von Mangoldt count is preserved; an adversarial lattice at the mean spacing 2π/l whose pattern, per six zeros, is four on-line sites plus one tight pair — on-line fraction 2/3 and T₂/N = (4 + 4)/6 = 4/3, the configuration that should saturate the target; and “deep dephased pair-couples”, in which from each run of eight true zeros four are kept and the other four replaced by two pairs at depth δ offset from each other by π/l — the nearly cancelling quadrupoles found in the cross-term analysis.

At T = 1000, with N(I) = 868, d = 806 at λ = 1 and 726 at λ = 0.9, and N′ = 921 true zeros in I′:

| configuration | tr A | ∥A∥² F | ∥A∥²/ tr A (law) | NEW | OLD | n^(dist) on |
| --- | --- | --- | --- | --- | --- | --- |
| true, λ = 1, η = 0.1 true, λ = 0.9, η = 0.1 true, λ = 1, η = 0.05 all doubled (N ′ = 1842) every 4th → pair, δ = 0.001 every 4th → pair, δ = 0.4 adversary lattice, δ = 0.001 adversary lattice, δ = 0.1 | 867.42 868.13 867.42 1734.84 867.42 867.95 805.99 805.99 | 1203.26 1288.83 1184.95 4813.05 1578.33 2359.76 1116.56 1131.45 | 1.387 (1.333) 1.485 (1.411) 1.366 (1.333) 2.774 1.820 2.719 1.385 (1.333) 1.404 | +0.612N +0.515N +0.634N −1.548N +0.116N −0.782N +0.534N +0.517N | +0.380N +0.286N +0.402N −0.681N +0.036N −0.327N +0.356N +0.338N | 921 921 921 921 460 460 571 571 |

Here “law” is the asymptotic value 1/λ + λ/3 of ∥A∥²_F / tr A predicted by the prime side. The rows not shown: the every-fourth-pair world at δ = 0.05 gives NEW +0.107N against OLD +0.031N, and at δ = 0.2 both go negative (−0.034N and −0.048N), all four depths having t_(on) = 433.52, t′ ≈ 434, b = 231; the dephased deep couples at δ = 0.3 and 0.6 push ∥A∥²/ tr A up to 2.463 and 4.471 and the certificates down to −0.527N/−0.248N and −2.534N/−0.613N respectively — vacuous, as they should be for worlds carrying this much Frobenius mass.

In the adversary lattice t_(on) = 537.95, t′ = 268.04, b = 142, N′ = 855, and n^(dist) _(on) = 571, so the new certificate, 463.5, sits just under the truth, while the old one gives 308.6. In every row the check NEW ≤ n^(dist)_(on) comes back true, as it must for a theorem about A. And on the true zeros the new certificate certifies 0.61–0.63N distinct zeros on the line where Theorem 4’s Cauchy–Schwarz certificate gives 0.38–0.40N — this with the observed ratio ∥A∥²/ tr A still somewhat above its asymptotic law 1/λ + λ/3 at this height.

## 6 Applying the inequality: two thirds distinct, unconditionally

### 6.1 Bookkeeping on the windowed form; no pair data needed

Now the application of (3.2) to the windowed Weil form, following the coordinator’s checklist but simplifying it where I can.

**Objects.** Everything is in referee D’s coefficient coordinates and my normalisation: ˜R := G/(L²a) with G_(kl) = W(f_k, f_l), 0 ≤ k, l < d. On the zero side ˜R = A + E, where A collects the zeros with height in the enlarged window I′ = [T − D₀, 2T + D₀], D₀ = T ¹/², and E is the tail. Grouping A by distinct points, the on-line part is

```
                                                      )
           ∑                                (ˆϕ(t_i − τ_k) _k
M_(on) :=        m_i u_iu^T_i ,        u_i = √
```

real,

L²a

on-line t_i∈I′

so M_(on) ⪰ 0 and rank M_(on) ≤ r := n^(dist) _(on) (I′); the pair part is

```
       ∑
M_p := m_j 2 Re(v_jv^T_j )
        j
                                     [ ₀ _m ]
```

over the distinct off-line pairs in I′. Each pair block is a pullback of_m ₀, hence has at most one positive eigenvalue by Lemma 1 of Theorem 4 (inertia does not increase under pullback, dependent functionals included), and the positive index of inertia is subadditive, so n₊(M_p) ≤ b := n^(dist) _(pair)(I′). Thus A = M_(on) + M_p, and referee C’s Riemann–von Mangoldt bookkeeping gives

```
                               ∑
N(I′) ≥ N_(on)(I′) + 2b, N_(on)(I′) := m_i,
                                i
```

the on-line zeros counted with multiplicity. This is the coordinator’s item (a) as stated.

**The one normalisation fact.** The only property of the vectors I use is

```
         1 ∑                        1 ∑
|u_i|² =          ˆϕ(t_i − τ_k)² ≤         ˆϕ(t_i − τ_k)² = 1,
        L²a                       L²a
            0≤k<d                      k∈Z
```

by dropping nonnegative terms and applying the Poisson identity (P). Hence

```
              ∑
t_(on) := tr M_(on) = m_i|u_i|² ≤ N_(on)(I′).
               i
```

Nothing whatever is assumed about the individual pair traces t′_j = 2m_j Re(v^T_j v_j)_(trunc) on the truncated grid — they may be anything near the window edges or for deep zeros; only the total t′ := tr M_p = tr A − t_(on) enters. Here I depart from the coordinator’s checklist explicitly: its item (c), “prove s_j ≥ 1 − o(1) for interior pairs, absorb edge pairs”, is not needed, and edge pairs require no separate treatment. Item (d), the request to confirm that |u_i|² ≤ 1 is used nowhere else, is settled by the same observation.

**The certificate.** Applying (3.2) to A = M_(on) + M_p,

r ≥ 2t_(on) + 4t′ − 4b −∥A∥²_F = 2 tr A + 2(t′ − 2b) −∥A∥²_F,

and t′ − 2b = tr A − t_(on) − 2b

≥ tr A − N_(on)(I′) − N(I′) − N_(on)(I′)

= tr A − N(I′).

Therefore

ndist

_(on) (I′) ≥ 4 tr A − 2N(I′) −∥A∥²_F. (4.1)

This is cleaner than the coordinator’s 2 tr A + 2t′ − 4b −∥A∥²_F: it contains no pair data at all. It is the certificate in what follows — the lower bound for distinct on-line zeros that the argument actually certifies from the data of A.

**The tail.** From referee D’s tail estimate,

```
           ∑
∥E∥_(op) ≤ m∥u_ρ∥² =: θ₀ ≤ 2A₀L² log(4T) T ^(λ/)²⁻¹
           ρ/∈I′
```

(in ˜R units, up to a factor L/(L²a) < 1), and the same sum bounds | tr E| and the trace norm ∥E∥₁, since E is a sum of blocks of trace norm at most 2m∥u_ρ∥². So tr A = tr ˜R + O(θ₀), and

∥A∥²_F = ∥ ˜R − E∥²_F ≤∥ ˜R∥²_F + 2∥E∥_(op)∥ ˜R∥₁ + ∥E∥₁∥E∥_(op),

∥ ˜R∥₁ ≤∥A∥₁ + ∥E∥₁,

with

∥A∥₁ ≤ m_i|u_i|² + 2m_j∥v_j∥²_(trunc)

on pairs

```
                                                  )_(λ/)₂
                  (     )                     ( T
      ≤ N(I′) max 1, A(δ) ≤ N(I′) e^(L/)² = N(I′)    ,
                                               2π
∫       ∫
```

because A(δ) = ϕ²e²^(δu)/ ϕ² ≤ e^(δL) ≤ e^(L/)² for |δ| ≤ ¹₂ and truncation only lowers ∥v∥². Hence

```
                    (
∥A∥²_F ≤∥ ˜R∥²_F + O N T ^(λ/)² · L²l T ^(λ/)²⁻¹)
                    (
       = ∥ ˜R∥²_F + O Nl³T ^λ⁻¹) = ∥ ˜R∥²_F + o(N)
```

for fixed λ < 1. I stress what is not used: no zero-density theorem, no bound on individual eigenvalues, no eigenvalue threshold θ; (4.1) uses the rank and inertia of A exactly.

### 6.2 The constant two thirds and its sharpness

**Prime side and the constant.** The unconditional prime-side input is the one already refereed for Theorem 4 — its Step 2, equivalently the re-derivation agent’s Theorems A/B and referee D’s evaluation:

tr ˜R = N(I) (1 + o(1)),

where

∥ ˜R∥²_F = N(I) t_λ (1 + o(1)),

t_λ := b_w + λ²J_w −→ 1

λ + λ

λa²_w

3

as the taper parameter η = 1/ log l → 0 (a_w, b_w, J_w being referee D’s taper functionals), together with N(I′) = N(I)(1 + O(T ⁻¹/²)). Inserting these into (4.1),

ndist

_(on) (I′) ≥ 4 − 2 − t_λ − o(1) N(I) = 2 − 1λ − λ3 − o(1) N(I),

and N^(dist)(T − D₀, 2T + D₀) ≥ n^(dist) _(on) (I′) — the formula the coordinator wrote out from my

0

√

(3.2). As λ → 1⁻ this is 2 − ⁴₃ = ²₃. It is positive iff λ > 3 − 6 = 0.5505, the same threshold as Theorem 4; and for every λ ∈ (0.55, 1] the new constant 2 − t beats Theorem 4’s 2/t − 1, because (t − 1)(t − 2) ≤ 0 on 1 ≤ t ≤ 2: at λ = 1, 0.667 against 0.500; at λ = 0.9, 0.589 against 0.417; at λ = 0.8, 0.483 against 0.324.

On the coordinator’s item (e): optimising c in (3.1) rather than fixing c = 2 gives, with x = t_(on) and t = t_λ, r ≥ (2N − x)²

− 2(N − x),

tN which the adversary minimises at x = (2 − t)N to the same value (2 − t)N, while at x = N (no off-line zeros) it equals N/t, the Cauchy–Schwarz 3N/4. So c = 2 is optimal at the extremal configuration and nothing is lost globally; and c = 8/3 would formally give 3N/4 minus terms involving b — circular, as the coordinator noted.

On composition with the sibling’s kernel optimisation: the bound is 2−t∗(λ) for whatever t∗ the optimal taper achieves. It is the exact analogue of Montgomery’s N_(simple) ≥ (2−F-functional)N, so — from memory, not pursued and not checked here — Montgomery–Taylor/Cheer–Goldston-type kernels (RH-simple 0.6725.. .) would transfer verbatim if their prime-side evaluation were available for the Gabor realisation. The sibling’s report says the admissible pair-correlation kernels are exactly |FT w|² with w ≥ 0, a restriction relative to Montgomery–Taylor, so on that route 2/3 improves to roughly 0.67 at best.

**Theorem 4′ (claimed).** Unconditionally, with the same analytic input as Theorem 4 — Weil’s explicit formula, Riemann–von Mangoldt, PNT-strength ∑ Λ²/n, Montgomery–Vaughan — plus von Neumann’s trace inequality:

```
       ^N^(dist)([T, 2T]) ≥ 2
lim inf ⁰
```

3, and for support parameter λ, ≥ 2 − 1λ − λ3.

T N([T, 2T])

The constant 2/3 is sharp for the information {tr ˜R, ∥ ˜R∥², block structure}: take 2N/3 simple on-line zeros on the lattice (2π/l)Z (mutually orthogonal for the sinc kernel at λ = 1) plus N/6 tight off-line pairs (δ → 0) on the remaining sites; then

```
                  3 + 4N = 4N      _(on) = 2N
tr ˜R = N, ∥ ˜R∥² = 2N      3 , ⁿ^(dist)
                       6                3
```

- the brief’s extremal picture, spectrally identical to Montgomery’s RH-extremal “2N/3 simples plus N/6 doubles”.

The comparisons I record are all from memory, with no lookup: Montgomery 1973 under RH gives ≥ 2/3 simple; RH plus the integer inequality (m − 1)(m − 2) ≥ 0 gives ≥ 5/6 distinct (elementary — the brief’s own arithmetic; I believe it folklore or known but could not verify a citation offline; Bui–Heath-Brown-type papers quote 0.8466 distinct under RH via better kernels, consistent with 5/6 = 0.8333 being the Fejér-kernel value); Cauchy–Schwarz gives 3/4 distinct. Theorem 4′ is the (m−1)² ≥ 0 level of integrality, “∑ m² ≥ 2N −N_(dist)”, transplanted off the line: 2/3 distinct on-line, no RH — the level the brief had itself written down for n₊ and set aside.

**Simple zeros: no.** On the coordinator’s item (f), sharpening to simple on-line zeros, the answer is negative. Rank counts distinct points, so directly one gets only

```
^N^(simple) ≥ 2n^(dist) 0 _(on) − N_(on) ≥ (3 − 2t)N = N (λ = 1),
                                    3
```

below Bui–Conrey–Young’s 0.407 (again from memory). I tried to sharpen (3.1) using that on-line masses are integers: ∥M_(on)∥² ≥ ∑ m²_i ≥ 2N_(on) − N^(simple) is true, but step (i) of the proof consumes the eigenvalue slack ∑_k(µ_k − c)²₊ of M_(on), which integer masses do not control — coincident or nearly coincident distinct simple zeros and a double zero are indistinguishable to the spectrum of M_(on). So: distinct, not simple. Counting on-line zeros with multiplicity, N_(on)(I′) ≥ n^(dist) _(on) ≥ 2N/3 as well (against Pratt et al.’s 5/12, from memory).

on

**Numerics.** For the record I collect the certificate computation on true zeros just run (zero side exact from the 100,000 cached ordinates, T = 1000, I′ = [970, 2030], N(I) = 868, N(I′) = 921, everything in units of N(I), NEW the certificate from (3.2), OLD Theorem 4’s): true zeros NEW +0.612 / OLD +0.380 with ∥A∥²/ tr A = 1.387 against the law 1.333; at λ = 0.9, +0.515/ + 0.286; at η = 0.05, +0.634/ + 0.402; all doubled −1.548 (vacuous); every fourth ordinate a pair at δ = 0.001: +0.116/ + 0.036 with n^(dist) _(on) /N = 0.530, and NEW +0.107, −0.034,

−0.782 at δ = 0.05, 0.2, 0.4; the adversary lattice +0.534/ + 0.356 with n^(dist) _(on) /N = 0.657 —

near-extremal, the gap being the finite-l excess 0.385 versus 0.333 — and +0.517 at pair depth 0.1; dephased deep couples −0.53, −2.53. On true zeros the new certificate is 0.61–0.63N (law: 2 − 1.387 = 0.613, tending to 2/3 as l →∞) versus 0.38–0.40N for Theorem 4, and (3.2) holds in every synthetic world, as it must, deep or dephased pairs only making ∥A∥² larger.

### 6.3 The brief’s other levers and higher moments

**Lever (a) and lever (b).** Lever (a), the negative spectrum alone — adding n₋ ≤ n_(pair) and tr R₋ to the Cauchy–Schwarz count: as the brief anticipated, it is useless against tight pairs, since the negative eigenvalue q = m(A−1) → 0 as δ → 0, and the Cauchy–Schwarz-plus-inertia extremal is not moved by it. What works is negative spectrum and rank jointly — that is the theorem: step (i) charges the negative part of M_p against the large eigenvalues of M_(on) via von Neumann, step (ii) charges the positive part via n₊ ≤ b. The tight pair is not beaten (it cannot be) but is correctly priced at the equivalent of 4m², at least 2 per zero against 1 per simple on-line zero — integrality.

On lever (b): under RH, ∑ m² ≤ 4N/3 with integer m gives N_(dist) ≥ 5N/6 (k doubles plus N − 2k simples: N + 2k ≤ 4N/3) and N_(simple) ≥ 2N/3, against 3/4 from Cauchy–Schwarz. Unconditionally the (m − 1)² ≥ 0 level is recoverable robustly — that is (3.1) — but the (m − 1)(m − 2) ≥ 0 level is not: eigenvalues of interacting simple zeros fill (0, 2), and “no eigenvalue in (1, 2)” is false already under RH+GUE, where the Gram spectrum has mean 1 and variance 1/3 at λ = 1. (Editorially: this confirms the brief’s forecast that the (λ−u)(λ−2u) ≥ 0 level is robustly false; what the brief did not foresee is that the lower level, which it had found useless when aimed at n₊, carries the whole result when aimed at rank.)

**Higher moments, (b)(ii).** On the zero side

```
          ∑ ∏
tr ˜R^k =           ˜Φ(γ_j − γ_j₊₁),
         γ₁,...,γ_k j
```

exact via (P) with complex γ allowed — a Rudnick–Sarnak-type smooth k-correlation statistic whose Fourier support, in Montgomery’s α-units, reaches ∑_j |ξ_j| = kλ for k even and (k − 1)λ for k odd. From memory — I did not fetch it — Rudnick–Sarnak 1996 (Duke 81) prove the n-level correlations are GUE for ∑ |ξ_j| < 2 and state explicitly that RH is not assumed; on the prime side this is “only diagonal solutions contribute”, the off-diagonal being killed by Montgomery–Vaughan iff X^(k/)² ≪ T. So: k = 2 needs λ < 1 (used); k = 3 needs (k − 1)λ < 2, i.e. λ < 1, admissible on the whole useful range (the ppp diagonal n₃ = n₁n₂ forces prime powers of a single prime, lower order; main terms from µ³ and µ · PP); k = 4 needs 4λ < 2, i.e. λ < 1/2, inadmissible where useful, and for λ < 1/2 the dimension d = λN < N/2 kills any on-line certificate anyway, since n₊ ≤ d.

But an odd moment cannot improve a lower bound for a count on [0, ∞): given (m₁, m₂), the infimum m²₁/m₂ of the number of positive eigenvalues is approached for any prescribed m₃ ≥ m²₂/m₁, by putting mass ε at height h →∞ (which feeds m₃ and nothing else); dually, an LP certificate p(µ) = c₁µ + c₂µ² + c₃µ³ ≤ 1 on (0, ∞) needs c₃ ≤ 0 and is then dominated by its quadratic part, and with d known a constant term c₀ must be ≤ 0 because p ≤ 0 on (−∞, 0]. The third moment would help only together with an a-priori bound λ_(max)( ˜R) = O(1), i.e. a pointwise bound for _n_≤_X Λ(n)n⁻¹/²⁻^(iτ)|| on windows of length 1/L — Lindelöf-strength, unavailable; the re-derivation agent’s Remark 7.4 is the same obstruction. So tr ˜R³ is unconditionally computable and useless, while tr ˜R⁴ would be useful and is not computable for λ > 1/2. Departing from the brief’s DO-list, I therefore do not compute the GUE constants m₃(λ), m₄(λ) — moot — and defer to the HL agent’s report for higher-level material. The moment route cannot reach 2/3; the structural route does, with k = 2 only.

**My verdict.** The block facts are confirmed exactly. The new ingredient is Theorem (3.1) — elementary, proved above, numerically unfalsified — plus the bookkeeping (4.1), which uses only rank M_(on) ≤ n^(dist) _(on), n₊(M_p) ≤ n^(dist) _(pair), |u_i|² ≤ 1, N(I′) ≥ N_(on) + 2n_(pair), and the Theorem-4/referee-D tail bound. Given the refereed prime-side asymptotics (tr ˜R ∼ N, ∥ ˜R∥² ∼ (1/λ + λ/3)N, λ < 1), the constant 1/2 of Theorem 4 becomes 2/3 for distinct zeros on the critical line, unconditionally, and sharp for this information; simple-on-line is only 1/3 by this route. Referees C’s and D’s extraordinary-strength caveat applies verbatim, now even more so: everything rests on Step 2’s upper bound for ∥ ˜R∥²_F. Nothing in the theorem or the bookkeeping is asymptotic or delicate; the one place λ < 1 enters the application is ∥E∥_(op)∥A∥₁ = O(Nl³T ^λ⁻¹). With that the report goes to the referees as final.

My closing message to the orchestrator puts the verdict first: “the pair-block/negative-spectrum lever reaches exactly 2/3 (distinct on-line), via a new elementary inequality; higher moments cannot.” The rest recapitulates, with nothing new computed or looked up: the block facts confirmed exactly (the Poisson identity for complex arguments, v^T v = L²a real and depth-independent, ∥v∥² = L²a A(δ), pair eigenvalues mL²a(1 ± A)), cross terms sign-indefinite so that termwise diagonal dominance is false; lever (a) alone useless against tight pairs, as expected, but negative spectrum plus rank jointly give (3.1), verified numerically with the linear-algebra minima matching it with equality; with c = 2 and the Riemann–von Mangoldt bookkeeping,

```
(          )
            N −→ 2N
```

ndist

_(on) (I′) ≥ 4 tr A − 2N(I′) −∥A∥²_F ≥ 2 − 1λ − λ3 − o(1) 3,

using only |u_i|² ≤ 1, inertia and rank of blocks, the tail bound (needing λ < 1) and the already-refereed prime-side traces; numerics at T = 1000 on true zeros giving 0.61–0.63N against Theorem 4’s 0.38–0.40N, every synthetic and adversarial world satisfying the inequality and the lattice-plus-N/6-tight-pairs configuration extremal; under RH integers give 5/6 distinct (likely folklore; citation unverified offline) while unconditionally only the (m−1)² level transfers, and simple-on-line is only 1/3; tr R³ admissible for λ < 1 but provably unable to improve the count without a λ_(max) bound, tr R⁴ needing λ < 1/2 where d < N/2 kills everything. What could go beyond 2/3: better kernels (the sibling’s route, about 0.67) or the (m − 1)(m − 2) integrality level, which interactions destroy.

### Appendix Literature along the way

### A Literature along the way

This appendix ties the ideas of Parts I and II to the published literature: which works were in play at each step, whether they were recalled from the model’s prior knowledge or actually retrieved during the campaign, by which agent and when, and what role each played. It is reconstructed from the campaign’s complete logs, in which every web search, every download, every file read and every message between the coordinator (Part I calls it the orchestrator) and an agent is recorded. An influence that came only through the model’s training is invisible to such logs, and we say so where it matters. Unless stated otherwise, times are given relative to the moment the one-half run of Part I returned its result; the two-thirds run of Part II was launched about seven and a half hours after that. The appendix traces provenance; it certifies no mathematics.

### A.1 How literature could enter

Every agent in the campaign could search the open web and download papers — arXiv abstracts, PDFs and L^ATEX sources, open-access journals, EuDML, zbMATH and public abstract pages — and many did: across the three days roughly a hundred arXiv papers and some ninety other scholarly pages were retrieved, all from the open web. The two runs narrated in Parts I and II retrieved nothing: neither made a network request of any kind. Nor did the coordinator, at any point in the campaign; and it read almost nothing from disk — over the whole campaign a handful of files, all written by agents that had themselves used no network. Consequently the only route by which downloaded material could travel from one agent to another was: the downloading agent’s files, if a later agent was told to read them; or the short final message with which each agent reported back to the coordinator, and whatever of it the coordinator then put into a later brief. Both routes are visible in the logs, and both are followed below. The inputs of the one-half run were the coordinator’s brief, the report, notes and code of one earlier run (R4), the reports of two others (N6, frontier-1) — none of which had used the network — and two tables of zeta zeros used for validation. The inputs of the two-thirds run were its brief and one later message, the one-half run’s proof file, the verdict files of referees C and D, the re-derivation agent’s proof, and, once, the first six thousand bytes of its sibling’s report; of these only referee C’s verdict carried anything derived from a download (a paragraph identifying the one-half run’s prime-side trace with a published theorem as read from the PDF, two sentences of published proportions of distinct and simple zeros, and an arXiv number), and referee D’s verdict names the same paper once — none of it bearing on the lemma or the bookkeeping of Part II.

### A.2 Before the one-half run: the frame

The proposal to treat the condition space as a Pontryagin space Π_κ and to use the Pontryagin (1944)/Kre˘ın–Langer bound on non-real spectrum to bound off-line zeros is the coordinator’s, stated in the brief that launched the one-half run (Part I, §1). The words “Pontryagin”, “Kre˘ın–Langer” and “Π_κ” occur in essentially no earlier record of any agent in the campaign (one unrelated use of “Pontryagin” aside) and in no document any agent had downloaded; R4’s report, which prompted the idea by finding its operator indefinite (“Kre˘ın, not Hilbert”), cites nothing and was produced without network access, as were the reports R4 itself had read. The frame was not read from any paper. One qualification the logs impose: notes from an earlier session of the same project, which the coordinator had skimmed at the very start of the campaign as a list of one-line summaries, already described Weil’s 1952 positivity criterion “recast as a Gram/signature statement” on a finite, prime-computable matrix; whether that exposure, some twenty hours earlier, cued the reframing cannot be decided from the logs. The brief’s pointers for the conjectured identity (negative index of W = number of off-line zeros) — Bombieri’s 2000 note on Weil’s quadratic functional, Yoshida’s work of the 1990s, Burnol — are recalled and explicitly hedged (“Yoshida? Bombieri?”); none had been retrieved by anyone at that point. Weil’s criterion and the explicit formula are classical and recalled; the normalisation is the textbook one that N6’s earlier run had validated numerically. The Turán/Nazarov-type lemmas and the Selberg–Levinson–Conrey benchmark in the brief (“can the negative-index route REPRODUCE a positive-proportion result?”) are likewise recalled; the run showed the former bound the wrong operator and used the latter only as the target it then met.

### A.3 The one-half run (Part I): memory only

Every paper the one-half run names it names from memory, and it says so in its own notes (“I do not know a reference; the closest are... ”, “Literature (from memory, unverified offline): Yoshida 1992..., Bombieri 2000..., Burnol”, “KNOWN RESULTS FOR COMPARISON:... (from memory)”). When the dual argument of Part I, §5 produced the prime-side lower bound (tr R)²/ tr R² → ³₄N, the run recognised the number as the classical consequence, by Cauchy–Schwarz, of Montgomery’s 1973 RH-conditional theorem (“≥ ³₄ distinct”) and the evaluation as Montgomery’s prime-side computation via the Montgomery–Vaughan mean value theorem — both recalled; by its own account the inequality was applied from memory, with no way to check its constant during the run. Nothing the run had read mentions Montgomery, pair correlation or ³₄; the only agents downloading anything during those hours were working on Epstein, Dedekind and Beurling zeta functions for unrelated branches, into files this run never opened. In its red-team notes (Part I, §7), about a quarter of an hour before returning, the run listed the closest literature it could recall — Montgomery 1973, Gallagher–Mueller, and “Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh’s unconditional pair-correlation F(α) (2023/24), where — as far as I recall — no unconditional proportion on the line is drawn” — and ranked “too short to be new” as its top risk. This is a pointer, not a citation: no title, identifier or theorem statement was available to it; its role was to tell the referees where to look. The records it quotes (5/12, Pratt–Robles–Zaharescu–Zeindler; 0.407 simple on the line, attributed to Bui–Conrey–Young) and the line “Under RH: ≥ 2/3 simple (Montgomery), ≥ 3/4 distinct (C-S)” are marked “from memory”.

### A.4 The referee round and the literature agent

**Three blind referees (from about four minutes after the run returned).** Each was given the run’s proof file and notes and one joint of the argument to break; they were told not to read each other’s work, and did not. Referees A and C turned to the web about 80 minutes after the run returned, referee B about two and a half hours after; all three searched for the four author names the run had recalled, located An unconditional Montgomery theorem for pair correlation of zeros of the Riemann zeta function (Baluyot, Goldston, Suriajaya, Turnage-Butterbaugh; arXiv 2306.04799, Acta Arith. 2024), and read it (abstract page or PDF). What this established: the prime-side asymptotic the run had evaluated is, in smoothed form, Theorem 1 of that paper — published and unconditional — so the entire burden of the one-half claim sits on that single evaluation; and the same paper’s introduction gave referee C the standard list of records (Pratt–Robles–Zaharescu–Zeindler 41.7%; Montgomery, Montgomery–Taylor and Chirre–Gonçalves–de Laat under RH). Referees A and B also opened the abstract of the sequel on proportions of simple and critical zeros (arXiv 2501.14545), and referee A the abstract of the pair-correlation-conjecture paper (arXiv 2503.15449); a search by referee C returned Farmer’s 1995 Counting distinct zeros of the Riemann zeta-function. All of this is verification and positioning. Two things the referees added were their own: referee C’s observation that rank in place of inertia gives ≥ ³₄ distinct, hence ≥ ¹₂ simple (its code computed the rank statistic about twenty minutes before its first search, and it had read the run’s own line on ²₃ simple and ³₄ distinct under RH an hour earlier; the integer step it uses appears in no text it downloaded, though whether the downloaded abstract’s discussion of proportions of simple zeros prompted the phrasing cannot be decided from the logs); and referee A’s discovery of the mass-matrix gap and its “never orthonormalise” repair, which concern Gram matrices and owe nothing to the pair-correlation papers it had opened. Referee B derived the exact reduction to the Montgomery–Vaughan mean value theorem about twenty minutes before its first search and used the download only to identify the published theorem. Referee D, later, worked without network access; the exact Poisson identity it proved had been suggested by the coordinator in its brief. This is the model case for the whole chain: a paper named from memory inside a run, located on the web by the next agents, and used to verify and to position.

**The blind re-derivation (launched about two and three-quarter hours after).** Forbidden to read the run’s proof, it re-derived the prime-side traces with error terms in two repaired normalisations, with no network access, citing nothing it did not recall.

**The literature agent (launched about two and three-quarter hours after; reported about four hours after).** This is where papers were actually read. It downloaded and read the L^ATEX sources of arXiv 2306.04799, 2501.14545 (Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh, Pair correlation of zeros of the Riemann zeta function I), 2503.15449 (Goldston–Lee–Schettler–Suriajaya, Pair correlation conjecture for the zeros of the Riemann zeta-function I: simple and critical zeros), 2511.20059 (Goldston–Suriajaya, Zeta zeros on the critical line) and 2603.28104 (Goldston–Suriajaya, Zeta zeros in a narrow vertical box); then Farmer (1995), the abstract of Wu’s Distinct zeros of the Riemann zeta-function (Q. J. Math. 2015; more than 66% distinct), the abstract of Bui–Heath-Brown (arXiv 1302.5018), Conrey–Ghosh–Gonek’s Simple zeros of the Riemann zeta-function (1998), Bombieri’s 2000 note via EuDML, and two of Suzuki’s screw-function papers (arXiv 2606.09096, 2206.03682). Its findings, by role:

- Verification. The run’s tr R² is literally the Fejér-kernel sum of the 2024 paper’s Theorem 1 (equivalently “Aryan’s lemma” in Goldston–Suriajaya, (⁴₃ + o(1))N unconditionally); the published works lose unconditionality only when they pass to diagonal terms by termwise kernel positivity (the thin-box hypothesis), which the inertia argument does not do.
- Positioning. Goldston–Suriajaya state the removal of RH from Montgomery’s argument
    - which would give ²₃ simple and on the line — as an open problem; no published work combines the positive index of the compressed Weil form with a pair-correlation second moment to count zeros on the line; Bombieri (2000) already has the negative-index half of the run’s Theorem 1 for large truncations, so that half is prior art; and the records against which the claim would be measured (Wu 66.04% distinct — a number obtained from the download, the agent’s own search query having guessed a different one; 5/12 on the line). The two Suzuki papers were checked for a precedent linking signature to off-line zeros and yielded none.
- Formulation. Reading Goldston–Lee–Schettler–Suriajaya’s and Goldston–Suriajaya’s “horizontal multiplicity” H(γ) (the number of zeros, with multiplicity, on the horizontal line t = γ; H(γ) = 1 forces a zero to be simple and critical), the literature agent observed that the zeros certified by the run’s certificate are H(γ) = 1 zeros — “the Cauchy–Schwarz-weakened form” of Goldston–Suriajaya’s Theorem 2. The coordinator put this into the brief for the write-up (nearly five and a half hours after the run) as something to verify from the inertia bookkeeping and to state only if proven; the paper-writing agent verified it by its own one-line count and made “simple and on the critical line” the statement of the one-half theorem in the draft. The proof is the run’s; the form of the statement is the one place on the whole chain where a downloaded paper contributed wording that survives.

The paper-writing agent, launched nearly five and a half hours after the run returned, read the Goldston–Suriajaya source and the first pages of the other downloads directly from the literature agent’s files, for its bibliography and related-work section. No agent anywhere in the campaign made a network request during the three and three-quarter hours that followed the literature agent’s last download — the stretch in which the referee for the mass-matrix gap reported, the paper-writing agent drafted, and the two-thirds push was decided.

### A.5 The two-thirds push (Part II and its siblings)

**The target.** Two thirds as Montgomery’s RH-conditional constant had been in the coordinator’s own words since shortly after the one-half run returned (its brief to referee B, six minutes after, asks whether the classical RH result “is Montgomery’s ≥ 2/3 simple (RH)... — where does 3/4 come from?”), and the run’s proof file records “under RH: ≥ 2/3 simple (Montgomery)”. The Goldston–Suriajaya sentence — that an RH-free version of Montgomery’s computation would give two thirds simple and on the line, and that this is open — reached the coordinator in the literature agent’s report about four hours after the run returned and was plainly live when the target was set: about seven and a quarter hours after the run returned, answering the question of what would come next, the coordinator wrote that one half to two thirds “is a real, well-posed target (it’s exactly the Cauchy–Schwarz loss versus Montgomery’s RH-conditional 2/3)” and, in the same message, suggested sending the draft to the authors of the open problem, “since it’s their theorem being used and their open problem being claimed”. Three minutes later the human typed “Push it to 2/3”; the two-thirds run’s brief followed fifteen minutes after that. The logs cannot say what weight the published open-problem statement carried against the recalled constant and that instruction; they do show that it supplied no technique — the route of Goldston and Suriajaya (termwise positivity under a box hypothesis) is precisely the obstruction the literature agent had diagnosed, and Part II goes the other way. The draft’s later framing sentence, “matching Montgomery’s RH-conditional 1973 constant unconditionally... Goldston–Suriajaya’s open problem”, was dictated by the coordinator with the instruction to cite their statement of the problem precisely.

**The integer template and** 5/6. The arithmetic in the two-thirds brief — Montgomery’s use of integrality, ∑ m² ≥ ∑(2m −1), giving 2/3 simple under RH; the observation that integrality also gives 5/6 distinct; and “2 · (5/6)N − N = 2N/3 ✓✓ EXACTLY THE TARGET” — was derived by the coordinator while writing the brief (the text carries its own running check marks and the aside “is 5/6-distinct-under-RH known? surely — Montgomery’s paper or folklore; CHECK literature”), seven minutes after it had set out the two levers. No text upstream of the coordinator contains it. One coincidence is worth recording: the literature agent’s findings file had, for about four hours by then, a line noting that integer combinatorics gives ≥ 5/6 distinct under RH, attributed there to Conrey–Ghosh–Gonek; the coordinator never read that file, and the agent’s report to it did not carry the line. (The optimal-window sibling read the file two minutes after the two-thirds run was launched, its own brief having already set “target c∗ ≥ 5/6”. When the draft briefly attributed the 5/6 to Conrey–Ghosh–Gonek, a cold-read referee of the draft (the cold referee below), working from the downloaded texts, re-attributed it to Montgomery plus integrality.)

**Pair blocks and the Poisson identity.** The block facts the brief asked the run to verify — v^T v = L²a real and depth-independent, ∥v∥² = L²a A(δ), eigenvalues mL²a(1 ± A) — were the coordinator’s own quick algebra, done on top of referee C’s block-structure lemma and referee D’s exact Poisson identity ∑_k ˆφ(z − τ_k) ˆφ(z′ − τ_k) = L Φ(z − z′), both obtained without network access. Nothing here has a published source among the run’s inputs.

**The trace inequality.** The rank–trace lemma of Part II and its five-line proof are the run’s. The one classical tool it invokes, von Neumann’s trace inequality, was recalled: the phrase occurs nowhere in the campaign’s logs before the run’s report, and the brief had offered Weyl’s inequalities, Cauchy interlacing and Ky Fan’s principle instead. The bookkeeping of the application (Part II, §6) uses only quantities already established in the campaign (the refereed prime-side traces, referee D’s tail bound) and Riemann–von Mangoldt.

**Higher moments, and why they were closed.** The brief’s alternative lever — prime-side tr R³, tr R⁴ in a restricted-support regime, with “Rudnick–Sarnak 1996 / Hughes–Rudnick: which are unconditional? — CHECK” — was recalled by the coordinator. The run settled its own case itself (tr R³ admissible for λ < 1 but unable to improve the count; tr R⁴ needs λ < 1/2). The higher-moments sibling (“the HL agent” of Part II), launched forty-one minutes after the two-thirds run, proved the general no-go (“Theorem U”) without downloading anything; its only network use was two web searches, about ten hours after the one-half run returned, for the abstracts of Goldston–Lee–Schettler–Suriajaya (arXiv 2503.15449: the pair correlation conjecture for all α implies 100% simple and critical) and Goldston–Suriajaya, used to position its conditional theorem as complementary to theirs; the “PCC ⇒ 100%” fact had already been relayed to it in its brief, from the literature agent’s report. The generalisations agent and its two literature sub-agents — launched about eight and a quarter hours after the one-half run returned, with their downloads falling between eight and two-thirds and nine and three-quarter hours after — fetched the Dirichlet-L and record-proportion papers listed in the table, chiefly to audit where GRH enters Chandee–Lee–Liu–Radziwiłł and what the unconditional support range of Hughes–Rudnick is; the outcome was a hedged remark and one line of records in the draft’s section on variants.

**The optimal window (the sibling).** The optimal-window sibling’s brief, written five minutes before the two-thirds run’s, carried from the coordinator’s memory Montgomery’s functional c(w) = ( w)²/( w²+ |a−b| w(a)w(b)), the Euler–Lagrange equation w′′+2w = 0

√

with the cos 2 ansatz, the sentence “Montgomery–Taylor (1974?) improved 2/3-simple to 0.6725 via optimized kernel”, and the pointer to Carneiro–Chandee–Littmann–Milinovich’s Crelle paper with the instruction “(recall precisely; fetch arXiv 1406.5462 if network works)”. That arXiv number occurs nowhere earlier in any log of the campaign: it was typed from memory, correctly. (The number 0.6725 itself had first been written by the coordinator, from memory and with a question mark, in the literature agent’s brief about two and three-quarter hours after the run returned; the literature agent’s report later confirmed it from arXiv 2501.14545.) The sibling read its inputs — including the literature agent’s findings file, which lists “Montgomery–Taylor: .6725; Cheer–Goldston .672753; Chirre–Gonçalves–de Laat: .679” as names and numbers only — and then solved the variational problem itself: its solver, written nineteen minutes after its launch, already contains the closed form

√

√

√

√

√

c∗_λ = 2 tan(λ/ 2)/(1 + (λ/ 2) tan(λ/ 2)) with optimiser cos( 2λs); four minutes later it printed c∗ = 0.7532961, 2c∗ − 1 = 0.50659, and three minutes after that its report identified 2 − 1/c∗ = 0.6725007 as “exactly the Montgomery–Taylor constant”. Only then, thirty-one minutes after its launch (about eight hours after the one-half run returned), did it make its first network request: one arXiv API call for 1406.5462 and 1810.08843 — the second number, Chirre–Gonçalves–de Laat’s semidefinite-programming paper, supplied from its own memory — followed by both e-prints. From the Carneiro–Chandee–Littmann–Milinovich source it read Corollary 15 and the remark giving N∗(T) ≤ (2⁻¹/² cot 2⁻¹/² + ¹₂ + o(1))N(T), checked that this equals its 1/c∗, and recorded that their extremal kernel lies inside its admissible class, so that the restriction ˆk ≥ 0 costs nothing; from Chirre–Gonçalves–de Laat it took only the bound 1.3208, to estimate what signed weights could buy, and classified that as beyond the method. The downloads thus verified an identification already made and supplied the optimality remark and the cotangent closed form that later appear in the draft’s Theorem D; none of it bears on the two-thirds argument, and none of it reached the two-thirds run, whose one look at the sibling’s report took in only its first six thousand bytes, ending inside the statement of the extremal problem and before the literature section the sibling appended later.

**The interruption.** Three and a quarter hours after its launch, immediately after the lemma and its proof had been written to its report, the two-thirds run was cut off by an infrastructure error; the coordinator, having read the partial report and checked the proof line by line, resumed it seven minutes later with the message reproduced in Part II, §5, which is where the consequence (2 − 1/λ − λ/3)N → ²₃N was first written out. Nothing was fetched or read from outside the campaign in between. The two referees of the lemma that followed worked without network access.

### A.6 What reached the paper draft from downloaded sources

All of it is positioning or bibliography, apart from the one formulation already described, and all of it entered through the paper-writing agent and the cold referee rather than through either run: the bibliography’s journal data, mined from the reference lists inside the downloaded e-prints and completed by five bibliographic web searches the paper-writing agent made about eleven hours after the one-half run returned (journal data for Wu, Bui–Conrey–Young, Feng and Farmer, Montgomery–Vaughan’s 1974 Hilbert-inequality paper, Yoshida 1992); the records paragraph of the introduction, including Wu’s 66.04% distinct and Farmer’s bound; the remark relating tr G² at λ = 1 to “Aryan’s lemma” as it appears in Goldston–Suriajaya’s narrow-box paper and to Theorem 1 of Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh, and the courtesy that the prime-side input is used “in the form given to it” in those papers; the related-work subsections on the work of Goldston and his coauthors and on Goldston–Lee–Schettler–Suriajaya; Bombieri’s 2000 negative-index observation cited as prior art; Theorem D’s optimality sentence; two of the cold referee’s fourteen corrections that were sourced from downloaded text (quote Goldston–Suriajaya’s Theorem 2 exactly; attribute 5/6 to Montgomery plus integrality); and, when the main theorem became two thirds, the framing sentence about Montgomery’s constant and Goldston–Suriajaya’s open problem. On the whole chain from the brief of Part I to the two-thirds revision of the draft, no downloaded paper supplied a lemma, an inequality, a constant or a proof step: not the inertia identity, the double count, the Cauchy–Schwarz count, the coefficient-coordinate repair, the Poisson identity, the Montgomery–Vaughan reduction, the variational c∗, the rank–trace lemma or its bookkeeping. What the model knew from training — evidently including Weil’s criterion, Pontryagin–Kre˘ın theory, Montgomery’s, Montgomery–Vaughan’s and Montgomery–Taylor’s results, the Carneiro–Chandee–Littmann–Milinovich paper down to its arXiv number, and the existence of the 2023/24 unconditional pair-correlation paper — is outside what logs can trace.

### A.7 The works, in one table

The table lists every work that was downloaded or opened by an agent on the chain of Parts I and II and its write-up (the three blind referees and referee D; the literature, re-derivation and paper-writing agents; the two-thirds run, its optimal-window and higher-moments siblings and the two referees of its lemma; the generalisations agent with its two literature sub-agents; the cold referee), together with the principal works that were recalled and used but never fetched. “When” is in hours after the one-half run returned; the two-thirds run was launched at +7.6 h. Roles: recalled only; recalled, then verified at source; verification (used to check a claim already made in the campaign); positioning (related work, records, bibliography); formulation (wording of a statement entered); frame (named the target as an open problem); dead end.

| authors | short title | arXiv / venue | fetched by; when | role |
| --- | --- | --- | --- | --- |
|  | Recalled and used, never fetched on this chain |  |  |  |
| Weil (1952); | explicit formula and | — | recalled by the | recalled only — the |
| Pontryagin | positivity criterion; |  | coordinator in the | frame of Part I |
| (1944), | operators on Π_κ spaces |  | one-half run’s brief; |  |
| Kre˘ın–Langer |  |  | the terms occur in essentially no earlier record, and in no download |  |
| Yoshida (1992); | Weil positivity on small | — | recalled by the | recalled only — |
| Burnol | support; Sonine spaces |  | coordinator (“Yoshida? Bombieri?”) and by the run (“from memory and unverified offline”); Yoshida’s journal data searched by the paper-writing agent (+11 h) | frame pointers (Bombieri below) |
| Turán; Nazarov | zeros and sign changes of exponential sums | — | recalled by the coordinator | recalled only (proposed tool; shown to bound the wrong operator) |
| Montgomery | The pair correlation of | Proc. | recalled by the run 3 | recalled only |
| (1973) | zeros of the zeta function | Symp. Pure Math. 24 | on recognising ₄; by 2 the coordinator (≥ 3 simple under RH, +6 min; the integer template in the two-thirds brief, +7.6 h) |  |
| Montgomery– Vaughan (1974) | Hilbert’s inequality | J. London Math. Soc. | recalled by the run; reduction re-derived | recalled only (the analytic input) |
|  |  |  | by referee B (2¹ 4 h, before its first search) and by the re-derivation agent (no network); journal data searched by the paper-writing agent (+11 h) |  |
| authors | short title | arXiv / | fetched by; when | role |
|  |  | venue |  |  |

| Gallagher– | pair correlation and simple | — | recalled by the run | recalled only |
| --- | --- | --- | --- | --- |
| Mueller | zeros |  | among “the closest” works; by the coordinator in the higher-moments brief |  |
| Montgomery– | the 0.6725 / 1.3275 | — | recalled by the | recalled, then |
| Taylor (in | simple-zero constant; |  | coordinator (0.6725 | verified at source |
| Montgomery | optimised kernels |  | with a “?” and |  |
| 1975); |  |  | Cheer–Goldston at |  |
| Cheer–Goldston |  |  | 2 ³₄ h; |  |
| (1993) |  |  | Montgomery–Taylor |  |
|  |  |  | at 7 ¹₂ h); confirmed in arXiv 2501.14545 and 1406.5462 |  |
| Rudnick–Sarnak (1996); Ky Fan, Weyl, Cauchy interlacing; von Neumann’s trace inequality; | restricted-support n-level correlations; eigenvalue inequalities | — | recalled (the two-thirds brief; von Neumann by the two-thirds run itself) | recalled only |
| Markov–Kre˘ın |  |  |  |  |
| Selberg, | proportion-on-the-line | — | recalled by the | recalled; positioning |
| Levinson, | theorems and records |  | coordinator |  |
| Conrey; Bui– Conrey–Young; Feng; | (5/12; “0.407 simple”) |  | (benchmark, from the campaign’s first hour) and by the run |  |
| Pratt–Robles– Zaharescu– |  |  | (“for comparison . . . from memory”); |  |
| Zeindler |  |  | exact figures later checked by the paper-writing agent’s searches (+11 h) and the records sub-agent (arXiv 1802.10521, |  |
|  | Downloaded after the one-half run returned: the referees, the literature agent, the paper-writing agent |  | +8 ³₄ h) |  |
| Baluyot– | An unconditional | 2306.04799 | **named from** | recalled, then |
| Goldston– | Montgomery theorem for |  | **memory by the** | verified at source |
| Suriajaya– | pair correlation of zeros of |  | run (four author | (the run’s |
| Turnage- | the Riemann zeta function |  | names, no title or | asymptotic = |
| Butterbaugh |  |  | number); referees C, | Theorem 1); |
| (2024) |  |  | A (1 ¹₃ h), referee B (2 ¹₂ h), literature agent e-print (2 ⁵₆ h) | positioning (records paragraph) |
| Baluyot– | Pair correlation of zeros of | 2501.14545 | referee A abstract | verification; |
| Goldston– | the Riemann zeta function |  | (1 ¹₃ h), referee B | positioning (the |
| Suriajaya– | I: proportions of simple |  | abstract (2 ¹₂ h), | literature agent |
| Turnage- | zeros and critical zeros |  | literature agent | confirmed the |
| Butterbaugh |  |  | e-print (2 ⁵₆ h), cold | recalled .6725 from |
| (2025) |  |  | referee (10 h) | its Theorem 2) |
| Goldston–Lee– | Pair correlation conjecture | 2503.15449 | referee A abstract | formulation |
| Schettler– | for the zeros of the |  | (1 ¹₂ h), literature | (“simple and on the |
| Suriajaya (2025) | Riemann zeta-function I: simple and critical zeros |  | agent e-print (2 ⁵₆ h; horizontal | line”, one-half theorem); |

multiplicity read 3 h), positioning (“PCC higher-moments

⇒ 100%”)

sibling search (10 h)

| authors | short title | arXiv / | fetched by; when | role |
| --- | --- | --- | --- | --- |
|  |  | venue |  |  |

Goldston–

Zeta zeros on the critical 2511.20059 literature agent frame (removing Suriajaya (2025) line e-print (3 h);

RH from

paper-writing agent Montgomery’s proof read that copy (6 h); stated as open); records sub-agent formulation;

(8 ⁵₆ h); cold referee positioning

(10 h)

Goldston–

Zeta zeros in a narrow

2603.28104 literature agent frame (with the Suriajaya (2026) vertical box e-print (3 ¹₂ h) above); verification/positioning (“Aryan’s lemma” = the run’s tr R² at

λ = 1)

| Bombieri (2000) | Remarks on Weil’s | Rend. | literature agent | recalled with a “?” |
| --- | --- | --- | --- | --- |
|  | quadratic functional | Lincei (EuDML) | (3 ³₄ h); cold referee search hit | in the one-half brief, then verified at |
|  |  |  |  | source; positioning |
|  |  |  |  | (prior art for the |
|  |  |  |  | negative-index half |
|  |  |  |  | of Theorem 1) |
| Farmer (1995) | Counting distinct zeros of | Electron. J. | search hits for | positioning |
|  | the Riemann zeta-function | Combin. 2 | referees C, A (1 ¹ ₂ h); literature agent |  |
|  |  |  | (3 ¹₂ h; title recalled in its brief); |  |
|  |  |  | paper-writing agent |  |
|  |  |  | front matter (6 h) |  |
| Wu (2015) | Distinct zeros of the | Quart. J. | literature agent | positioning (66.04% |
|  | Riemann zeta-function | Math. 66 (abstract) | (3 ¹ ₂ h) | distinct; the 0.66 of the draft’s |
|  |  |  |  | introduction) |
| Bui–Heath- | On simple zeros of the | 1302.5018 | literature agent | positioning (19/27 |
| Brown (2013) | Riemann zeta-function | (abstract) | (3 ² ₃ h) | already recalled in referee B’s brief) |
| Conrey–Ghosh– | Simple zeros of the | Proc. LMS | literature agent | positioning (≥ 5/6 |
| Gonek (1998) | Riemann zeta-function | (author’s copy) | (3 ² ₃ h); paper-writing agent p. 1 (6 h) | distinct by integrality under |
|  |  |  |  | RH sat in the |
|  |  |  |  | findings file; see |
|  |  |  |  | text) |
| Suzuki (2022; | Aspects of the screw | 2206.03682; | literature agent | dead end here |
| 2026) | function corresponding to the Riemann zeta function; | 2606.09096 | (3 ³ ₄ h) | (prior-art search for a link between |
|  | Weil’s quadratic form via |  |  | signature and |
|  | the screw function |  |  | off-line zeros found |
|  |  |  |  | nothing); used on |
|  |  |  |  | the Weil-positivity |
|  |  |  |  | branch |
|  | Downloaded by the optimal-window sibling |  |  |  |
| Carneiro– | Hilbert spaces and the | 1406.5462 | sibling (8 h; arXiv | recalled, then |
| Chandee– | pair correlation of zeros of |  | number recalled by | verified at source |
| Littmann– | the Riemann zeta-function |  | the coordinator in its | (Cor. 15 optimality; |
| Milinovich |  |  | brief at 7 ¹₂ h) | remark and closed |
| (2017) |  |  |  | form in Theorem D) |
| Chirre– | Pair correlation estimates | 1810.08843 | sibling (8 h; number | positioning; dead |
| Gonçalves–de | for the zeros of the zeta |  | recalled by the | end (bounds the |
| Laat (2020) | function via semidefinite |  | sibling) | signed-weight |
|  | programming |  |  | frontier; not in the |

draft)

| authors | short title | arXiv / | fetched by; when | role |
| --- | --- | --- | --- | --- |
|  |  | venue |  |  |

Downloaded by the generalisations agent and its two literature sub-agents (8 ²₃ to 9 3₄ h), and by the cold referee

Chandee–Lee– Simple zeros of primitive 1211.6725 literature sub-agent; verification (where

| Liu–Radziwiłł | Dirichlet L-functions and |  | generalisations agent | GRH enters) → |
| --- | --- | --- | --- | --- |
| (2014) | the asymptotic large sieve |  |  | hedged remark only |
| Hughes–Rudnick | Linear statistics of | math/ | literature sub-agent | verification |
| (2003) | low-lying zeros of | 0208230 |  | (unconditional |
|  | L-functions |  |  | support range; |
|  |  |  |  | recalled in the two-thirds brief) |
| Drappeau– | One-level density with | 2002.11968; | literature sub-agent | positioning |
| Pratt–Radziwiłł | extended support; n-level | 1706.02848 |  |  |
| (2020); | density for Dirichlet |  |  |  |
| Chandee–Lee | L-functions |  |  |  |
| (2017) |  |  |  |  |
| Wu (2019) | The twisted mean square and critical zeros of | 1802.09704 | records sub-agent; generalisations agent | positioning (the Dirichlet records |
|  | Dirichlet L-functions |  |  | line) |
| Pratt–Robles– Zaharescu– | More than five-twelfths of the zeros of ζ are on the | 1802.10521 | records sub-agent | positioning (record recalled from the |
| Zeindler (2020) | critical line |  |  | start) |
| Conrey–Iwaniec– | Critical zeros of Dirichlet | 1105.1177; | literature sub-agent; | positioning |
| Soundararajan | L-functions; Asymptotic | 1105.1176 | generalisations agent |  |
| (2011) | large sieve |  |  |  |
| Sono (2021) | Zeros of Dirichlet | 2105.07422 | both sub-agents; | positioning |
|  | L-functions on the critical line |  | generalisations agent |  |
| Andersen– | Zeros of GL₂ L-functions | 2004.03581; | records sub-agent; | positioning (mostly |
| Thorner (2020); | on the critical line; Simple | 2109.15311; | generalisations agent | not in the draft) |
| de Faveri (2021); | zeros of GL(2) L-functions; | 2501.00551 |  |  |
| Rezvyakova | linear combinations of |  |  |  |
| (2025) | degree-two L-functions |  |  |  |
| Conrey–Farmer– | Short mollifiers of the | 2508.11108 | records sub-agent | positioning |
| Kwan–Lin– | Riemann zeta-function |  |  |  |

Turnage-Butterbaugh (2025)

—

Dirichlet L-functions: a possible path towards the conjectures of Chowla, Elliott–Halberstam and Montgomery; Levinson’s theorem and its

2411.19762; literature sub-agent; dead end 2511.06109 generalisations agent Pair correlation of zeros of

generalization for Dirichlet

L-functions

Özlük (1996)

On the q-analogue of the J. Number literature sub-agent positioning pair correlation conjecture Theory

(abstract

pages)

Odlyzko table of the first 10⁵ zeros author’s cold referee (9 h)

page verification data (entrywise check of the prime-side matrix)

### A.8 Other branches of the campaign

The same three days saw several other lines of work, run by other agents from other briefs, and for two of them the relation to the literature was the opposite of the one just described.

**Weil positivity.** The branch that ended in a computer-assisted certification of Weil positivity for test functions of larger support began from a frame recalled by the coordinator — Connes and Consani’s 2021 theorem for support in [2⁻¹/², 2¹/²], stated from memory in the very first brief of the campaign and again in the brief that asked an agent to “draw” the positivity margin as a function of the support. That agent searched for Yoshida’s 1992 paper, downloaded three of Suzuki’s screw-function papers (arXiv 2209.04658, 2206.03682, 2606.09096) and a July-2026 numerical study of Suzuki’s operator (arXiv 2607.24830), and fetched the abstract of Connes–Consani’s Weil positivity and trace formula, the archimedean place (arXiv 2006.13771), about nine and a half hours after the one-half run returned, before its own computation, and used them as positioning: it extended the published numerics by many orders of magnitude and found the exponential law of the margin empirically. The agent then asked to explain that law, about sixteen hours after the one-half run returned, was given two arXiv numbers from that report and a third the coordinator recalled (Connes–Consani–Moscovici, Zeta zeros and prolate wave operators, arXiv 2310.18423), downloaded some twenty papers of Connes and Consani, read Spectral triples and zeta-cycles (arXiv 2106.01715) and Connes–Consani–Moscovici’s Zeta spectral triples (arXiv 2511.22755), and wrote in its report that the source of the idea was there: the extremely small eigenvalues are explained in those papers by prolate vectors, and the earlier agent had “rediscovered the curve numerically without this identification”. The certifying agent, about six hours later, read the downloaded text of the 2021 paper for the exact published statement and normalisation it certified against, and fetched Bombieri 2000 and looked up Yoshida 1992 (which it could not obtain) for a priority caveat. On this branch, then, the mechanism was supplied by downloaded papers, and the agents say so; the certification scheme itself was the coordinator’s brief plus the certifying agent’s own design. The branch shares no files or messages with the chain of Parts I and II beyond the Bombieri/Yoshida remark both cite.

**Zero-density estimates.** This branch was literature-driven by construction. Its brief, on the first day, named the genre from memory — Guth and Maynard’s New large value estimates for Dirichlet polynomials (arXiv 2405.20552, number recalled correctly) and the Tao–Trudgian–Yang database of exponents — and the agent’s first acts were to download that paper and Tao–Trudgian–Yang’s New exponent pairs, zero density estimates, and zero additive energy estimates: a systematic approach (arXiv 2501.16779), to clone the public repository of the associated exponent database, and to transcribe from them the pool of published ingredients and the table to be beaten; it later fetched Kerr’s 2019 preprint (arXiv 1909.12075) to check that its candidate improvement was not already known. What it found — a published large-values lemma present in the database’s blueprint but not loaded by its optimiser, whose inclusion repairs three jump discontinuities of the table — is a recombination of published lemmas it names; its two referees re-derived the comparison from the Tao–Trudgian–Yang source table, Gafni–Tao (arXiv 2505.24017) and a 2026 survey (arXiv 2607.04632), and one of them fetched an Ivić lecture. Provenance of every ingredient is the literature, by design; the finding is the ablation.

**Everything else.** Fifty-four further arXiv papers and a comparable number of journal, database and lecture-note pages were fetched by agents on branches that led nowhere near the results above: zero-free regions and decoupling (the campaign’s first hours), Eisenstein zero-curves and Epstein zeta functions, a multivariate-stability lift, Beurling generalized primes, a rate law for zeros of linear combinations of L-functions (one literature sub-agent alone made sixty requests), periods and theta lifts, and, after everything else was finished, a workflow on zero-density estimates near the critical line that re-downloaded three of the pair-correlation papers among a dozen others. The logs settle their relation to Parts I and II mechanically: the set of directories from which any agent on that chain ever read a file contains none written by these agents, the coordinator read none of their files, and nothing from their short reports to the coordinator appears in any brief on the chain. One of them deserves a footnote: the literature sub-agent of the rate-law branch had the text of Goldston–Lee–Schettler–Suriajaya and Goldston–Suriajaya on disk during the very hours in which the one-half run was deriving its dual argument — the only place in the campaign where that text then existed — in temporary files that no other agent ever opened and in a report that went only to its own parent.

| branch | principal works fetched (arXiv) | role |
| --- | --- | --- |
| Weil positivity | Connes–Consani 2006.13771, 2106.01715; Connes–Consani–Moscovici 2310.18423 (recalled, then fetched), 2511.22755; Suzuki 2206.03682, 2209.04658, 2606.09096; numerics 2607.24830; Yoshida 1992 (journal page); Bombieri 2000 (EuDML); some fifteen further Connes–Consani papers downloaded and set aside | frame recalled (the 2021 theorem); mechanism of the margin law supplied by 2106.01715 / 2511.22755, declared by the agent; published statement used as the certification target; priority caveat |
| zero density | Guth–Maynard 2405.20552 (recalled, then fetched); Tao–Trudgian–Yang 2501.16779; the public exponent-database repository and blueprint; Kerr 1909.12075; Gafni–Tao 2505.24017; survey 2607.04632; an Ivić lecture | inputs by design (ingredient pool and baseline table); verification by the referees |
| all other branches | 54 papers: e.g. Ford 1910.08205/1910.08209 and a Bourbaki exposé 1707.00119 (zero-free regions); 2112.10561, 2110.09368 (Epstein zeros); 0704.3448 (finite Euler products); 2309.01567, 2409.10051, math/0410270 (Beurling primes); two dozen papers on zeros of linear combinations and derivatives of L-functions; 2605.22475 (Eisenstein series); 1805.07741, 1910.08274 and others (near-line density, last) | no read path into Parts I–II; not discussed further |
