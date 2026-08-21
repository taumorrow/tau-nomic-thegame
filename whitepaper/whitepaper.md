# A Playable Nomic with a Provably Entrenched Core

**Two-level self-amendment on a decidable substrate**

Taumorrow · Draft · August 2026 (first public draft July 2026)

doi:10.5281/zenodo.22038825

---

## Abstract

Nomic — the game in which changing the rules is the game — has been played since 1982.
Where it has been computerized, a machine *executes* player-authored rules; whether a
proposed rule change is *legal* with respect to the constitution so far still rests on
human interpretation. We report — and are not aware of prior work combining — a playable Nomic-family
multiplayer system in which the legality of a proposed rule change, *defined as* logical
consistency with the current constitution (with redundancy and conflict against a sealed
core), is **decided by computation in a decidable logic** rather than *executed* by a
general-purpose interpreter or *adjudicated* by humans — the same verdict for every player
on a common build, for the ratified specification — and in which preservation of the
sealed core under **every amendment the kernel admits** is an **inductive invariant of the
kernel specification**: its step a validity in the theory of atomless Boolean algebras,
its base the genesis seal, its realization by the running kernel evidenced by
verdict-identical replay. We establish *preservation*, not the *wisdom*, of a sealed
core. Three single-level designs each
lose one of {replace-open content, closed rule-of-change, decidable adjudication}; a
two-level design — a fixed kernel governing law-held-as-state — attains all three, and we
argue this is not incidental. We describe the institution built on the kernel (computed
ratification of natural-language proposals, commit–reveal fairness with order-independent
resolution, roles as entailments, a well-formed randomness beacon, quantitative rights) and the
proofs-as-gates discipline behind each claim (kernel claims reproducible today from a
public suite; institution-layer artifacts remain private, §10). We state the trusted
computing base and the limits plainly: this proves nothing about arbitrary programs; it is
precisely the restriction to a decidable fragment that makes the invariant possible and
bounds what "law" can express. Read most sharply, the design is a *separation*: the kernel
computes what the logic decides; the value residue is surfaced for human choice, never
simulated. The construction is disclosed openly; §9 explains what is
public, what is the operational moat, and how priority is anchored.

---

## 1. Introduction

In 1982 Peter Suber published Nomic, a game whose moves are changes to its own rules. Its
long-running descendants — Agora (1993–), BlogNomic (2003–) — share a feature with every
constitution ever written: when players disagree about what a rule means or whether a
change is legal, **a human judges**. Even computerized Nomic has, to date, meant a machine
that *runs* player-authored rules (§8); the question "is this amendment consistent with the
constitution we already have?" is not one such systems answer — their rule bodies are
Turing-complete, so in general they cannot.

This paper reports a system that answers that question for a well-defined class of rules:

1. Rules are values in a decidable logic. Whether a proposed amendment is consistent with
   the current constitution, redundant given it, or in conflict with an entrenched core is
   **decided by computation** — identically for every player, every time.
2. A **sealed core** (the "floor") can only grow. That the floor is preserved under every
   admissible amendment is a **machine-checked invariant**, not a design intention (§4).
3. Everything else is a game: proposals, debate, votes, points, scheming. Finding
   loopholes is allowed and celebrated, in the tradition of Agora — with the property,
   new here, that any exploit's blast radius is bounded from below by the sealed floor.

**Contribution.** We are not aware of prior work combining, in one system:
**(a)** a playable Nomic-family multiplayer game in which the legality of a proposed rule
change — *defined as* logical consistency with the current constitution, together with
redundancy and conflict with a sealed core — is *decided by computation in a decidable
logic* (rather than *executed* by a general-purpose interpreter or *adjudicated* by
humans), the same verdict for every player on a common build, for the ratified
specification; and **(b)** preservation of the sealed core under every amendment the kernel
admits, established as an *inductive invariant of the kernel specification* whose step is
machine-checked and whose realization by the running kernel is *evidenced by
verdict-identical replay*. We establish *preservation, not the wisdom*, of a sealed core,
and claim nothing about arbitrary programs (§7). We lead with these properties, not with
the ordinal 'first': the contribution stands even should a prior prototype surface.
Secondary: an argument, with a machine-checked algebraic core (§3, Appendix B), that
single-level self-amendment cannot combine replace-openness, a closed rule-of-change, and
decidable adjudication; a decomposition of "consensus" into computed validity,
CRDT-mergeable adoption, and a provably minimal ordering residue (§5.6); and a
proofs-as-gates discipline (§6, Appendix A).

**The contribution, framed most sharply, is a *separation*.** A self-governing system that
computes *in full* what its logic decides — legality, entrenchment, consistency — and *names*,
rather than simulates, the value residue it cannot. The separation *principle* is not ours: the
determinate/discretionary boundary (Hart; Leiter's determinate/underdeterminate/indeterminate
taxonomy; Sartor) and the relocation-rather-than-elimination of discretion (Soames; Binns) are
established, and closely prior work (Heydari & Leowald, June 2026) draws the same
propose-then-verify line (§8). What is new here is the *instantiation*: the boundary discipline
running inside a *playable, self-amending* institution whose decidable side carries a
*machine-checked entrenchment invariant* it cannot cross — a combination §8 finds unoccupied. We
claim the instance, not the principle.

**Why a game.** A game is the honest testbed for governance mechanics: stakes are real to
players, adversarial behavior is invited rather than assumed away, failure is observable. A
mechanism that survives motivated players trying to break it *inside the rules* has shown
something no assertion can — which is why a public instance, if and when one is operated,
is designed to stand as an open invitation to break the core (§9).

## 2. Substrate and the decidable fragment

The engine is the Tau Language framework (IDNI AG); the substrate is theirs, the
architecture in this paper is the author's. Three properties carry everything:

- **Specifications are values.** A rule such as "if o1 then o4" is an element of an
  (atomless) Boolean algebra, not text to be interpreted. Conjunction of rules is the
  lattice meet; "rule set A entails rule B" is a decidable question.
- **Decidability.** The elementary theory of Boolean algebras is decidable (Tarski); the
  atomless theory is complete. Satisfiability, validity and entailment over rule values are
  therefore decided — an amendment's compatibility with the constitution is a computation
  with one correct answer, not a jury question.
- **Temporal execution.** A specification can be *run*: state streams evolve step by step,
  the previous state feeding the next. This makes a *living* constitution — content is the
  product of its whole history — executable, not merely checkable.

**The fragment, precisely.** Qualitative law lives in the atomless-BA theory (decidable).
Quantitative law (points, caps; §5.5) uses fixed-width bitvectors — a finite, decidable
theory — injected as facts, never as unbounded arithmetic. The living constitution is a
finite-state temporal recurrence over these. Decidability of the *combination* is inherited
from the engine's decision procedures and is therefore part of the trusted computing base
(§7); what the architecture guarantees is that it never leaves this fragment — no
Turing-complete rule bodies, no unbounded arithmetic. That exclusion is the price paid for
verdicts that are computations (§7).

## 3. The trilemma, and why two levels are forced

The naive design is one level: a single self-referential rule set that also contains its
own rule of change. Parametrize the meta-rule by an *update guard* `u` controlling which
amendments to the rule-of-change itself are admitted. Three settings, three failure modes,
each an executable trace on the substrate:

- **Open guard** (`u` free) → the *two-step coup*: amend the guard, then walk through the
  opened door. This is exactly the **double-amendment** move known from constitutional law
  and from Suber's *Paradox of Self-Amendment* (repeal the clause forbidding a change, then
  make it). We do not claim to discover it; we exhibit it as an executable two-step trace,
  and show a constant guard provably fails at exactly step two. **Loses:** closed meta.
