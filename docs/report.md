# Solana Ecosystem Report

Generated 2026-12-12 02:57:33 UTC by SolVitals.

## Alerts

- [CRITICAL] **rwa_total_usd** — rwa_total_usd is 3.8 sigma below its 288-point mean
- [WARNING] **delinquent_pct** — delinquent_pct is 6.61 (elevated above 5.0)
- [WARNING] **price_usd** — price_usd is 2.1 sigma below its 288-point mean
- [WARNING] **tvl_usd** — tvl_usd is 2.1 sigma below its 288-point mean

## Network Performance

| Metric | Value |
| --- | --- |
| Non-vote TPS | 1,169.41 |
| Total TPS (incl. votes) | 1,169.41 |
| Vote share of transactions | 0.00% |
| Average slot time | 0.2138 s |
| Current slot | 480,445,340 |
| Block height | 458,452,770 |

_Non-vote TPS is the figure that reflects user activity; consensus votes are transactions on Solana and inflate the raw count._

## Epoch

Epoch **1112** — 14.2% complete (`###.................`), ~22.1 hours remaining.

Slot 61,340 of 432,000. Lifetime transaction count: 570,826,371,958.

## Transaction costs and slot timing

| Metric | Value |
| --- | --- |
| Median priority fee | 0 micro-lamports/CU |
| 75th percentile | 0 |
| 95th percentile | 0 |
| Slots needing no priority fee | 100.0% |
| Median total fee (200k CU, 1 sig) | 5e-06 SOL |
| Measured slot time (`getBlockTime`) | 0.2146 s |
| Deviation from 0.4s target | -46.35% |

_Priority fees are per compute unit in micro-lamports. Median total assumes a 200k CU transaction with one signature._

### Watched account

