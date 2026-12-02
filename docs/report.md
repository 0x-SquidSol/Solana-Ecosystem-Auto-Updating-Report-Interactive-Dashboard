# Solana Ecosystem Report

> Generated 2026-12-02T13:59:04Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-11-30T11:33Z delinquent stake is 31.8 standard deviations above its recent mean (0.48 vs 0.0357143)
- 2026-11-30T11:33Z data source 'solana_com' failed this run
- 2026-12-01T00:20Z data source 'solana_com' failed this run
- 2026-12-01T16:20Z data source 'solana_com' failed this run
- 2026-12-02T13:59Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,686 |
| Total TPS (incl. votes) | 1,686 |
| Peak true TPS (30 min) | 2,285 |
| Mean slot time | 0.214 s |
| Slot | 476,593,891 |
| Block height | 454,605,400 |
| Epoch | 1103 - 22.66% complete, ~19.9 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 645 |
| Delinquent | 28 (0.06% of stake) |
| Consensus stall buffer | 0.2% of the 33.3% halt threshold consumed |
| Total stake | 424,455,995 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 24.8% |
| Top-20 stake share | 36.0% |
| Client stake split | agave 99.3% / firedancer 0.7% |
| Stake-weighted commission | 26.21% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,834,059 SOL | 3.97% | 0% |
| 2 | `CcaH..oTN1` | 16,049,455 SOL | 3.78% | 7% |
| 3 | `3N7s..iD5g` | 11,641,380 SOL | 2.74% | 0% |
| 4 | `8Gbw..F8iD` | 10,145,838 SOL | 2.39% | 0% |
| 5 | `51JB..UNAm` | 9,932,152 SOL | 2.34% | 10% |
| 6 | `Catz..Diqb` | 9,623,223 SOL | 2.27% | 5% |
| 7 | `26pV..3dJx` | 9,175,403 SOL | 2.16% | 7% |
| 8 | `9QU2..29mF` | 8,077,603 SOL | 1.90% | 7% |
| 9 | `Dumi..Zk4a` | 6,977,214 SOL | 1.64% | 0% |
| 10 | `CvSb..wycB` | 6,744,355 SOL | 1.59% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $72.40 (-1.1% 24h, +7.2% 7d) |
| Price sources | cross-checked, 0.023% apart |
| Market cap | $42.90B |
| TVL | $4.65B (+0.2% 24h) |
| Stablecoin supply | $12.53B |
| DEX volume (24h) | $1.31B |
| REV (24h) | $507.9K (network fees $402.8K + Jito tips $105.1K) |
| App fees (24h) | $7.40M |
| Median fee (user txs) | – lamports |
| Circulating supply | 592,650,490 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $589.05M across 11 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- OnRe: $295.92M
- Huma: $283.90M
- International Stable Currency: $2.41M
- Mansory: $2.30M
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
| network | ok | 2026-12-02T13:58:54Z |
| validators | ok | 2026-12-02T13:59:04Z |
| supply | ok | 2026-12-02T13:59:04Z |
| defillama | ok | 2026-12-02T13:58:55Z |
| price | ok | 2026-12-02T13:58:53Z |
| news | ok | 2026-12-02T13:58:59Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-02T13:58:57Z |
| dune | off (optional) | 2026-12-02T13:58:52Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
