---
publication_date: 2026-12-28T14:32:00Z
slug: mainnet-upgrade-v1-10-0
tags: [gnoland, ecosystem, updates, mainnet, community, blog]
authors: [ryanlee19]
---

# Gno.land Mainnet Upgraded to v1.10.0

Gno.land mainnet was upgraded to v1.10.0 on December 26, 2026. Validators halted together at a block height set by GovDAO and restarted on the new release. v1.10.0 is a security release, cut on the same commit as v1.10.0-rc.1, which ran on the Onyx testnet first.

## Upgrade Details

- Version: v1.10.0, released from chain/mainnet at commit 0b32dcfaf
- Previous version: v1.9.0
- Halt: block 2546700 at 09:15 UTC on December 26, 2026, set by [GovDAO proposal #26](https://gno.land/r/gov/dao:26)
- Chain resumed: block 2546703 at 09:19 UTC on December 26, 2026, after 4 minutes and 2 seconds without blocks
- Upgrade completed: 15:29 UTC on December 26, 2026
- Tested on: Onyx, running v1.10.0-rc.1 on the same commit since block 2118001

## What's New

The release includes security fixes for the GnoVM. The fixes change what some transactions do, so every node had to move to the new release at the same block height. Node operators do not need to change config.toml or add any gnoland start flags, and gnoweb needs no configuration change. Older versions will not run past the halt.

GNOT transfers and GPAS are still temporarily disabled. We will announce when they are enabled again.

## Links

- GitHub release: [https://github.com/gnolang/gno/releases/tag/v1.10.0](https://github.com/gnolang/gno/releases/tag/v1.10.0)
- Upgrade tracking issue: [https://github.com/gnolang/gno/issues/6656](https://github.com/gnolang/gno/issues/6656)
- Gnoweb: [https://gno.land](https://gno.land)
- RPC: [https://rpc.gno.land](https://rpc.gno.land)
- Gnockpit: [https://gnockpit.gno.land](https://gnockpit.gno.land)
- Status: [https://status.gno.land](https://status.gno.land)
- Tx-indexer: [https://indexer.gno.land/graphql](https://indexer.gno.land/graphql)
