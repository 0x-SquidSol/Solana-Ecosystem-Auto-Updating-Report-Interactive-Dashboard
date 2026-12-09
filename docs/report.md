# Solana Ecosystem Report

> Generated 2026-12-09T22:06:19Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-08T11:16Z data source 'solana_com' failed this run
- 2026-12-08T22:30Z data source 'solana_com' failed this run
- 2026-12-09T06:59Z delinquent stake is 5.2 standard deviations above its recent mean (0.26 vs 0.07375)
- 2026-12-09T06:59Z data source 'solana_com' failed this run
- 2026-12-09T22:06Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,386 |
| Total TPS (incl. votes) | 2,386 |
| Peak true TPS (30 min) | 4,810 |
| Mean slot time | 0.214 s |
| Slot | 479,558,387 |
| Block height | 457,566,428 |
| Epoch | 1110 - 8.89% complete, ~23.4 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent | 39 (0.05% of stake) |
| Consensus stall buffer | 0.2% of the 33.3% halt threshold consumed |
| Total stake | 413,706,092 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.0% |
| Top-20 stake share | 35.7% |
| Client stake split | agave 99.1% / firedancer 0.9% |
| Stake-weighted commission | 26.72% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,329,808 SOL | 3.95% | 0% |
| 2 | `CcaH..oTN1` | 16,203,185 SOL | 3.92% | 7% |
| 3 | `3N7s..iD5g` | 11,479,219 SOL | 2.78% | 0% |
| 4 | `51JB..UNAm` | 10,197,784 SOL | 2.47% | 10% |
| 5 | `8Gbw..F8iD` | 10,103,111 SOL | 2.44% | 0% |
| 6 | `26pV..3dJx` | 8,931,992 SOL | 2.16% | 7% |
| 7 | `Catz..Diqb` | 8,901,117 SOL | 2.15% | 5% |
| 8 | `9QU2..29mF` | 7,947,829 SOL | 1.92% | 7% |
| 9 | `Dumi..Zk4a` | 7,006,837 SOL | 1.69% | 0% |
| 10 | `DdCN..v28m` | 6,438,151 SOL | 1.56% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $61.89 (+3.5% 24h, -14.4% 7d) |
| Price sources | cross-checked, 0.028% apart |
| Market cap | $36.76B |
| TVL | $4.33B (+5.4% 24h) |
| Stablecoin supply | $13.21B |
| DEX volume (24h) | $1.04B |
| REV (24h) | $378.2K (network fees $294.4K + Jito tips $83.8K) |
| App fees (24h) | $5.86M |
| Median fee (user txs) | – lamports |
| Circulating supply | 593,921,052 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $271.76M across 9 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $264.52M
- Mansory: $2.24M
- Exceed Finance exUSDC: $1.90M
- International Stable Currency: $1.35M
- Byzanlink RWA Markets: $961.9K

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
| network | ok | 2026-12-09T22:06:09Z |
| validators | ok | 2026-12-09T22:06:18Z |
| supply | ok | 2026-12-09T22:06:19Z |
| defillama | ok | 2026-12-09T22:06:09Z |
| price | ok | 2026-12-09T22:06:07Z |
| news | ok | 2026-12-09T22:06:13Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-09T22:06:11Z |
| dune | off (optional) | 2026-12-09T22:06:07Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
