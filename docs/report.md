# Solana Ecosystem Report

> Generated 2026-12-05T00:10:18Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: true TPS is 4.7 standard deviations above its recent mean (3,486 vs 1,705)
- 🔴 **ALERT**: TVL is 4.2 standard deviations below its recent mean (4.09B vs 4.54B)
- 🔴 **ALERT**: SOL price is 5.8 standard deviations below its recent mean (56.75 vs 70.438)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-04T17:40Z data source 'solana_com' failed this run
- 2026-12-05T00:10Z true TPS is 4.7 standard deviations above its recent mean (3,486 vs 1,705)
- 2026-12-05T00:10Z TVL is 4.2 standard deviations below its recent mean (4.09B vs 4.54B)
- 2026-12-05T00:10Z SOL price is 5.8 standard deviations below its recent mean (56.75 vs 70.438)
- 2026-12-05T00:10Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 3,486 |
| Total TPS (incl. votes) | 3,486 |
| Peak true TPS (30 min) | 4,287 |
| Mean slot time | 0.214 s |
| Slot | 477,569,942 |
| Block height | 455,580,276 |
| Epoch | 1105 - 48.60% complete, ~13.2 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent | 34 (0.07% of stake) |
| Consensus stall buffer | 0.2% of the 33.3% halt threshold consumed |
| Total stake | 420,381,217 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 24.7% |
| Top-20 stake share | 35.8% |
| Client stake split | agave 98.7% / firedancer 1.3% |
| Stake-weighted commission | 26.35% |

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
| SOL price | $56.75 (-17.7% 24h, -19.4% 7d) |
| Price sources | cross-checked, 0.276% apart |
| Market cap | $33.65B |
| TVL | $4.09B (-11.4% 24h) |
| Stablecoin supply | $12.07B |
| DEX volume (24h) | $2.53B |
| REV (24h) | $546.8K (network fees $441.0K + Jito tips $105.8K) |
| App fees (24h) | $10.72M |
| Median fee (user txs) | – lamports |
| Circulating supply | 593,002,553 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $247.15M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $238.20M
- International Stable Currency: $2.41M
- Mansory: $2.11M
- Exceed Finance exUSDC: $1.89M
- Byzanlink RWA Markets: $961.8K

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
| network | ok | 2026-12-05T00:10:06Z |
| validators | ok | 2026-12-05T00:10:17Z |
| supply | ok | 2026-12-05T00:10:18Z |
| defillama | ok | 2026-12-05T00:10:06Z |
| price | ok | 2026-12-05T00:10:04Z |
| news | ok | 2026-12-05T00:10:10Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-05T00:10:08Z |
| dune | off (optional) | 2026-12-05T00:10:04Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
