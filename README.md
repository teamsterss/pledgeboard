# PledgeBoard — public commitments on Gno.land

**PledgeBoard** is a realm (smart contract) for the Gnome Tavern Hackathon on
Gno.land. It is a public commitment board: anyone can post a pledge — a promise
with a target date — and only its owner can later mark it fulfilled. The board
itself is the realm's home page on gnoweb, so every pledge is public by design.

A commitment nobody can see is easy to abandon. PledgeBoard makes promises
visible, countable, and permanent on-chain.

## Live deployment (onyx-1 testnet)

- Realm path: `gno.land/r/g1s3ryhghqrx42hpcyhgq3kv539jwznxjvffy2gk/pledgeboard`
- gnoweb: https://onyx.testnets.gno.land/r/g1s3ryhghqrx42hpcyhgq3kv539jwznxjvffy2gk/pledgeboard

## What it does

- `Pledge(text, target)` — post a commitment (max 280 chars) with a target date
  label; returns the pledge id. The caller becomes its owner.
- `Fulfill(id)` — mark your own pledge fulfilled. Nobody else can; the realm
  checks the caller against the pledge owner on every call.
- `Render(path)` — the public board: totals (pledges / fulfilled), the latest
  pledges with owner, target and status; `Render("<id>")` shows one pledge.
- `Count()` / `DoneCount()` — board totals.

## Design notes

- Written in the Gno v1.8 idiom: exported functions take `cur realm` and the
  caller is read from `cur.Previous().Address()` — no `tx.origin` auth.
- Core logic lives in small internal helpers (`addPledge`, `fulfillAs`) so the
  rules (ownership, non-empty text, single fulfillment) are unit-testable
  without simulating callers.
- No admin keys, no upgrade hooks, no coin handling in v1: a pledge is a
  statement, not a payment.

## Roadmap

- Optional GNOT bond per pledge, returned on fulfillment and forfeited to a
  community pool when a pledge is abandoned past its target.
- Deadline-aware status using block height windows.
- A "witness" action: anyone can attest that they saw a pledge fulfilled
  off-chain.

## Develop

```sh
gno test .   # unit tests
gno lint .   # lint
```

Requires the Gno toolchain v1.8.0 and `GNOROOT` pointing at the gno source
tree.

## License

MIT
