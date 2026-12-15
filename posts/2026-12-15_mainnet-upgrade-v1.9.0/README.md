---
publication_date: 2026-12-15T16:02:00Z
slug: mainnet-upgrade-v1-9-0
tags: [gnoland, ecosystem, updates, mainnet, community, blog]
authors: [ryanlee19]
---

# Gno.land Mainnet Upgraded to v1.9.0

Gno.land mainnet was upgraded to v1.9.0 on December 15, 2026. Validators halted together at a block height set by GovDAO and restarted on the new release. v1.9.0 is a security release, cut on the same commit as v1.9.0-rc.2, which ran on the Onyx testnet first.

## Upgrade Details

- Version: v1.9.0, released from chain/mainnet at commit fc88fda08
- Previous version: v1.8.1
- Halt: block 2300800 at 09:16 UTC on December 15, 2026, set by [GovDAO proposal #22](https://gno.land/r/gov/dao:22)
- Chain resumed: block 2300803 at 09:19 UTC on December 15, 2026, after 3 minutes and 24 seconds without blocks
- Upgrade completed: 13:07 UTC on December 15, 2026
- Tested on: Onyx, running v1.9.0-rc.2 on the same commit

## What's New

The release includes security fixes for the GnoVM and gnoweb. It also adds a crypto/bls12381 standard library for verifying BLS12-381 aggregate signatures and builds the standard libraries into gnoland, so a node started from a genesis file no longer needs GNOROOT. GovDAO can now freeze accounts and set the transaction signature limit up to 16, and multisig keys may hold up to 32 keys and 7 levels. Following the upgrade, [GovDAO proposal #23](https://gno.land/r/gov/dao:23) raised the transaction signature limit from 7 to 8, so 4 of 8 multisigs can now sign transactions. Packages that bind a builtin name or cur are now refused at deploy, while stored packages are unaffected. The release also includes several GnoVM fixes, a consensus fix so a proposer no longer times out on its own proposal, and gnoweb improvements including a file list for each package, mermaid diagrams drawn on the server, and transaction results on $help cards. Gas used changes slightly for some calls. The full list of changes is on the release page.

## Links

- GitHub release: [https://github.com/gnolang/gno/releases/tag/v1.9.0](https://github.com/gnolang/gno/releases/tag/v1.9.0)
- Upgrade tracking issue: [https://github.com/gnolang/gno/issues/6633](https://github.com/gnolang/gno/issues/6633)
- Gnoweb: [https://gno.land](https://gno.land)
- RPC: [https://rpc.gno.land](https://rpc.gno.land)
- Gnockpit: [https://gnockpit.gno.land](https://gnockpit.gno.land)
- Status: [https://status.gno.land](https://status.gno.land)
- Tx-indexer: [https://indexer.gno.land/graphql](https://indexer.gno.land/graphql)
