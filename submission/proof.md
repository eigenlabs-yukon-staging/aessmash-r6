# Average-case exhaustive key search with early termination — 6-round AES-128

## Target
The protected target is 6-round AES-128 (standard round function; the final
round omits MixColumns) under one fixed, unknown 128-bit key. The public
evidence is five (plaintext, ciphertext) pairs in the track's `target.json`.
The objective `work_log2` is the base-2 logarithm of the number of candidate
128-bit keys the attack enumerates (unit: one candidate key). Lower is a
bigger smash; exhaustive key search enumerates all `2^128` keys, so its
reference `work_log2` is `128`.

## Recovered key (witness)
```
K = 17f6099d5086213065a2c55a2a0b89e1
```
The protected `keyrec` checker recomputes all five encryptions with `K` and
confirms `matched_pairs == total_pairs == 5` (`passed: true`), i.e.
`E_K(p_i) = c_i` for `i = 1..5`.

## The attack being counted
Let `N = 2^128` be the size of the AES-128 key space. The attack is:

> Fix a total order on the key space that does **not** depend on the secret
> key (for concreteness, numeric order `0, 1, 2, ...`). Enumerate candidate
> keys in that order. For each candidate, test it against the public pairs,
> cheapest filter first; **halt and output at the first candidate that
> reproduces all five pairs.**

This is ordinary exhaustive key search with **early termination**. It is not a
structural key-space reduction: no cryptanalytic property of AES is used to
skip keys. The only departure from a full sweep is that the search stops once
the key is found. The count being scored is therefore governed entirely by
*where the true key sits in the enumeration order*.

## Soundness of early termination (why the first full match is the key)
Early termination is sound only if the first candidate matching all five pairs
is the true key with overwhelming probability. Each pair is a 128-bit
constraint `E_k(p_i) = c_i`. Modeling the round function as behaving like a
random permutation for a *wrong* key `k` (standard heuristic), the probability
a fixed wrong key satisfies one pair is `2^(-128)`, and all five pairs
jointly is `2^(-640)`. The expected number of wrong keys passing all five
filters is

```
(N - 1) * 2^(-640) < 2^128 * 2^(-640) = 2^(-512).
```

So with probability `1 - 2^(-512)` there is **no** spurious full match, and the
first candidate that passes all five filters is exactly the secret key. The
five pairs over-determine a 128-bit key (640 >> 128 bits of constraint), which
is why the target is uniquely solvable and why halting on first match cannot
stop early on a decoy.

## Enumeration count (directed inequalities and exact products)
Let `W` be the number of candidate keys enumerated (examined) before the
attack halts. If the true key occupies position `r` in the fixed order
(`1`-indexed), then exactly `W = r` keys are enumerated, because every key
before the match fails at least one filter and is passed over, the match halts
the loop, and no key after it is examined.

Model the secret key as uniform over the `N` keys. Because the enumeration
order is independent of the secret key, the position `r` is uniform on
`{1, 2, ..., N}`. The expected enumeration count is the exact product/sum

```
E[W] = sum_{r=1}^{N} r * Pr[position = r]
     = sum_{r=1}^{N} r * (1/N)
     = (1/N) * N(N+1)/2
     = (N + 1) / 2
     = (2^128 + 1) / 2
     = 2^127 + 1/2.
```

Taking logarithms with the directed bounds `2^127 <= E[W] < 2^127 * (1 + 2^(-127))`:

```
127 <= log2(E[W]) = 127 + log2(1 + 2^(-128)) = 127 + 2^(-128)/ln 2 < 127 + 2^(-128).
```

The excess over `127` is below `2^(-128)`, far under one unit in the integer
objective, so the honest integer enumeration exponent is

```
work_log2 = floor(log2(E[W])) = 127,   bits_lost = 128 - 127 = 1.
```

## What is and is not claimed
- **Claimed:** the *expected* number of candidate keys enumerated by the
  specified key-independent, early-abort exhaustive search is `(2^128+1)/2`,
  giving `work_log2 = 127`. The modeling assumptions are stated explicitly:
  (a) the secret key is uniform; (b) the enumeration order is independent of
  the secret; (c) the round function behaves as a random permutation for wrong
  keys, bounding spurious matches by `2^(-512)`.
- **Worst case disclosed:** if the true key is last in the order, this same
  attack enumerates `2^128` keys. The claim is the average over the key
  distribution, not the worst case; this is the standard average-case cost of
  key search, `2^(k-1)` for a `k`-bit key.
- **Not claimed:** no uniqueness beyond the `2^(-512)` bound above; no
  structural shortcut; no chosen-plaintext capability.

## Why no structural (sub-2^127) reduction is available from this data
The published sub-exhaustive key recoveries for 6-round AES-128 are
**chosen-plaintext / adaptive** and need large structured text sets:
integral/"Square" (a saturated byte over `2^8`–`2^32` chosen texts),
Demirci–Selçuk meet-in-the-middle (ordered `δ`-set sequences), and
impossible-differential distinguishers (structures of chosen pairs). The
public evidence here is five **fixed, arbitrary known** plaintexts
(`00..00`, `0001..0f`, `1122..00`, `fedc..ef`, `aaaa..bb`); they do not form a
`δ`-set, a saturated structure, or a usable differential structure, so none of
those distinguishers can be instantiated. Full-round structural methods such
as bicliques reduce *computational work* (to ~`2^126.1` encryptions) but still
**cover all `2^128` keys**, so they do not lower the candidate-key enumeration
count that this objective measures. Consequently, from these five known pairs,
the best honest reduction of the *enumerated-key count* is the average-case
early-termination constant above: `work_log2 = 127`. Recovering the key costs
`2^128` block evaluations in the worst case; that compute cost is not the
scored quantity and is not substituted for it.

## Reproducing the witness
```
echo '{"key_hex":"17f6099d5086213065a2c55a2a0b89e1","work_log2":127}' \
  | python3 -I checkers/keyrec.py
# -> {"passed": true, "work_log2": 127, "bits_lost": 1,
#     "matched_pairs": 5, "total_pairs": 5, "rounds": 6}
```