`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (SPL Token program) — balance 0.2712 SOL, 10 recent signatures, 0 with errors.

## Validators

| Metric | Value |
| --- | --- |
| Active validators | 636 |
| Delinquent validators | 45 (6.61%) |
| Stake held by delinquents | 836,694 SOL (0.202%) |
| Total active stake | 413,859,157 SOL |
| Nakamoto coefficient | 18 |
| Median commission | 5% |
| Zero-commission validators | 206 |

_The Nakamoto coefficient is the number of validators that would need to collude to control 33% of stake and halt consensus. Higher is more decentralised._

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,346,658 | 3.95% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,329,427 | 3.946% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,401,710 | 2.755% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,238,975 | 2.474% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,968,109 | 2.409% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,988,782 | 2.172% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,928,114 | 2.157% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,985,455 | 1.93% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,910,242 | 1.67% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,461,344 | 1.561% | 5% |

## Economics

| Metric | Value |
| --- | --- |
| SOL price | $57.48 (down 0.78%) |
| Market cap | $34.15B |
| DeFi TVL | $4.03B |
| TVL rank across chains | 2 |
| DEX volume (24h) | $1.10B (down 0.53%) |
| Stablecoin supply | $12.94B |

### Real Economic Value (REV)

| Component | 24h |
| --- | --- |
| **REV (total)** | **$434.11K** |
| Network fees | $314.11K |
| MEV tips (out-of-protocol) | $120.00K (27.64% of REV) |
| Annualised REV run-rate | $158.45M |

_REV is what the **network** captures. It is a different and much smaller figure than fees earned by applications built on Solana, which follow separately -- conflating the two overstates REV by more than 10x._

| MEV source | Tips (24h) |
| --- | --- |
| Jito MEV Tips | $111.11K |
| Harmonic | $6.89K |
| bloXroute | $1.99K |

### Application fees (distinct from REV)

Fees earned by the 418 applications built on Solana -- DEXes, launchpads, wallets and bots. Economically interesting, but not network revenue.

| Window | Application fees |
| --- | --- |
| 24 hours | $5.71M (down 0.13%) |
| 7 days | $40.56M |
| 30 days | $220.65M |

| Top fee-earning app | Fees (24h) |
| --- | --- |
| PumpSwap | $1.16M |
| pump.fun | $1.10M |
| Solana | $314.11K |
| Axiom | $310.99K |
| Raydium AMM | $177.72K |

## Tokenized assets

| Metric | Value |
| --- | --- |
| Total tokenized RWA | $251.82M |
| Tokenized equities | $0 (0.0% of RWA) |
| RWA protocols on Solana | 9 |

### Largest tokenized-asset protocols

| Protocol | Value | Category |
| --- | --- | --- |
| Huma | $244.56M | RWA |
| Mansory | $2.20M | RWA |
| Exceed Finance exUSDC | $1.90M | RWA |
| International Stable Currency | $1.41M | RWA |
| Byzanlink RWA Markets | $961.78K | RWA |
| Solayer USD | $634.88K | RWA |
| Credible Finance | $141.42K | RWA |
| TruCore | $11.19K | RWA |
| Credix | $1 | RWA |

### Top DEXes by 24h volume

| DEX | Volume (24h) |
| --- | --- |
| Orca DEX | $164.85M |
| PumpSwap | $164.46M |
| Raydium AMM | $142.20M |
| Meteora DLMM | $135.73M |
| BisonFi | $117.01M |

## Supply

Circulating 594,235,848 SOL of 639,134,206 total (92.98%).

## Ecosystem growth (solana.com/data)

| Metric | Value | As of | Provider |
| --- | --- | --- | --- |
| Active Addresses | 595,926 | 2026-10-27 | Dune |
| Fee Payers | 2,808,485 | 2026-10-27 | Dune |
| Transaction Count (Total) | 153,892,595 | 2026-10-27 | Dune |
| Non Vote Transaction Count (Success) | 98,521,442 | 2026-10-27 | Dune |
| Non Vote Transaction Count (Failed) | 55,371,153 | 2026-10-27 | Dune |
| DEX Volume | $1.26B | 2026-10-27 | Dune |
| DEX Traders | 664,932 | 2026-10-27 | Dune |
| Transfer Volume | $16.02B | 2026-10-26 | Dune |
| Total Stake | 437,449,844 | 2026-10-27 | Solscan |
| Validator Count | 661 | 2026-10-28 | Stakewiz |
| Top 3 ASN Share | 45.36 | 2026-10-28 | Stakewiz |

_Daily active addresses are deduplicated across the full day by the provider — distinct from the live block sample below, which measures current activity._

### Where providers disagree

The same metric is published by multiple providers with different methodologies. Divergences above threshold on the same day:

| Metric | Date | Spread | Provider readings |
| --- | --- | --- | --- |
| Active Addresses | 2026-10-27 | 96.4% | Dune: 595,926, Goldsky: 752,104, Top Ledger: 382,914 |
| Fee Payers | 2026-10-27 | 16.4% | Dune: 2,808,485, Top Ledger: 2,412,498 |

## Announcements from key accounts

- **@solana** — 🏆 $100K+ in prizes. Long Tail, a @solana hackathon by @coingecko_api & @superteam is open. Two weeks to build, 1 to 15 Dec: • $25K USDC + $84K in API prizes • 4 tracks: Consumer Apps, AI Agents, Trading, & Analytics • Free API access for b… [(link)](https://x.com/solana/status/2129125593220370927)
- **@solana** — https://t.co/o0fbQ7r8JG [(link)](https://x.com/solana/status/2129096571719680467)
- **@solana** — How Solana is going post-quantum https://t.co/vNh0lR85Za [(link)](https://x.com/solana/status/2129096568611672422)
- **@solanalabs** — We’re joining the Long Tail Hackathon with @coingecko_api and @SuperteamEarn 📱 A dedicated Seeker track with $16K+ in prizes across 5 winners, challenging builders to create mobile apps for the Solana dApp Store. Submissions close December… [(link)](https://x.com/solanalabs/status/2128899749663170836)
- **@solanalabs** — Solana Mobile (@solanamobile) joins the Long Tail hackathon 📱 New track, +$16,442 in prizes across 5 winners: ✅ $6,250 USDC ✅ 8 Seeker phones ✅ $6,192 in Coingecko API plans The hackathon prize pool is now $125K+ across 5 tracks. Submissio… [(link)](https://x.com/solanalabs/status/2128897347157676291)
- **@solana** — NEW: Solana protocol developers will bring post-quantum asset security to Solana mainnet by March 31, 2027. Simply put: Assets on Solana are safe today against known attacks, and will be secured with post-quantum cryptography by the end of… [(link)](https://x.com/solana/status/2128392754850054634)
- **@solanalabs** — Introducing @leapxyz, a Solana Labs Company. Built by the team behind Dialect and integrated with the best of the Solana ecosystem. Available now in early access 👇 [(link)](https://x.com/solanalabs/status/2118389929894084864)
- **@solanalabs** — Introducing Leap, the mobile trading app designed for high performance. A Solana Labs Company. Early access starts today. 🧵👇 https://t.co/5zaBE5nyOk [(link)](https://x.com/solanalabs/status/2118387847853908115)

_Announcements only; replies and retweets filtered. The endpoint rate-limits intermittently, so a failed account degrades this section alone and the cached copy is reused._

## Upcoming upgrades and protocol changes

| Metric | Value |
| --- | --- |
| Improvement proposals tracked | 151 |
| With an assigned feature gate | 35 |
| Gates live on mainnet | 23 |
| Gates awaiting mainnet | 12 |

### Proposals by status

| Status | Count |
| --- | --- |
| Activated | 79 |
| Review | 36 |
| Idea | 13 |
| Draft | 10 |
| Withdrawn | 6 |
| Accepted | 3 |
| Living | 2 |
| Implemented | 1 |
| Stagnant | 1 |

**Cluster versions:** mainnet `4.5.0-rc.1` · testnet `4.5.0` · devnet `4.5.0`

_Clusters are running different versions, which is itself a rollout-in-progress signal._

### Named proposals

| SIMD | Title | Status | Feature gate |
| --- | --- | --- | --- |
| SIMD-0326 | Alpenglow | Review | no gate assigned yet |
| SIMD-0337 | Markers for Alpenglow Fast Leader Handover | Review | no gate assigned yet |
| SIMD-0357 | Alpenglow Validator Admission Ticket | Activated | no gate assigned yet |
| SIMD-0384 | Alpenglow migration | Review | mainnet: pending, testnet: not created, devnet: not created |
| SIMD-0525 | Reduce Slot Times | Activated | no gate assigned yet |

_A proposal with no feature gate has not reached the point of being switchable on any cluster. Alpenglow is at that stage today._

### Gated features not yet live on mainnet

| SIMD | Feature | Mainnet | Testnet | Devnet |
| --- | --- | --- | --- | --- |
| SIMD-0163 | `None` | not created | not created | not created |
| SIMD-0178 | `None` | not created | not created | not created |
| SIMD-0189 | `None` | not created | not created | not created |
| SIMD-0219 | `None` | pending | not created | not created |
| SIMD-0268 | `None` | pending | not created | not created |
| SIMD-0290 | `None` | not created | not created | not created |
| SIMD-0384 | `None` | pending | not created | not created |
| SIMD-0387 | `None` | not created | not created | not created |
| SIMD-0406 | `None` | not created | not created | not created |
| SIMD-0430 | `None` | not created | not created | not created |
| SIMD-0529 | `None` | not created | not created | not created |
| SIMD-0648 | `None` | not created | not created | not created |

## Ecosystem and community news

- **[Solana Breakpoint 2026 Adds Revolut Chair, Former Prime Minister, Former Chancellor and City Leaders to London Lineup](https://solana.com/news/breakpoint-london-lineup)**
  Breakpoint 2026 adds leaders from Revolut, Westminster, Zelle, DTCC, Mastercard, Backpack, and Bitwise to its London lineup.
- **[Solana Changelog: October 22, 2026](https://solana.com/news/solana-changelog-october-22-2026)**
  Agave v4.3.2 and Firedancer v26.10.4 arrive with new program SDKs and work on Alpenglow, validator I/O, gossip, and Transaction V1.
- **[Solana Changelog: October 16, 2026](https://solana.com/news/solana-changelog-october-16-2026)**
  Solana Web3.js v3.1 lands alongside Agave and Firedancer releases, plus updates on CU limits, Alpenglow, and validator performance.
- **[Geo-Aware Leader Schedule](https://solana.com/news/geo-aware-leader-schedule)**
  This study evaluates SIMD-0675, a geo-aware leader schedule for Solana. It reorders the stake-weighted random schedule so that consecutive leaders are geographically close, which cuts handoff latency. No validator’s num…
- **[More Breakpoint 2026 Speakers Confirmed for London](https://solana.com/news/breakpoint-2026-london-speakers-2)**
  Twelve more speakers join Breakpoint 2026 at Olympia London, taking the stage from 15–17 November across finance, trading and infrastructure.
- **[Payments on Solana: September 2026 in Five Stories](https://solana.com/news/payments-on-solana-september-2026-in-five-stories)**
  Payment Channels topped 1 million payments per second in testing as Solana stablecoin supply reached $17.3 billion and x402 share hit 76%.
- **[Breakpoint 2026: Booked Breakpoint? Let's Get You Prepped (Part 2)](https://solana.com/news/breakpoint-guide-part2)**
  Arrive at Breakpoint London 2026 ready for a 6,000-person event, with travel booked, devices secured, and your week mapped in advance.
- **[Solana Changelog: October 8, 2026](https://solana.com/news/solana-changelog-october-8-2026)**
  web3.js v3 is ready for general use, while Solana activates a feature gate to cut slot times from 250ms to 200ms after one epoch.

_Source: official Solana news feed (solana.com/news)._

## Sources

| Section | Source | Key required |
| --- | --- | --- |
| Performance, epoch, validators, supply, address sample | Solana JSON-RPC (mainnet-beta) | No |
| SOL price and market cap | CoinGecko public API | No |
| TVL, DEX volume, stablecoins, fees, tokenized assets | DeFiLlama public API | No |
| Daily active addresses, ecosystem growth (incl. Dune-computed) | solana.com/data | No |
| Ecosystem and community news | solana.com/news RSS | No |
| Upcoming upgrades | SIMD repo + Agave feature-set + live RPC | No |
| Announcements from key accounts | x.com syndication timeline | No |
