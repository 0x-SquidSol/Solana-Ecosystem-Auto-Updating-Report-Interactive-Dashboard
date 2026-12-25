# Solana Ecosystem Report

> Generated 2026-12-25T06:39:00Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: delinquent stake is 4.0 standard deviations above its recent mean (0.27 vs 0.0575758)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-24T20:21Z delinquent stake is 6.7 standard deviations above its recent mean (0.28 vs 0.0469444)
- 2026-12-24T20:21Z data source 'solana_com' failed this run
- 2026-12-25T00:26Z data source 'solana_com' failed this run
- 2026-12-25T06:39Z delinquent stake is 4.0 standard deviations above its recent mean (0.27 vs 0.0575758)
- 2026-12-25T06:39Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,399 |
| Total TPS (incl. votes) | 1,399 |
| Peak true TPS (30 min) | 1,817 |
| Mean slot time | 0.216 s |
| Slot | 485,700,196 |
| Block height | 463,700,655 |
| Epoch | 1124 - 30.60% complete, ~18.0 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent | 51 (0.27% of stake) |
| Consensus stall buffer | 0.8% of the 33.3% halt threshold consumed |
| Total stake | 416,606,916 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.2% |
| Top-20 stake share | 36.2% |
| Client stake split | agave 99.1% / firedancer 0.9% |
| Stake-weighted commission | 26.63% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH..oTN1` | 17,203,129 SOL | 4.14% | 7% |
| 2 | `he1i..uBtk` | 16,288,387 SOL | 3.92% | 0% |
| 3 | `3N7s..iD5g` | 11,112,926 SOL | 2.67% | 0% |
| 4 | `51JB..UNAm` | 10,463,897 SOL | 2.52% | 10% |
| 5 | `8Gbw..F8iD` | 9,881,856 SOL | 2.38% | 0% |
| 6 | `26pV..3dJx` | 9,248,954 SOL | 2.23% | 7% |
| 7 | `Catz..Diqb` | 8,931,338 SOL | 2.15% | 5% |
| 8 | `9QU2..29mF` | 8,139,604 SOL | 1.96% | 7% |
| 9 | `Dumi..Zk4a` | 6,950,743 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,587,477 SOL | 1.59% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $61.78 (+3.7% 24h, +11.2% 7d) |
| Price sources | cross-checked, 0.059% apart |
| Market cap | $36.86B |
| TVL | $4.11B (+2.2% 24h) |
| Stablecoin supply | $12.51B |
| DEX volume (24h) | $1.39B |
| REV (24h) | $356.9K (network fees $294.3K + Jito tips $62.6K) |
| App fees (24h) | $5.85M |
| Median fee (user txs) | – lamports |
| Circulating supply | 596,582,376 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $313.39M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $276.63M
- Ethena USDtb: $30.29M
- Exceed Finance exUSDC: $2.46M
- Mansory: $2.27M
- Byzanlink RWA Markets: $964.7K

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) - 2026-12-23
- [Release v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) - 2026-12-23
- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) - 2026-12-23

**Firedancer Releases**

- [Firedancer Testnet Release v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) - 2026-12-22
- [Firedancer Mainnet Release v26.11.5](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.5) - 2026-12-22
- [Firedancer Testnet Release v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) - 2026-12-16

**SIMD Activity**

- [Clarify v5 commission selection in SIMD-0676 (#790)](https://github.com/solana-foundation/solana-improvement-documents/commit/eeeeb966deb9169b19a81cb03368b981b8d1cb31) - 2026-12-23
- [SIMD 0772: Post Quantum Consensus Safety (#772)](https://github.com/solana-foundation/solana-improvement-documents/commit/22a89cbdb526db9f08ec05e5cc3f813ade5e5568) - 2026-12-23
- [SIMD-0674: Validator Location Registration (#674)](https://github.com/solana-foundation/solana-improvement-documents/commit/2a456ae23ad34c6e5855b9548a8646a3af6ea822) - 2026-12-23

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-25T06:38:49Z |
| validators | ok | 2026-12-25T06:38:59Z |
| supply | ok | 2026-12-25T06:39:00Z |
| defillama | ok | 2026-12-25T06:38:50Z |
| price | ok | 2026-12-25T06:38:47Z |
| news | ok | 2026-12-25T06:38:52Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-25T06:38:51Z |
| dune | off (optional) | 2026-12-25T06:38:47Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
