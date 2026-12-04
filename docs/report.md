# Solana Ecosystem Report

> Generated 2026-12-04T17:40:46Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: TVL is 3.1 standard deviations below its recent mean (4.31B vs 4.57B)
- 🔴 **ALERT**: SOL price is 4.4 standard deviations below its recent mean (64.08 vs 71.0806)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-04T08:57Z SOL price is 4.1 standard deviations below its recent mean (66.68 vs 71.3556)
- 2026-12-04T08:57Z data source 'solana_com' failed this run
- 2026-12-04T17:40Z TVL is 3.1 standard deviations below its recent mean (4.31B vs 4.57B)
- 2026-12-04T17:40Z SOL price is 4.4 standard deviations below its recent mean (64.08 vs 71.0806)
- 2026-12-04T17:40Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,173 |
| Total TPS (incl. votes) | 2,173 |
| Peak true TPS (30 min) | 2,991 |
| Mean slot time | 0.214 s |
| Slot | 477,461,175 |
| Block height | 455,471,715 |
| Epoch | 1105 - 23.42% complete, ~19.7 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent | 35 (0.06% of stake) |
| Consensus stall buffer | 0.2% of the 33.3% halt threshold consumed |
| Total stake | 420,381,217 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 24.7% |
| Top-20 stake share | 35.8% |
| Client stake split | agave 99.3% / firedancer 0.7% |
| Stake-weighted commission | 26.34% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,534,505 SOL | 3.94% | 0% |
| 2 | `CcaH..oTN1` | 15,961,737 SOL | 3.80% | 7% |
| 3 | `3N7s..iD5g` | 11,618,887 SOL | 2.77% | 0% |
| 4 | `8Gbw..F8iD` | 10,148,858 SOL | 2.42% | 0% |
| 5 | `51JB..UNAm` | 9,955,170 SOL | 2.37% | 10% |
| 6 | `26pV..3dJx` | 9,122,522 SOL | 2.17% | 7% |
| 7 | `Catz..Diqb` | 8,883,102 SOL | 2.11% | 5% |
| 8 | `9QU2..29mF` | 8,082,522 SOL | 1.92% | 7% |
| 9 | `Dumi..Zk4a` | 6,950,725 SOL | 1.65% | 0% |
| 10 | `CvSb..wycB` | 6,473,754 SOL | 1.54% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $64.08 (-5.8% 24h, -10.8% 7d) |
| Price sources | cross-checked, 0.229% apart |
| Market cap | $38.00B |
| TVL | $4.31B (-6.7% 24h) |
| Stablecoin supply | $12.18B |
| DEX volume (24h) | $2.53B |
| REV (24h) | $549.9K (network fees $441.0K + Jito tips $108.9K) |
| App fees (24h) | $10.72M |
| Median fee (user txs) | – lamports |
| Circulating supply | 593,002,392 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $274.11M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $265.07M
- International Stable Currency: $2.41M
- Mansory: $2.21M
- Exceed Finance exUSDC: $1.89M
- Byzanlink RWA Markets: $961.7K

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
| network | ok | 2026-12-04T17:40:36Z |
| validators | ok | 2026-12-04T17:40:46Z |
| supply | ok | 2026-12-04T17:40:46Z |
| defillama | ok | 2026-12-04T17:40:36Z |
| price | ok | 2026-12-04T17:40:35Z |
| news | ok | 2026-12-04T17:40:40Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-04T17:40:38Z |
| dune | off (optional) | 2026-12-04T17:40:34Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