- **Sealed guard** (`u = 0`) → the meta is closed permanently, but *content* becomes
  one-way too: nothing can ever be repealed. **Loses:** replace-open content.
- **Self-referential guard** (`u = i1 ∧ this`) → provably admits only itself; the coup
  becomes unsatisfiable at proposal time. But the same self-reference freezes the guard:
  total monotonicity. **Loses:** replace-open content.

> **Claim (the trilemma).** No single-level design in this family attains all three of
> (i) replace-open content, (ii) a closed rule-of-change, (iii) decidable total
> adjudication. A two-level design attains all three by moving the rule-of-change *out of
> the amendable object*: a fixed kernel governs law held as state.

Two honesty notes. First, this is an argument over the parametrized family above, not a
universal impossibility over every conceivable single-level mechanism; the strength is that
the three settings exhaust the *qualitative* choices for the guard (open / closed /
self-referential), and each fails a *different*
corner. Second, its algebraic backbone — the lattice facts that make "redundant = entailed",
"floor absorbs", and "meet preserves entailment" precise — is seven machine-checked
validities with three negative controls (Appendix B); the failure-mode traces are
executable. The trilemma is thus an *argued* result with a *checked* core, not a single
impossibility formula. Quantitative variants a reader may propose — a *time-locked* guard
(amendments to the meta take effect only after a delay) or a *threshold* guard
(supermajority to amend the meta) — postpone or raise the price of the two-step coup but do
not close it: the guard remains in the amendable object, so a sufficiently patient or
sufficiently large coalition still walks through. Only removing the rule-of-change from the
amendable object closes it, which is the two-level move.

The escape — the two-level architecture:

```
        ┌──────────────────────────────────────────────┐
        │  KERNEL  (fixed spec — the rule of change)     │   never amendable in-game
        │  decides: ADD · SEAL · REPLACE · redundant ·   │
        │           unauthorized                          │
        └───────────────────────┬──────────────────────┘
                                 │ governs
        ┌───────────────────────▼──────────────────────┐
        │  LAW  (held as state, fully replace-open)      │
        │                                                │
        │   law[t] ───ADD (∧ p)──▶ grows                 │
        │      │                                         │
        │      └───SEAL──▶  seal[t] ◀── floor, monotone  │
        │                     │                          │
        │   REPLACE: law ← seal ∧ p   (never below floor)│
        └────────────────────────────────────────────────┘
              two levels ⇒ replace-open law + closed meta
```

The kernel is the notary; the law is the living document. The rule-of-change is closed
*to in-game moves* because it is not in the amendable object at all — which is exactly why
it needs no guard that could be couped. It is not closed to the operator, who can change
the engine build; that is a separate, external trust boundary we treat explicitly rather
than hide (§7, "the operator is in the trusted base").

## 4. The ratchet, and the preservation invariant

The kernel maintains two state streams: `law` (the living constitution) and `seal` (the
floor). Five operations, each returning a verdict code:

| Op | Semantics | Verdict |
|---|---|---|
| ADD | `law ← law ∧ p` if consistent, else rejected | 9 / 8 |
| SEAL | `seal ← law` — today's law becomes permanent floor | 5 |
| REPLACE | `law ← seal ∧ p` if consistent with floor, else rejected | 3 / 8 |
| (redundant) | proposal already entailed — law untouched | 10 |
| (unauthorized) | proposer lacks the role entailment (§5.4) | 7 |

**What is checked, and what it rests on.** Four properties are decided as
*universally quantified validities* in the atomless-BA theory: the engine normalizes each
quantified formula to `T`. Because the quantifiers range over all values and the theory is
decidable, these are machine-checked validities — not instance tests — modulo two things we
state openly: the engine's soundness (§7), and that each formula *encodes* the property
named. We give the formulas in Appendix B so the reader can judge the encoding directly.
Two negative controls (Appendix B, K1–K2) confirm the checker returns `F` when it should.

- **G1 (floor absorbs).** Once the floor is part of the law, re-meeting with it changes
  nothing; sealing never weakens the floor.
- **G2 (ADD preserves).** If the current law entails the floor, so does the law after any
  ADD.
- **G3 (REPLACE preserves).** The law produced by REPLACE (floor met with the proposal)
  entails the floor.
- **G4 (no escape).** A floor-derived law that is inconsistent with the floor was already
  the empty (inconsistent) law — which the guards reject. There is no admissible route to a
  floor-violating law.

**Core preservation is an inductive invariant — this is the actual proof structure, and it
is why we never enumerate sequences.** Let `I(law) ≜ "law entails the floor"`. *Base case:*
at genesis, `law = seal = core`, so `I` holds. *Inductive step:* ADD preserves `I` by G2;
REPLACE preserves it by G3; SEAL leaves the law unchanged while the floor only grows (G1).
*No escape:* the sole way to break `I` is the empty law, blocked by G4 (and by the guards,
which reject inconsistent proposals with verdict 8). Therefore **every reachable state
satisfies `I`** — by induction over a machine-checked step, not by trying sequences. This is
what "provably entrenched" means here: an inductive invariant with a checked step and a
checked base, on the recorded build.

Two further verified properties fix what the system *is*:

- **Path dependence (checked, gate 0d).** Order matters: `[ADD p, SEAL, REPLACE q]` seals
  `p` into the floor before the replace, so `p` survives; `[ADD p, REPLACE q, SEAL]` lets
  the replace wipe `p` first. The two final constitutions differ, checked by entailment:
  the first entails `p`, the second does not. This is also why the substrate is
  irreducible: a one-shot SAT encoding decides a *given* trajectory but cannot serve an
  unbounded, path-dependent, reactive institution; the living run is the small kernel that
  cannot be compiled away.
- **Entrenchment is not counting.** The ratchet constrains *which states are reachable*,
  not *who votes*. Sybil multiplicity is gameable against vote counts; it is meaningless
  against lattice entailment.

## 5. The institution

The kernel decides legality. Around it, a game needs fairness, translation, identity,
randomness and economy — each built so its critical step is either computed by the kernel
or cryptographically bound to the journal.

### 5.1 Commit–reveal and order independence

Proposals are submitted as salted hashes and revealed together; the batch resolves in
**canonical content-hash order**, never submission order (a permutation test over executions
verifies order independence). Winners are checked *jointly* — pairwise compatibility does
not imply joint consistency; the canonical order filters higher-order conflicts
deterministically. Commit–reveal fixes *content* — a proposal's text is bound at commit
time, so no player can tailor a proposal to others' revealed moves — but it does not prevent
*withdrawal*: a player who dislikes the revealed landscape may decline to reveal, dropping
their own proposal (a forfeited turn). This grants a limited last-look — the ability to
withdraw, never to alter. Resolution proceeds on the revealed set (a round with no reveals
is a no-op, not a stall); liveness under a committed-but-withheld reveal is closed by the
round deadline: where a table runs with one — round pacing is itself part of game setup — a
commit whose reveal has not arrived at the deadline is withdrawn (the turn forfeits on
expiry), and the withdrawal is a journaled event with its reason recorded, so a griefer who
commits and never reveals loses exactly their own proposal, nothing else. A table that
chooses to run without any deadline has chosen to wait; the clock itself never enters the
replayed state — only its journaled consequences do.

### 5.2 One constitutional operation per round

SEAL and REPLACE do not commute (§4). Any scheme admitting more than one constitutional
operation per round needs a sequencer — whose choice would itself change permanent law: a
miniature of the orderer-extractable-value problem. One slot per round leaves nothing to
order; the ordering decision surfaces as what it politically is — a public vote. As a side
effect, the two-step coup of §3 spans two *rounds* and is publicly visible after round one.

### 5.3 Computed ratification of natural language

