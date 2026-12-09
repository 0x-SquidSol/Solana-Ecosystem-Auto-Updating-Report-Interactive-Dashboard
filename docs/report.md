# Solana Ecosystem Report

> Generated 2026-12-09T06:59:02Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: delinquent stake is 5.2 standard deviations above its recent mean (0.26 vs 0.07375)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-08T00:39Z data source 'solana_com' failed this run
- 2026-12-08T11:16Z data source 'solana_com' failed this run
- 2026-12-08T22:30Z data source 'solana_com' failed this run
- 2026-12-09T06:59Z delinquent stake is 5.2 standard deviations above its recent mean (0.26 vs 0.07375)
- 2026-12-09T06:59Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,223 |
| Total TPS (incl. votes) | 1,223 |
| Peak true TPS (30 min) | 1,690 |
| Mean slot time | 0.213 s |
| Slot | 479,303,808 |
| Block height | 457,312,142 |
| Epoch | 1109 - 49.96% complete, ~12.8 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 629 |
| Delinquent | 45 (0.26% of stake) |
| Consensus stall buffer | 0.8% of the 33.3% halt threshold consumed |
| Total stake | 412,795,475 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.1% |
| Top-20 stake share | 35.8% |
| Client stake split | agave 99.2% / firedancer 0.8% |
| Stake-weighted commission | 26.80% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,257,790 SOL | 3.95% | 0% |
| 2 | `CcaH..oTN1` | 16,202,296 SOL | 3.94% | 7% |
| 3 | `3N7s..iD5g` | 11,349,123 SOL | 2.76% | 0% |
| 4 | `51JB..UNAm` | 10,218,770 SOL | 2.48% | 10% |
| 5 | `8Gbw..F8iD` | 10,157,192 SOL | 2.47% | 0% |
| 6 | `26pV..3dJx` | 9,023,233 SOL | 2.19% | 7% |
| 7 | `Catz..Diqb` | 8,889,433 SOL | 2.16% | 5% |
| 8 | `9QU2..29mF` | 7,941,890 SOL | 1.93% | 7% |
| 9 | `Dumi..Zk4a` | 7,033,699 SOL | 1.71% | 0% |
| 10 | `DdCN..v28m` | 6,421,685 SOL | 1.56% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $59.58 (-0.6% 24h, -18.1% 7d) |
| Price sources | cross-checked, 0.230% apart |
| Market cap | $35.39B |
| TVL | $4.13B (+0.5% 24h) |
| Stablecoin supply | $13.18B |
| DEX volume (24h) | $1.21B |
| REV (24h) | $378.9K (network fees $294.4K + Jito tips $84.4K) |
| App fees (24h) | $5.74M |
| Median fee (user txs) | – lamports |
| Circulating supply | 593,866,164 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $268.74M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $260.73M
- Mansory: $2.19M
- Exceed Finance exUSDC: $1.90M
- International Stable Currency: $1.40M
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
| network | ok | 2026-12-09T06:58:53Z |
| validators | ok | 2026-12-09T06:59:01Z |
| supply | ok | 2026-12-09T06:59:02Z |
| defillama | ok | 2026-12-09T06:58:53Z |
| price | ok | 2026-12-09T06:58:51Z |
| news | ok | 2026-12-09T06:58:56Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-09T06:58:55Z |
| dune | off (optional) | 2026-12-09T06:58:51Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
