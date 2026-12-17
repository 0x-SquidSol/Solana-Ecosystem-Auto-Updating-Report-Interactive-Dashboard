# Solana Ecosystem Report

> Generated 2026-12-17T19:09:35Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: true TPS is 3.2 standard deviations above its recent mean (2,767 vs 1,662)
- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-17T01:04Z data source 'solana_com' failed this run
- 2026-12-17T07:11Z data source 'solana_com' failed this run
- 2026-12-17T14:18Z data source 'solana_com' failed this run
- 2026-12-17T19:09Z true TPS is 3.2 standard deviations above its recent mean (2,767 vs 1,662)
- 2026-12-17T19:09Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,767 |
| Total TPS (incl. votes) | 2,767 |
| Peak true TPS (30 min) | 4,147 |
| Mean slot time | 0.215 s |
| Slot | 482,717,562 |
| Block height | 460,719,404 |
| Epoch | 1117 - 40.18% complete, ~15.4 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent | 45 (0.01% of stake) |
| Consensus stall buffer | 0.0% of the 33.3% halt threshold consumed |
| Total stake | 413,133,586 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.1% |
| Top-20 stake share | 35.8% |
| Client stake split | agave 99.6% / firedancer 0.4% |
| Stake-weighted commission | 26.76% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH..oTN1` | 16,516,919 SOL | 4.00% | 7% |
| 2 | `he1i..uBtk` | 16,375,158 SOL | 3.96% | 0% |
| 3 | `3N7s..iD5g` | 11,059,286 SOL | 2.68% | 0% |
| 4 | `51JB..UNAm` | 10,366,289 SOL | 2.51% | 10% |
| 5 | `8Gbw..F8iD` | 9,980,527 SOL | 2.42% | 0% |
| 6 | `26pV..3dJx` | 9,151,826 SOL | 2.22% | 7% |
| 7 | `Catz..Diqb` | 8,907,483 SOL | 2.16% | 5% |
| 8 | `9QU2..29mF` | 8,073,209 SOL | 1.95% | 7% |
| 9 | `Dumi..Zk4a` | 6,932,691 SOL | 1.68% | 0% |
| 10 | `DdCN..v28m` | 6,498,498 SOL | 1.57% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $57.87 (+7.3% 24h, -2.2% 7d) |
| Price sources | cross-checked, 0.048% apart |
| Market cap | $34.47B |
| TVL | $3.99B (+3.4% 24h) |
| Stablecoin supply | $12.73B |
| DEX volume (24h) | $1.14B |
| REV (24h) | $379.3K (network fees $301.3K + Jito tips $77.9K) |
| App fees (24h) | $6.02M |
| Median fee (user txs) | – lamports |
| Circulating supply | 595,652,422 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $283.41M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $246.93M
- Ethena USDtb: $30.27M
- Mansory: $2.23M
- Exceed Finance exUSDC: $2.20M
- Byzanlink RWA Markets: $964.8K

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

- [SIMD-0759: Typed Transaction Signers (#759)](https://github.com/solana-foundation/solana-improvement-documents/commit/74c50984158b8fd7271cd4af95e274aa9b0e96e7) - 2026-12-17
- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614) - 2026-12-11
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb) - 2026-12-11

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-17T19:09:24Z |
| validators | ok | 2026-12-17T19:09:34Z |
| supply | ok | 2026-12-17T19:09:35Z |
| defillama | ok | 2026-12-17T19:09:24Z |
| price | ok | 2026-12-17T19:09:22Z |
| news | ok | 2026-12-17T19:09:28Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-17T19:09:26Z |
| dune | off (optional) | 2026-12-17T19:09:22Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
