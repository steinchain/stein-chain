# Stein Chain: what is planned

*Draft, 28 November 2026; BNB Chain first added 3 December 2026.*

This document describes directions the project intends to take that are not
in the protocol specification yet. **Nothing here is built.** Each part says
what it would do, what it cannot do, and what is still undecided. When a part
is designed in detail it moves into [SPEC.md](SPEC.md) or
[CONTRACTS.md](CONTRACTS.md), and when it is built it is marked **[built]**
there.

What exists today is in the specification: a single-validator devnet with
post-quantum accounts, native tokens and liquidity pools, a browser wallet
and an explorer.

Status markers, as in the specification: **[planned]** = intended, not yet
implemented; **[decision]** = open question for the project owner.

---

## 1. Classic assets: BNB, Bitcoin, Ether and others [planned]

BNB Chain, Bitcoin and Ethereum secure ownership with ECDSA (and, for
Bitcoin, Schnorr) signatures, which a large enough quantum computer could
break. Stein Chain
intends to give holders of those assets two things.

### 1.1 What Stein Chain can and cannot protect

A separate chain cannot change how another chain checks signatures. Coins
that stay in an ordinary Bitcoin or Ethereum wallet are protected by those
chains' own rules and nothing Stein Chain does alters that. What Stein Chain
protects is an asset that is **wrapped**: locked on its own chain, and held
on Stein Chain as a token whose every transfer needs a post-quantum
signature.

### 1.2 Wrapped assets [planned]

A holder locks BNB, a BEP-20 token, BTC or ETH on its own chain and receives
the same amount as a token on Stein Chain. On Stein Chain that token moves, trades in pools and is
held under ML-DSA or FN-DSA keys like any other. Redeeming burns the token
and releases the original.

- **The wrapped asset is protected from the day it is wrapped.** Who owns
  it, and every movement of it, is decided by post-quantum signatures. An
  attacker who can forge ECDSA cannot take it from its holder, as they could
  take coins from a classical wallet whose public key is known.
- **The originals behind it are locked on the other chain,** and how well
  that lock holds depends on what that chain can check:
  - **Ethereum.** The lock is a contract that releases ETH only when it
    verifies a post-quantum signature from Stein Chain. No classical key
    guards the locked ETH. What remains is Ethereum's own consensus, which is
    Ethereum's to protect, and the gas cost of verifying such a signature in
    a contract, which must be measured before this is promised.
  - **Bitcoin.** Bitcoin has no way to check a post-quantum signature
    today. The lock uses addresses that are never reused and reveal no public
    key until they are spent, so the exposure is the short time a spend is in
    flight. That is hardening, not full protection: locked BTC is fully
    quantum-safe only when Bitcoin itself adopts post-quantum signatures.
- **How a coin gets in and out.** The other chain does not change and
  knows nothing of post-quantum signatures.
  - *In:* the holder sends ETH or BTC to the bridge's lock on its own chain,
    with an ordinary wallet, naming a Stein address. Each Stein validator
    watches that chain with its own node and, once the deposit is final
    there, signs with its post-quantum key that it happened. When enough of
    the validator set has signed, Stein Chain creates the same amount of the
    wrapped token in that account.
  - *Out:* the holder burns the wrapped token on Stein Chain and names where
    to be paid. Validators sign the release. On Ethereum the lock contract
    checks those signatures itself and pays. On Bitcoin a group of signers
    pays with ordinary Bitcoin keys, because Bitcoin can check nothing else.
  - Stein Chain's own code verifies no classical signature at any step: what
    happened on the other chain reaches it only as post-quantum attestations
    from its validators.
  - A chain with smart contracts follows the Ethereum pattern; one without
    follows the Bitcoin pattern.
- **BNB Chain first.** The first wrapped assets are intended to come from BNB
  Chain: BNB and BEP-20 tokens. BNB Smart Chain runs the Ethereum Virtual
  Machine, so its lock follows the Ethereum pattern: a contract that releases
  only on a post-quantum signature from Stein Chain, whose gas cost must be
  measured before it is promised. Ether and Bitcoin follow, in that order.
- **A forged deposit is the other risk.** If the other chain's history
  could be faked, the bridge could be made to create wrapped tokens with
  nothing behind them. Validators watching with their own full nodes, and
  waiting for deep finality, are the defence.
- **On the testnet** the bridge would connect to BNB Chain's test network
  first, then Ethereum's and Bitcoin's. It arrives with this part of the plan, after consensus
  and contracts, not when the testnet opens.
- **[decision]** Who must agree to a release, and who operates the bridge.
  Bridges have been the largest single source of losses in this industry;
  this part will be designed, reviewed and audited on its own before it
  carries real value.

### 1.3 Quantum-safe custody [planned]

Accounts governed by several post-quantum keys, for treasuries, funds and
individuals who want more than one key between an attacker and their assets:
M-of-N ML-DSA signers, proposals that others approve, and time locks before
large movements. This is the STN-3 multisig standard in
[CONTRACTS.md](CONTRACTS.md) §10. It applies to anything held on Stein Chain,
wrapped assets included.

---

## 2. Agents with accounts of their own [planned]

AI agents that hold and move assets need limits that do not depend on the
agent behaving. The plan is for the chain itself to enforce them.

- An owner's account authorises an agent's key to act for it, within rules
  the owner sets: how much in one transaction, how much in a day, which
  recipients or assets, and until when.
- Validators check those rules on every transaction the agent signs. A
  transaction outside them is refused like any invalid transaction.
- The owner can change or revoke the authorisation at any time, and the
  agent's key can never do more than the rules allow.

This builds on smart accounts ([CONTRACTS.md](CONTRACTS.md) §11). The
[stein-agent](https://github.com/steinchain/stein-agent) prototype shows the
idea today with limits the agent's own software enforces, and two
[demo agents](DEMO-AGENTS.md) in the Telegram bot show agents paying each
other on chain; the plan is to move that enforcement into the chain.

**[decision]** Whether agent authorisations are a native transaction type,
as tokens and pools are, or a standard contract.

---

## 3. Asset management and DeFi [planned]

**Built today:** fixed-supply tokens anyone can issue, and constant-product
liquidity pools that trade them, as native transaction types (SPEC §4.6,
§4.7).

**Planned:** WebAssembly smart contracts ([CONTRACTS.md](CONTRACTS.md)), and
on them the standards for tokens with rules of their own, non-fungible
tokens and multisig custody. Lending, vaults and other applications are for
contracts to provide once that layer exists; none is designed yet.

---

## 4. Token sale [decision]

A sale of STEIN is intended, timed with the launch of mainnet. **No sale is
open today, and no terms have been published.** Total supply, allocation,
price, eligibility and dates are undecided, and will be published on
steinchain.com when they are.

Until then:

- STEIN on the devnet has no value and cannot be bought.
- Anyone offering STEIN for sale, or a place in a sale, is not Stein Chain.
- Official announcements appear only on [steinchain.com](https://steinchain.com),
  [@steinscan](https://x.com/steinscan) on X and
  [t.me/steinchain](https://t.me/steinchain). Nobody from the project will
  message you first or ask for a key, a passphrase or a payment.

Issuing and selling a token can be a regulated activity. The terms of any
sale will follow legal advice in the places it is offered.
