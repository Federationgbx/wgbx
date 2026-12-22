# Wrapped GoldBrix (wGBX)

wGBX is GBX mined by an independent miner, then wrapped and listed on Solana. **It is not the GoldBrix project.** The miner has no role in the project.

## The original project: GoldBrix

GoldBrix is an open proof-of-work network created by Gideon Brick. Anyone can take part, without permission or sign-up:

- **Mine GBX** or run a node: [how to join](https://goldbrix.app/v3/join.html)
- **Create your own memecoin** on the GoldBrix chain: [launch page](https://goldbrix.app/v3/launch.html)
- **Get the app:** [goldbrix.app](https://goldbrix.app) or the [Android download](https://goldbrix.app/get/index.html)
- **Source code:** [goldbrix-core](https://github.com/GOLDBRIX-GBX/goldbrix-core)
- **On X:** [Gideon Brick](https://x.com/GideonBrick), the founder, and [GBX Community](https://x.com/GBX_Community)

The founder and the network do not issue wGBX and do not hold its reserve.

## What wGBX is

Every wGBX is backed by one GBX held at a public reserve address. The wrap is custodial: the miner is the custodian, who holds the reserve and the issuing key.

## Addresses

| What | Address |
|---|---|
| wGBX token on Solana (8 decimals) | `ELLA6vrzaq2m8sKDohiXUWwrPuYbi9wZNncg4pdNYgJG` |
| GBX reserve on GoldBrix | `bn1qf9c63jx0p5nm775zcjcwwsyps8tmsjedlmt2pl` |
| Issuing wallet on Solana | `84wLjoZPzwTYVb8ds6wEqe6pwXqwo5wKq41AEVfn3Fzm` |
| Freeze authority | none: nobody can freeze your wGBX |

Any token with another address is not this wGBX.

## Check the reserve yourself

1. Reserve: [balance on the GoldBrix explorer](https://goldbrix.app/v3/explorer.html?q=bn1qf9c63jx0p5nm775zcjcwwsyps8tmsjedlmt2pl)
2. Supply: [wGBX on the Solana explorer](https://explorer.solana.com/address/ELLA6vrzaq2m8sKDohiXUWwrPuYbi9wZNncg4pdNYgJG)

The reserve must never be smaller than the supply.

## Every issue so far

| Date | GBX deposited | wGBX issued | Proof |
|---|---|---|---|
| 14 September 2026 | 8,100 | 8,100 | GBX transaction `a522c296470a446ff708127906115a0b9fe00d22550b40cd7e228d5095545c08`, [issue on Solana](https://explorer.solana.com/tx/gVxXBYjCKBYcVvnXQDqzu9VL5nH27HgxVeWwfr4x26BLoaaZA9LyCkBm7aYuzG1vBsdwbrUSqy6jfVPKQF4itMu) |

## GBX to wGBX

Wraps are done by hand. [Open an issue in this repository](https://github.com/Federationgbx/wgbx/issues) before you send anything: a GBX transfer does not carry a Solana address, so the custodian has to know where to issue.

1. Agree the amount and give your Solana address.
2. Send GBX to the reserve address.
3. After the deposit is confirmed, the same amount of wGBX is issued to your Solana address and added to the table above.

## wGBX to GBX

Burn wGBX with a memo that contains your GBX address. The custodian sends the same amount of GBX from the reserve to that address, by hand.

## Before you use it

- You trust the custodian with the reserve and with the issuing key.
- wGBX trades on a small market, so its price can move a lot. No price is promised.