Players legislate in natural language; a *formalizer* (a language model acting as notary)
produces the candidate specification. The notary is built so that nothing about it needs to
be trusted, and its architecture is worth stating — much of it was bought by observed
failure rather than designed in the abstract.

**The notary emits a structured intermediate, never engine syntax.** A hosted language model
cannot be held to an arbitrary context-free grammar — only to a strict schema. A model that
writes engine text can fail syntactically, and a grammar-repair loop is a guessing game. The
notary therefore emits a validated *deontic AST* — a small vocabulary of norm shapes:
prohibition, conditional obligation, exclusion, biconditional, reward, quantitative
comparison over terms with bounded history — and the engine syntax is produced by our own serializer, which
is **total**: every tree the validator admits serializes without exception. Validation is
strict; an unknown field is *rejected*, never ignored. That rule was bought, not designed: an
atom carrying an unrecognized history field once passed validation by being skipped, and the
serializer silently wrote the present tense — turning "whoever did X last round" into
"whoever does X now", with no error anywhere. Notably, running two notaries does not catch
this class: both lose the same field, so their agreement *confirms* the loss. The
four-eyes principle sits before the serializer; that damage happened after it. Strictness has
to live where the damage happens.

**Two notaries, and the engine as referee.** Every proposal is formalized twice,
independently. Whether the two candidate specifications agree is not a judgment call:
agreement is equivalence of the two specification *values*, decided by the kernel
(syntactic identity is accepted only as the shortcut that is trivially sound — identical
text, same value; non-identical text always goes to the engine). Consensus proceeds to
consequence ratification; divergence returns to the proposer with both readings shown.
Divergence is not a failure mode but the mechanism working: on adversarial phrasings — the
folk readings of "and", silently repaired boundary values, ambiguous scope — a diverging
pair surfaces exactly the ambiguity that a single confident translation would have
laundered into law. Where phrasing is lexically conventional but genuinely variable
(boundary words of the "over"/"up to" family), the notary never chooses silently: the chosen
reading is named to the proposer alongside the consequences. Type guards refuse category
mistakes before serialization — an event used as a number is a confusion, not a possible
intent — and the system's own facts (scores, dice, the round) can never be asserted by a
law, only read by one. What the fragment cannot carry is declined with a stated reason, not
approximated.

**A blind back-translation.** A separate model instance, which has never seen the original
text, renders the candidate specification back into prose. It renders; it does not
authorize. Its purpose is to hand the proposer an independent reading to check against
their intention before the computed consequences — the only authority — are ratified.

**Honest limits of the notary layer.** The notaries are drawn from one model family, and
language-model errors are documented to correlate even across vendors and architectures
(Kim et al. 2025); agreement between two of them is evidence of unambiguity, never of
truth. Determinism is not fidelity — a shared misreading is reproduced consistently. This
is exactly why the notary stands outside the verdict path (§7): what a player ratifies is
never the translation, but the computed consequences of the ratified value.

