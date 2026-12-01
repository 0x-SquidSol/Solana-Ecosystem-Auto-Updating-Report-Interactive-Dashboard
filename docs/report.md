# Solana Ecosystem Report

> Generated 2026-12-01T00:20:43Z - heliostat 0.1.0 - 6/8 sources ok - refreshes every 15 min

## Anomalies

- 🟡 **WARNING**: data source 'solana_com' failed this run

**Recently seen**

- 2026-11-29T20:45Z data source 'solana_com' failed this run
- 2026-11-30T02:13Z data source 'solana_com' failed this run
- 2026-11-30T11:33Z delinquent stake is 31.8 standard deviations above its recent mean (0.48 vs 0.0357143)
- 2026-11-30T11:33Z data source 'solana_com' failed this run
- 2026-12-01T00:20Z data source 'solana_com' failed this run

## Network

| Metric | Value |
|---|---|
| Health | healthy |
| True TPS (non-vote) | 2,032 |
| Total TPS (incl. votes) | 2,032 |
| Peak true TPS (30 min) | 2,609 |
| Mean slot time | 0.214 s |
| Slot | 475,961,517 |
| Block height | 453,973,545 |
| Epoch | 1101 - 76.28% complete, ~6.1 h remaining |

## Validators

| Metric | Value |
|---|---|
| Active validators | 649 |
| Delinquent | 24 (0.13% of stake) |
| Consensus stall buffer | 0.4% of the 33.3% halt threshold consumed |
| Total stake | 424,590,317 SOL |
| Nakamoto coefficient | 17 |
| Top-10 stake share | 25.1% |
| Top-20 stake share | 36.2% |
| Client stake split | agave 98.8% / firedancer 0.7% / unknown 0.5% |
| Stake-weighted commission | 26.19% |

**Top validators by stake**

| # | Vote account | Stake | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i..uBtk` | 17,113,555 SOL | 4.04% | 0% |
| 2 | `CcaH..oTN1` | 15,968,005 SOL | 3.77% | 7% |
| 3 | `3N7s..iD5g` | 12,444,055 SOL | 2.93% | 0% |
| 4 | `8Gbw..F8iD` | 10,242,632 SOL | 2.42% | 0% |
| 5 | `51JB..UNAm` | 9,942,748 SOL | 2.34% | 10% |
| 6 | `Catz..Diqb` | 9,665,748 SOL | 2.28% | 5% |
| 7 | `26pV..3dJx` | 9,227,821 SOL | 2.18% | 7% |
| 8 | `9QU2..29mF` | 8,053,542 SOL | 1.90% | 7% |
| 9 | `Dumi..Zk4a` | 6,974,931 SOL | 1.64% | 0% |
| 10 | `CvSb..wycB` | 6,742,340 SOL | 1.59% | 5% |

## Economy

| Metric | Value |
|---|---|
| SOL price | $72.23 (+1.2% 24h, +0.9% 7d) |
| Price sources | cross-checked, 0.087% apart |
| Market cap | $42.81B |
| TVL | $4.58B (+0.7% 24h) |
| Stablecoin supply | $12.58B |
| DEX volume (24h) | $955.00M |
| REV (24h) | $401.8K (network fees $304.8K + Jito tips $97.0K) |
| App fees (24h) | $5.81M |
| Median fee (user txs) | – lamports |
| Circulating supply | 592,540,312 SOL |

## Ecosystem Growth

| Metric | Value |
|---|---|
| Tokenized assets (RWA) on Solana | $535.56M across 11 protocols |
| Daily active addresses | available via optional DUNE_API_KEY |

**Largest tokenized-asset protocols**

- OnRe: $292.52M
- Huma: $233.79M
- International Stable Currency: $2.44M
- Mansory: $2.29M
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

- [SIMD-0743: Increase TxV1 Account Lock Limit to 128 (#743)](https://github.com/solana-foundation/solana-improvement-documents/commit/22864419d5cd57ba9bea0a004cc0aeda91cec489) - 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes (#742)](https://github.com/solana-foundation/solana-improvement-documents/commit/40a236e2d6027d4ed2d9eadb44db47303671b708) - 2026-11-30
- [SIMD-0579: Keccak-p1600 syscall (#579)](https://github.com/solana-foundation/solana-improvement-documents/commit/7a56bc9241056930caa2312bf0c8790a6799bccf) - 2026-11-27

## Data Sources

| Source | Status | Fetched |
|---|---|---|
| network | ok | 2026-12-01T00:20:33Z |
| validators | ok | 2026-12-01T00:20:42Z |
| supply | ok | 2026-12-01T00:20:43Z |
| defillama | ok | 2026-12-01T00:20:34Z |
| price | ok | 2026-12-01T00:20:31Z |
| news | ok | 2026-12-01T00:20:36Z |
| solana_com | failed: HTTP 429 (https://solana.com/data) | 2026-12-01T00:20:35Z |
| dune | off (optional) | 2026-12-01T00:20:31Z |

_On-chain data served by `https://api.mainnet-beta.solana.com`._
