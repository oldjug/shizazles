# <img src="assets/readme/emoji/cards.png" alt="" width="30"> Shizazles Hold’em

**Pronounced: Shiz-Ah-Zels**

<p align="center">
  <img src="assets/readme/shizazles-social-banner.jpg" alt="Shizazles Hold'em social poker table aboard a neon sci-fi station" width="900">
</p>

<p align="center">
  <img src="assets/readme/shizazles-mark.png" alt="Shizazles Hold'em neon UFO and playing-card artwork" width="72">
</p>

<p align="center">
  <img src="assets/readme/community-alpha-preview.jpg" alt="Clipped preview of the Shizazles Community Playable Alpha interface" width="900">
</p>

<p align="center"><em>Private deterministic demo preview — presentation only, not a public wagering product.</em></p>

**Shizazles Hold’em** is a fun social Hold’em-style room game built to stress-test the Vitruveo ecosystem and its embedded VTRU rails inside one application.

The point is not price talk, promises, percentages, or financial hype.

The point is to build a real working game flow that puts the rails to work:

**rooms, seats, bots, random/shuffle support, narration, marker records, drum ticket tracking, access checks, proofs, receipts, and workflow triggers.**

Simple version:

> **Shizazles is a game engine plugged into Vitruveo rails.**

---

## <img src="assets/readme/emoji/alien.png" alt="" width="26"> The Main Theme: The Game Engine Is the Brain

The **Shizazles Game Engine** is the brain.

It controls:

- rooms
- seats
- GO button state
- bot fill
- room lock
- dealer/button rotation
- hand flow
- blinds and pots
- SHIZ table balances
- winner calculation
- marker detection
- drum ticket eligibility
- narration
- hand history
- human/bot separation

The chain does **not** decide the winner.  
Discord does **not** decide the winner.  
HOST does **not** decide the winner.  
MCP does **not** decide the winner.

**The Game Engine decides table truth.**

---

## <img src="assets/readme/emoji/zap.png" alt="" width="26"> The Second Theme: VTRU Rails Power the Game

Vitruveo describes its developer stack as:

> **“Familiar EVM. Unfamiliar Power.”**

The idea is that normal EVM tooling still works, but Vitruveo adds embedded protocol-level capabilities around it.

That matters for Shizazles because the game can stress-test multiple rails in one application:

- **RNG** for randomness
- **Shuffle** for card-deck integrity
- **Batch Balance / Batch Balance Native** for checks
- **MCP** for reads and review
- **HOST** for alerts and workflows
- **Merkle Proof Verification** for proofs
- **Passkey Auth** for approvals
- **IBC Interop** for future chain plug-ins

The embedded VTRU functions do not replace the game.

They power the game.

---

## <img src="assets/readme/emoji/table.png" alt="" width="26"> The Third Theme: Social Game First

Shizazles is simple on the surface:

**Sit down. Press GO. Play Hold’em.**

The table fills with humans first.  
When the humans are ready, empty seats can fill with bots.  
Once the first hand is dealt, the room locks.

Bots can fill seats for gameplay.

Bots cannot receive:

- leaderboard rank
- drum tickets
- marker rewards
- human winner status

That keeps the social/game side clean.

---

## <img src="assets/readme/emoji/peek.png" alt="" width="26"> Why This Is Being Built

The best way to test an ecosystem is not another theory deck.

It is an actual application.

A Hold’em-style game is a strong stress test because it forces many systems to work together:

- timing
- randomness
- private/public data separation
- player state
- bot state
- eligibility checks
- event logs
- reward tracking
- proof records
- outside alerts
- admin review

If embedded rails are useful, they should be able to support a live-style game flow.

That is what Shizazles is testing.

---

## <img src="assets/readme/emoji/rocket.png" alt="" width="26"> What Is Being Built

Target flow:

```text
Player enters lobby
→ account / eligibility checked
→ access is confirmed
→ SHIZ table stack is assigned
→ humans press GO
→ empty seats fill with bots
→ room locks
→ RNG / Shuffle supports the deal

Token: SHIZ
Name: Shizazles Hold'em
Network: Vitruveo Mainnet
Chain ID: 1490
Contract Address:
0xE1B72328133C89F6d47E39dc08ed0274F4850073

Deployer / Receiver:
0x2926069E8a716de89C978c7A609348676C0e5A64

Supply:
1,000,000,000 SHIZ

Decimals:
18

Minting:
Fixed supply. No owner mint. No tax. No blacklist. No admin controls.
→ Game Engine runs the hand
→ narration records public-safe events
→ SHIZ ledger records table balance changes
→ marker registry records special events
→ drum ticket registry tracks eligible humans
→ HOST can trigger recaps / alerts / workflows
→ MCP / Batch Balance / receipts support checks and review

---

## <img src="assets/readme/emoji/signal.png" alt="" width="26"> Public Test Evidence

The July 12, 2026 Vitruveo precompile evidence is published under:

[`evidence/vitruveo-precompile-tests/2026-07-12/`](evidence/vitruveo-precompile-tests/2026-07-12/)

It includes the reproducible test package, raw unsigned report, concise public report, signed transaction references, provenance hashes, and an explicit list of what the evidence does and does not prove.
