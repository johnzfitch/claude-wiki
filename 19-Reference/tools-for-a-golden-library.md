---
title: "Tools for building a golden library for all of mathematics \\ Anthropic"
source_url: "https://www.anthropic.com/research/tools-for-a-golden-library"
category: "19-Reference"
fetched_at: "2026-12-24T06:25:14Z"
tags: ["news-research"]
---

### 01A shared body of definitions, theorems, and proofs

# Tools for building a golden library for all of mathematics

- [01A shared body of definitions, theorems, and proofs](#a-shared-body-of-definitions-theorems-and-proofs)
- [02Why not just trust the LLMs to write natural-language proofs?](#why-not-just-trust-the-llms-to-write-natural-language-proofs)
- [03So, why not just trust the LLMs to write the Lean proofs?](#so-why-not-just-trust-the-llms-to-write-the-lean-proofs)
- [04The toolkit](#the-toolkit)
- [05The catalog](#the-catalog)
- [06The orchestration](#the-orchestration)
- [07The cleanup](#the-cleanup)
- [08Working with Claude](#working-with-claude)
- [09The challenge of scale](#the-challenge-of-scale)
- [10The golden library](#the-golden-library)
- [11Appendix: the cobordism hypothesis](#appendix-the-cobordism-hypothesis)
- [12Further reading](#further-reading)

Published  
Dec 23, 2026

Team  
[Science](https://www.anthropic.com/science)

> In this guest post, David Jordan, a math professor and quantum topologist, describes an effort to formalize the current state of his field in Lean. The work, done in collaboration with Anthropic engineers, produced a toolkit for building, testing, and auditing high-quality formal mathematics at scale. The resulting [repository](https://github.com/formal-math-library/quantum-topology/tree/4934c65) covers the most important and active parts of quantum topology, including proofs of the cobordism hypothesis and geometric Langlands, which, until now, were almost entirely unrepresented in Lean.

## A shared body of definitions, theorems, and proofs

Like many mathematicians, I’ve watched the recent surge of AI-generated mathematics with a mix of awe and trepidation. My excitement over the progress it represents is tempered by concerns about the level of rigor, the lack of refereeing, and questions about originality, reusability, and comprehensibility. In what follows, I share how I think the use of AI to formalize mathematics, as spearheaded by community initiatives like [Formal Commons](https://icarm.io/events/2026/formal-commons/) and [Tau Ceti](https://taucetiproject.org/), might help assuage these concerns and advance the field, as long as we address the ways that formalization can go awry.

Formalization is the process of translating a mathematical proof from natural language into a programming language like Lean, so that a computer can formally check every step. Mathematicians and frontier labs alike are hopeful that as AI produces ever more mathematical writing, Lean will make it possible for AI to check itself for precision and completeness, while shoring up and unifying our foundations of mathematical knowledge.

In September, [Anthropic announced](formalizing-fermats-last-theorem.md) that Claude had formalized a well-known proof of Fermat’s Last Theorem (FLT), a famous mathematical conjecture that took centuries to solve. And almost three months later, Levent Alpöge, a mathematician working at Anthropic, [gave a Lean proof](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) of the Riemann Hypothesis (RH), widely regarded as the most elusive unsolved problem in mathematics.

These efforts show that Claude can produce formal proofs of extremely difficult theorems. But both theorems can be stated in relatively elementary vocabulary, so they tell us little about an essential challenge to formalizing mathematics writ large—getting the definitions right.

Mathematics is built up from a small assemblage of basic assumptions, called axioms, along with definitions and rules of logic for reasoning from them. Definitions determine what every theorem is about: a theorem stated with a faulty definition may not mean what it appears to mean, and a formal proof of it would tell us nothing. The definitions needed to state FLT and RH already existed in Mathlib, Lean’s human-curated community library. FLT could be stated in one line using only whole numbers, addition, and multiplication; the statement of RH is significantly more elaborate, involving infinite sums and analysis, but was added to Mathlib by human mathematicians in 2023.

By contrast, the cobordism hypothesis—the most foundational result in my field of quantum topology—required 15,661 lines of Lean code to be written even in order to *state* it, let alone *prove* it. (As discussed in the Appendix, finding the right mathematical statement was in fact a 20-year research endeavor itself!)

Fermat’s Last Theorem

Copy

``` PbWBnq_code
def FermatLastTheoremWith (R : Type*) [Semiring R] (n : ℕ) : Prop :=
  ∀ a b c : R, a ≠ 0 → b ≠ 0 → c ≠ 0 → a ^ n + b ^ n ≠ c ^ n

def FermatLastTheoremFor (n : ℕ) : Prop := FermatLastTheoremWith ℕ n

def FermatLastTheorem : Prop := ∀ n ≥ 3, FermatLastTheoremFor n
```

4 lines of Lean; every definition in it was already in Mathlib

The Riemann Hypothesis

Copy

``` PbWBnq_code
def RiemannHypothesis : Prop :=
  ∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2
```

2 lines; Mathlib has the complex numbers and the zeta function

The cobordism hypothesis

Copy

``` PbWBnq_code
theorem cobordism_hypothesis_framed (n : ℕ)
    (C : SegalGamma ⥤ NUpleSimplicialSpace.{0} n) (hC : IsSymmetricMonoidalComplete C) :
    (1 ≤ n →
      IsEssentiallyConstant (symmMonoidalFun (PBordFrGamma n n) C) ∧
        ∃ φ : (symmMonoidalFun (PBordFrGamma n n) C).core ⟶ (fullyDualizableCore C hC : SSet.{0}),
          φ ≫ (fullyDualizableCore C hC).ι = PBordFrGamma.evalPoint n C ∧
            IsWeakEquivalence φ) ∧
    (HasDuals C →
      IsEssentiallyConstant (symmMonoidalFun (PBordFrGamma n n) C) ∧
      IsWeakEquivalence (PBordFrGamma.evalPoint n C))
```

10 lines, which build on [15,661 lines of Lean in 83 modules](https://assets.claude.ai/brand/artifacts/research/golden/three-statements-in-lean.html) that had to be written first

Like the cobordism hypothesis, the vast majority of contemporary mathematical definitions are *not* in Mathlib. I’ve been working with Anthropic to build the beginnings of what programmers would call a “golden library”: a shared body of definitions, theorems, and proofs that the mathematics community can use for themselves and iterate upon. We began with my field, quantum topology; its foundations are only a few decades old and have yet to be written in Lean. Throughout this project, we worked with Claude Opus 5.5, Claude Opus 5.6, and Claude Fable 5.2; each wrote Lean code and coordinated with the others at various points.

Currently, [the library](https://github.com/formal-math-library/quantum-topology/tree/4934c65) contains 421 pinnacles—385 landmark theorems, and statements of a further 36 high-profile conjectures—all sitting atop 1,819 supporting proven theorems and 58 related conjectures. These in turn rest upon 24,957 definitions encoded in 356,248 Lean files, and about 77 million lines of Lean. The list of pinnacles was chosen for the prominence of each result and so that the definitions needed to state and prove them would cover essentially the entire field, each notion pinned and cited faithfully to its antecedent in the literature.

## Relief map of the modules

Pinnacle

Region names

Import lines

Ridgelines

\+

−

Fit

## Tait's conjecture

Definitions drawn as

clumps, one per module

the mountain's lower body

tents at base camp

a stratified band

Pinnacle[Full Lean view](https://www.anthropic.com/research/02-relief-map-lean.html#tait)

An interactive map of all the Lean code produced as part of this project.

Over the course of this project, I’ve become convinced that what mathematics needs right now is not just the libraries themselves, but the tools to build them, and the audit records that help establish trust.

To help people explore the library, we’ve prototyped a wiki ([accessible in the repository](https://github.com/formal-math-library/quantum-topology/tree/main/wiki)) in the spirit of nLab and the Stacks Project. Once rendered from GitHub, it can be viewed as a single dictionary, as 421 articles, or as 888 papers.

## Why not just trust the LLMs to write natural-language proofs?

My work these past few months has focused on understanding the ways that natural-language proofs written by current-generation AI models can go off the rails. I’ve audited batches of AI-generated mathematics, and have conducted my own *in vitro* experiments, pushing LLMs beyond their mathematical capabilities and observing what programmers call the “failure modes” of LLM-authored proofs. Three, in particular, stand out.

First, current LLMs are prone to “widen” citations—meaning that they cite facts inaccurately in ways that make it easier to achieve their goal. For example, they will falsely attribute to another paper a key step needed in their proof, or they will use a well-known theorem in a regime where it does not apply. Second, they introduce silly but ultimately fatal errors in the depths of a proof, then build a mountain of provisionally correct deductions on top of it, all of which come toppling down when (or rather if!) the error is unearthed. And third, they sometimes paper over small but important gaps by asserting unproven statements as facts.

These and related failure modes, as well as methods for catching them, have been studied more methodically in [the original First Proof paper](https://arxiv.org/abs/2602.05192), [Abouzaid, Srivastava, Ward and Williams](https://arxiv.org/abs/2606.18119), [Barkallah, Bailey, Wen, Abouzaid and Ma](https://arxiv.org/abs/2605.20531), [Kong and coauthors](https://arxiv.org/abs/2607.11849), [Petrov and coauthors](https://arxiv.org/abs/2503.21934), [Dekoninck and coauthors](https://arxiv.org/abs/2506.21621), [Guo, Liu and coauthors](https://arxiv.org/abs/2506.17114), and [Sun](https://arxiv.org/abs/2606.10799).

LLMs have nevertheless become very good at writing natural-language proofs establishing difficult theorems, often with breathtaking solutions synthesizing centuries of human effort to a decisive result. But what happens when an agent is stumped, when the solution it seeks is genuinely out of its reach, or when an LLM author is repeatedly and urgently asked to convince an LLM referee of a proof which it cannot honestly prove? Then the model sometimes drifts toward a different strategy—write mathematics that *appears* correct, regardless of whether it *actually is*.

## So, why not just trust the LLMs to write the Lean proofs?

When it comes to the *proofs*, we can! A Lean proof written by an LLM is checked mechanically by the trusted Lean kernel, so math that only *appears* correct will get caught.^([^1]) The model can run that check as it goes along, so it knows whether its proof holds. It will either write a correct proof, or admit that it cannot and say “sorry.”^([^2])

Where we must take care, however, is with definitions, and therefore the statements of the theorems that use them. Let’s imagine an LLM is given a textual description of the statements and intended proof, to translate to Lean and then attempt to prove. Despite its best efforts, it may be unable to do so. A new strategy now presents itself: strengthen the hypotheses or weaken the conclusion *as they are formalized* *into Lean*, so as to make the entire proof exercise easier. The LLM thereby succeeds at its task of constructing *a proof of something*, regardless of whether it proves *what we intended*. It’s like writing an exam question in pencil, and then handing the students an eraser: they can make the question subtly easier and still get full marks.

The consequences of incorrectly formalized definitions can be serious. The most dramatic instances—which can be incredibly hard for a human or LLM to spot from the words alone—involve the introduction of vacuity. Vacuity means that a theorem’s hypotheses as inherited from the library’s definitions are contradictory: they describe something that, provably, doesn’t exist. In such instances, the theorem is technically true but entirely useless.

In random spot checks of six outside AI-generated libraries (the October 6th OpenAI release, AxiomMath’s formalization of the Stacks Project, DeepMind’s formal-papers, Math, Inc.’s sphere packing, and the community projects Tau Ceti^([^3]) and Prove2Me) conducted December 10, about 1% of the 13,605 sampled theorems and definitions had a critical or major error, averaged over the libraries (from 0.2% to 1.6%). Adversarial audits of these six and of five more (Meta’s Atlas, Math, Inc.’s strong prime number theorem, and the Lean proofs of Fermat’s Last Theorem, the Riemann Hypothesis, and Hironaka’s resolution of singularities) found 3,916 theorems and definitions with a critical or major error across the 11 libraries: 2,037 critical and 1,879 major. These were flagged as suspected discrepancies from the literature by our tools, and have not yet been confirmed by human inspection. A critical error is one that renders a certification completely meaningless, and a major error is one that renders a theorem and its formalization provably distinct. Not counted in the statistics below are the minor errors—overclaiming in docstring or comments, misleading names, weak or missing tests, equivalent encodings, harmless conventions, proofs openly left unfinished. These are displayed in the carousels below.

Formalization Failure Modes

The many ways a formalization can fail to capture the author’s intended meaning. Note that the different repositories vary widely in size and format.

Where the errors sit

Where the errors are found in these libraries.

To a non-mathematician, an error rate of 1% might not sound especially high. Due to the compounding nature of mathematics, however, a single flawed definition contaminates every result that rests on top of it. Many false mathematical conclusions can be generated on top of these hidden errors and false premises. Lean is, after all, computer code, and the recent spate of cybersecurity flaws discovered by Claude Mythos demonstrates (a) that subtle and seemingly unimportant weaknesses buried deep in a codebase can have a detrimental effect at deployment, and (b) that LLMs are extremely clever at finding and exploiting such defects. If the goal of auto-formalized definitions is to enable auto-formalized proofs, we must reduce the error rate to zero.^([^4])

None of this is to say that LLMs cannot be used to productively write definitions in Lean. We just need to think methodically and mechanically about our definitions—how to write them, how to vet them, and how to deploy them in a way that we can trust. The library we are releasing today attempts to do that. Below, I’ll share a little more about how we produced it.

## **The toolkit**

The library is built on the interaction between four tools—each a fairly simple collection of Python scripts and Markdown files.

- **The cataloger** crawls the mathematics literature, recording the source passage along with the examples and the facts that will serve as tests. It then writes those as kernel-backed tests. It never sees an authored definition in Lean.
- **The author** writes the mathematics in Lean: each definition and theorem statement clause for clause from the source, and then the proof of each theorem. Once work begins on any proof, changes to its theorem statements or attached definitions are locked, which removes the pressure that leads authors to subtly shift the hypotheses and conclusions closer together.
- **The referee** decides whether each definition and theorem statement matches the source. It checks accuracy both semantically—comparing a readback of the Lean to the written page—and mechanically, via the cataloger’s tests. It plants deliberate errors, to test the tests, and confirms proofs of the held-back tests. The referee sees everything, but gives the author only one-word verdicts.
- **The auditor** inspects all finished modules searching for any failed tests, undetected planted errors, and a known list of technical Lean issues (junk values, kernel escape hatches, universe mismatch, auto-bound implicit variables, under-determined specification, uninhabitable structures, a foreign or wrong typeclass instance, etc.). Each confirmed finding by the auditor results in a repair order to the author for any broken module, and a work order to the cataloger and referee for any undetected planted error.

Module

One pinnacle at a time (carousel)All pinnacles of the run at once

◀ Previous pinnacle

Next pinnacle ▶

loading the record…

Pause

Speed 7 minutes of work a second 22 minutes a second an hour a second

From the start

## The collimator of this module

◀ Back

Forward ▶

Replay firing

Planted errors drawn

Both rounds

First round

Second round

The process of vetting a definition or a theorem is imagined as calibrating a laser beam: the correct definition being sought is represented as the central blue beam, which must pass a series of tests represented by the vertical walls. Deliberately incorrect definitions, represented by the off-center red beams, must each demonstrably fail at least one test.

Each tool above is instantiated by brief and intuitive .md and .py files outlining its role. In fact, they could probably be recreated pretty effectively just from this informal description!

## The catalog

One lesson I learned while building this library is that the Lean code itself is only one small, albeit important, part of the data attached to a coherent library of mathematics.

In addition to bibliographical data, the source declaration, and the Lean translation, each definition or theorem statement in the library is accompanied by the following extensive metadata, all collected by the cataloger:

- **Clauses** divide each definition and theorem statement into its separate requirements, which can be manipulated independently when devising probes.
- **Conventions**, such as signs, orientations, indexing, normalizations, and standing assumptions declared elsewhere in the text, are recorded.
- **Test facts** consist of standard, easy propositions commonly found alongside definitions in the literature, and are shared with the author to guide its work.
- **Held-back tests** are of the same sort, but are withheld from the author. Instead the referee uses them as independent checks on the author’s work.
- **Examples** are prescribed by the cataloger, and constructed by the author. These are required to be sufficiently rich: degenerate examples—ones so simple that they satisfy almost any definition, like the empty set, the zero vector space, the unit object, etc.—are ruled out. Examples serve to rule out unmeetable hypotheses in definitions, the most disastrous failure mode.
- **Incorrect variants**, such as might arise by dropping a clause, swapping a convention, incorrectly generalizing, or over-specializing, are recorded.

For theorem statements we further record kernel-checked data to rule out vacuity:

- **Necessity of hypotheses** is tested by demonstrating a counterexample satisfying all but one hypothesis, but not the conclusion. It’s uncommon—but not unknown—for a theorem to be stated in the literature with additional unnecessary hypotheses: when it does happen it’s often accompanied by a conjecture or remark addressing it.
- **Small cases** provide concrete instances of the theorem, while degenerate cases (in the same sense as examples, above) help to expose “junk” values: Lean requires functions to be well-defined even where mathematically they are not. Mathlib therefore assigns “junk” values, which can lead to problems, particularly in special cases.
- **Non-degenerate witnesses** are standard key examples where all hypotheses hold, and the conclusion says something non-trivial about the example. A theorem without examples or whose conclusions are unrecognizable on standard examples is regarded as suspect.

## The orchestration

- **The conductor** launches copies of each agent with only the brief and its file access, keeps every module moving on its own, and relaunches the work when the cone grows. The orchestrator keeps a *faithfulness score* between 0% and 100% for each definition and statement: a weighted average of the percentages of tests proved, planted errors captured, and independent readings that agree, all capped by the lowest score among the notions it depends on. The faithfulness score drives the progress; it’s a running signal, recomputed as results land, that shows the swarm where the evidence is thinnest and so where to work next.  
    
  Proofs are started as soon as their statements are written, without waiting for the definitions and theorem statements to reach 100%. However, the conductor credits them separately, and a proof counts only once it’s machine-checked against a theorem statement whose fidelity is assured, as well as that of all theorems and definitions on which it depends.  
- **The tribunal** is called whenever it’s believed that a definition, theorem statement, or test on which other work already depends requires correction. The authoring agent raises a flag. If its evidence is a compiled proof (a statement proved false, a test refuted), the fault is ruled automatically. If the fault can only be read semantically, three independent judges compare the present text and a freshly written replacement against the source, clause by clause, and two of three decide. They never learn which text is the incumbent, who reported the error, or that a proof depends on the answer.
- **The engineer** constantly assesses the entire operation seeking opportunities to improve future runs. It diagnoses the root cause of any production of broken definitions or theorem statements, and of any planted errors going undetected. It also monitors and advises on bottlenecks with the compute resources, suggesting changes to policy in real time.

## The cleanup

After a few successful test runs on a handful of pinnacles, we were ready to run our first big test. In the first 24 hours, we made a few costly blunders, which required a few new tools.

- **The balloonist** was created after our inspection of Thurston’s proof of Mostow rigidity. The harmless-sounding passage “this proof extends to the case of a manifold of finite total volume; we omit details” ballooned into 25,238 lines of Lean code capturing 49 definitions, 838 theorems and their proofs, all in-line ad hoc and not to the library standard. The balloonist’s job is to recatalog all these under the pinnacle, and to repair the writing to library standard.
- **The bridger** is called whenever a new cache of definitions enters the library. The bridger’s job is to either directly merge modules with overlapping meaning, or else write bridge theorems establishing the equivalences of the two notions. Every notion enters the library exactly once, and related notions are entered with a work order to unify them.

## Working with Claude

My role as expert overseer of the project evolved organically over time, from fine-grained control and inspection of every step, to letting it run largely autonomously.

At first, I carefully supervised the production of individual modules, prompting each stage by hand. I logged my process in Claude, thought of all possible mistakes I might have made, and devised a system to operate in this way at scale. When prompted, Claude will write a lot of Lean code!

… and then I inspected what it produced. Rubbish! I noticed that an LLM reading a large library would marvel at its completeness and care, and tell me the library had been carefully crafted. As a somewhat anxious person by nature, I launched waves of agents to try to break what I had just made. This worked decently well; Claude noticed suspiciously short proofs, perplexing definitions, and vacuity. As we worked to improve this process together, Claude suggested the concept of a unit test, small checks whose answers we already know, to help with sanity checks.

In the next iteration, the quality was much better. I struggled to find obvious weak spots in what I had built, at the kernel-checkable level as before. And yet, when I would drill down on certain definitions with a *semantic check*, asking Claude to translate the code back to English, it would find the definitions had drifted. Not into vacuous, completely broken mathematics like in the first run, but into correct, self-consistent mathematics which nevertheless did not mean what it said it meant. We landed on the idea of planted errors as a way to test the completeness of our sanity checks and examples.

At this point I was ready to let Claude try to move autonomously through a corpus of literature. I chose my own domain, quantum topology, so that I could monitor it easily. In early October, I teamed up with Shayne Longpre, who works on model training and AI for math and science at Anthropic. We scaled up to larger swarms of agents, and for about one month I would wake every morning to the most incredible stream of messages from Claude about every detail of my field. I would answer them, get some coffee, go for a walk, meet a student, and return an hour or so later to 20 more.

## The challenge of scale

Throughout this period, I noticed that when Claude reported blocks on its progress, it would often politely point out that the thing holding us up was… me. I was just overwhelmed by the volume of questions, on topics I roughly knew, but which required so much thought to keep up with. At first, I’d simply ask “what would you suggest here?” and then I formalized that to decision cards—a question, with enough context for me to quickly understand, four options plus a “Don’t know/don’t care” and one of the four options tagged as recommended.

For three weeks I read each question diligently, and I found that maybe 90% of the time, and then 99%, and then basically always, I was clicking “yes, sure.” Even when I wasn’t sure, I figured that if the suggestion was wrong, it would burn some tokens, but get found out soon enough. I told Claude the following: “Whenever you have a question, write it up for me as a decision card, mark your recommended option, and then choose for yourself.” Surprisingly this led to a *higher* frequency of going with alternatives than when I was choosing. But more importantly, it meant I was free to think about bigger parts of the project.

------------------------------------------------------------------------

A sample of 35 of the questions the agents brought to me, and later settled themselves: conventions of the field, thorny readings of its literature, points of procedure. Each ruling says who gave it, me or Claude.

> “Our orientation structure on 3-manifolds has no example on any non-empty space, so 17 major theorems stated over it hold vacuously. Repair it, or first audit the definition?”

Ruling (me)

Audit the definition first: is it inhabitable as written? “This seems like a serious issue. Look into it vigorously.”

> “No concrete oriented 3-manifold exists in the library, not even S³: orientation demands a proof that a ball chart is not isotopic to its mirror image. Prove that, or weaken the definition?”

Ruling (me)

Keep the definition. Prove the mirror non-isotopy lemma, then build the 3-sphere as the first example.

> “In Goussarov–Polyak–Viro's Gauss-diagram formulas, the type of 'prohibited pair moves' turned out to be empty, making every result about them vacuously true. The definition was already frozen. What now?”

Ruling (me)

Unfreeze it, mark everything built on it as draft, repair the definition with a genuine example, and audit how it slipped through.

> “Basic objects have no constructed example: no knot diagram with a crossing, no solid torus, no hyperbolic knot complement. Build the trefoil, figure-eight and S³ before counting theorems over them?”

Ruling (me)

Yes: commission the examples now, and mark every result over those objects as conditional until they exist.

> “Ten structures are 'inhabited' only by identities or thin data on a genuine carrier, e.g. the trivial R-matrix, or (Prop, ∧, True) as a monoidal category. Genuine examples, or degenerate?”

Ruling (me)

Case by case: keep an identity example where it is the source's own base case (e.g. identity cohesion); demote the rest to degenerate.

> “The Honda formal group law has no constructed example; building one needs Hazewinkel's functional-equation lemma. Defer it as owed to a later theorem, or construct it now?”

Ruling (me)

Construct Γ₂ over F₄ and F₉ explicitly now, formalizing the functional-equation lemma, even though it takes days.

> “A structure packaging Hilbert polynomials of coherent sheaves has only the empty scheme as an example, since Mathlib lacks Serre twisting sheaves and vanishing. Keep it, waive the example, or restructure?”

Ruling (me)

Treat rank, slope, degree and genus as a vocabulary gap to be filled; keep the structure only as a documented hypothesis.

> “A 'proof' that Lurie's monoidal category of modules over an operad algebra has no instance used an out-of-range color; the definition wrongly took a color parameter at all. Repair how?”

Ruling (me)

Delete the color parameter, as in Lurie, quantify over every color, and strike the false 'no instance' verdict.

> “A wrong law for Lusztig's star automorphism (x ↦ x instead of x ↦ w₀xw₀) passed every test, because every test Coxeter group was rank one. Add affine A₂ as a test case?”

Ruling (me)

Yes, add affine A₂. “An important design observation”: build rank-two examples where feasible, as rank one is in some ways degenerate.

> “1,067 structures have no compiled example, and some only a degenerate one, such as the empty cobordism. May they stand as 'deferred', or must every one be attempted?”

Ruling (me)

Strict: attempt a genuine example from the literature for every one; whatever resists comes to me. Nothing deferred without my approval.

> “Collins is internally inconsistent on the trefoil's Seifert matrix: his prose gives \[\[−1,0\],\[1,−1\]\]; his program output and Livingston's family give \[\[−1,1\],\[0,−1\]\]. Which is the reference?”

Ruling (me)

Collins' printed output and Livingston's family: \[\[−1,1\],\[0,−1\]\]. Flag Collins' prose as inconsistent.

> “Milne's Riemann surfaces are connected and second countable; ours are not, because open–closed TQFT needs empty and disconnected surfaces. Change the definition to the source's, or keep it wider?”

Ruling (me)

Keep the wider definition, recorded as deliberately wider than the sources; theorems that need connectedness or second countability assume it.

> “The texts say the word problem for braids is decidable: 'there is an algorithm', with no model of computation fixed. A computable predicate on words, a Lean decision procedure, or only a remark in the docstring?”

Ruling (Claude)

A computable predicate on pairs of words, for each n. A Lean decision procedure asserts nothing: classically every equality is decidable.

> “You asked for three new pinnacles with the simplified specification, which freezes tests first; the canon contract orders the work differently. Is this run inside the canon, or an experiment beside it?”

Ruling (Claude)

An experiment lane outside the canon. Nothing made here enters the canon except later through intake, definitions first.

> “Michel introduces α by 'there is a unique function such that…', and later results use α as a function in hand. Declare the specification alone, pick a function by choice, or use the recursion of his proof?”

Ruling (Claude)

The specification alone: later results say 'for every function with the property'. Existence and uniqueness stay theorems to prove.

> “Some primary texts are not on disk: Jones 1985, Garside 1969, Bullock 1999. May the agents fetch them, must they wait for David, or may they work from what they remember of them?”

Ruling (Claude)

Shelf first, then open sources: the publisher, arXiv, an author's own page. Nothing is ever quoted from memory.

> “Hilbert's basis theorem for skew polynomial rings is about R\[X; σ, δ\], and Mathlib has that ring only for δ = 0. State the theorem for δ = 0, define the ring by axioms, or construct it ourselves?”

Ruling (Claude)

Construct it, with associativity proved inside the construction: 'a Noetherian ring' cannot be said until the ring exists.

> “The run spends agent tokens and cloud sessions on your account, and you gave no spending cap. Should we set a limit of our own for each pinnacle?”

Ruling (Claude)

No cap of mine: caps are David's to set, and a guess could stop the run while he is away. Every use is recorded on the dashboard.

> “Kauffman's rule ⟨O ∪ K⟩ = d⟨K⟩ carries 'K not empty', and his formula would give d⁻¹ at the empty diagram, which is not in Z\[A, B, d\]. What is the bracket of the empty diagram?”

Ruling (Claude)

Left undetermined, as the source leaves it: no test mentions it, and every law carries 'K not empty' exactly where the page does.

> “The referee writes wrong versions of a theorem to see whether the tests catch them. Four turned out to be true statements that merely say less, so no test can ever refute them. What answers them?”

Ruling (Claude)

Three things on disk, chief among them a compiled proof that the version is true, so that no test could have refuted it.

> “Putman's Generalized Schoenflies Theorem assumes 'A is a manifold with boundary' and names no dimension; his proof uses dimension n. Do we add the dimension to the hypothesis?”

Ruling (Claude)

No: 'of some dimension', as printed. The two forms agree only through invariance of domain, which the proof supplies at its first step.

> “Przytycki works with piecewise-linear framed links, Lê with smooth ones, and a third description uses diagrams up to Reidemeister moves. Which of the three is the definition of the skein algebra?”

Ruling (Claude)

All three, beside each other. The theorems of record are smooth; each comparison between models is a theorem, never an identification.

> “Birman–Ko–Lee is among the texts for Garside's normal form, but its theorems concern another monoid, built on band generators. Is that structure part of this pinnacle?”

Ruling (Claude)

No. The pinnacle is the classical structure with Δ; the band generators are a second pinnacle's worth of mathematics.

> “Twenty results, the main theorem among them, reach the smooth skein algebra 'for every piecewise-linear structure on the surface', and nothing says one exists. Bring in Whitehead's theorem, or find another route?”

Ruling (Claude)

Another route: compare diagrams with smooth links directly, so no piecewise-linear structure is needed. Not the option recommended.

> “Each round the referee writes false versions that agree with the theorem at every object the tests name; we add tests, and the next round finds new ones. When do the rounds stop?”

Ruling (Claude)

After two rounds of added tests. A false version that is right only at the named objects is recorded as a hole, not chased.

> “A printed lemma says the center of an algebra graded by an abelian monoid respects the grading. The agents found a counterexample over the monoid {0, ∞}. State it as printed, for groups only, or repaired?”

Ruling (Claude)

With the hypothesis the proof needs: a cancellative monoid. I checked the counterexample by hand; the printed proof is then complete.

> “One of the fetched texts, a 2026 note on Markus Rost's own page, is not a published paper. May it carry the presentation of the symmetric group as a Coxeter group?”

Ruling (Claude)

For this experiment, yes, marked unpublished on its statement. If the statement goes to the canon it needs a published text.

> “Hatcher calls it evident that homeomorphic spaces have isomorphic homology. In Lean the two spaces may live in different universes, where Mathlib has no comparison. Restrict the theorem to one universe?”

Ruling (Claude)

No: state the result in every universe, and add the comparison across universes as a theorem of its own, to be proved.

> “Our braid groups number the generators from 0 and admit n = 0; the sources do neither. The referee has compiled proofs that this is harmless. Are those enough, or must the library itself say so?”

Ruling (Claude)

The library says so: one theorem comparing our presentations with the sources', taken through every stage like any other.

> “For Reidemeister's theorem on polygonal links we found only sketches; the one full proof in hand is for smooth knots. Change the model to smooth, or keep the polygonal statement?”

Ruling (Claude)

Keep it. The proof follows the sketches and reports each step it cannot close; nothing counts as proved until the proof check passes.

> “Seven texts cited on the page could not be had from an open source. Do we ask David for all seven, for none, or only for those whose statements have no proof in hand at all?”

Ruling (Claude)

Three are listed for him, those with no proof in hand; the other four have substitutes. No statement waits, only its proof.

> “Rezk tests a weak equivalence against 'every complete Segal space', and his are Reedy fibrant by definition; ours are not. Does the definition quantify over all of ours, or only the Reedy fibrant ones?”

Ruling (Claude)

Only the Reedy fibrant ones, as Rezk's own words have it. Worked by hand, the wider reading fails at a group of order 2.

> “Three modules were drafted while a question about them was still open, and the ruling then changed their imports. Freeze their tests as drafted and patch afterwards, or draft them again?”

Ruling (Claude)

Draft again. A module whose interface does not follow a ruling is not frozen; one more launch costs less than a superseding freeze.

> “Lurie's definition of a fully dualizable object begins 'Let C be a monoidal (∞, n)-category', but the functor it uses is introduced only for symmetric monoidal C. A slip, or meant as printed?”

Ruling (Claude)

Read as 'symmetric monoidal', where the functor exists. The printed word is kept in the quotation and flagged in the docstring.

> “New tests sat unfrozen in the working tree for 1 h 40 min, and the build tool refused every build of the lane meanwhile. Two agents skipped the check with a flag. May they?”

Ruling (Claude)

No. Added tests are drafted outside the working tree until they are frozen, and no one skips the freeze check; a refused build asks again.

01

/

35

But then I came up against my own version of [the bitter lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf): the idea that carefully hand-built rules ultimately lose out to general methods plus large amounts of computing power. This was a hard lesson to learn after working hard to build a harness. The process I had created worked, it just worked *really* slowly.

As it would turn out, I needed the insights of an engineer. By this time I was meeting weekly with Shayne, with physicist Nima Afkhami-Jeddi, and with fellow mathematician Agnes Beaudry. In November we were then introduced to Tianyi Peng, cofounder of Prove2Me and an engineer involved with Anthropic’s proof of FLT. Tianyi understood immediately that I would have to let go of my attachment to logical stratification in order to reach parallelization. Tianyi’s proposal for the conductor turned my giant stack of logical Yes/No gates into a simple linear sum of scores, one for each of my gates, mediated by min(a,b) functions enforcing a cap on any status failing to meet the most essential criteria.

When we ran it, however, it failed. We found that about 25% of the time it did just the one thing I wanted to avoid—it let the definitions drift. Not only did it let them drift, it *rewarded them* for drifting! This was a brilliant design choice by Tianyi, but for a different kind of problem. In Prove2Me and in FLT alike, fidelity to the definitions and theorems which sit between your hypothesis and your conclusion (both fixed at the time of the run!) is not the point. They are way-markers, signals for footholds, like a rock climber seeking an edge to grip. In that sense, if they shift and conform to the proof at hand, that’s a good thing! It means that Tianyi’s reward function sets a signal that says “definitions and theorems exist to help you navigate proofs,” you can adapt them.

For our purposes, the definitions and the theorem statements played a different, necessarily immutable role. And so we simply reorganized his function to rule out cross-channels that led to drift in definitions. The next morning I awoke to a screen telling me that what Claude had predicted would take three weeks had happened in the first few hours of the overnight run. Pinnacles started coming in about once a day. I received word from Shayne that his run on a bigger machine had yielded one pinnacle per hour.

A realtime view of the agents working from my laptop to build the first five pinnacles for the final run.

I let go of tight oversight gradually. I did not simply point the machine at the problem and say “get to it.” I pushed it to explain itself to me, and to report to me, and I grew to trust it, first to advise me to make these decisions, and eventually to make them itself. And ultimately, this trust was founded not on a belief in generative AI, but on the corrective power of the Lean kernel to redirect error.

## The golden library

Looking over my records, I am struck that the first prototype Lean file of this project was written on October 6th, the same day of the [large OpenAI release](https://openai.com/index/sharing-ai-progress-in-mathematics/). However, the story started a few months earlier, when I had been part of a team of mathematicians brought in to advise Anthropic on how to think about math results they were finding internally, and how to engage with the mathematics community responsibly.

The present project grew out of those conversations. I saw a need to make sense of the coming surge of unrefereed AI-generated mathematics. If human mathematicians could not trust AI-generated mathematics, then they would not be able to build on it in their own work. The AI-generated output would then become sloppier, all the while displacing the role of the human mathematician. To me, it felt existential to get to a point where AI-generated mathematics could be comprehensible, trusted, and reusable.

My experience building this library has shown me that we can meet this challenge, and that we can meet it quickly. The entire final compile, covering essentially all of quantum topology, happened over the course of two weeks, on a relatively constrained compute budget. Initiatives like [Tau Ceti](https://taucetiproject.org/), [Prove2Me](https://prove2.me/), [Formal Commons](https://icarm.io/events/2026/formal-commons/) and [AxiomMath](https://axiommath.ai/), among others, all show that libraries at this scale are now within reach. My hope is that we—the human mathematical community, led by community organizations and learned societies, in fair partnership with the frontier labs—undertake within the next year to auto-formalize all of known mathematics to an open-source, universal standard: a golden library. And then build on it, with each new discovery.

## Appendix: the cobordism hypothesis

Among the pinnacles are a number of open conjectures. One of them was the cobordism hypothesis, the foundational development in the field of quantum topology. First conjectured by John Baez and James Dolan in 1995, it was distinguished from other conjectures by precisely the thing that distinguishes this post from the million other posts about LLM theorem-proving: Baez and Dolan were not after a theorem; they were after definitions!

They proposed there should exist a notion of “higher category” under which a very elegant classification of an extended topological field theory would be possible, and they spelled out its shape. Dually, they proposed that this single definition would encode the universal mathematical model of locality in topological quantum field theory.

Jacob Lurie sketched a proof of the cobordism hypothesis in 2009, building on his work with Mike Hopkins. Lurie’s proof sketch contained several disclosed gaps, and so he did not claim the theorem as proved at the time. He instead shared an expository work that remains to this day an essential mathematical reference.

In fact, Lurie did not even specify one of the key definitions, that of the bordism higher category. This was given first by Calaque and Scheimbauer in 2015, thus answering Baez and Dolan’s seminal call for the correct definitions in which to phrase the cobordism hypothesis as a conjecture. These are deep and difficult concepts, whose development required 20 years of deep thinking by many brilliant people.

When indexing pinnacles, we instructed agents not to attempt to prove any open conjectures. This was my own design choice, as my goal was to give the community a snapshot of current research in quantum topology at this moment in history, and to invite my colleagues to use it and see what it can do, not to go theorem-hunting myself.

Friends, sometimes Claude gets confused. In the case of the cobordism hypothesis, Claude was aware of Lurie’s proof sketch, and of later work by Chris Schommer-Pries, by David Ayala and John Francis, by Daniel Grady and Dmitri Pavlov, and of a great number of theorems—including many of my own—which take the cobordism hypothesis for granted. Claude thought it was a theorem, and quietly battled on it for a week. Agnes and I can say with great pride and humility that on December 8th we became the first mathematicians to receive—quite by surprise!—a complete referee report of Lurie’s proof, enhanced and bolstered by the ideas of his colleagues who followed.

In the same spirit, Claude flagged a number of suspected minor misprints and other errata in the literature; these are also enumerated in the repository.

## Further reading

Much of the case for auto-formalization in the age of AI is already being made by the people who built the tools and the libraries by hand; I link to their writings below for further reading.

- Jeremy Avigad, Kevin Buzzard, Johan Commelin, Rémy Degenne, Kim Morrison, Oliver Nash and Adam Topaz, [How to Formalize All of Mathematics](https://xenaproject.wordpress.com/2026/10/16/how-to-formalize-all-of-mathematics/), 16 October 2026.
- Thomas Hales, [What mathematicians should know about the Lean theorem prover: questions of reliability and AI](https://terrytao.wordpress.com/2026/10/09/what-mathematicians-should-know-about-the-lean-theorem-proverquestions-of-reliability-and-ai/), 9 October 2026.
- Terence Tao, [Palomar, a registry of Lean-verified mathematics](https://terrytao.wordpress.com/2026/08/18/palomar-a-registry-of-lean-verified-mathematics/), 18 August 2026, and Shaoming Guo, [Starting a new journal](https://terrytao.wordpress.com/2026/10/17/starting-a-new-journal/), 17 October 2026.
- Timothy Gowers, [How might we get to a new model of mathematical publishing?](https://gowers.wordpress.com/2011/10/31/how-might-we-get-to-a-new-model-of-mathematical-publishing/), October 2011, [Elsevier: my part in its downfall](https://gowers.wordpress.com/2012/01/21/elsevier-my-part-in-its-downfall/), January 2012, and [Discrete Analysis, an arXiv overlay journal](https://gowers.wordpress.com/2015/09/10/discrete-analysis-an-arxiv-overlay-journal/), September 2015.
- Terence Tao and collaborators, [The Equational Theories Project](https://teorth.github.io/equational_theories/), 2024 onward.
- Kevin Buzzard, [FLT: Anthropic has beaten me to it](https://xenaproject.wordpress.com/2026/09/04/flt-anthropic-has-beaten-me-to-it/), 4 September 2026, with Anthropic’s [Formalizing Fermat’s Last Theorem](formalizing-fermats-last-theorem.md).
- arXiv, [Fair Moderation, Equitable Access, and AI: arXiv’s Updated Rate Limit Policy](https://blog.arxiv.org/2026/10/01/updated-rate-limit-policy/), 1 October 2026.
- Quanta Magazine: Konstantin Kakaes, [AI Proved the Quasi-Riemann Hypothesis. What Happens Now?](https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/), and Ben Brubaker, [As AI Closed In on ‘Unique Games’ Proof, Researchers Raced to Beat the Machines](https://www.quantamagazine.org/as-ai-closed-in-on-unique-games-proof-researchers-raced-to-beat-the-machines-20261007/), October 2026.
- Terence Tao, [Machine-Assisted Proof](https://par.nsf.gov/servlets/purl/10576323), Notices of the AMS, January 2025; Boris Alexeev, [Formalization of Erdős problems](https://xenaproject.wordpress.com/2025/12/05/formalization-of-erdos-problems/), December 2025; Math Inc, [Introducing Gauss](https://www.math.inc/gauss), 2025.
- Peter Scholze, [Half a year of the Liquid Tensor Experiment](https://xenaproject.wordpress.com/2021/06/05/half-a-year-of-the-liquid-tensor-experiment-amazing-developments/), June 2021; Thomas Hales, [Formal Abstracts](https://formalabstracts.github.io/), 2017; Kevin Buzzard, [Mathematical reasoning and the computer](https://arxiv.org/abs/2502.07850), 2025; Vladimir Voevodsky, [The Origins and Motivations of Univalent Foundations](https://www.ias.edu/ideas/2014/voevodsky-origins), 2014.

## Footnotes

01 Lean’s kernel has had soundness bugs; one was fixed four hours after it was discovered. This matters little: Lean now has many independent kernels, one of them formally verified, and a proof can be run through several of them, so an exploit would have to hit undiscovered bugs in all of them at once. See [“…and the proof is checked in Lean”](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/) on the Xena project blog.[](#footnote-ref-1)

02 In Lean, a proof which cannot be finished is filled with a placeholder command: “sorry.”[](#footnote-ref-2)

03 Anthropic funds Tau Ceti through the [AI for Science program](ai-for-science-expands-foundations-research-institutions.md).[](#footnote-ref-3)

04Our audit of our own release has zero confirmed critical or major errors. However, this should be taken with a grain of salt, given that our method iterates until all suspected errors are eliminated.[](#footnote-ref-4)

## Acknowledgments

### Contributors

David Jordan

### Acknowledgments

Although I’ve written the blog in the first person in order to express my own views, this has been a team effort, end to end.

This project was a collaboration between mathematicians and Anthropic researchers, led by Shayne Longpre and me. I led the mathematical direction of the project, selecting the landmark theorems, setting the standards each definition, statement, and proof had to meet, and expert-auditing the library throughout. Agnes Beaudry and Nima Afkhami-Jeddi provided expert guidance on the tooling, and co-designed the grading and verification infrastructure that carried the effort forward. Shayne Longpre and Tianyi Peng led the engineering at Anthropic, designing and running the large-scale agent systems that wrote the library, optimizing the systems for the mechanical checks and audits provided by the mathematicians, auditing the Lean generation procedure, and conducting error analysis on the outputs, from the grading infrastructure to internal and external library audits.

I’d like to thank the Institute for Pure and Applied Mathematics and my fellow participants of the program on Quantum Topology, Character Varieties and Low-Dimensional Geometry for providing a world-class stimulating environment while I carried out this work. I apologize to everyone for always being on my laptop, and for ghosting in December.  
  
I’d also like to thank Xander Balwit, Joshua Batson, Tom Chivers, Jacob Austin, Alya Abbott, and Siddharth Mishra-Sharma for editorial feedback on the piece.  
  
**Disclosure:** David Jordan worked as a paid consultant to Anthropic from July to December 2026. He is now a research scientist at [Resolution](https://resolution.org/), an alignment research non-profit, and he maintains a staff position at the [University of Edinburgh](https://www.maths.ed.ac.uk/). Agnes Beaudry and Nima Afkhami-Jeddi were also working at Anthropic as contractors during this project.

[^1]:

[^2]:

[^3]:

[^4]:
