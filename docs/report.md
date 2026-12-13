# Solana Ecosystem Report

> Generated 2026-12-13T16:18:33Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-11T20:05Z data source 'solana_com' failed this run
- 2026-12-12T10:30Z data source 'solana_com' failed this run
- 2026-12-13T02:18Z slot time is 2.7 standard deviations above its recent mean (0.215 vs 0.213714)
- 2026-12-13T02:18Z data source 'solana_com' failed this run
- 2026-12-13T16:18Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 1,461 |
| Total TPS (incl. votes) | 1,461 |
| Peak true TPS (30 min) | 1,933 |
| Mean slot time | 0.215 s |
| Slot | 481,072,042 |
| Block height | 459,079,137 |
| Epoch | 1113 - 59.27% complete, ~10.5 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent | 44 (0.09% of stake) |
| Consensus stall buffer | 0.3% of the 33.3% halt threshold consumed |
| Total stake | 414,632,828 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.0% |
| Top-20 stake share | 35.7% |
| Client stake split | agave 99.1% / firedancer 0.9% |
| Stake-weighted commission | 26.72% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,370,083 SOL | 3.95% | 0% |
| 2 | `CcaH..oTN1` | 16,344,582 SOL | 3.95% | 7% |
| 3 | `3N7s..iD5g` | 11,392,762 SOL | 2.75% | 0% |
| 4 | `51JB..UNAm` | 10,265,394 SOL | 2.48% | 10% |
| 5 | `8Gbw..F8iD` | 9,970,399 SOL | 2.41% | 0% |
| 6 | `26pV..3dJx` | 8,975,460 SOL | 2.17% | 7% |
| 7 | `Catz..Diqb` | 8,932,297 SOL | 2.16% | 5% |
| 8 | `9QU2..29mF` | 7,971,463 SOL | 1.92% | 7% |
| 9 | `Dumi..Zk4a` | 6,910,641 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,470,768 SOL | 1.56% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $57.61 (-0.8% 24h, -5.5% 7d) |
| Price sources | cross-checked, 0.031% apart |
| Market cap | $34.24B |
| TVL | $4.01B (+0.2% 24h) |
| Stablecoin supply | $12.98B |
| DEX volume (24h) | $684.14M |
| REV (24h) | $333.2K (network fees $256.3K + Jito tips $76.9K) |
| App fees (24h) | $7.80M |
| Median fee (user txs) | – lamports |
| Circulating supply | 594,326,902 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $284.68M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $247.15M
- Ethena USDtb: $30.27M
- Mansory: $2.20M
- Exceed Finance exUSDC: $1.90M
- International Stable Currency: $1.41M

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
| network | ok | 2026-12-13T16:18:22Z |
| validators | ok | 2026-12-13T16:18:33Z |
| supply | ok | 2026-12-13T16:18:33Z |
| defillama | ok | 2026-12-13T16:18:23Z |
| price | ok | 2026-12-13T16:18:21Z |
| news | ok | 2026-12-13T16:18:26Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-13T16:18:24Z |
| dune | off (optional) | 2026-12-13T16:18:20Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
