# Solana Ecosystem Report

> Generated 2026-12-03T16:18:47Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: TVL is 4.7 standard deviations below its recent mean (4.37B vs 4.60B)
- 🟡 **WARNING**: SOL price is 2.9 standard deviations below its recent mean (68.79 vs 71.4606)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-01T16:20Z data source 'solana_com' failed this run
- 2026-12-02T13:59Z data source 'solana_com' failed this run
- 2026-12-03T16:18Z TVL is 4.7 standard deviations below its recent mean (4.37B vs 4.60B)
- 2026-12-03T16:18Z SOL price is 2.9 standard deviations below its recent mean (68.79 vs 71.4606)
- 2026-12-03T16:18Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,339 |
| Total TPS (incl. votes) | 2,339 |
| Peak true TPS (30 min) | 2,884 |
| Mean slot time | 0.215 s |
| Slot | 477,035,242 |
| Block height | 455,046,177 |
| Epoch | 1104 - 24.82% complete, ~19.4 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent | 33 (0.12% of stake) |
| Consensus stall buffer | 0.4% of the 33.3% halt threshold consumed |
| Total stake | 422,585,461 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.0% |
| Top-20 stake share | 36.2% |
| Client stake split | agave 99.2% / firedancer 0.7% / unknown 0.1% |
| Stake-weighted commission | 26.28% |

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
| SOL price | $68.79 (-4.7% 24h, -4.4% 7d) |
| Price sources | cross-checked, 0.107% apart |
| Market cap | $40.79B |
| TVL | $4.37B (-6.0% 24h) |
| Stablecoin supply | $11.95B |
| DEX volume (24h) | $1.16B |
| REV (24h) | $478.8K (network fees $363.6K + Jito tips $115.2K) |
| App fees (24h) | $7.21M |
| Median fee (user txs) | – lamports |
| Circulating supply | 592,946,123 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $585.46M across 11 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- OnRe: $292.55M
- Huma: $283.85M
- International Stable Currency: $2.44M
- Mansory: $2.21M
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

- [rewards: Use live block commission collector (#700)](https://github.com/solana-foundation/solana-improvement-documents/commit/84d9b495da43121f6b140e7663e90006f0f15abb) - 2026-12-01
- [VoteStateV5: updates to break dependency on SIMD-0674 (#740)](https://github.com/solana-foundation/solana-improvement-documents/commit/9aff56d713f8599714ac091b660cd7c818872105) - 2026-12-01
- [SIMD-0741: Remove Transaction V0 (#741)](https://github.com/solana-foundation/solana-improvement-documents/commit/7ce5ed14a177a1473cb64e897404b98fd4081c4b) - 2026-12-01

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-03T16:18:37Z |
| validators | ok | 2026-12-03T16:18:46Z |
| supply | ok | 2026-12-03T16:18:47Z |
| defillama | ok | 2026-12-03T16:18:37Z |
| price | ok | 2026-12-03T16:18:35Z |
| news | ok | 2026-12-03T16:18:41Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-03T16:18:39Z |
| dune | off (optional) | 2026-12-03T16:18:35Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
