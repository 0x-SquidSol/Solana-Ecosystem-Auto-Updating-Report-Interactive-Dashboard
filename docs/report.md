# Solana Ecosystem Report

> Generated 2026-12-14T06:35:05Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: delinquent stake is 35.2 standard deviations above its recent mean (2.6 vs 0.0769231)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-13T02:18Z slot time is 2.7 standard deviations above its recent mean (0.215 vs 0.213714)
- 2026-12-13T02:18Z data source 'solana_com' failed this run
- 2026-12-13T16:18Z data source 'solana_com' failed this run
- 2026-12-14T06:35Z delinquent stake is 35.2 standard deviations above its recent mean (2.6 vs 0.0769231)
- 2026-12-14T06:35Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,686 |
| Total TPS (incl. votes) | 1,686 |
| Peak true TPS (30 min) | 2,402 |
| Mean slot time | 0.215 s |
| Slot | 481,311,378 |
| Block height | 459,318,185 |
| Epoch | 1114 - 14.67% complete, ~22.0 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent | 46 (2.60% of stake) |
| Consensus stall buffer | 7.8% of the 33.3% halt threshold consumed |
| Total stake | 414,590,813 SOL |
| Nakamoto coefficient | 19 |
| Top-10 stake share | 24.6% |
| Top-20 stake share | 35.0% |
| Client stake split | agave 99.0% / firedancer 1.0% |
| Stake-weighted commission | 27.15% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,457,490 SOL | 4.08% | 0% |
| 2 | `CcaH..oTN1` | 16,351,297 SOL | 4.05% | 7% |
| 3 | `3N7s..iD5g` | 11,114,374 SOL | 2.75% | 0% |
| 4 | `8Gbw..F8iD` | 9,972,248 SOL | 2.47% | 0% |
| 5 | `26pV..3dJx` | 8,979,716 SOL | 2.22% | 7% |
| 6 | `Catz..Diqb` | 8,868,352 SOL | 2.20% | 5% |
| 7 | `9QU2..29mF` | 8,055,889 SOL | 1.99% | 7% |
| 8 | `Dumi..Zk4a` | 6,913,854 SOL | 1.71% | 0% |
| 9 | `DdCN..v28m` | 6,471,853 SOL | 1.60% | 5% |
| 10 | `GHVi..KF5n` | 6,156,089 SOL | 1.52% | 10% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $58.14 (+0.0% 24h, -6.2% 7d) |
| Price sources | cross-checked, 0.060% apart |
| Market cap | $34.56B |
| TVL | $4.01B (+0.2% 24h) |
| Stablecoin supply | $13.00B |
| DEX volume (24h) | $675.93M |
| REV (24h) | $320.5K (network fees $248.3K + Jito tips $72.2K) |
| App fees (24h) | $5.14M |
| Median fee (user txs) | – lamports |
| Circulating supply | 594,382,087 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $284.67M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $247.08M
- Ethena USDtb: $30.26M
- Mansory: $2.21M
- Exceed Finance exUSDC: $1.90M
- International Stable Currency: $1.47M

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) - 2026-12-11
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) - 2026-12-08
- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) - 2026-11-30

**Firedancer Releases**

- [Firedancer Mainnet Release v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) - 2026-12-08
- [Firedancer Mainnet Release v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) - 2026-11-25
- [Firedancer Testnet Release v26.11.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.0) - 2026-11-11

**SIMD Activity**

- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614) - 2026-12-11
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb) - 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa) - 2026-12-04

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-14T06:34:53Z |
| validators | ok | 2026-12-14T06:35:04Z |
| supply | ok | 2026-12-14T06:35:05Z |
| defillama | ok | 2026-12-14T06:34:57Z |
| price | ok | 2026-12-14T06:34:52Z |
| news | ok | 2026-12-14T06:34:58Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-14T06:34:56Z |
| dune | off (optional) | 2026-12-14T06:34:51Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
