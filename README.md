<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

<div align="center">

<img src="assets/stakrr-banner.png" alt="Stakrr — proof-of-belief launchpad on Solana" width="100%" />

<br/>

**Self-serve launchpad for Solana tokens with built-in staking and real-yield fee sharing.**

Launch on **Pump.fun** or **Meteora**, lock your token's trading/creator fees on-chain, and let holders stake to earn a share of those fees — paid as real SOL or USDC.

<br/>

[![Website](https://img.shields.io/badge/Website-stakrr.xyz-4bb9e7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://stakrr.xyz)
[![X / Twitter](https://img.shields.io/badge/Follow-@stakrr__pad-1d9bf0?style=for-the-badge&logo=x&logoColor=white)](https://x.com/stakrr_pad)
[![Telegram](https://img.shields.io/badge/Chat-stakrronsol-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/stakrronsol)

![Solana](https://img.shields.io/badge/Solana-mainnet-14F195?style=flat-square&logo=solana&logoColor=white)
![Anchor](https://img.shields.io/badge/Anchor-0.31-512da8?style=flat-square)
![Node](https://img.shields.io/badge/Node-%E2%89%A518-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React%20%2B%20Vite-frontend-61dafb?style=flat-square&logo=react&logoColor=black)

</div>

---

## Overview

Stakrr turns any token launch into a **proof-of-belief staking economy**. When a token is created through Stakrr, its trading/creator fees are immutably routed to a fee vault on-chain. Holders who stake the token earn a pro-rata share of those fees, while a small platform fee sustains the protocol. No new on-chain program is deployed — Stakrr reuses the multi-pool [`pob-index-stake`](https://github.com/scufffd/pob500) staking program and spins up an isolated pool per token.

- **Creator-funded launches** — the launching wallet pays for everything (create, fee-lock, pool init). The platform treasury is never charged.
- **Real yield** — fees are distributed to stakers as wSOL (auto-unwrapped to SOL) or USDC, not inflationary emissions.
- **Locked, not promised** — fee routing is enforced by an on-chain config the creator cannot redirect after launch.

## Features

| | |
|---|---|
| **Two launch venues** | Pump.fun bonding curves and Meteora Dynamic Bonding Curves (DBC), selectable per launch. |
| **SOL or USDC fees** | Launch against a SOL or USDC quote (Pump.fun), with fees collected and distributed in the matching asset. |
| **Flexible rewards** | Pay stakers in SOL, USDC, the launched token (buyback-and-distribute), or a **custom multi-reward split** across several mints. |
| **Import existing tokens** | Already have a token? Route its fees to the Stakrr fee vault and get a staking pool with no relaunch. |
| **Discovery page** | Browse every live pool, its rewards, and staking stats. |
| **Lock tiers & multipliers** | 1 / 3 / 7 / 14 / 21 / 30-day locks with 1.00×–3.00× reward weighting. |
| **Early-unstake penalty** | Exit before lock-end pays a penalty that is redistributed to the remaining stakers. |
| **Post-graduation fees** | Meteora pools that migrate to DAMM v2 keep streaming fees to stakers via the partner-locked LP. |

## How it works

```
 ┌─────────────┐  1. launch (wallet pays)        ┌──────────────────────────┐
 │   Creator    │ ───────────────────────────────►│  Pump.fun / Meteora DBC  │
 └─────────────┘                                  └──────────────────────────┘
        │                                                       │
        │ 2. lock fees on-chain (immutable)                     │ trading / creator fees
        ▼                                                       ▼
 ┌──────────────────────┐                          ┌──────────────────────────┐
 │  Fee-sharing config  │◄─────────────────────────│        Fee vault          │
 │  (creator can't move) │                          └──────────────────────────┘
 └──────────────────────┘                                       │
        │ 3. holders stake                                      │ 4. worker claims each cycle
        ▼                                                       ▼
 ┌──────────────────────┐    deposit_rewards / claim_push   ┌──────────────────────┐
 │   pob-index-stake     │◄──────────────────────────────────│     Stakrr Worker     │
 │  (isolated pool/mint) │                                   │  claim → split → pay  │
 └──────────────────────┘                                   └──────────────────────┘
        │ 5. stakers claim real SOL / USDC
        ▼
   [ Holders ]
```

1. **Launch.** The creator picks a venue (Pump.fun or Meteora) and quote (SOL/USDC). The wallet signs the create, the fee-lock, and the staking-pool init.
2. **Lock.** Fees are routed to a fee-sharing config / partner vault that the creator cannot later redirect.
3. **Stake.** Holders lock tokens into the pool at their chosen tier.
4. **Distribute.** A worker periodically claims accrued fees, keeps the 2% platform fee, and deposits the rest as staker rewards. Post-graduation Meteora pools are claimed via their DAMM v2 partner-locked position.
5. **Claim.** Stakers withdraw rewards as native SOL or USDC.

## Repo layout

```
STAKRR/
├── worker/      # Node worker + Express API (launch, claim, fee-split, distribute)
│   ├── src/
│   ├── scripts/
│   └── data/    # local pool registry (gitignored)
├── frontend/    # React + Vite + Wallet Adapter UI
├── shared/idl/  # pob_index_stake IDL (read-only copy)
├── assets/      # brand assets
└── docs/
```

## Quickstart (dev)

```bash
# worker — API + claim/distribute loop
cd worker
cp .env.example .env        # fill in keys + RPC
npm install
npm run serve               # API on :3060
npm run loop                # claim / distribute loop

# frontend
cd ../frontend
cp .env.example .env        # set VITE_RPC_URL=<helius> (public mainnet-beta is throttled)
npm install
npm run dev                 # http://localhost:5180
```

## Configuration

All worker settings live in `worker/.env` — see `worker/.env.example`. Key variables:

| Variable | Purpose |
|---|---|
| `PLATFORM_TREASURY_PRIVATE_KEY` | Receives the platform fee + (by default) launched-token fees via the fee-sharing config. Does **not** pay for launches. |
| `PLATFORM_AUTHORITY_PRIVATE_KEY` | Worker signer for reward deposits / `claim_push`. Each pool's authority is the launching wallet. |
| `STAKE_PROGRAM_ID` | `65YrGaBL5ukm4SVcsEBoUgnqTrNXy2pDiPKeQKjSexVA` |
| `METEORA_CONFIG_KEY` | Pre-deployed Meteora DBC config used for Meteora launches. |
| `PLATFORM_FEE_BPS` | Platform fee, default `200` (2%). |
| `LOCK_FEES_ENABLED` / `LOCK_FEES_RECIPIENT` | Wire every launch through the fee-lock and set who receives the routed fees (treasury by default). |

## On-chain program

Stakrr does not deploy its own program. It reuses the multi-pool [`pob-index-stake`](https://github.com/scufffd/pob500) staking program on Solana mainnet (`65YrGaBL5ukm4SVcsEBoUgnqTrNXy2pDiPKeQKjSexVA`). Every launch creates a fresh, isolated `StakePool` for that token's mint.

## Links

- Website — [stakrr.xyz](https://stakrr.xyz)
- X / Twitter — [@stakrr_pad](https://x.com/stakrr_pad)
- Telegram — [t.me/stakrronsol](https://t.me/stakrronsol)

<div align="center"><sub>Built on Solana · fees flow to the believers.</sub></div>
