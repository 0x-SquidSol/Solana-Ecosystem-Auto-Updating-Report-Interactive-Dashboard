# Solana Ecosystem Report

> Generated 2026-12-30T03:08:19Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-12-29T09:59Z data source 'solana_com' failed this run
- 2026-12-29T17:44Z true TPS is 4.5 standard deviations above its recent mean (3,201 vs 1,803)
- 2026-12-29T17:44Z data source 'solana_com' failed this run
- 2026-12-29T22:51Z data source 'solana_com' failed this run
- 2026-12-30T03:08Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,576 |
| Total TPS (incl. votes) | 2,576 |
| Peak true TPS (30 min) | 3,053 |
| Mean slot time | 0.216 s |
| Slot | 487,638,682 |
| Block height | 465,637,629 |
| Epoch | 1128 - 79.33% complete, ~5.4 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent | 57 (0.03% of stake) |
| Consensus stall buffer | 0.1% of the 33.3% halt threshold consumed |
| Total stake | 416,325,776 SOL |
| Nakamoto coefficient | 18 |
| Top-10 stake share | 25.3% |
| Top-20 stake share | 36.2% |
| Client stake split | agave 99.1% / firedancer 0.9% / unknown 0.0% |
| Stake-weighted commission | 26.62% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH..oTN1` | 17,226,893 SOL | 4.14% | 7% |
| 2 | `he1i..uBtk` | 16,290,300 SOL | 3.91% | 0% |
| 3 | `3N7s..iD5g` | 11,608,982 SOL | 2.79% | 0% |
| 4 | `51JB..UNAm` | 10,514,677 SOL | 2.53% | 10% |
| 5 | `8Gbw..F8iD` | 9,888,437 SOL | 2.38% | 0% |
| 6 | `26pV..3dJx` | 9,174,047 SOL | 2.20% | 7% |
| 7 | `Catz..Diqb` | 9,050,842 SOL | 2.17% | 5% |
| 8 | `9QU2..29mF` | 8,165,233 SOL | 1.96% | 7% |
| 9 | `Dumi..Zk4a` | 6,955,106 SOL | 1.67% | 0% |
| 10 | `DdCN..v28m` | 6,605,505 SOL | 1.59% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $59.43 (-1.0% 24h, +0.9% 7d) |
| Price sources | cross-checked, 0.008% apart |
| Market cap | $35.47B |
| TVL | $4.08B (+0.5% 24h) |
| Stablecoin supply | $12.53B |
| DEX volume (24h) | $1.12B |
| REV (24h) | $405.2K (network fees $325.0K + Jito tips $80.3K) |
| App fees (24h) | $6.22M |
| Median fee (user txs) | – lamports |
| Circulating supply | 596,800,850 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $323.62M across 10 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- Huma: $286.61M
- Ethena USDtb: $30.29M
- Exceed Finance exUSDC: $2.94M
- Mansory: $2.23M
- Byzanlink RWA Markets: $964.7K

## News & Upgrades


**Solana Status**

- [mb-020624](https://status.solana.com/incidents/n5kcgs8dl9pj) - 2024-02-06
- [Cluster Instability](https://status.solana.com/incidents/ymr0gyj9xqyz) - 2023-02-26
- [Public Endpoints and Explorer offline](https://status.solana.com/incidents/mf9plxrkjhnk) - 2023-01-08

**Agave Releases**

- [Release v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) - 2026-12-23
- [Release v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) - 2026-12-23
- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) - 2026-12-23

**Firedancer Releases**

- [Firedancer Mainnet Release v26.12.2](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.2) - 2026-12-29
- [Firedancer Testnet Release v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) - 2026-12-22
- [Firedancer Mainnet Release v26.11.5](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.5) - 2026-12-22

**SIMD Activity**

- [Clarify v5 commission selection in SIMD-0676 (#790)](https://github.com/solana-foundation/solana-improvement-documents/commit/eeeeb966deb9169b19a81cb03368b981b8d1cb31) - 2026-12-23
- [SIMD 0772: Post Quantum Consensus Safety (#772)](https://github.com/solana-foundation/solana-improvement-documents/commit/22a89cbdb526db9f08ec05e5cc3f813ade5e5568) - 2026-12-23
- [SIMD-0674: Validator Location Registration (#674)](https://github.com/solana-foundation/solana-improvement-documents/commit/2a456ae23ad34c6e5855b9548a8646a3af6ea822) - 2026-12-23

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-30T03:08:08Z |
| validators | ok | 2026-12-30T03:08:18Z |
| supply | ok | 2026-12-30T03:08:19Z |
| defillama | ok | 2026-12-30T03:08:08Z |
| price | ok | 2026-12-30T03:08:06Z |
| news | ok | 2026-12-30T03:08:12Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-30T03:08:10Z |
| dune | off (optional) | 2026-12-30T03:08:06Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
