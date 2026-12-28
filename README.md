# DEBRIEF-math-erdos701

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #701 (Chvátal's conjecture on intersecting subfamilies of a downward-closed family)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let F be a family of finite sets such that every subset of a member is a member. Is there an element x such that every subfamily of F in which any two sets meet has at most as many sets as there are members of F containing x?

Source: https://www.erdosproblems.com/701 (posed: Chvátal (1974); listed by Erdős).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/701.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `44d43e733e1d427b3411b9270d6009f9c68fb89a`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claim

**F. Chang, H. Liu and M. Liu**, using none stated in the sources this register read, submitted 2026-09 at https://arxiv.org/abs/2609.19123.

The paper claims the conjecture by way of a sharp correlation inequality. This register has read the paper's title and its citation in formal-conjectures, not the paper; the method is not summarised beyond that. Two Lean developments are registered, PALOMAR-2026-09-17-000004 and PALOMAR-2026-12-22-000050, and both are linked from formal-conjectures. This register could not reach the registry to record who wrote them or their commits.

Artifacts, pinned:

- an arXiv preprint: arXiv:2609.19123 "A proof of Chvátal's conjecture via a sharp correlation inequality" (published 2026-09, last revised not read)
- a Lean development: https://palomar-registry.org/entry.html?id=PALOMAR-2026-09-17-000004
- a Lean development: https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000050

Status on the problem page as of 2026-12-28: listed as falsifiable, with a Lean formalisation recorded; one proof claim counted; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos701.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
