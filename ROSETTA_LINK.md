# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`fabeb56`](https://github.com/JinnZ2/PhysicsGuard/commit/fabeb56bd1906085756a67c1c22cc90baf8b84b8), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

Both ask whether a claim breaks a conservation law. This repo checks a claim against the law. Rosetta uses the laws to decide whether two relations can be joined without creating energy from nothing. In both, the answer depends on conditions: what is inside the boundary, and at what scale.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| the laws | `domains/` and `core/constraint_mapper.py` | a March 2026 copy, `atlas/remote/physics-guard/laws.json`, which `src/rosetta_shape_core/self_audit.py` reads | one way, by copied file. OBSERVED |
| the conditions a claim holds under | `core/conditional_verdict.py` | `atlas/remote/physics-guard/scope_conditions.json`, read by the same audit | one way, by copied file. OBSERVED |
| joins that fail in Rosetta | would be test cases for the checker | recorded as blocked merges | no. PROPOSED |

## EXPLANATION GAP?

Rosetta turns three verdicts into three fixed actions: CLEAN is merged, SUSPECT is secondary, CORRUPTED is blocked (`bridges/thermodynamic-validation-bridge.json:149`). That reads as a gate with three positions. This repo was already moving to a boundary that shifts with the conditions.

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `core/conditional_verdict.py:3` | [`b3f06e6a`](https://github.com/JinnZ2/PhysicsGuard/commit/b3f06e6a), 2026-03-22 | `Replaces binary CLEAN/CORRUPTED with condition-mapped truth boundaries.` |
| `trait_waveform_validator.py:9` | [`948968e0`](https://github.com/JinnZ2/PhysicsGuard/commit/948968e0), 2026-05-01 | `phase-space comparison ("A(t, phase, load, duration, task) vs` |
| `trait_waveform_validator.py:430` | [`948968e0`](https://github.com/JinnZ2/PhysicsGuard/commit/948968e0), 2026-05-01 | `The evaluator functions are simplified placeholders` |
| `README.md:106` | [`4effd9cb`](https://github.com/JinnZ2/PhysicsGuard/commit/4effd9cb), 2026-10-27 | `` \| `OUT_OF_SCOPE` \| 0.0 \| Nothing was compared — no law applies to what the premise states. Not a pass (added 2026-10-27, F-010) \| `` |

## What does not line up today

- `core/conditional_verdict.py` stands alone here: the main checking path does not import it. OBSERVED.
- Rosetta's copy sets the verdict by a tolerance (5 and 10 percent for the first law). This repo's `core/flag_engine.py` sets it by a severity score. OBSERVED.
- The later verdict `OUT_OF_SCOPE` has no place in Rosetta's mapping. OBSERVED.

Nothing above was corrected in either repo.

## Open (VOID)

- What Rosetta should do when a claim is out of scope. That is neither a pass nor a block.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.
