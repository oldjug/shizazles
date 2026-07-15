# Shizazles RNG and Shuffle Suitability Note — July 15, 2026

## Purpose

This note records a narrow technical concern relevant to Shizazles. It does not claim that the Vitruveo RNG or Shuffle precompiles are broken. The July 12 evidence already demonstrates that both addresses respond and that Shuffle can return 52 valid unique cards.

The remaining question is different:

> Are the results unpredictable and resistant to manipulation by a block-producing validator strongly enough to serve as the sole dealing source for poker or wagering?

The public evidence reviewed so far does not establish that.

## Public claims reviewed

The Vitruveo developer page describes:

- RNG at `0x00000000000000000000000000000000000000FF` as “Protocol-level random numbers.”
- Shuffle at `0x00000000000000000000000000000000000000AB` as a “Cryptographic card deck shuffle.”

Sources:

- https://www.vitruveo.ai/developers
- Reviewed protocol commit: `ba0ef28d9844b84cd114b638b541c241af33e345`
- https://github.com/Vitruveo/vitruveo-protocol/blob/ba0ef28d9844b84cd114b638b541c241af33e345/core/vm/precompile_random.go

## What the implementation uses

The reviewed source derives its seed from public or block-context information including:

- parent block hash;
- PREVRANDAO or a fallback based on difficulty;
- transaction origin;
- account nonce;
- block timestamp;
- chain ID;
- optional caller-provided salt.

It then repeatedly hashes the seed and uses the result to generate numbers or shuffle a 52-card deck. Repeated hashing can mix existing inputs, but it does not create new secret entropy.

## Shizazles concern

Vitruveo currently uses Clique-style block production. A block signer can know or influence several seed inputs, including transaction inclusion, transaction ordering and block timestamp. The parent hash and submitted transaction data are also observable.

That means a block producer may be able to calculate a proposed result before publishing the block and then choose whether to include, reorder, delay or omit a transaction. This is commonly called block-producer influence or grinding.

This review has not demonstrated an actual manipulated Shizazles hand. It identifies a design-level fairness question that must be resolved before the precompiles are trusted as the sole randomness source for valuable poker play.

## What the July 12 tests prove

The existing evidence supports that:

- RNG returned encoded output from Vitruveo Mainnet.
- Shuffle returned 52 valid unique cards.
- Recorded RNG and Shuffle transactions were mined.

Those tests do not prove:

- that a validator cannot predict a result;
- that a validator cannot influence a result;
- that a player or operator cannot selectively retry;
- that private hole cards remain confidential;
- that the mechanism is suitable for real-money or prize-bearing poker.

## Shizazles operating decision

Until stronger evidence is available:

- **Suitable:** demonstrations, development, non-wagering test rooms and visible stress testing.
- **Not yet established as suitable:** the sole fairness source for real-money, prize-bearing or materially valuable poker hands.

Shizazles should retain an independent game-engine safety boundary and should not describe the current dealing rail as provably fair.

## Evidence required to clear the concern

At least one of the following should be specified, implemented and independently tested:

1. A verifiable randomness function or independent randomness beacon with an on-chain proof.
2. A multi-party commit/reveal protocol where no single player, operator or validator controls the final seed.
3. A threshold randomness protocol with penalties and timeout recovery.
4. A formal explanation and adversarial test showing why a Clique block signer cannot profitably predict, reorder, censor or discard an unfavorable result.

The final design also needs domain-separated hand and table identifiers, replay protection, deterministic hand reconstruction, private-card confidentiality, failure rules, and an independent audit of the exact deployed implementation.

## Status

**Open compatibility and fairness concern.**

The precompiles are operational. Their suitability as the sole source of fair poker dealing is not yet proven by the public implementation or the recorded probe results.
