# Solana Ecosystem Report

> Generated 2026-12-15T22:07:49Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-14T06:35Z delinquent stake is 35.2 standard deviations above its recent mean (2.6 vs 0.0769231)
- 2026-12-14T06:35Z data source 'solana_com' failed this run
- 2026-12-15T02:40Z slot time is 4.4 standard deviations above its recent mean (0.217 vs 0.214083)
- 2026-12-15T02:40Z data source 'solana_com' failed this run
- 2026-12-15T22:07Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,041 |
| Total TPS (incl. votes) | 2,041 |
| Peak true TPS (30 min) | 2,981 |
| Mean slot time | 0.216 s |
| Slot | 481,967,355 |
| Block height | 459,970,016 |
| Epoch | 1115 - 66.52% complete, ~8.7 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 633 |
| Delinquent | 49 (0.26% of stake) |
| Consensus stall buffer | 0.8% of the 33.3% halt threshold consumed |
| Total stake | 414,872,773 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.1% |
| Top-20 stake share | 35.8% |
| Client stake split | agave 99.0% / firedancer 0.9% / unknown 0.0% |
| Stake-weighted commission | 26.73% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH..oTN1` | 16,495,182 SOL | 3.99% | 7% |
| 2 | `he1i..uBtk` | 16,378,457 SOL | 3.96% | 0% |
| 3 | `3N7s..iD5g` | 11,161,811 SOL | 2.70% | 0% |
| 4 | `51JB..UNAm` | 10,337,340 SOL | 2.50% | 10% |
| 5 | `8Gbw..F8iD` | 9,973,181 SOL | 2.41% | 0% |
| 6 | `26pV..3dJx` | 9,154,687 SOL | 2.21% | 7% |
| 7 | `Catz..Diqb` | 8,879,307 SOL | 2.15% | 5% |
| 8 | `9QU2..29mF` | 8,071,577 SOL | 1.95% | 7% |
| 9 | `Dumi..Zk4a` | 6,919,730 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,454,112 SOL | 1.56% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $55.43 (-2.0% 24h, -7.3% 7d) |
| Price sources | cross-checked, 0.041% apart |
| Market cap | $33.01B |
| TVL | $3.91B (-2.5% 24h) |
| Stablecoin supply | $12.77B |
| DEX volume (24h) | $972.04M |
| REV (24h) | $391.0K (network fees $302.8K + Jito tips $88.2K) |
| App fees (24h) | $5.89M |
| Median fee (user txs) | – lamports |
| Circulating supply | 595,541,355 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $282.03M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $245.69M
- Ethena USDtb: $30.25M
- Mansory: $2.19M
- Exceed Finance exUSDC: $2.10M
- Byzanlink RWA Markets: $965.0K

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

- [Firedancer Mainnet Release v26.11.4](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.4) - 2026-12-14
- [Firedancer Mainnet Release v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) - 2026-12-08
- [Firedancer Mainnet Release v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) - 2026-11-25

**SIMD Activity**

- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614) - 2026-12-11
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb) - 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa) - 2026-12-04

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-15T22:07:39Z |
| validators | ok | 2026-12-15T22:07:49Z |
| supply | ok | 2026-12-15T22:07:49Z |
| defillama | ok | 2026-12-15T22:07:39Z |
| price | ok | 2026-12-15T22:07:37Z |
| news | ok | 2026-12-15T22:07:44Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-15T22:07:42Z |
| dune | off (optional) | 2026-12-15T22:07:37Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
