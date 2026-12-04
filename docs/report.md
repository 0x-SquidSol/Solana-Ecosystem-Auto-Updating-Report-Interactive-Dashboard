# Solana Ecosystem Report

> Generated 2026-12-04T08:57:38Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: TVL is 2.6 standard deviations below its recent mean (4.39B vs 4.58B)
- 🔴 **ALERT**: SOL price is 4.1 standard deviations below its recent mean (66.68 vs 71.3556)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-03T16:18Z SOL price is 2.9 standard deviations below its recent mean (68.79 vs 71.4606)
- 2026-12-03T16:18Z data source 'solana_com' failed this run
- 2026-12-04T08:57Z TVL is 2.6 standard deviations below its recent mean (4.39B vs 4.58B)
- 2026-12-04T08:57Z SOL price is 4.1 standard deviations below its recent mean (66.68 vs 71.3556)
- 2026-12-04T08:57Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,642 |
| Total TPS (incl. votes) | 1,642 |
| Peak true TPS (30 min) | 2,863 |
| Mean slot time | 0.214 s |
| Slot | 477,314,778 |
| Block height | 455,325,467 |
| Epoch | 1104 - 89.53% complete, ~2.7 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent | 35 (0.11% of stake) |
| Consensus stall buffer | 0.3% of the 33.3% halt threshold consumed |
| Total stake | 422,585,461 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.0% |
| Top-20 stake share | 36.2% |
| Client stake split | agave 99.2% / firedancer 0.7% / unknown 0.1% |
| Stake-weighted commission | 26.27% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,786,177 SOL | 3.98% | 0% |
| 2 | `CcaH..oTN1` | 16,323,681 SOL | 3.87% | 7% |
| 3 | `3N7s..iD5g` | 11,610,276 SOL | 2.75% | 0% |
| 4 | `8Gbw..F8iD` | 10,147,349 SOL | 2.40% | 0% |
| 5 | `51JB..UNAm` | 9,942,453 SOL | 2.36% | 10% |
| 6 | `Catz..Diqb` | 9,623,623 SOL | 2.28% | 5% |
| 7 | `26pV..3dJx` | 9,125,958 SOL | 2.16% | 7% |
| 8 | `9QU2..29mF` | 8,081,405 SOL | 1.91% | 7% |
| 9 | `Dumi..Zk4a` | 6,950,320 SOL | 1.65% | 0% |
| 10 | `CvSb..wycB` | 6,745,202 SOL | 1.60% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $66.68 (-0.3% 24h, -8.4% 7d) |
| Price sources | cross-checked, 0.105% apart |
| Market cap | $39.49B |
| TVL | $4.39B (-5.0% 24h) |
| Stablecoin supply | $11.62B |
| DEX volume (24h) | $1.89B |
| REV (24h) | $555.0K (network fees $441.0K + Jito tips $114.0K) |
| App fees (24h) | $10.56M |
| Median fee (user txs) | – lamports |
| Circulating supply | 592,947,301 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $575.40M across 11 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- OnRe: $290.94M
- Huma: $275.39M
- International Stable Currency: $2.41M
- Mansory: $2.24M
- Exceed Finance exUSDC: $1.89M

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) - 2026-11-30
- [Release v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) - 2026-11-27
- [Release v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) - 2026-11-26

**Firedancer Releases**

- [Firedancer Mainnet Release v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) - 2026-11-25
- [Firedancer Testnet Release v26.11.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.0) - 2026-11-11
- [Firedancer Mainnet Release v26.10.8](https://github.com/firedancer-io/firedancer/releases/tag/v26.10.8) - 2026-11-11

**SIMD Activity**

- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa) - 2026-12-04
- [rewards: Use live block commission collector (#700)](https://github.com/solana-foundation/solana-improvement-documents/commit/84d9b495da43121f6b140e7663e90006f0f15abb) - 2026-12-01
- [VoteStateV5: updates to break dependency on SIMD-0674 (#740)](https://github.com/solana-foundation/solana-improvement-documents/commit/9aff56d713f8599714ac091b660cd7c818872105) - 2026-12-01

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-04T08:57:28Z |
| validators | ok | 2026-12-04T08:57:37Z |
| supply | ok | 2026-12-04T08:57:38Z |
| defillama | ok | 2026-12-04T08:57:28Z |
| price | ok | 2026-12-04T08:57:26Z |
| news | ok | 2026-12-04T08:57:32Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-04T08:57:30Z |
| dune | off (optional) | 2026-12-04T08:57:26Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
