# S05: the retained AZ parity contradiction excludes all 52 parameter descriptions

**Disposition (2026-12-10): analytically excluded.** No new K4 target test, input processing, or replay. This closes only the exact frozen [N100-005 specification](https://github.com/reggiechan74/kryptos-k4/blob/c8d15005386ae0534d76eba9dbc066ebf4f6aec4/research/next-100-hypotheses-20261101/structural.md#n100-005), not the full family of state-dependent substitution.

With same-position AZ values and a fixed offset b in 0–25, the frozen rule emits C=(1+4q)P+b mod 26, where q is either 0 or 1. After emission, q becomes 0 at P≤7, 1 at P≥18, and otherwise stays unchanged. Reduction to parity is valid because 2 divides 26. Both multipliers are odd, so in F₂:

```text
C mod 2 = (P mod 2) + (b mod 2).
```

The state and its entire history disappear. For either adjacent-pair origin the output parity pair is therefore the input parity pair plus (b mod 2, b mod 2). In particular, equal input parity pairs must emit equal output parity pairs. The previously [retained adjacent-digraph assessment](../AFFINE-DIGRAPH-PARITY-BOUNDARY.md) (blob b5c4c2e0dd15dc4c710eee9d596abb6ce247f5d7) documents equal-input/unequal-output witnesses in AZ for **both** origins. Their contradiction applies to this parity projection regardless of whether the full digraph is affine. This covers both initial states and all 26 offsets, not 52 fresh target attempts.

Synthetic checks evaluated every (q,b,P) triple (1,352); each obeyed the parity quotient and round-tripped with inverses 1 and 21. For q₀=0 and b=3, the invented histories [2,9,10] and [19,9,10] emit the middle pairs [12,13] and [22,1], preserving pair parity despite genuinely different symbols. The mutated pair [23,1] violates the equality. A separate direct parity check agreed over all 1,352 triples. These tests used no K4 symbols.

EXT-030's interrupted periodic additive schedules and EXT-050's fixed-position stage maps do not furnish a full-operator equivalence. The exact inherited negative above is sufficient. It says nothing about mixed alphabets, reordered positions, nonconstant offsets, or a parity-changing outer layer. The original 100 drafts and the 3 target-tested / 97 target-unrun count are unchanged.
