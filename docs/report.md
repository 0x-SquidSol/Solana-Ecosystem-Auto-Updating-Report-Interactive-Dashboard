# Solana Ecosystem Report

> Generated 2026-12-16T19:43:14Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-15T02:40Z slot time is 4.4 standard deviations above its recent mean (0.217 vs 0.214083)
- 2026-12-15T02:40Z data source 'solana_com' failed this run
- 2026-12-15T22:07Z data source 'solana_com' failed this run
- 2026-12-16T09:49Z data source 'solana_com' failed this run
- 2026-12-16T19:43Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,155 |
| Total TPS (incl. votes) | 2,155 |
| Peak true TPS (30 min) | 2,814 |
| Mean slot time | 0.218 s |
| Slot | 482,324,625 |
| Block height | 460,327,017 |
| Epoch | 1116 - 49.22% complete, ~13.3 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent | 46 (0.03% of stake) |
| Consensus stall buffer | 0.1% of the 33.3% halt threshold consumed |
| Total stake | 415,897,404 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.0% |
| Top-20 stake share | 35.6% |
| Client stake split | agave 99.5% / firedancer 0.4% / unknown 0.0% |
| Stake-weighted commission | 26.66% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH..oTN1` | 16,501,859 SOL | 3.97% | 7% |
| 2 | `he1i..uBtk` | 16,384,367 SOL | 3.94% | 0% |
| 3 | `3N7s..iD5g` | 11,056,443 SOL | 2.66% | 0% |
| 4 | `51JB..UNAm` | 10,352,948 SOL | 2.49% | 10% |
| 5 | `8Gbw..F8iD` | 9,978,660 SOL | 2.40% | 0% |
| 6 | `26pV..3dJx` | 9,145,846 SOL | 2.20% | 7% |
| 7 | `Catz..Diqb` | 8,903,590 SOL | 2.14% | 5% |
| 8 | `9QU2..29mF` | 8,059,707 SOL | 1.94% | 7% |
| 9 | `Dumi..Zk4a` | 6,920,373 SOL | 1.66% | 0% |
| 10 | `DdCN..v28m` | 6,470,953 SOL | 1.56% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $53.62 (-4.8% 24h, -12.9% 7d) |
| Price sources | cross-checked, 0.055% apart |
| Market cap | $31.94B |
| TVL | $3.76B (-3.6% 24h) |
| Stablecoin supply | $12.68B |
| DEX volume (24h) | $1.07B |
| REV (24h) | $388.0K (network fees $296.7K + Jito tips $91.3K) |
| App fees (24h) | $5.86M |
| Median fee (user txs) | – lamports |
| Circulating supply | 595,596,288 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $275.47M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $239.09M
- Ethena USDtb: $30.25M
- Exceed Finance exUSDC: $2.20M
- Mansory: $2.14M
- Byzanlink RWA Markets: $964.7K

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) - 2026-12-16
- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) - 2026-12-11
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) - 2026-12-08

**Firedancer Releases**

- [Firedancer Testnet Release v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) - 2026-12-16
- [Firedancer Mainnet Release v26.11.4](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.4) - 2026-12-14
- [Firedancer Mainnet Release v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) - 2026-12-08

**SIMD Activity**

- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614) - 2026-12-11
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb) - 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa) - 2026-12-04

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-16T19:43:11Z |
| validators | ok | 2026-12-16T19:43:13Z |
| supply | ok | 2026-12-16T19:43:14Z |
| defillama | ok | 2026-12-16T19:43:02Z |
| price | ok | 2026-12-16T19:43:01Z |
| news | ok | 2026-12-16T19:43:05Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-16T19:43:04Z |
| dune | off (optional) | 2026-12-16T19:43:00Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
