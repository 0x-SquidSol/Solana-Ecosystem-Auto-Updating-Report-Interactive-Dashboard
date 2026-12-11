# Solana Ecosystem Report

> Generated 2026-12-11T03:40:06Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-09T06:59Z delinquent stake is 5.2 standard deviations above its recent mean (0.26 vs 0.07375)
- 2026-12-09T06:59Z data source 'solana_com' failed this run
- 2026-12-09T22:06Z data source 'solana_com' failed this run
- 2026-12-10T10:21Z data source 'solana_com' failed this run
- 2026-12-11T03:40Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,726 |
| Total TPS (incl. votes) | 1,726 |
| Peak true TPS (30 min) | 2,316 |
| Mean slot time | 0.214 s |
| Slot | 480,054,534 |
| Block height | 458,062,294 |
| Epoch | 1111 - 23.74% complete, ~19.6 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent | 41 (0.02% of stake) |
| Consensus stall buffer | 0.1% of the 33.3% halt threshold consumed |
| Total stake | 412,165,877 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.1% |
| Top-20 stake share | 35.8% |
| Client stake split | agave 99.0% / firedancer 0.9% / unknown 0.1% |
| Stake-weighted commission | 26.81% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,336,394 SOL | 3.96% | 0% |
| 2 | `CcaH..oTN1` | 16,316,860 SOL | 3.96% | 7% |
| 3 | `3N7s..iD5g` | 11,404,734 SOL | 2.77% | 0% |
| 4 | `51JB..UNAm` | 10,173,284 SOL | 2.47% | 10% |
| 5 | `8Gbw..F8iD` | 9,966,167 SOL | 2.42% | 0% |
| 6 | `26pV..3dJx` | 8,978,085 SOL | 2.18% | 7% |
| 7 | `Catz..Diqb` | 8,949,201 SOL | 2.17% | 5% |
| 8 | `9QU2..29mF` | 7,984,247 SOL | 1.94% | 7% |
| 9 | `Dumi..Zk4a` | 6,909,490 SOL | 1.68% | 0% |
| 10 | `DdCN..v28m` | 6,449,307 SOL | 1.57% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $57.97 (-5.0% 24h, -15.6% 7d) |
| Price sources | cross-checked, 0.214% apart |
| Market cap | $34.45B |
| TVL | $4.06B (-2.1% 24h) |
| Stablecoin supply | $12.89B |
| DEX volume (24h) | $1.32B |
| REV (24h) | $442.6K (network fees $353.5K + Jito tips $89.1K) |
| App fees (24h) | $6.25M |
| Median fee (user txs) | – lamports |
| Circulating supply | 594,180,845 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $248.63M across 9 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $241.43M
- Mansory: $2.21M
- Exceed Finance exUSDC: $1.90M
- International Stable Currency: $1.34M
- Byzanlink RWA Markets: $961.8K

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) - 2026-12-08
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) - 2026-12-08
- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) - 2026-11-30

**Firedancer Releases**

- [Firedancer Mainnet Release v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) - 2026-12-08
- [Firedancer Mainnet Release v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) - 2026-11-25
- [Firedancer Testnet Release v26.11.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.0) - 2026-11-11

**SIMD Activity**

- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa) - 2026-12-04
- [rewards: Use live block commission collector (#700)](https://github.com/solana-foundation/solana-improvement-documents/commit/84d9b495da43121f6b140e7663e90006f0f15abb) - 2026-12-01
- [VoteStateV5: updates to break dependency on SIMD-0674 (#740)](https://github.com/solana-foundation/solana-improvement-documents/commit/9aff56d713f8599714ac091b660cd7c818872105) - 2026-12-01

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-11T03:39:56Z |
| validators | ok | 2026-12-11T03:40:06Z |
| supply | ok | 2026-12-11T03:40:06Z |
| defillama | ok | 2026-12-11T03:39:56Z |
| price | ok | 2026-12-11T03:39:54Z |
| news | ok | 2026-12-11T03:40:00Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-11T03:39:59Z |
| dune | off (optional) | 2026-12-11T03:39:54Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
