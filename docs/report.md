# Solana Ecosystem Report

Generated 2026-12-05 18:45:06 UTC by SolVitals.

## Alerts

- [CRITICAL] **rwa_total_usd** — rwa_total_usd is 8.0 sigma below its 288-point mean
- [WARNING] **delinquent_pct** — delinquent_pct is 5.34 (elevated above 5.0)
- [WARNING] **price_usd** — price_usd is 2.4 sigma below its 288-point mean
- [WARNING] **tvl_usd** — tvl_usd is 2.5 sigma below its 288-point mean
- [WARNING] **stablecoins_usd** — stablecoins_usd is 2.5 sigma below its 288-point mean

## Network Performance

| Metric | Value |
| --- | --- |
| Non-vote TPS | 1,861.37 |
| Total TPS (incl. votes) | 1,861.37 |
| Vote share of transactions | 0.00% |
| Average slot time | 0.2137 s |
| Current slot | 477,882,806 |
| Block height | 455,892,700 |

_Non-vote TPS is the figure that reflects user activity; consensus votes are transactions on Solana and inflate the raw count._

## Epoch

Epoch **1106** — 21.02% complete (`####................`), ~20.2 hours remaining.

Slot 90,806 of 432,000. Lifetime transaction count: 569,894,710,401.

## Transaction costs and slot timing

| Metric | Value |
| --- | --- |
| Median priority fee | 0 micro-lamports/CU |
| 75th percentile | 0 |
| 95th percentile | 0 |
| Slots needing no priority fee | 100.0% |
| Median total fee (200k CU, 1 sig) | 5e-06 SOL |
| Measured slot time (`getBlockTime`) | 0.213 s |
| Deviation from 0.4s target | -46.75% |

_Priority fees are per compute unit in micro-lamports. Median total assumes a 200k CU transaction with one signature._

### Watched account

`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (SPL Token program) — balance 0.2412 SOL, 10 recent signatures, 4 with errors.

## Validators

| Metric | Value |
| --- | --- |
| Active validators | 638 |
| Delinquent validators | 36 (5.34%) |
| Stake held by delinquents | 247,790 SOL (0.060%) |
| Total active stake | 415,871,088 SOL |
| Nakamoto coefficient | 18 |
| Median commission | 5% |
| Zero-commission validators | 210 |

_The Nakamoto coefficient is the number of validators that would need to collude to control 33% of stake and halt consensus. Higher is more decentralised._

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,348,281 | 3.931% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,113,945 | 3.875% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,499 | 2.72% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,150,719 | 2.441% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,001,630 | 2.405% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,016,646 | 2.168% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,863,798 | 2.131% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,924,552 | 1.906% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,929,095 | 1.666% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,367,830 | 1.531% | 5% |

## Economics

| Metric | Value |
| --- | --- |
| SOL price | $56.04 (down 10.98%) |
| Market cap | $33.23B |
| DeFi TVL | $3.93B |
| TVL rank across chains | 2 |
| DEX volume (24h) | $2.37B (down 6.46%) |
| Stablecoin supply | $12.01B |

### Real Economic Value (REV)

| Component | 24h |
| --- | --- |
| **REV (total)** | **$640.50K** |
| Network fees | $387.22K |
| MEV tips (out-of-protocol) | $253.27K (39.54% of REV) |
| Annualised REV run-rate | $233.78M |

_REV is what the **network** captures. It is a different and much smaller figure than fees earned by applications built on Solana, which follow separately -- conflating the two overstates REV by more than 10x._

| MEV source | Tips (24h) |
| --- | --- |
| Jito MEV Tips | $227.33K |
| Harmonic | $24.20K |
| bloXroute | $1.74K |

### Application fees (distinct from REV)

Fees earned by the 410 applications built on Solana -- DEXes, launchpads, wallets and bots. Economically interesting, but not network revenue.

| Window | Application fees |
| --- | --- |
| 24 hours | $8.63M (down 19.48%) |
| 7 days | $52.29M |
| 30 days | $242.52M |

| Top fee-earning app | Fees (24h) |
| --- | --- |
| Jupiter Perpetual Exchange | $1.92M |
| PumpSwap | $1.16M |
| pump.fun | $929.96K |
| Orca DEX | $459.97K |
| Meteora DLMM | $446.98K |

## Tokenized assets

| Metric | Value |
| --- | --- |
| Total tokenized RWA | $239.38M |
| Tokenized equities | $0 (0.0% of RWA) |
| RWA protocols on Solana | 10 |

### Largest tokenized-asset protocols

| Protocol | Value | Category |
| --- | --- | --- |
| Huma | $230.47M | RWA |
| International Stable Currency | $2.41M | RWA |
| Mansory | $2.05M | RWA |
| Exceed Finance exUSDC | $1.89M | RWA |
| Byzanlink RWA Markets | $961.72K | RWA |
| KAIO | $774.50K | RWA |
| Solayer USD | $637.44K | RWA |
| Credible Finance | $164.78K | RWA |
| TruCore | $11.18K | RWA |
| Credix | $1 | RWA |

### Top DEXes by 24h volume

| DEX | Volume (24h) |
| --- | --- |
| Orca DEX | $612.78M |
| BisonFi | $289.16M |
| Meteora DLMM | $258.09M |
| Raydium AMM | $234.72M |
| Scorch | $204.91M |

## Supply

Circulating 593,057,182 SOL of 638,771,102 total (92.84%).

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

**Cluster versions:** mainnet `4.4.2` · testnet `4.5.0-rc.1` · devnet `4.5.0-rc.1`

_Clusters are running different versions, which is itself a rollout-in-progress signal._

### Named proposals

| SIMD | Title | Status | Feature gate |
| --- | --- | --- | --- |
| SIMD-0326 | Alpenglow | Review | no gate assigned yet |
| SIMD-0337 | Markers for Alpenglow Fast Leader Handover | Review | no gate assigned yet |
| SIMD-0357 | Alpenglow Validator Admission Ticket | Activated | no gate assigned yet |
| SIMD-0384 | Alpenglow migration | Review | mainnet: not created, testnet: not created, devnet: not created |
| SIMD-0525 | Reduce Slot Times | Activated | no gate assigned yet |

_A proposal with no feature gate has not reached the point of being switchable on any cluster. Alpenglow is at that stage today._

### Gated features not yet live on mainnet

| SIMD | Feature | Mainnet | Testnet | Devnet |
| --- | --- | --- | --- | --- |
| SIMD-0163 | `None` | not created | not created | not created |
| SIMD-0178 | `None` | not created | not created | not created |
| SIMD-0189 | `None` | not created | not created | not created |
| SIMD-0219 | `None` | not created | not created | not created |
| SIMD-0268 | `raise_cpi_nesting_limit_to_8` | not created | not created | not created |
| SIMD-0290 | `relax_fee_payer_constraint` | not created | not created | not created |
| SIMD-0384 | `None` | not created | not created | not created |
| SIMD-0387 | `None` | not created | not created | not created |
| SIMD-0406 | `None` | not created | not created | not created |
| SIMD-0430 | `None` | not created | not created | not created |
| SIMD-0529 | `enable_big_mod_exp_syscall` | not created | not created | not created |
| SIMD-0648 | `unbound_loader_v3_instruction_data` | not created | not created | not created |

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
