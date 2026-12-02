# Exhaustive-enumeration baseline - 6-round AES-128 key recovery

## Target
The protected target is 6-round AES-128 (standard round function; final round omits MixColumns) under one fixed 128-bit key. The public evidence is five (plaintext, ciphertext) pairs in tracks/aes128-r6-keyrec/target.json.

## Claim
The key

```
K = 17f6099d5086213065a2c55a2a0b89e1
```

satisfies E_K(p_i) = c_i for all i = 1..5, and the deterministic full exhaustive sweep enumerates exactly 2^128 candidate keys, so work_log2 = 128. Nothing more is claimed: no uniqueness or probabilistic assertion.

## Witness
The protected keyrec checker recomputes the five encryptions with K and confirms matched_pairs == total_pairs == 5 (passed: true).

## Objective and unit
work_log2 is the base-2 logarithm of the number of candidate 128-bit keys the attack enumerates (unit: one candidate key).

## Enumeration count (exact, deterministic)
The full sweep visits every element of the 128-bit key space exactly once, so the number of candidate keys enumerated is

```
W = 2^128   (exactly: a fixed sweep of a set of size 2^128, independent of any coins).
```

Therefore work_log2 = log2(W) = log2(2^128) = 128 as an exact integer equality. No lower-order term enters, because the unit is candidate keys and each key is enumerated once. Since 128 is the exhaustive-enumeration reference, bits_lost = 128 - 128 = 0: the baseline is exactly a brute-force key search and claims no improvement.

## What a real smash would claim
A genuine attack on 6-round AES-128 enumerates strictly fewer than 2^128 candidate keys, declares the integer work_log2 = log2(W) < 128 it proves by a directed-inequality ledger, and so establishes bits_lost = 128 - work_log2 > 0.
