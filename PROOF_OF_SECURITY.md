# Proof of security

*Break it, keep the bitcoin.*

Seal the key to real bitcoin with your product and ship everything: the product, the sealed key, the software that sealed it. Whoever breaks the seal keeps the coins. Until then, the untouched balance is public proof that nobody has.

Anyone can claim security. This claim carries coins, and tests one [first principle](README.md#first-principles) of Immune software: **keys**, not walls.

| Go to | For |
|---|---|
| [The board](https://immune-software.github.io) | Every target, its bounty and whether it still stands |
| [List your product](#list-your-product) | Three prompts to your agent, one pull request |
| [Hello world](EXAMPLE.md) | The same by hand, from two files |
| [Weak hello world](WEAK.md) | The same with a passphrase: how the break works |

## How it works

- **Seal**: your product locks a bitcoin key in a record, under a secret nobody keeps.
- **Ship**: one public image, the target, holds the product, the record and the software that sealed it.
- **Fund**: the coins you send to the key's address are the bounty.
- **List**: one pull request puts the target on the board, which reads every bounty from the blockchain each hour.
- **Break**: anyone pulls everything; whoever opens the record moves the coins.

```mermaid
flowchart LR
  U([Builder]) -->|1 seal, build| I["Image<br/>product + sealed record"]
  I -->|2 push| R[(Public registry)]
  U -->|3 fund| B[(Bitcoin)]
  U -->|4 list| G[Board]
  G -->|read balance| B
  X([Breaker]) -->|pull everything| R
  X -.->|move coins, only if broken| B
```

No claim form, no judge: the key is the payout.

## Everything ships

Bitcoin is the model: the whole ledger sits on every disk, and no coin moves without a key that is not there.

- The breaker gets what an insider gets: binary, data, configuration. Source code is a plus, not a must.
- No hosting, no endpoint, no permission: breakers attack their own copy.
- So the secret cannot live in the box: the build creates a random one, seals the bounty with it and drops it.

| Design | Qualifies |
|---|---|
| Access control in front of plaintext on disk | No: the disk ships |
| Encryption at rest, key held by the server | No: the key ships too |
| Encryption with a key only the data owner holds | Yes |

## The board

[immune-software.github.io](https://immune-software.github.io) draws [BOARD.md](BOARD.md). A [workflow](.github/workflows/board.yml) rebuilds it each hour from the blockchain and the manifests in [targets/](targets), one small JSON file per target. Nobody edits it; anyone can recompute it from a clone, with `jq` and `curl`:

```bash
bash board.sh
```

| Rule | Why |
|---|---|
| One image digest is one target: a new version is a new target with its own bounty | The evidence belongs to exact bits |
| Coins moved means claimed, whoever moved them and however they got in | The builder cannot withdraw quietly |

To break a target, take its manifest: [one command](EXAMPLE.md#breaker-one-command) pulls everything. A target whose seal is a passphrase: [how the break works](WEAK.md#breaker-one-file-one-crack).

## What it proves

- Exactly this: nobody turned this image into X BTC since date D. You judge X and D.
- It covers the product as shipped: its design, this exact build, every file it wrote and the software that sealed the record. It does not cover how you guard your own keys.

| Gap | Next rung |
|---|---|
| You take the builder's word that the record holds the key, and the builder has no honest exit | Keep the secret offline instead of dropping it. To retire, move the coins and publish it: anyone opens the record and checks |
| Only secrecy is tested, not forgery | Open: a forged record steals no key, so something must judge it |
| The winner does not have to explain the break | Accepted: `claimed` is the signal to stop trusting that image |

## List your product

**Agents build it, you fund it, Bitcoin keeps score.** The board never touches the coins; it only reads them.

Clone this repository and open it in VS Code: GitHub Copilot finds the skills in `.github/skills/`.

```bash
git clone https://github.com/immune-software/immune-software && code immune-software
```

| Say | Your agent | You |
|---|---|---|
| `Seal restic as a bounty target` | [seal-target](.github/skills/seal-target/SKILL.md): builds the image, proves on a throwaway key that the seal opens, prints only the address | Nothing: no key ever shows, to you or the agent |
| `Audit the target` | [audit-target](.github/skills/audit-target/SKILL.md): takes every layer apart without running the image, hunting for the key | Read the verdict and the sealing script |
| `List the target` | [list-target](.github/skills/list-target/SKILL.md): checks that anyone can pull the image and the address is funded, writes the manifest | Push, make public, fund, open the pull request |

- Fits any product where only the data owner holds the key: file encryption, encrypted databases, backups, password vaults, secrets stores.
- Tested [recipes](.github/skills/seal-target/references/recipes.md): age, restic, GPG, SQLCipher. A new product changes a few lines.
- Your pull request gets the [run-board](.github/skills/run-board/SKILL.md) review: one manifest, a public image by digest, a funded and unspent address, an audit. A human merges. The same skill starts a board of your own.
- By hand: the [hello world](EXAMPLE.md#builder-four-steps), in four steps.

In other workspaces, link the four skills as personal skills. Run from the root of this repository:

```bash
ls -d .github/skills/*/ && mkdir -p ~/.copilot/skills && for s in .github/skills/*/; do ln -sfn "$PWD/${s%/}" ~/.copilot/skills/"$(basename "$s")"; done
```

## Compared with a bug bounty program

| | Bug bounty program | Proof of security |
|---|---|---|
| What the attacker gets | An endpoint | Everything an insider has |
| Who pays out | The program, after triage | Nobody |
| Rules | A legal scope document | None needed: nothing live is attacked |
| Public evidence | What the program chooses to disclose | An address anyone can check |
| The claim | "We run a bounty program" | "1 BTC, unclaimed since 2026-11-25" |

**Precedent.** In 2013 Peter Todd set up a [Bitcoin bounty](https://bitcointalk.org/index.php?topic=293382.0) that only a SHA-1 collision could unlock. It stood 1,259 days and [paid itself out](https://mempool.space/address/37k7toV1Nv4DfmQbmZ8KuZDQCYK9x5KpzP) on 2017-02-23, the day the first collision was published: 2.49 BTC. Gregory Maxwell in that thread: "How sure do you want to be? Insert coins."