The residual trust problem — "does the formal text mean what I said?" — is then addressed
not by trusting the notary but by **consequence ratification**: before
adoption, the system computes and displays concrete consequences ("this would forbid X; Y
would remain legal"), derived by entailment queries against the actual candidate value, and
the proposer ratifies *those*. An adversarial miscoding suite (deliberately wrong
formalizations, including sign and boundary flips) is exposed by the consequence step
in our gate tests — those whose consequences differ visibly; a miscoding whose consequences
look right to a player who does not check the affected edge case is not caught, so this
reduces the trust surface without eliminating it. An *independent* adversarial battery —
novel miscodings, not the design suite — characterizes the coverage boundary precisely: the
consequence step surfaced every single-variable, pairwise, and bv±1 miscoding we tried, and,
by construction, missed those whose divergence needs a three-way interaction, a bitvector
value far from a candidate constant, or a stream the candidate never names. The guarantee is
therefore exact and *bounded* — consequence-ratification catches miscodings up to the
pairwise/boundary probe depth; higher-order divergences fall to the sandbox and human
inspection. A real reduction of the trust surface, with a stated boundary, not an
elimination. Two honest bounds even on that: the battery is *independent* only thinly —
authored apart from the design suite, but not by a wholly external party with different blind
spots — and it exhibits the boundary with one case per beyond-coverage category, not a
statistical characterization. And it tests whether the *mechanism* surfaces a divergence, not
whether a *human* notices it: a player who does not read, or misjudges, a correct consequence
card is a gap no gate covers. Ratification itself is cryptographically load-bearing, not
ceremonial: the hash of the consequence report the player saw is folded into their
commitment, and at reveal the institution recomputes the report for the same candidate
under the round-frozen context — a commitment formed without the report, or against a stale
or foreign one, is rejected. A player cannot have ratified consequences they were never
shown; what is signed is the exact computed report, not a paraphrase.

### 5.4 Roles as kernel entailments

Authorization is not a backend permission table. "May player p perform constitutional
operations" is an entailment question against the current law: rights are themselves
legislated values (a grant is an ordinary ADD; revocation is harder than granting — it needs
displacement via REPLACE, an economy of power the ratchet imposes by construction). The
kernel refuses unauthorized constitutional operations with its own verdict code;
closed-world, no negation needed. (A role sealed into the floor is thereby *irrevocable* —
the sharp edge discussed in §7, "you can entrench your own power".)

### 5.5 A well-formed randomness beacon, and quantitative rights

Randomness (turn order, ties, dice) comes from a stateful generator whose transitions run in
the kernel, seeded per round by commit–reveal entropy injection; draws use rejection
sampling. Its structural properties — transition bijectivity, absence of deadlock — are
checked as quantified validities (with a failing negative control), and every draw is
journaled and replay-verifiable. This proves the generator *well-formed*, not the outcomes
*fair* in the game-theoretic sense: the entropy is player-sourced via commit–reveal, so
unpredictability holds only to the extent contributors are non-colluding and the injection
honest — a low-participation or fully-colluding round has weak entropy. The beacon stretches
and binds entropy; it does not manufacture it. One design lesson is worth recording:
bijectivity alone is not a spread argument. An early mixer was provably bijective and still
fed the sampler from bits it barely stirred, yielding a deterministic cycle of "honest"
identical rolls — *which bits a draw reads* belongs to the security argument, not to the
implementation details. The mixer itself is, by design, mutable law: strengthening it is
legislative, not architectural, material. Quantitative law ("no player may hold more than 100
points") enters through **fact substitution**: world facts (scores, round number, dice) are
injected as data into entailment queries, so quantitative rights are decided by the same
machinery as qualitative ones; boundary probes (c−1 / c / c+1) are generated automatically
to expose off-by-one and ≤-vs-< miscodings before adoption.

One boundary belongs here rather than in the fine print. Qualitative and quantitative law do
not share a cost class on our substrate: constitutions of propositional and temporal
clauses scale into the hundreds, while the cost of quantitative clauses grows exponentially
in how many stand in force at once — and quantitative content in the standing law taxes
every subsequent check, not only its own. Quantitative rights are therefore a deliberately
*sparse* instrument: fully supported, decided by the same machinery, priced honestly in the
interface — and a constitution that leaned on them in bulk would not be playable today. We
state this as a property of the current decision procedures, not of the design: the
architecture is indifferent to where that edge sits, but a reader should know it exists.

### 5.6 What remains of "consensus"

Decomposing the usual bundle against this substrate: *validity* is computed (no validators
needed for legality); *adoption of compatible law* is a CRDT — the meet is commutative and
idempotent, so gossip suffices (checked as quantified validities); *ordering* is required
**only** for provably non-commuting constitutional moments, detected state-finely (most
rounds have none). What is irreducibly left is exactly two things: the ordering of ratchet
moments (here: one public vote, §5.2) and the identity/Sybil root (§7). Making this residue
explicit is a feature, and a discipline: the mechanism computes everything computable and
*names* what remains political — it does not manufacture a verdict for the residue, which
would not resolve the choice but only relocate it into whatever produced the number
(§8, "automated adjudication").

### 5.7 The institution under its own law

Two later additions extend the separation discipline to the institution itself. First,
*operational* acts — exporting a game's journal, loading one back, even re-ordering how the
standing law is presented — are bound concepts like any other: whether such an act is currently
permitted is an entailment question against the standing law. A table can legislate over
its own operation ("loading a saved game only from day three onward"), and the restriction
is computed, not configured; the administrative layer sits under the same law it administers, as far as the
fragment reaches. We record this because it is the seed of the design's most distinctive
long-term property: a game whose operation is itself legislable material. Second, the
interior of the algebra is surfaced rather than merely acknowledged. For any bound concept
a player can ask how *free* it currently is — whether the standing law forces it true,
forces it false, or leaves it open — as two kernel-decided questions against the full
corpus: can it still be true, can it still be false. §8
argues that the undetermined interior *is* the discretion, represented in the logic; this
makes that discretion visible and queryable in play, clause by clause, instead of leaving
it a philosophical remark.

### 5.8 Instruments that fall out beyond play

Because law is a value and entailment is decided, several instruments fall out of the
kernel that have nothing to do with winning a game, and we record them because they were
not designed — they were noticed. First, **equivalence of two bodies of law is a decidable
question with a direction**: two formalizations of "the same" rule can be judged equal,
strictly narrower, or strictly wider, and where they differ the judge names a separating
witness — a concrete case one side permits and the other forbids — rather than a boolean.
Where no two-valued probe separates them, the verdict says so honestly: over an atomless
algebra a case distinction can be strictly narrower than its two-valued shadow, and in the
real comparison we ran, *both* sides — a statute-derived formalization and its production
implementation — turned out to assume two-valuedness silently. The instrument does not
grant that assumption; it requires it to be declared, which turns a silent modeling choice
into a stated one. Second, **a bug fix is a decidable claim**: "the
code now matches the clause" is, inside the fragment, a computation — the old version
inequivalent to the statute with a self-named witness, the new one equivalent, and the
delta between old and new stated exactly. A test suite says the checked cases agree; this
says all cases agree, within the lifted fragment, with the fragment's boundary stated.
Third, the same form compares **two versions of the law itself** — a reform judged
narrower or wider than what it replaced, with the witness naming whom it affects. Honest
bounds, stated plainly: fragment coverage is a property of the *pair* (fragment, kind of
law) — corpora that compute amounts lift poorly, ordering and constitutional text lifts
well; the liftings behind these instruments were produced by a single formalizer, which demonstrates
the instruments and proves nothing about inter-formalizer agreement; and we make **no
reliability claim** here — whether independent formalizers, judged by this decidable
equivalence, in fact agree is an empirical question that requires people, and it is
deliberately out of scope for this paper.

## 6. Implementation and measurements

### 6.1 Discipline

Every claim corresponds to a gate: a script that runs against a pinned binary and writes a
proof artifact (Appendix A maps claims to gates). The chain covers the tutorial suite (12/12
files with machine-readable expected-output contracts), the property suites (Appendix B),
golden sessions, crash-kill replay at **every** journal event boundary (verdict-identical
resume), snapshot resume (verdict-identical against full replay), client-side hash-chain
verification (the same chain logic the browser SPA uses detects tampered content and gaps),
commit–reveal permutation tests, the adversarial miscoding suite, beacon invariants, and the
quantitative-rights battery. No phase begins before its predecessor's gate passes; the gates
drive the engine through its programmatic interface, not the interactive shell, so they
survive engine interface changes.

### 6.2 The shape of cost

Absolute timings are machine-specific; the *shape* is the finding. On the **one-shot query
path** — `sat` posed against the full conjunction as a single value, which is what the table
below measures — deciding an ever-growing conjunction of independent clauses
**monolithically** walks into the 2^k normal form of the decision procedure (`k` independent
implications produce 2^k DNF terms). Deciding the *same* question **factored** over connected
components of the variable-support graph stays flat. (Exploiting component structure this way
is itself established solver technique — connected-component decomposition in SAT and #SAT,
e.g. Biere & Sinz 2006; the finding here is where the institution's questions land on each
side of it.)
The 2^k statement is deliberately scoped to that one-shot path: on the **accumulating run**
(the temporal recurrence that carries the ratchet), the same growing-conjunction pattern was
measured and does *not* reproduce it — step cost grows sublinearly in the number of
independent components at fixed total size. The run has its own, separately measured
capacity; see the scope notes below. One machine, one mid-2026 research build, `sat` on a
satisfiable k-clause constitution, internal decision time — the *shape* is the claim, not
the milliseconds, and per scope note (1) below the numbers are dated the day the build
changes; the deployment never lives in the monolithic column, which is measured here as the
regime the architecture is built *against*:

| k clauses | 2 | 6 | 10 | 12 | 16 | 20 | 28 |
|---|---|---|---|---|---|---|---|
| monolithic | 1× | 6× | 260× | **4000×** | (>15 s) | — | — |
| factored | 1× | 1.1× | 1.9× | 1.2× | 0.9× | 0.8× | 0.9× |

(Baseline ≈ 16–20 ms; monolithic reaches ~82 s at k=12 and is then intractable, factored
stays ~13–30 ms through k=28.) The consequence is the whole deployment story: the living run
is **serial** (recurrence chains state; cores do not help it), so all mass lives on the
parallel, factored path — ordinary legislation is validated by stateless entailment queries
(a worker pool scaling with cores) consuming **zero run steps**; exactly one run step is
spent per constitutional moment. "Follow the state — whether it chains, and where it lives"
is the entire capacity model. This resolves an apparent tension with §4, where the run is
called *irreducible*: the two statements are about different things. The run is irreducible
for what is genuinely path-dependent — the ratchet (floor and constitutional operations),
which no one-shot query can serve — and *only* that lives on it; ordinary legislation is
order-independent and factorable, so it is validated off the run. The architecture routes
mass around the run not because the run is dispensable but because most of the work is not
the part that needs it. (These scaling figures come from the project's measurement scripts,
not from the pass/fail gates.)

Three scope notes bound every capacity figure in this section, each from our own
measurements. **(1) Capacity is build-relative.** The run's measured capacity — how many
constitutional moments fit a given per-move time budget — is a property of a *recorded
build*, never of the architecture: across engine builds during development it moved by
large factors for one and the same encoding. This is the same build-drift that §6.3
governs; it is why we report shapes and ratios measured within a single build, and treat
any absolute capacity number as dated the day the build changes. **(2) Edge figures are
encoding-relative.** The same semantic content written in a different surface form can
shift costs substantially on the load/parse path, with no rule we could state; the
*accumulating* run, by contrast, measured encoding-independent at the points we probed
(factor ≈ 1.0). Any edge
number is thus quoted for its encoding, and loading is handled operationally — a
time-budgeted attempt with fallback to journal replay, the replay being the independently
verifiable path anyway (§7). **(3) Topology matters, in opposite directions per path.**
Real legal text sits between the synthetic extremes: the full-Grundgesetz corpus, in the
encoding we measured, decomposes into 119 support components joined by three meta-norms, which makes it cheap on
the factored query path and *dearer* than a chained form on the living run — the same
structural property acts oppositely on the two paths, which is why the deployment story
routes mass to the factored path in the first place.

### 6.3 Substrate as constitution

Research-stage engines drift in behavior between builds. The system treats the engine build
as constitutional substrate: each game records the build it was played on, and a substrate
change is a governed event — the full gate chain is re-run against the candidate build and
the decision recorded, with existing games remaining bound and replayable on their original
build. The gates are transport-independent, so substrate evaluation survives changes to the
engine's external interfaces.

## 7. Honest limits

**Trusted computing base.** The results are relative to the engine's decision procedures (a
large, research-stage codebase), our thin host layer, the parser, and the operating
environment. A soundness bug in the engine is a soundness bug in the constitution.
Cross-path verification during development, pinned re-verifiable builds, and public
reproducibility reduce but do not eliminate this.

**Encoding fidelity.** Each machine-checked property (§4, Appendix B) is a *validity of a
formula*; that the formula expresses the property named is a modeling judgment, not a
theorem. We publish the formulas precisely so this judgment is the reader's, not ours to
assert.

**The formalization boundary.** Between a natural-language intention and a specification
value stands the notary. Consequence ratification (§5.3) converts "trust the translator"
into "ratify computed consequences" — a real reduction of the trust surface — but a player
who ratifies without reading has left the protected zone. No formal system crosses the
intention gap.

**Identity is external.** The kernel decides *what* may be done and — given a bound identity
— *by whom*. That a keypair is one human, or that five accounts are not one person, is not
decidable in any logic. We surface this as explicit trust tiers per room rather than
claiming Sybil resistance we do not have. Quorums inherit the strength of the identity layer
beneath them; entailment does not (§4).

**Rice's theorem is not violated.** We claim nothing about arbitrary programs. Preservation
under self-modification is undecidable in general; it is precisely the restriction to a
decidable fragment — no unbounded arithmetic, no Turing-complete rule bodies — that makes
the preservation invariant possible *and* bounds what "law" can express. The deliberate
trade: less expressive law, in exchange for verdicts that are computations.

**The operator is in the trusted base.** The kernel is unamendable *by players*; it is not
unamendable by the *operator*, who can change the engine build (§6.3). By another name, the
substrate-change mechanism is an *upgrade key* — the very pattern we note relocates the coup
in upgradeable smart contracts (§8). We do not claim to have eliminated that key; we claim a
different and, we think, better bargain with it. First, it is an *external* trust boundary
(operator, hosting, key custody), not an in-game move: no player, however clever, reaches it
through the rules. Second, a build change is a *governed, journaled, verdict-checked* event
— the full gate chain re-runs against the candidate, the decision is recorded, existing
games stay bound to their build (§6.3) — so it is auditable rather than silent, unlike a
quietly rotated upgrade key. Third, and consequently, the preservation invariant is
*per-build*: eternal for the players within a build, and for the operator a matter of
process and trust, not of proof. An honest one-line summary: we move the only remaining coup
from *inside the game* to *the named party who runs it*, and make its use auditable.

**The engine is research-stage, and known to be imperfect.** Decidability is a property of
the *theory*; the *engine* is alpha software with at least one documented unsound query route
(a normalization path that returns wrong verdicts on certain value forms) and paths that fail
to terminate. The architecture routes verdicts through the direct entailment path, which is
*empirically robust* across extensive testing — but "empirically robust" is not "proven free
of analogous defects": we avoid the one unsound route we *found*, on an alpha engine that may
harbour others we have not hit. A reader should weigh the results as "machine-checked,
relative to an alpha decision procedure we do not control and cannot certify sound," not as
"verified by a battle-hardened prover." This is stated up front, rather than left to be
discovered.

**The trust model, explicitly.** Verdicts are computed server-side; a player does not re-run
the engine. What each party is trusted for, and what a player can verify independently:

| Component | Trusted for | Player verifies independently |
|---|---|---|
| Engine (pinned build) | soundness of each verdict | — (would require running the engine) |
| Server | liveness and round sequencing | **verdicts, by independent replay** (any party re-derives them from the journaled inputs, gate 0f) — plus chain integrity |
| Journal + hash chain | — | integrity: content untampered, no gaps (client chain logic) |
| Backend ledger | correctness of injected facts (scores, round) | — (facts are trusted state) |
| Operator | not deploying an unsound build; genesis | that the build is recorded; that a change is a governed event |
| Formalizer (LLM) | nothing — output ratified via consequences (§5.3) | the computed consequences they ratified |

"The same verdict for every player" is first a *determinism* claim (same input and build →
same output). It is also *server-independent*: any party holding the journal and the pinned
engine re-derives every verdict from the journaled inputs and confirms the recorded ones
(gate 0f). We say *server-independent*, not *trustless*, on purpose (bounds below).
Verification composes three mechanisms, each separately gated: **commit–reveal binds what was
proposed** (players commit hashes before reveal, so a server cannot alter a proposal after
the fact — gate 2); **the hash chain binds order and integrity** (client-verifiable); and
**verdict replay binds the verdicts to the inputs** (gate 0f). Gate 0f exercises only the
third — replay alone is necessary but not sufficient: a server that also forged inputs would
break the commit bindings, not the replay. A server that lies about a verdict and re-hashes
the chain passes the chain check but fails replay; we demonstrate exactly this, a consistent
liar caught by replay where the chain alone cannot. Two honest bounds. *Shared-engine, not
correct*: everyone verifies against the *same* pinned build, so a soundness bug misleads all
peers alike — replay defeats a lying server, not a wrong engine; it buys resistance to a
malicious operator, not ground truth. *Cost*: replay is O(game length) and the run is serial
(§6.2), so verifying a long-lived game from genesis costs what the game cost; incremental
verification from an attested snapshot is possible but moves the verification root to the
snapshot's provenance. Hence *server-independent* is the honest term; *trustless* would
overclaim.

**Genesis is fiat.** The sealed core and the initial role grants are set at genesis by the
game's creator, outside the kernel's guarantees. "Provably entrenched core" therefore means
"provably preserves whatever was sealed at genesis." This is Suber's genesis problem: the
legitimacy of the initial constitution is a social fact, not a computed one. What the system
adds is only that, *after* genesis, preservation is not a matter of good behavior.

**You can entrench your own power (demonstrated, gate 0e).** Because roles are law and the
floor only grows, a player who grants themselves a permission and then SEALs it holds it
irrevocably: a subsequent revocation is a REPLACE against a floor that already carries the
permission, so the guard rejects it (verdict 8) and the power survives — we exhibit exactly
this as an executable trace (grant→seal→revoke-fails, checked by entailment). The same
preservation that protects a good core protects a captured one. This is the sharp edge of
"preservation, not wisdom": the mechanism guarantees that what is sealed stays, not that it
is just. Whether it is a safety property or a tyranny-preservation tool depends entirely on
what a polity chooses to seal — which the mechanism, by design, does not decide. We have no
computational means to tell a just seal from an unjust one; that indistinguishability is the
irreducible price of a *value-neutral* decision procedure, and we claim it as a limit, not a
feature.

**The invariant is checked on the robust path; the living constitution runs on the fragile
one.** The preservation properties (§4) are decided as one-off validities — the stable query
route. The living ratchet, which must *satisfy* those properties turn by turn, is the
temporal run — the path most exposed to engine drift (§6.3). Golden-session replay evidences
that the running ratchet conforms to the checked algebra, but that evidence is itself on the
temporal path. The gap between "the property is valid" and "the running system has the
property" is exactly this path; we narrow it by replay, we do not close it.

**What "provably entrenched" does and does not mean.** It means: on the recorded build, core
preservation is an inductive invariant with a machine-checked step and base (§4), against
every *in-game* amendment. It does not mean the operator cannot change the build, the server
cannot be unplugged, the journal cannot be lost (hence hash chains, replicas, client
witnesses), or the players cannot walk away. Constitutions bind play, not physics.

**No independent reproduction yet.** With one exception — the public tutorial suite — every
gate in this paper was authored and run within the project, on one machine; that includes
gate 0f, whose very subject is server-independent verification. Nothing has yet been
reproduced by a third party. A paper whose virtue is "decided and checked, not judged and
asserted" thus still asks the reader to trust the project's own checks. This resolves only two
ways, neither textual: public reproduction (the curated artifacts and a live instance) and a
game played by people who are not us (§9). We name it as the sharpest limit of all, because
it is.

**What remains, after every caveat.** The limits above are extensive by design; lest the
contribution be lost among them, we state the positive core flatly. In a playable multiplayer
game, the legality of a rule change is *computed* — a decision in a decidable logic — rather
than argued by humans or merely executed by an interpreter; and the preservation of a sealed
core under every admitted in-game amendment is a *machine-checked inductive invariant*,
demonstrated on the running kernel (gates 0c–0e). Everything the caveats bound —
server-side computation, an operator who holds the build, a genesis set by fiat, an alpha
engine, entrenchment that is value-neutral — narrows the *scope* of that core; none of it
touches the core itself. We do not offer a trustless, complete, or wise constitution. We
offer a demonstration that, inside a decidable fragment, amendment-legality and
core-preservation can be *decided and checked* rather than *judged and asserted* — and that
this is enough to build a playable institution around. That claim survives every limit in
this section; the limits say how far it reaches, not whether it holds.

## 8. Related work

**Nomic tradition (human adjudication).** Suber's original (1982), his *Paradox of
Self-Amendment* (1990), and the long-running descendants — Agora (1993–), BlogNomic (2003–)
— established rule-change-as-play, the self-amendment paradox (including the double-amendment
move we mechanize in §3), and a rich culture of loophole exploitation ("scams"). All
adjudicate by human judgment; entrenchment is social convention, and even "immutable"
clauses have fallen to clever play. We inherit the culture and replace the judge for the
computable class.

**Computerized Nomic with executed rules (closest prior art).** Nomyx (C. Dupont, ~2013) is
a playable computerized Nomic in which rules are written in a Haskell DSL and *interpreted by
the machine*; community "Automated Nomic" (GitHub pull-requests + CI) flags files
mutable/immutable, immutable requiring unanimous approval; other variants use player-edited
scripts or LLMs as adjudicators. All realize "rules a computer runs" — and all occupy the
opposite corner of §3. Rule bodies are Turing-complete or free text/code, so the machine
*executes* a rule's effect; it does not *decide* a proposed rule's legality against the
constitution. Where entrenchment appears (immutable files) it is enforced by a *social* rule
(unanimity), not decidable logic, and remains a flag rather than a proven-unreachable state
— still open to the double-amendment coup. *Executed vs decided; code vs value* is the §3
boundary.

**Academic Nomic and self-organising institutions.** Holland, Pitt, Sanderson and Busquets
("Reasoning and Reflection in the Game of Nomic", IEEE SASO Workshops 2013) study multi-agent
Nomic — how mutable rule-sets yield
paradox and how agents reason about amendments — and a broader line formalizes institutional
design and commons governance (Ostrom-principles formalizations; institutional-design
frameworks). These analyze *rule dynamics and agent reasoning*, or *specify and reason
about* institutions; they do not compute amendment-legality verdicts or prove core
preservation as invariants of an executing game. Adjacent lineage, not the same object.

**Constitutional entrenchment as doctrine.** The literature on entrenched and eternity
clauses (Albert; Roznai; Suteu) and deontic analyses of amendment consistency are the
conceptual ancestry of our entrenchment work — a real eternity clause is one of our demos.
Behind it stands the older sovereignty line. Bodin's classical argument is that a sovereign
cannot bind itself — whoever can repeal at will has promised nothing; Kelsen's *Grundnorm*
and Hart's *rule of recognition* are the analytic answer: a legal order rests on an apex
norm that is not itself enacted under the order — presupposed, for Kelsen; a social fact,
for Hart — and that nothing above it validates. The two-level design is
that apex made executable — the fixed kernel is a mechanized rule of recognition — and the
trilemma (§3) is an argument for *why* the apex is forced rather than chosen: every
single-level guard setting fails a different corner. Read against the old debate, each side
keeps its level: Bodin is right on one level (self-binding is possible only at the price of
freezing everything, the self-referential guard), the constitutionalists are right once two
levels are admitted. That literature is doctrine, without computation; our contribution is
its *mechanization*, entrenchment as a machine-checked reachability property.

**Smart contracts and DAO governance.** "Code is law" systems execute rules mechanically but
share the executed/Turing-complete corner: amendment legality against invariants is
undecidable in general, and upgradeable-contract patterns relocate the coup to the upgrade
key (one level, open meta). We do not claim to escape upgrade keys — our substrate-change
path is one (§7, "the operator is in the trusted base") — but we differ on two axes: the
*in-game* rule-of-change is decidably preserved per build (not merely empirically), and the
key's use is a governed, journaled, verdict-checked event rather than a silent rotation.
Contract verification (Move Prover, Certora) proves properties of *fixed* code; in DAO
governance specifically, invariants are typically *empirically validated rather than
machine-verified* — the gap our in-game claim occupies. Our object of proof is the
*amendment process itself* under open-ended, adversarial *in-game* self-modification.

**Provably safe self-modifying agents (delineation, not competition).** A formal line on
corrigible agents (e.g. Core Safety Values for Provably Corrigible Agents, 2025) proves an
agent stays corrigible under self-modification in a decision-theoretic setting — and notes
that for arbitrary self-modified agents the property is *undecidable* in general, forcing
bounded, probabilistic guarantees. That is the same Rice wall we acknowledge (§7). Their
object is agent utility and behavior; ours is a rule corpus in a decidable logic. We claim
nothing about arbitrary agents or general corrigibility; the "AI-agent constitution" reading
is an *application* — agents may legislate under a constitution whose core they provably
cannot amend away, within the fragment — an instance of the "restrict to a decidable
fragment" strategy, not a solution to self-modifying-agent safety.

**Automated adjudication and algorithmic governance (delineation).** A growing class of
systems proposes to *decide* substantive questions — eligibility, moderation, sentencing,
policy — by model or by rule engine. Our stance is the opposite, and it is a design
commitment rather than a shortfall: the mechanism computes only what the *logic* decides
(consistency, entailment, entrenchment) and leaves every genuine value choice to explicit,
on-the-record, human decision. This is why the formalizer (§5.3) sits *outside* the verdict
path. The reason is structural, not stylistic. In an atomless Boolean algebra a proposition
need not be two-valued — a value term left undetermined by the facts settles to an interior
element, not to true or false; that interior *is* the discretion, represented in the logic.
A system can therefore *pin* a proposition to a definite verdict only by supplying a
determinant that is itself definite. Where that determinant is a fact, the verdict is
computed (our case). Where it is a value, pinning the proposition requires introducing a
fresh undetermined element — so the discretion is not removed, only moved to wherever the
"decision" is manufactured. An LLM, or a hardcoded weight, that *decided* a value question
would thus relocate the judgment into its own parameters, where it is unauditable, rather
than eliminate it — the "laundering into code" Citron ("Technological Due Process", 2008)
identified in automated adjudication. (This *conservation of discretion* — that pinning a value
proposition requires a determinant that is itself definite, so a value determinant only relocates
the choice — is not ours: it is stated in the philosophy of vagueness (Soames) and the
AI-governance literature on relocated discretion (Oswald 2018; Binns 2022; Goldsmith & Yang 2026).
It is an *argument* framing our design, not among this paper's gates.) The honest
use of a decidable substrate is therefore to compute the computable and *name* the rest (§5.6) — never to *simulate* a decision on the interior, which
launders a choice through an oracle. The discipline of bounding a probabilistic model by
deterministic formal verification is not ours alone: Heydari & Leowald ("Closing the Loop: Formally
Verified Law as a Reward Signal for Self-Improving Legal AI", arXiv:2606.23913, June 2026) verify
LLM-produced legal reasoning against a formal kernel — their end is *training* a self-improving legal
AI, ours a *governed institution*, but the move (probabilistic generation, deterministic
verification) is shared — and Binns (2022) argues individual justice requires human judgment in the
loop. We do not claim the principle. Our contribution is its instantiation *inside a playable,
self-amending institution*: the formalizer outside the verdict path (§5.3), bounded by a
machine-checked entrenchment invariant (§4) it cannot cross — verdicts are the logic's, the value
residue stays visible and human.

**Mechanized law, decidable fragments, and legal vagueness.** Every *component* of this work has
prior art, and we name it so the priority claim is not mistaken for more than it is. Decidable
formalization of law is established — deontic norms in decidable description-logic fragments with
off-the-shelf reasoners (Francesconi & Governatori, *AI & Law* 2023); access-control and deontic
policy fragments compute permissions. The determinate/discretionary boundary has a conceptual
taxonomy (Leiter, 1995: determinate / underdeterminate / indeterminate) and formal treatments
(Sartor, *Ratio Juris* 2023, on when interpretation yields a determinate outcome; Soames on
truth-value gaps). Legal vagueness has a dedicated many-valued/fuzzy line (Legrand, *AI & Law*
1999; da Costa Pereira et al., ICAIL 2017) and a supervaluationist one. None of these ideas is our
object: our object is a *self-amending institution*. A 2026 prior-art sweep confirmed that no
surveyed source combines playable multiplayer governance, amendment-legality *decided* in a
decidable logic, computed ratification, and a *machine-checked entrenchment invariant* — that
**combination** is the priority-bearing claim, not any component. It is stated precisely so it can
be refuted precisely; counterexamples are welcome.

## 9. Priority and disclosure

This work is disclosed openly, on purpose. The history of ideas is unambiguous: credit
attaches to whoever discloses and explains a result, not to whoever held it first in
private. Accordingly:

- **Public and priority-bearing.** The kernel results — the trilemma's algebraic core, the
  ratchet, the preservation invariant, path dependence, the consensus decomposition — are
  reproducible from a public tutorial suite (Appendix A, Appendix B). The architecture is
  taught here in full; nothing load-bearing is withheld.
- **The moat is operational, not conceptual.** What is not "given away" is the operational
  side — a running service, its community, its accumulated operation. That is where a
  project of this kind is defended, and it is defended by being run well and openly, not by
  hiding the idea.
- **A live instance would be the strongest evidence.** A public room, if and when one is
  operated, stands as a standing invitation: *try to amend the core away; every attempt is
  journaled, hash-chained, and publicly dated.* An institution that survives motivated
  public attack, with its history cryptographically timestamped, is a claim no sealed
  envelope can match. None is announced here; this paper anchors the claims, not a
  schedule.
- **Anchoring.** Priority rests on what is public and dated: this paper and the tutorial
  suite. The full construction (kernel spec, property suites, gate scripts, measurement
  data) remains private and is not separately anchored; the claims are stated precisely
  enough to be checked against what is public. This anchors priority without turning
  secrecy into the strategy — because secrecy, here, is how one becomes a footnote.

## 10. Reproducing this work

The tutorial series (12 executable files with expected-output contracts and a self-check
runner) is public and reproduces the kernel-level claims that rest on it: the trilemma's
algebraic core, the ratchet mechanics (path dependence is visible directly in the ratchet
tutorial), and the consensus decomposition. The G1–G4 preservation validities can be
reproduced by any reader by running the Appendix B formulas against that same public engine.
The *dedicated* institution gates (0d, 0e, 1–8 in Appendix A), the exact fixed kernel
specification, and the live instance are not public in this draft, and they are not part
of the deposit. This is deliberate sequencing, not concealment: the deposit anchors the
claims in time (§9). If and when these artifacts are published — a later version of this
deposit is the natural vehicle — they arrive attached to an already-anchored claim rather
than scattered ahead of it. The kernel spec is small, and its mechanics are the
ratchet the tutorials already exercise.
A complete example dynasty is among these private artifacts — founding legislation, actions scoring
points, a *failed coup* (verdict 8: the constitution rejecting a replace that would break the
core), a legal recovery, and a closing *seal* (verdict 5), ending with a winner who would
shape the next dynasty — rendered as a journal and a narrative chronicle, every constitutional
verdict independently re-derived (§7). It is a genuine reactive playthrough with an emergent
arc (a schemer punished by his own law, a coup broken on the floor, redemption by lawful
play). It is, by design, a single-author demonstration: all three roles follow one script,
which exercises the full mechanic end to end but says nothing about human multiplayer — a
game with human strangers remains the open item behind a public instance (§9). A longer stress playthrough is also
included — a five-player dynasty driven over a hundred action rounds (528 journal events, a
real points race decided 58–57, a defended coup and a seal among the drama, three
provably-fair beacon rolls) whose
two constitutional verdicts are likewise independently re-derived — evidencing that the
mechanism sustains a long game with an emergent winner, not only a short demonstration. Finally, a three-dynasty *saga* (592 events) chains games on
one continuous constitution: each dynasty's winner seals a signature law into the floor, so
the world's entrenched core visibly accumulates across ages, and an overall champion (winning
two of three) shapes it — with the ratchet defending the sealed core against a coup in every
single dynasty (three verdict-8 defenses), all eleven constitutional verdicts independently
re-derived.

## Acknowledgements

The Tau Language framework is developed by IDNI AG; this work builds on their engine. The
architecture, institution design, proofs-as-gates methodology and the game are the author's.

---

## Appendix A: Claims → artifacts

Every row audited against the actual gate report on the pinned substrate (all passing);
artifact names are as committed. Availability: **●** public today (tutorial suite);
**◐** reader-reproducible against the public engine (formulas in Appendix B); **○** local,
local, publication deferred (§10). This deposit: doi:10.5281/zenodo.22038825.

| § | Claim | Check (executable) | Artifact | Avail. |
|---|---|---|---|---|
| 3 | Trilemma algebraic core | 7 lemmata + 3 negative controls (Appendix B) | tutorial `10_the_trilemma` | ● |
| 3 | Failure-mode traces (coups) | executable two-step / self-guard traces | u-stream tutorial | ● |
| 5.6 | Adoption is a CRDT | commutativity + idempotence validities | consensus tutorial | ● |
| 4 | G1–G4 preservation validities | quantified formulas → T; K1,K2 → F | property suite (Appendix B) | ◐ |
| 4 | Path dependence A ≠ B | two orderings; final `law` differs, by entailment | gate 0d (`0d-report.md`) | ○ |
| 7 | Self-entrenchment (sealed power irrevocable) | grant→seal→revoke-fails; power survives, by entailment | gate 0e (`0e-report.md`) | ○ |
| 7 | Server-independent verdict verification | replay re-derives all verdicts; consistent liar caught (composes with commit–reveal + chain) | gate 0f (`0f-report.md`) | ○ |
| 5.3 | Consequence-ratification coverage boundary | independent battery: pairwise/bv±1 caught, ≥3-way missed | gate 0g (`0g-report.md`) | ○ |
| — | Playable end to end (documented, self-verified) | scripted multi-round game: laws, seal, defended attack | example dynasty (chronicle+journal) | ○ |
| 4 | Ratchet verdict sequence | golden session codes | contract test | ○ |
| 5.1 | Order independence | permutation test over batch resolutions | gate 2 | ○ |
| 5.3 | Miscodings exposed (tested class) | adversarial miscoding suite | gate 3 | ○ |
| 5.4 | Roles as entailment (code 7) | authorized vs unauthorized executions | gate 7 | ○ |
| 5.5 | Beacon generator well-formed | bijectivity / no-deadlock validities + control | gate 5 | ○ |
| 5.5 | Quantitative rights + boundary probes | fact-substitution battery (c−1/c/c+1) | gate 8 | ○ |
| 6.1 | Crash-replay verdict-identical | kill at every event boundary → identical state | gate 1 | ○ |
| 6.1 | Tamper detection | SPA chain logic re-verifies (content + gap) | gate 4b | ○ |

## Appendix B: The machine-checked properties, stated

So the reader can judge the encodings (§7). `∧` is meet; `S` = floor, `L` = law, `P` = ADD
proposal, `X` = REPLACE proposal, `K` = arbitrary law. Each is decided over all values in
the atomless-BA theory; `T` = valid, `F` = refuted.

**Preservation suite** (expected `T T T T F F`):

- **G1** `∀S ∀K. ((S∧K)∧S) = (S∧K)` — the floor absorbs: re-meeting a law with the floor
  changes nothing; sealing never weakens the floor. → **T**
- **G2** `∀S ∀L ∀P. (L∧S = L) → ((L∧P)∧S = L∧P)` — if law entails the floor, so does the law
  after ADD. → **T** (the ADD inductive step)
- **G3** `∀S ∀X. ((S∧X)∧S) = (S∧X)` — the law produced by REPLACE entails the floor. → **T**
  (the REPLACE inductive step)
- **G4** `∀S ∀X. (((S∧X)∧S) = 0) → ((S∧X) = 0)` — a floor-derived law inconsistent with the
  floor was already empty; a floor-violating law is unreachable except as the empty law,
  which the guards reject. → **T**
- **K1** `∀S ∀L ∀P. ((L∧P)∧S = L∧P)` — G2 *without* its premise; false, so the premise
  (law entails floor) is necessary. → **F**
- **K2** `∀S ∀X. (S∧X = S)` — "REPLACE leaves the floor unchanged"; false in general. → **F**

The induction of §4 uses exactly G1–G4: base case genesis (`law = seal`), step ADD/REPLACE
(G2/G3), floor growth under SEAL (G1), escape blocked (G4).

**Trilemma algebraic core** (tutorial `10_the_trilemma`; expected `T×7, F×3`): seven
validities establishing the lattice facts the two-level design relies on — equality via
common witness; extensionality of meet; the top and bottom characterizations; **redundancy =
entailment** (`(C∧E)=C` iff adopting `E` under `C` changes nothing — the basis of verdict
10); floor **absorption**; and **monotone preservation** (`(C∧R)=C → (P∧C)∧R = P∧C`). Three
negative controls confirm premise-necessity and checker discrimination — notably the same
preservation statement *without* its entailment premise is refuted, showing the premise is
doing real work.

---

## References

Works cited in the text. Web resources (Agora, BlogNomic, engine repositories) are cited
inline by name.

- Albert, R. *Constitutional Amendments: Making, Breaking, and Changing Constitutions.*
  Oxford University Press, 2019.
- Asor, O. "Guarded Successor: A Novel Temporal Logic." arXiv:2407.06214.
- Biere, A., and Sinz, C. "Decomposing SAT Problems into Connected Components." *Journal
  on Satisfiability, Boolean Modeling and Computation* 2:191–198, 2006.
- Binns, R. "Human Judgment in Algorithmic Loops: Individual Justice and Automated
  Decision-Making." *Regulation & Governance* 16(1):197–211, 2022.
- Bodin, J. *Les Six Livres de la République.* 1576.
- Citron, D. K. "Technological Due Process." *Washington University Law Review*
  85:1249–1313, 2008.
- da Costa Pereira, C., et al. "Combining Fuzzy Logic and Formal Argumentation for Legal
  Interpretation." *Proc. ICAIL 2017*, ACM. doi:10.1145/3086512.3086532.
- Dupont, C. *Nomyx* — a Nomic game in Haskell. hackage.haskell.org/package/Nomyx, ~2013.
- Francesconi, E., and Governatori, G. "Patterns for Legal Compliance Checking in a
  Decidable Framework of Linked Open Data." *Artificial Intelligence and Law*
  31:445–464, 2023. doi:10.1007/s10506-022-09317-8.
- Goldsmith, S., and Yang, J. T. "AI and the Transformation of Accountability and
  Discretion in Urban Governance." *Urban Governance*, 2026. arXiv:2502.13101.
- Hart, H. L. A. *The Concept of Law.* Clarendon Press, 1961.
- Heydari, A., and Leowald, T. "Closing the Loop: Formally Verified Law as a Reward Signal
  for Self-Improving Legal AI." arXiv:2606.23913, June 2026.
- Holland, S., Pitt, J., Sanderson, D., and Busquets, D. "Reasoning and Reflection in the
  Game of Nomic: Self-Organising Self-Aware Agents with Mutable Rule-Sets." *IEEE SASO
  Workshops*, 2013.
- Kaufman, J. "Automated Nomic." jefftk.com/p/automated-nomic.
- Kelsen, H. *Reine Rechtslehre.* 1934; 2nd ed. 1960 (English: *Pure Theory of Law*).
- Kim, E. M., Garg, A., Peng, K., and Garg, N. "Correlated Errors in Large Language
  Models." *Proc. ICML 2025*, PMLR 267:30038–30066.
- Legrand, J. "Some Guidelines for Fuzzy Sets Application in Legal Reasoning." *Artificial
  Intelligence and Law* 7:235–257, 1999.
- Leiter, B. "Legal Indeterminacy." *Legal Theory* 1(4):481–492, 1995.
- Nayebi, A. "Core Safety Values for Provably Corrigible Agents." arXiv:2507.20964, 2025.
- Oswald, M. "Algorithm-Assisted Decision-Making in the Public Sector: Framing the Issues
  Using Administrative Law Rules Governing Discretionary Power." *Phil. Trans. R. Soc. A*
  376(2128), 2018.
- Roznai, Y. *Unconstitutional Constitutional Amendments: The Limits of Amendment Powers.*
  Oxford University Press, 2017.
- Sartor, G. "Interpretation, Argumentation, and the Determinacy of Law." *Ratio Juris*
  36(3):214–241, 2023.
- Soames, S. "Vagueness and the Law." In A. Marmor (ed.), *The Routledge Companion to
  Philosophy of Law*, Routledge, 2012, pp. 95–108.
- Suber, P. *The Paradox of Self-Amendment: A Study of Law, Logic, Omnipotence, and
  Change.* Peter Lang, 1990. (Nomic first appeared in D. Hofstadter's "Metamagical
  Themas" column, *Scientific American*, June 1982.)
- Suteu, S. *Eternity Clauses in Democratic Constitutionalism.* Oxford University Press,
  2021.
- Tarski, A. "Arithmetical Classes and Types of Boolean Algebras." *Bull. Amer. Math.
  Soc.* 55:64, 1949 (abstract).

---

*(c) 2026 Taumorrow. This paper may be shared verbatim with attribution for
noncommercial purposes (CC BY-NC-ND 4.0,
https://creativecommons.org/licenses/by-nc-nd/4.0/). Quotation with citation is
welcome. Commercial use requires written permission (taumorrow@gmail.com). The
accompanying software is licensed separately - see LICENSE.md (free for
research and the Tau-Net ecosystem; other commercial use restricted). Tau
Language is (c) IDNI AG under its own license.)*
