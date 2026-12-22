# Verification-of-Lamport-s-Bakery-Algorithm-using-NuXmv-and-Pono
Formal verification of Lamport's Bakery algorithm: parameterised SMV model (N threads), 17 safety checks and 7 liveness properties in nuXmv, a hand-built liveness-to-safety (L2S) reduction( Biere, Artho and Schuppan) , and VMT export to Pono (k-induction, IC3-IA).


# Formal Verification of Lamport's Bakery Algorithm: nuXmv and Pono

A reproducible pipeline that models Lamport's Bakery mutual-exclusion algorithm
for an arbitrary number of threads N ≥ 2 and verifies safety and liveness
properties with two independent engine families:

1. **nuXmv 2.1.0**: BDD-based full model checking, SAT-based BMC, native LTL with fairness.
2. **Pono**: SMT-based safety engines (k-induction, IC3-IA, interpolation) on VMT models.

Liveness is checked in Pono by a **hand-written liveness-to-safety (L2S)
transformation** applied to the SMV model, so that every liveness property becomes
an ordinary invariant. No engine-internal liveness support is used.

## Pipeline

```
Python generator ──> .smv ──┬─> nuXmv  (BDD, BMC, LTL+JUSTICE)
                            └─> nuXmv write_vmt_model ──> .vmt ──> Pono (ind | ic3ia | interp)
```

One SMV file and one VMT file are produced per property, because a VMT file
carries exactly one property.

## Model

- Transition system: each thread i has `pc` (L0–L9), `choosing`, `number`, a running
  maximum `m` and a loop index `idx`. One labelled line of the pseudocode is one atomic step.
- Interleaving semantics: a free scheduler variable `sched` selects the thread that moves.
  A free input `nd` lets a thread remain in the non-critical section indefinitely.
- Ticket domain: bounded (`0..MAX`, a restriction of real behaviour) or unbounded `integer`.
- Encodings: SMV integer ranges (`int`) or bit-vectors (`word`).
- Variant: Lamport's *safe-register* model, where `number[]` writes take two steps and a
  read that overlaps a write returns an arbitrary value.

## Properties

**Safety (17 checks, 11 families):** mutual exclusion; ticket ordering in the critical section;
first-come-first-served; bounded overtaking; ticket and choosing-flag consistency;
ticket reset on exit; ticket bound (expected to fail); waiting-loop correctness;
mutual exclusion under safe registers; deadlock freedom as a safety check; non-vacuity witnesses.
Properties that are expected to fail are labelled `expected false` in the tables.

**Liveness (7):**

| ID | Property | Fairness |
|----|----------|----------|
| L1 | Starvation freedom | `sched = i` infinitely often, ∀i |
| L2 | Deadlock freedom | as L1 |
| L3 | Wait-free doorway | thread i only |
| L4 | Progress if other threads halt in L0 | `sched = i ∨ pc_i = L0` |
| L5 | Halting anywhere (expected to fail) | thread i only |
| L6 | Repeated entry | as L1, plus `GF pc_i ≠ L0` |
| L7 | Tickets eventually reset | as L1 |

## Liveness-to-safety construction

Following Biere, Artho and Schuppan, the model is extended with an oracle `saved`
that guesses the start of a loop, a shadow copy of every state variable, and
monitor bits recording (a) that each fairness constraint held inside the loop and
(b) that a pending request was never answered, or a `GF` witness never occurred, inside
the loop. The resulting safety property is `INVARSPEC !bad`, where
`bad = closed ∧ all fairness seen ∧ violation`. A counterexample is a lasso.

**Soundness boundary.** The construction is complete only for finite-state systems.
With unbounded integer tickets a counterexample may never repeat a state, so a `proved`
result for L7 on the unbounded model is *unsound*. Experiment 11 demonstrates this.

## Results

nuXmv, N = 2, MAX = 4, `int` encoding:

- **Safety (BDD, complete).** All 17 verdicts match the expected value.
  Mutual exclusion holds, including under safe registers. S7, S10, S1/S8 on safe
  registers, and S11a–c are `False`, as intended.
- **Safety (BMC, k = 25).** Only the three S11 witnesses are found. The remaining
  expected-false properties need deeper counterexamples, so `no-cex<=k` is not a proof.
- **Liveness (native LTL + JUSTICE).** All 7 verdicts match the expected value.
  L5 is `False`; L7 is `True` only vacuously, because the ticket bound blocks endless contention.
- **Liveness (BMC on the L2S model, k = 30).** Only L5 yields a lasso.

Pono (VMT, 24 files at N = 2): ⟨fill from `pono_all_engines_N2.csv`⟩
Scaling, N = 2..6 (ME, S1, L1): ⟨fill from `scaling.csv` / `scaling.png`⟩
Helper-lemma decomposition of ME: ⟨fill⟩
L7, bounded vs unbounded tickets: ⟨fill⟩

## Reproducing

Run `NuXmv_Pono_bakery_liveness.ipynb` top to bottom in Google Colab.
It installs nuXmv 2.1.0 and runs Pono from the official container
(`ghcr.io/stanford-centaur/pono:latest`) through udocker. Models using `integer` are
solved with cvc5, since Bitwuzla does not support `Int`.

## Limitations

- Results are for the stated bounded-ticket abstraction unless the unbounded experiment is cited.
- BMC without a counterexample is a bounded statement only.
- The L2S reduction is valid for finite-state models only.
- Atomicity is fixed at one pseudocode line per step; other granularities are not modelled.

## References

- L. Lamport, "A New Solution of Dijkstra's Concurrent Programming Problem", *CACM* 17(8), 1974.
- A. Biere, C. Artho, V. Schuppan, "Liveness Checking as Safety Checking", *ENTCS* 66(2), 2002.
- R. Cavada et al., "The nuXmv Symbolic Model Checker", *CAV* 2014.
- M. Mann et al., "Pono: A Flexible and Extensible SMT-Based Model Checker", *CAV* 2021.
