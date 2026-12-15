# Solana Ecosystem Report

> Generated 2026-12-15T02:40:22Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🔴 **ALERT**: slot time is 4.4 standard deviations above its recent mean (0.217 vs 0.214083)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-13T16:18Z data source 'solana_com' failed this run
- 2026-12-14T06:35Z delinquent stake is 35.2 standard deviations above its recent mean (2.6 vs 0.0769231)
- 2026-12-14T06:35Z data source 'solana_com' failed this run
- 2026-12-15T02:40Z slot time is 4.4 standard deviations above its recent mean (0.217 vs 0.214083)
- 2026-12-15T02:40Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,054 |
| Total TPS (incl. votes) | 2,054 |
| Peak true TPS (30 min) | 3,226 |
| Mean slot time | 0.217 s |
| Slot | 481,644,927 |
| Block height | 459,647,731 |
| Epoch | 1114 - 91.88% complete, ~2.1 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 635 |
| Delinquent | 47 (0.25% of stake) |
| Consensus stall buffer | 0.8% of the 33.3% halt threshold consumed |
| Total stake | 414,590,813 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.0% |
| Top-20 stake share | 35.7% |
| Client stake split | agave 99.1% / firedancer 0.9% |
| Stake-weighted commission | 26.75% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 16,457,490 SOL | 3.98% | 0% |
| 2 | `CcaH..oTN1` | 16,351,297 SOL | 3.95% | 7% |
| 3 | `3N7s..iD5g` | 11,114,374 SOL | 2.69% | 0% |
| 4 | `51JB..UNAm` | 10,289,150 SOL | 2.49% | 10% |
| 5 | `8Gbw..F8iD` | 9,972,248 SOL | 2.41% | 0% |
| 6 | `26pV..3dJx` | 8,979,716 SOL | 2.17% | 7% |
| 7 | `Catz..Diqb` | 8,868,352 SOL | 2.14% | 5% |
| 8 | `9QU2..29mF` | 8,055,889 SOL | 1.95% | 7% |
| 9 | `Dumi..Zk4a` | 6,913,854 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,471,853 SOL | 1.56% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $55.45 (-4.3% 24h, -5.8% 7d) |
| Price sources | cross-checked, 0.143% apart |
| Market cap | $32.96B |
| TVL | $3.91B (-2.0% 24h) |
| Stablecoin supply | $12.82B |
| DEX volume (24h) | $811.81M |
| REV (24h) | $393.1K (network fees $302.8K + Jito tips $90.3K) |
| App fees (24h) | $5.77M |
| Median fee (user txs) | – lamports |
| Circulating supply | 594,386,999 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $284.11M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $246.48M
- Ethena USDtb: $30.25M
- Mansory: $2.17M
- Exceed Finance exUSDC: $2.10M
- International Stable Currency: $1.34M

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
| network | ok | 2026-12-15T02:40:12Z |
| validators | ok | 2026-12-15T02:40:22Z |
| supply | ok | 2026-12-15T02:40:22Z |
| defillama | ok | 2026-12-15T02:40:12Z |
| price | ok | 2026-12-15T02:40:12Z |
| news | ok | 2026-12-15T02:40:17Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-15T02:40:15Z |
| dune | off (optional) | 2026-12-15T02:40:10Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
