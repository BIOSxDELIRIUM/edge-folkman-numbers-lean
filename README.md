# Edge Folkman numbers in Lean 4: F_e(3,5;13) = 18 and F_e(4,4;17) = 22

G → (a,b) means that every colouring of the edges of G in red and blue contains a red K_a or a blue K_b. The edge Folkman number F_e(a,b;q) is the least number of vertices of a graph without K_q such that G → (a,b). The value F_e(3,5;13) = 18 is not new: C. A. Wood found it in 2013 with a SAT solver ([report](https://github.com/chris-wood/RamseyTheory/blob/c18ccb8a2ff95e4ac604ba36295d53b5ed6e23c1/doc/sat_evaluation/SATreport.tex)); here it gets a proof checked by Lean. For F_e(4,4;17) the bounds 22 to 25 were known: the lower bound is due to S. Lin (1972), see Theorem 8.1 and Remark 8.2 in N. D. Nenov, On the vertex Folkman numbers F_v(2,...,2;q), Serdica Math. J. 35 (2009), 251-272 ([arXiv:0903.3812](https://arxiv.org/abs/0903.3812)); the upper bound is Theorem 2 in N. Kolev, Bounds on some edge Folkman numbers, 2011 ([arXiv:1001.1905](https://arxiv.org/abs/1001.1905)). The upper bounds are attained by the joins K_8 + C_5 + C_5 and K_12 + C_5 + C_5. The mathematical account, the literature and an independent check in Python are in [records-and-proofs/folkman](https://github.com/BIOSxDELIRIUM/records-and-proofs/tree/main/folkman).

The proofs were found and formalised by Claude Opus 5.6 for the BIOS × Delirium Research Lab; Ernest Fadeev is responsible for this repository. No mathematician has refereed the result.

Lean v4.36.0, Mathlib v4.36.0. No `sorry`, no new axioms, no `native_decide`.

| theorem | file | statement |
|---|---|---|
| `Folkman.edgeFolkman_3_5_13` | Solution.lean | F_e(3,5;13) = 18 |
| `Folkman.edgeFolkman_4_4_17` | Solution.lean | F_e(4,4;17) = 22 |
| `Folkman.not_arrows_K7_Q` | Solution.lean | K_7 + Q does not arrow (3,5) |

The definitions are in `Folkman/Defs.lean`; `Challenge.lean` repeats them next to the statements.

    lake exe cache get
    lake build                                  # about five minutes of processor time
    lake env lean tools/Axioms.lean             # the axioms

## How the proof is organised

- `Check.lean`: a checker for refutations by unit propagation, and its correctness. A clause is a number, the kernel
  computes with its fast operations on numbers. The clauses are the leaves of a fixed tree, so the steps are checked in
  separate theorems of about 15,000 hints each.
- `Normal.lean`: the conditions of a normalised colouring, and the proof that they give the clauses. Every clause has a name
  ("this list of vertices is no red clique", ...); its literals are computed from the name.
- `Load.lean`: two commands that read `Folkman/data/*.txt` and state the theorems `case_...`, one for every choice of the
  class sizes: there is no good colouring in normal form. The files are not trusted.
- `Ramsey.lean`: R(3,4) ≤ 9 and Lemma 1, every vertex of K_m sends one colour to some pentagon.
- `Exists.lean`: every good colouring has a normal form (turn the pentagons, sort the vertices of K_m).
- `Lower.lean`: Lin's bound for the chromatic number and Nenov's inequality |V| ≥ χ + 4.
- `Upper.lean`, `Main.lean`, `Control.lean`: the assembly.

The data files are made by `tools/export.py` from the refutations of `tools/verify.py --write`:

    python3 tools/export.py 3 5 2 K8_2C5-3_5.json.xz  Folkman/data/K8  2
    python3 tools/export.py 4 4 2 K12_2C5-4_4.json.xz Folkman/data/K12 8
