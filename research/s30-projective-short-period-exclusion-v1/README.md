# S30: inherited exclusion of 2,439,750 short-period descriptions

**Disposition (2026-12-11 UTC): exact partial inherited exclusion.** Of 15,750,250 registered descriptions, 2,439,750 have state period at most 26 and are excluded. The other 13,310,500 are unclassified by this test, not shown compatible. No new K4 target evaluation or replay occurred.

The [frozen S30 / N100-030 proposal](https://github.com/reggiechan74/kryptos-k4/blob/c8d15005386ae0534d76eba9dbc066ebf4f6aec4/research/next-100-hypotheses-20261101/structural.md#n100-030) has a=1..250, b=0..250 and all 251 starting states. It emits an AZ additive shift from the representative x modulo 26, then advances x to a/x+b in F251, using x=0 → b. By deterministic readout, the emitted period divides its state period. [Candidate First 048](https://github.com/reggiechan74/kryptos-k4/blob/c8d15005386ae0534d76eba9dbc066ebf4f6aec4/research/CANDIDATE-FIRST-048-FINDINGS.md) (blob 10fceef8e1395702940172d980a97f556bead92e) excludes unrestricted ordinary periods 1–26 for the matching AZ direct-additive case before applying corpus constraints. It therefore excludes every S30 description in that bounded state-period subset.

The projective completion sends 0→∞→b. Deleting infinity turns that two-edge passage into the frozen 0→b rule, shortening just the infinity orbit by one; nothing changes on other cycles. With infinity's projective period d and f finite fixed points, there are f fixed starts, d−1 starts on the shortened orbit, and 252−f−d remaining starts of period d. Indeed, a nonidentity Möbius map with distinct eigenvalues acts by multiplication after conjugation over the splitting field, so all nonfixed points have the same orbit length. In the repeated-eigenvalue case, conjugation gives a nonzero translation. The number of fixed points is 1 plus the quadratic character of b²+4a. Count those roots separately and stop the infinity return diagnostic at 27; for d>27 neither d nor d−1 qualifies.

An independent exact check decomposed each frozen finite permutation directly, without invoking the projective formula:

```text
for each (a,b):
    start with all 251 states unmarked
    for each unmarked state x:
        follow f(x) = (a*inv0(x)+b) mod 251 until it returns to x
        mark the full cycle
        if cycle length is at most 26, add its length to the retired count
```

Here inv0 denotes the inverse on nonzero elements and 0 at zero. The process marks every state once per parameter pair; it matched the separate projective count exactly. Controls (a,b)=(1,0),(1,1),(250,2) give, respectively, period-to-state-count maps {1:3, 2:248}, {1:2, 249:249}, {1:1, 250:250}. These are finite generator checks, not target runs. Readout aliases may give more short emitted periods than this subset proves. No broader exclusion is claimed.
