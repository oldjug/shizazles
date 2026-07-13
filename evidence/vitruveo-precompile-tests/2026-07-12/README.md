# Vitruveo Precompile Test Evidence — July 12, 2026

This folder publishes the public-safe evidence from the Shizazles Vitruveo precompile probe package.

## Test scope

- Network: Vitruveo Mainnet
- Chain ID: `1490`
- RPC used by the recorded run: `https://rpc.vitruveo.ai`
- Read-only report generated: `2026-07-12T18:59:58.344Z`
- Read-only report block: `3,319,873`
- Signed tests in the raw JSON: disabled

The harness starts with read-only `eth_call` probes. A revert from empty or malformed input does not, by itself, prove that a precompile is broken. Semantic testing requires the documented input encoding for each precompile.

## Read-only results

| Precompile | Address | Recorded result |
|---|---|---|
| HOST | `0x0000000000000000000000000000000000000099` | Responded with 32 bytes |
| Passkey | `0x00000000000000000000000000000000000000AA` | Responded with 32 bytes |
| Shuffle | `0x00000000000000000000000000000000000000AB` | Passed: 52 valid unique cards |
| Batch Balance | `0x00000000000000000000000000000000000000bb` | Reverted on empty input |
| IBC or Batch Balance Native | `0x00000000000000000000000000000000000000Bc` | Reverted on empty input |
| Compound Interest | `0x00000000000000000000000000000000000000cc` | Empty response |
| Trend | `0x00000000000000000000000000000000000000dc` | Reverted on empty input |
| Merkle Proof | `0x00000000000000000000000000000000000000dd` | Empty response |
| Batch Send Native | `0x00000000000000000000000000000000000000ec` | Reverted on empty input |
| Batch Send ERC-20 | `0x00000000000000000000000000000000000000eE` | Reverted on empty input |
| RNG | `0x00000000000000000000000000000000000000ff` | Responded with 3,744 bytes |

## Signed transaction references

These signed zero-value probe results were recorded after the unsigned JSON report and therefore do not appear inside that JSON file.

### Shuffle

- Status: recorded as mined successfully
- Block: `3,322,304`
- Gas used: `26,448`
- Transaction: `0x490b231e3e217f9491235a92a7d5ed752db2ec72a56eb1c68297ec4c64fe664b`

### RNG

- Status: recorded as mined successfully
- Block: `3,322,305`
- Gas used: `33,348`
- Transaction: `0xa6178b741f204ccea34e27a9ec373538884b9500d1921376278660dd26d542aa`

## Published artifacts

- `Shizazles_Vitruveo_Precompile_Tests.zip` — original reproducible probe package.
- `precompile-test-report.raw.json` — original unsigned report.
- `precompile-test-report.public.json` — concise public version. The large raw return bytes are omitted, while statuses, timing, byte counts, addresses, inputs, and the complete Shuffle deck are retained.
- `SHA256SUMS.txt` — provenance hashes.

## What this evidence supports

- The listed addresses were probed on Vitruveo Mainnet at the recorded block.
- Shuffle returned a parseable deck containing 52 valid unique cards during the recorded read call.
- RNG returned data during the recorded read call.
- The project recorded later zero-value Shuffle and RNG transactions as mined at the listed blocks.

## What this evidence does not prove

- That Shuffle or RNG is cryptographically unpredictable or manipulation-resistant.
- That every advertised precompile is semantically correct.
- That reverted empty-input calls indicate broken precompiles.
- That private poker cards remain confidential.
- That the multiplayer game server is complete, secure, or ready for public wagering.

## Safety and disclosure boundary

No private key, seed phrase, `.env` file, private game source, deployment secret, or wallet credential is published here. The original package contains only an `.env.example` placeholder and requires signed probes to be explicitly enabled.
