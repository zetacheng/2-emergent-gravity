# Review — P2-EP-PROGRAMME-01 v2

**Reviewed specification:** `2026-09-08T2316Z_ep-programme-01_v2.md`  
**Reviewed specification SHA-256:** `ca9f19ef163932b9b777d5aa92b00d3c000ae8d633e6ee603f436c63d39c8849`  
**Reviewed specification size:** 31889 bytes  
**Review date:** 2026-09-09  
**Reviewer:** Claude  
**Review verdict:** `APPROVE FOR EXECUTION`

## 0. Review jurisdiction, and a role note

This is a pre-execution specification review: internal consistency,
measurability of acceptance criteria, authority boundaries, scope
containment, measurement discipline, and stop/escape paths. It is not
an adjudication of any scientific proposition the specification names,
and it does not approve or reject the PI's decision to open an EP/QGI
programme line.

**Role note, recorded for provenance.** In this programme the
Researcher normally authors specifications and the Reviewer reviews
them. This specification was authored elsewhere, so the Researcher is
acting as Reviewer for it. The v1 review comments this Reviewer gave
were advisory and informal; **this artifact is the SHA-bound review**,
and it is bound exclusively to the bytes named above. It does not
apply to v1 (sha256
`5131466cfd7c88204c5026acf4c2e78263284b37ed5892dd839f1792e8f8b1f0`).

## 1. Binding and identity — PASS

The reviewed bytes were measured on receipt: sha256
`ca9f19ef163932b9b777d5aa92b00d3c000ae8d633e6ee603f436c63d39c8849`
over 31889 bytes.

The specification's canonical Base
`a2d0bdc6311296b8b68da4d84e3472e78bb6ec85` was measured against
`origin/main` on a clean clone and is equal.

The repository identifier now reads `zetacheng/2-emergent-gravity`,
which matches the measured remote. **v1's `tacheng/...` was a factual
error in a pinned field and is corrected**; M0 additionally requires
the remote identity to be verified at execution rather than assumed.

## 2. Task class and non-adjudication — PASS

The specification is a roadmap-authoring task. Scientific computation
and scientific adjudication are both marked NOT AUTHORIZED, and §0
states that the roadmap is a research-control document rather than a
scientific result.

§1.3 correctly forbids the roadmap from converting universal matter
coupling, `m_g = m_i`, exact QGI phase matching, or a lattice-induced
EP correction into definitions. Defining task names, gate meanings,
verdict vocabulary and dependencies is permitted; defining physics is
not. That is the right line.

## 3. XI non-interference — PASS

§1.1 forbids the EP line from altering or adjudicating XI, answering
the routed HSPRESC gaps, defining or constraining `N_alpha[g]`,
resolving `DET-01`, authorizing a Q-M3 rerun, or disposing of either
OPEN XI ledger row, and requires a separately reviewed specification
to establish any logical bridge before an EP result could close an XI
question.

This matters at this moment specifically: `N_alpha[g]` is landed as
identified but not defined, with two elements routed to the PI. A new
line that touched it would disturb a live constructive gap. The
boundary is stated and is enforced by A2.

## 4. Anti-drift propositions — PASS

§3.2's numbered propositions preserve the non-implications that matter
for this chain, including that Einstein-Hilbert emergence does not by
itself establish universal matter coupling, that a historical wording
does not establish a derivation, that a massless-spin-2 theorem is
usable only after its applicability conditions are audited for this
model, and that QGI agreement establishes neither quantum gravity, nor
emergent gravity, nor this model.

Proposition 10 — no experimental bound converted into a bound on a
microscopic lattice parameter without an established observable bridge
— is the one that protects the programme's eventual contact with data,
and it is stated.

## 5. The three `1/6` quantities — PASS, and stronger than requested

The repository already carries a conformal/non-minimal value
`ξ = 1/6` and XI-line quantities involving `1/6` and `−1/6`; this
programme introduces a third, the kinematic free-fall phase
coefficient in `(1/6) g² t³`.

§3.2's proposition 11 names all three and holds them distinct unless a
later derivation establishes a relation. **A4 goes further and makes
adjudicating a relation among them a scientific decision requiring
authority.** That is stronger than the informal v1 comment asked for,
and correctly so: whether the survival threshold and the conformal
value are related is itself an open physical question in this
repository, not a notational coincidence to be resolved in a roadmap.

## 6. Acceptance criteria and measurement pairing — PASS

v1's single prose PASS sentence is replaced by C0–C10, each naming the
measurement it evaluates, with M3 decomposed into M3a–M3e so that
coverage, content, stage integrity, prohibited-promotion discipline
and carrier fidelity are separately measured.

## 7. Enumeration discipline — PASS

§3.1 requires the anti-drift domain to be enumerated **from the
specification bytes** before any roadmap content is inspected, with
the enumeration rule, the item numbers and the total count recorded
first, and per-item recording of the source number, the roadmap span
relied on, and whether the substantive prohibition is preserved.

It states: *a proposition is not satisfied merely because a keyword
occurs*. This closes the failure mode in which a token count is
mistaken for an assignment count — a fault this programme has
observed, including in a Researcher-side check.

