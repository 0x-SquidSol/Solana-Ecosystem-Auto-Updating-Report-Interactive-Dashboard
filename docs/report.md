# Solana Ecosystem Report

> Generated 2026-12-05T16:34:47Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: TVL is 3.1 standard deviations below its recent mean (3.87B vs 4.48B)
- 🟡 **WARNING**: SOL price is 3.0 standard deviations below its recent mean (54.12 vs 68.8947)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-05T07:35Z SOL price is 2.8 standard deviations below its recent mean (57.89 vs 69.5825)
- 2026-12-05T07:35Z data source 'solana_com' failed this run
- 2026-12-05T16:34Z TVL is 3.1 standard deviations below its recent mean (3.87B vs 4.48B)
- 2026-12-05T16:34Z SOL price is 3.0 standard deviations below its recent mean (54.12 vs 68.8947)
- 2026-12-05T16:34Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,214 |
| Total TPS (incl. votes) | 2,214 |
| Peak true TPS (30 min) | 3,032 |
| Mean slot time | 0.213 s |
| Slot | 477,846,157 |
| Block height | 455,856,242 |
| Epoch | 1106 - 12.54% complete, ~22.4 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent | 36 (0.06% of stake) |
| Consensus stall buffer | 0.2% of the 33.3% halt threshold consumed |
| Total stake | 416,118,878 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 24.8% |
| Top-20 stake share | 36.0% |
| Client stake split | agave 98.7% / firedancer 1.3% |
| Stake-weighted commission | 26.58% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,348,281 SOL | 3.93% | 0% |
| 2 | `CcaH..oTN1` | 16,113,945 SOL | 3.87% | 7% |
| 3 | `3N7s..iD5g` | 11,313,499 SOL | 2.72% | 0% |
| 4 | `8Gbw..F8iD` | 10,150,719 SOL | 2.44% | 0% |
| 5 | `51JB..UNAm` | 10,001,630 SOL | 2.40% | 10% |
| 6 | `26pV..3dJx` | 9,016,646 SOL | 2.17% | 7% |
| 7 | `Catz..Diqb` | 8,863,798 SOL | 2.13% | 5% |
| 8 | `9QU2..29mF` | 7,924,552 SOL | 1.91% | 7% |
| 9 | `Dumi..Zk4a` | 6,929,095 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,367,830 SOL | 1.53% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $54.12 (-15.6% 24h, -23.2% 7d) |
| Price sources | cross-checked, 0.070% apart |
| Market cap | $32.10B |
| TVL | $3.87B (-13.0% 24h) |
| Stablecoin supply | $12.03B |
| DEX volume (24h) | $2.37B |
| REV (24h) | $614.7K (network fees $387.2K + Jito tips $227.4K) |
| App fees (24h) | $8.63M |
| Median fee (user txs) | – lamports |
| Circulating supply | 593,057,233 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $246.89M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $237.99M
- International Stable Currency: $2.41M
- Mansory: $2.05M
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
| network | ok | 2026-12-05T16:34:38Z |
| validators | ok | 2026-12-05T16:34:46Z |
| supply | ok | 2026-12-05T16:34:47Z |
| defillama | ok | 2026-12-05T16:34:38Z |
| price | ok | 2026-12-05T16:34:36Z |
| news | ok | 2026-12-05T16:34:42Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-05T16:34:40Z |
| dune | off (optional) | 2026-12-05T16:34:35Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
