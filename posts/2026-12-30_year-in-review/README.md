---
publication_date: 2026-12-30T13:58:00Z
slug: year-in-review-2026
tags: [gnoland, ecosystem, updates, mainnet, community, blog]
authors: [ryanlee19]
---

# Gno.land 2026 Year in Review

To every builder who deployed a realm, every validator who kept blocks coming, every ambassador, and every community member who showed up to “like” a post on X, join an AMA, or participate in a hackathon - thank you. This year does not exist without you.

Let’s just say that a lot has happened this past year. In March, Gno.land was a beta network. By December, it was a live mainnet with 17 validators, multiple successful upgrades, and a growing ecosystem of apps. Here is a look back at 2026.

## The Road to Mainnet

The year opened with [Test11](https://gno.land/r/gnoland/blog:p/monthly-dev-17) in February, which added multisig support, GovDAO updates, and critical GnoVM fixes. On March 25, the [Beta Mainnet](https://gno.land/r/gnoland/blog:p/beta-mainnet) went live with the first GNOT distribution (transfers disabled), a network powered by the GnoVM, and the first release of GovDAO, Gno.land’s on-chain governance system.

From there, the testnets came quickly. [Test13](https://gno.land/r/gnoland/blog:p/test-13) launched on June 16 and passed 1,000,000 transactions within a month. [Topaz](https://gno.land/r/gnoland/blog:p/topaz) followed on July 22 with partner validators, [Sapphire](https://gno.land/r/gnoland/blog:p/sapphire) launched on August 10 and passed 300,000 transactions, and [Pearl](https://gno.land/r/gnoland/blog:p/pearl) went live on August 27 as the final step before launch.

On September 12, [Gno.land mainnet (gnoland-1)](https://gno.land/r/gnoland/blog:p/gnoland-1) arrived. It launched with 3,262,481 accounts, 89 curated packages, and four founding validators: Gnocore, OnBloc, Samourai Crew, and Berty. Two weeks later, the [Onyx testnet](https://gno.land/r/gnoland/blog:p/onyx-1) opened so developers could test their code before deploying on mainnet.

## A Stronger Network Every Month

Since launch, mainnet has been upgraded several times. [v1.7.0](https://gno.land/r/gnoland/blog:p/mainnet-upgrade) on October 30 brought the new gnoweb, VM fixes, and faster syncing. [v1.8.0](https://github.com/gnolang/gno/releases/tag/v1.8.0) on November 18 added canonical transaction encoding and faster block sync. [v1.8.1](https://github.com/gnolang/gno/releases/tag/v1.8.1) rolled out on December 3 with no downtime at all, and [v1.9.0](https://gno.land/r/gnoland/blog:p/mainnet-upgrade-v1-9-0) on December 15 added a BLS12-381 standard library and gave GovDAO the ability to freeze accounts whose keys have leaked. Most recently, [v1.10.0](https://github.com/gnolang/gno/releases/tag/v1.10.0) on December 26 shipped security fixes for the GnoVM through GovDAO proposal #26.

Under the hood, the work never stopped. The new B+32 tree cut disk operations by about four times per mutation, state queries got about 450 ms faster on mainnet, and deploy gas dropped by about 86% for packages with test files. The validator set grew from four at genesis to 17, and GovDAO grew to six T1 members.

*GNOT transfers and new package approvals have been temporarily paused since December 25, and we’ll announce when they’re enabled again.*

## GNOT, the Native Token for Gno.land, Goes Live

The [GNOT public auction](https://www.einpresswire.com/article/930678714/gno-land-raises-1-18-million-in-gnot-public-auction), powered by Sonar, closed with $1.18 million in total contributions. GNOT on [KuCoin Spotlight](https://x.com/kucoincom/status/2100154211090714714) was 15.54x oversubscribed, and GNOT is now listed on [Kraken](https://x.com/krakenlistings/status/2100224522180050995), [KuCoin](https://www.kucoin.com/), [HTX](https://x.com/_gnoland/status/2131328507993325966), and [MEXC](https://x.com/_gnoland/status/2131329715038540058). Gno.land is also tracked on [CoinMarketCap](https://coinmarketcap.com/currencies/gno-land/), [CoinGecko](https://www.coingecko.com/en/coins/gno-land), [DefiLlama](https://defillama.com/token/GNOT), and [CertiK Skynet](https://x.com/_gnoland/status/2127461406274711921).

## Gno.land and AI

AI became a big part of the Gno.land story this year. [gnomcp](https://mcp.gno.dev/) gave AI agents the ability to onboard developers, write and deploy realms on testnet, and audit code, and it now has read-only access to Gno.land mainnet. [Dora](https://x.com/_gnoland/status/2084595722985652501), an agentic security harness, began auditing Gno.land in August. In November, Jae Kwon introduced [Gnosh.ai](https://gnosh.ai/) at Cosmoverse, an AI harness that runs the GnoVM and keeps an agent’s memory on your own disk. In December, [Adena](https://adena.app/) launched Adena MCP so agents like Claude, Cursor, and Gemini CLI can act on Gno.land through approved session accounts.

## A Growing Ecosystem

[GnoSwap](https://gnoswap.io/) passed 1,000,000 swaps and $1 million in TVL, launched GNS, added Limit Orders and DCA, and closed its GnoSwap Guardians bug bounty with 24 valid findings fixed. [Akkadia](https://akkadia.land/) went from alpha to a beta on mainnet, passing 200 players and 4,000 transactions, with its official launch planned for February 2027. Adena now supports every account type on Gno.land and is [now available on mobile](https://x.com/adenaapp/status/2137473085376987257).

[GnoScan](https://gnoscan.io/) added an NFT gallery, account and validator pages, and a live Governance Dashboard. [Gnoscope](https://gnoscope.com/) brought analytics and dashboards for network activity, from blocks and transactions to validators and GNOT supply. Community builders shipped [GnoPulse](https://x.com/_gnoland/status/2114647224642920855), [gno.world](https://gno.world/), [Gnogolf](https://gnogolf.xyz/), [gnofly](https://gnofly.xyz/), [Guildhall](https://x.com/_gnoland/status/2108407107720777835), [Gnotchi](https://x.com/_gnoland/status/2109480425764827272), [Sugar.video](https://x.com/_gnoland/status/2120017565296873835), [Gatahub](https://x.com/_gnoland/status/2127238185319354583), and more.

## Builders Answer the Call

The [Gnome Tavern Hackathon](https://dorahacks.io/hackathon/gnome-tavern) drew 972 builds on Gno.land, all competing for a $40,000 prize pool paid in GNOT. First place went to [Totient](https://dorahacks.io/buidl/54447) by lazyKid64, a Google sign in that lets anyone use a Gno.land app with no browser wallet, seed phrase, or gas to buy. Second place went to [Torchbeat](https://dorahacks.io/buidl/52686) by Michael Krisna C, a dungeon rhythm game where the blockchain replays every run so scores can’t be faked. Fourteen more builds won Builder Awards, from a Bitcoin payment service and an on-chain Go (baduk) server to a crypto will and a payment tool for AI agents. [See all the winners](https://x.com/_gnoland/status/2135899297891971152). Winners who keep shipping can earn more through the Builder Retention Prize at three and six months.

## Toward a Safer Network

Every challenge this year left Gno.land stronger. When some GNOT airdrop accounts were drained using keys compromised on the Cosmos Hub side, we published our findings openly, and GovDAO gained a new way to freeze accounts with leaked keys, protecting holders going forward.

We are also thinking ahead, sharing what [post-quantum cryptography means for GNOT holders](https://x.com/_gnoland/status/2129207468467347892). Holders who manage GNOT with a seed phrase in gnokey, Adena, or Ledger need no migration today, and in a quantum emergency, a recovery fork can re-key their accounts.

## Connecting Gno.land to Other Chains

In May, the team built and tested IBC between Gno.land and AtomOne. In October, a Gno.land-to-Solana bridge went live, and the team is now working on a Gno.land-to-Ethereum bridge.

## Community Has Been Everything

Our community, in real life and on X, Telegram, and Discord, has been our best supporter all year. We launched the Gno.land Ambassador program and an official Korean Telegram community, sponsored Korea Blockchain Week, where Jae [delivered a keynote](https://www.youtube.com/watch?v=JQUYu0xGHyk), and hosted the Gno.land Korea Meetup. Jae also [spoke at Cosmoverse in Hong Kong](https://www.youtube.com/watch?v=gJ91uRtcXLU). The Gno and Tell writing contest brought new voices into the ecosystem.

To everyone who showed up, shared a post, joined an event, or built something on Gno.land this year, thank you. You made 2026 what it was.

## Looking Ahead

2026 was the year Gno.land went live. In 2027, we keep building. Thank you for being part of it, and see you in the new year.