## 8. Measurement substrate and A7 — PASS

The specification carries a substrate clause requiring byte-level
operation, explicit structural assumptions, live positive controls on
negative results, use of identifiers only at measured values, and no
completion of abbreviations.

**A7 is well-formed and is an improvement on prior practice.** It
makes substrate failure an abort in its own right, while stating that
a correctable probe-assumption error is not A7 — correct, re-measure,
record. That distinction matches what this programme has repeatedly
found to be the right handling and had until now carried only as
per-task prose.

## 9. M4 and M5 — PASS

M4 pins the suite to a full non-shallow tree, run on the exact Base,
recorded verbatim, with regression rather than a hard-coded count as
the criterion. M5 fixes the commit set and requires the report to
carry Base, reviewed-spec digest, review digest, product path and
digest, tested commit, suite result, STOP status, and confirmation
that no EP gate was adjudicated and no XI state changed.

M5 also states that the report need not contain its own final commit
SHA, and directs the pre-report tested tip to be recorded with the
final tip measured externally. That is the correct topology and avoids
the self-referential provenance this programme has had to correct
before.

## 10. Carrier fidelity — PASS

`derivations/P2-CHANNEL-B0_spin-channel-scope.md` is named a mandatory
B0 carrier. The Reviewer measured that artifact at the Base: it
records the equivalence principle's status as `DERIVED HERE` **for the
spin-2 channel, at the level of the linear coupling**, with the scope
declared in the section's own opening sentence.

The specification names it *without promoting its status beyond its
own landed wording*, which is the necessary qualification: the scope
limitation is part of what is landed, and an inventory that carried
the verdict without the scope would misstate canonical state.

## 11. Location authority and G-18 — PASS

A3 requires a STOP if the target path `docs/P2-EP-PROGRAMME.md`, or
the programme-document location generally, is not admitted by current
governance, **naming G-18 explicitly** as a live register-scope
limitation, and forbids silently choosing a new location or stretching
a register.

The Reviewer notes, without treating it as a defect: `docs/` currently
holds governance policy documents plus `amendments/` and `local/`, and
the question whether a programme roadmap falls within its stated scope
is exactly the gap G-18 records as unrepaired. **An A3 stop here is a
plausible outcome and would be a correct one.** The specification is
not obliged to pre-solve it.

## 12. Dependency graph and authorization — PASS

§5's graph is explicitly a dependency graph and not blanket
authorization: every scientific stage requires its own reviewed
executable specification, no stage is automatically authorized by its
predecessor completing, and a task may STOP and route a constructive
gap rather than force progression.

§13 is correspondingly strict: successful execution authorizes only
the preparation of a P2-EP-B0 specification, not B0 execution.

## 13. Stage-boundary containment — PASS

Stage C must classify `m_g = m_i` as derived, conditional, assumed,
contradicted or unresolved and must not silently set it. Stage D must
separate a kinematic coefficient from a microscopic lattice one, and
convention-dependent terms from observable phase differences. Stage E
forbids promoting a gravity-sector `O(p²/Λ²)` statement into
`η − 1 = O(p²/Λ²)` without a dedicated derivation. Stage F forbids a
news report as a quantitative source and requires the primary paper
and version to be pinned.

Each of these is a place where a plausible-sounding step would
otherwise pass unremarked, and each is closed.

## 14. Internal consistency — PASS

No contradiction was found among the task class, the stage
definitions, the dependency graph, the acceptance criteria, the abort
set, and §14's statement of what completion means. In particular the
abort set A1–A7 has distinct jurisdictions: identity/binding, scope
collision, location authority, scientific adjudication, dependency
architecture, regression, and substrate.

## 15. Observations, non-blocking

1. **Header field for review binding.** The specification carries the
   binding requirement inside M0 and A1 rather than as a header
   `Review` field. Functionally sufficient; inconsistent with the
   header style of this repository's other specifications. No change
   required.
2. **Queue effect, for the PI and not for the Executor.** Six
   model-level XI decisions are pending. B0 itself needs no PI ruling
   to run, so this line does not immediately add to that queue, but
   its return will. This is a resource judgement reserved to the PI
   and is recorded here only so that it is not discovered later.

## Final verdict

**`APPROVE FOR EXECUTION`**

`P2-EP-PROGRAMME-01 v2` is approved for execution subject to all
controls it states.

Reviewer determinations:

- Binding and Base identity: `PASS`
- Non-adjudication and task class: `PASS`
- XI / HSPRESC / DET-01 non-interference: `PASS`
- Anti-drift propositions: `PASS`
- Three-`1/6` separation: `PASS`
- Criteria-to-measurement pairing: `PASS`
- Enumeration discipline: `PASS`
- Measurement substrate and A7: `PASS`
- Suite and report topology: `PASS`
- Carrier fidelity: `PASS`
- Location authority and G-18 handling: `PASS`
- Dependency and authorization architecture: `PASS`
- Stage-boundary containment: `PASS`
- Internal consistency: `PASS`

**Reviewed specification SHA-256:** `ca9f19ef163932b9b777d5aa92b00d3c000ae8d633e6ee603f436c63d39c8849`

This review is bound exclusively to those exact bytes.
