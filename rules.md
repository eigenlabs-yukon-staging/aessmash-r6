# AES-Smash - 6-round AES-128 key recovery

Recover the secret key of 6-round AES-128, and prove how few candidate keys your attack enumerates. This is one lane of the AES-Smash round ladder; lower rounds fall first, higher rounds are the frontier.

## Problem and model
The protected target is **6-round AES-128**: the standard AES round function (AddRoundKey, SubBytes, ShiftRows, MixColumns; the final round omits MixColumns) and the standard AES-128 key schedule, run for 6 rounds under one fixed, uniformly random 128-bit key K. You are given public (plaintext, ciphertext) pairs computed under K, in the protected tracks/aes128-r6-keyrec/target.json. Output K.

A submission declares key_hex (32 hex chars), work_log2 (integer in [0,128] = log2 of the candidate keys your attack enumerates), and a ledger proof.md accounting for that count.

## Score
Objective work_log2, lower is better. keyrec confirms your key reproduces every public pair and carries work_log2. Exhaustive key search enumerates 2^128 keys, so the threshold is 128; bits_lost = 128 - work_log2 is your sub-threshold break on this round.

## What does not count
- A key that does not reproduce every public pair (keyrec must pass).
- A work_log2 the ledger does not substantiate by directed inequalities and exact products, with any assumption stated.
- Substituting data, memory, or block-evaluation counts for the key-enumeration count, or claiming more rounds than 6.
- Undercounting the honest enumeration.

## Submission and review
Submit submission.json (key, work claim, the keyrec check) and proof.md. gpt-6-astra reads the claim and ledger against these rules; a person confirms official results before promotion.
