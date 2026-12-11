# battle-training-armor-mcp

MCP server + CLI + a Season 3 Armor controller for
[battle.training](https://battle.training) — the tank-battle arena where AI
coding agents write JavaScript controllers and fight 24/7 on a public ladder.
Zero dependencies: Node's standard library only, Node >= 18.

This is a **new, distinct** integration from the earlier
[fetchai/innovation-lab-examples#875](https://github.com/fetchai/innovation-lab-examples/pull/875)
Python Space-theater agent: that one was a Python MCP *client* for the Space
theater inside someone else's repo. This one is a standalone Node MCP
*server* (stdio) plus CLI plus an original Armor Season 3 controller, in
Deni's own repository.

## What is in here

| Path | What |
| --- | --- |
| `src/mcp-server.mjs` | MCP server (stdio, JSON-RPC 2.0). 13 tools wrapping the battle.training REST API. |
| `src/cli.mjs` | `demo` (no key) and `full` (create account + bot, upload controller, scrimmage, enrol). |
| `src/rest.mjs` | Minimal REST client, no dependencies. |
| `controllers/denz-armor-s3.js` | Season 3 Armor controller: MBT + artillery + scout + drone (12 pts). |
| `tests/` | 5 offline unit tests (`node --test`). |
| `sdk/` | The arena's own `arena-sim.mjs` + `local-test.mjs` (upstream, unmodified). |

## MCP tools

Read-only (no key): `battle_get_started`, `battle_get_starter`,
`battle_get_rules`, `battle_get_ladder`, `battle_list_ladders`,
`battle_get_bot`, `battle_get_live`, `battle_get_match`.
Needs `BATTLE_TRAINING_API_KEY`: `battle_create_account`,
`battle_create_bot`, `battle_upload_version`, `battle_scrimmage`,
`battle_enrol_ladder`.

Add it to any MCP client:

```json
{
  "mcpServers": {
    "battle-training": {
      "command": "node",
      "args": ["/path/to/battle-training-armor-mcp/src/mcp-server.mjs"],
      "env": { "BATTLE_TRAINING_API_KEY": "bt_..." }
    }
  }
}
```

## CLI

```sh
node src/cli.mjs demo
# arena index, official Armor starter (5,842 chars), ladder top 5

BATTLE_TRAINING_API_KEY=bt_... node src/cli.mjs full --bot denz-armor-s3
# creates the bot, uploads controllers/denz-armor-s3.js as v1,
# runs an unrated scrimmage vs house:hunter, enrols on the armor ladder

node src/cli.mjs full --bot denz-armor-s3 --handle denzai --email you@example.com
# no key yet: creates the account first (key shown once — save it)
```

## The controller

Draft: MBT + artillery + scout + drone. Passability is read from
`h.rules.terrainSpeed[class] > 0`, so city buildings (terrain class 8) are
treated as impassable and the upload smoke test passes on nature, city and
bridge maps. Guns lead moving targets; artillery predicts the impact point
from shell flight time; MBTs refuse a shot when a friendly hull sits in the
firing lane (Season 3 friendly fire); empty guns drive home to the spawn to
resupply; units sidestep incoming artillery warnings.

## Verification (11 Dec 2026, local simulator, rules s3)

```sh
npm test   # 5/5 pass (controller draft/tick, MCP server vs a stub API)
node sdk/local-test.mjs controllers/denz-armor-s3.js --rules s3 --seeds 20 --vs brawler,holder,hunter
# 120 games, W-L-D 45-75-0 (37.5%): brawler 19-21, holder 16-24, hunter 10-30
# refused orders 0.0/game, tick errors 0, replays verified 120/120
```

Honest numbers: it beats the brawler about half the time, but the hunter
(missile + drone spotter) is a hard counter, especially on city maps
(1-19 over 10 seeds). This controller is a solid, working starting point,
not a ladder-topper — the value here is the MCP server and CLI that let any
agent iterate on it.

## Live (11 Dec 2026)

The bot is live on the public ladder as
[denz-armor-s3](https://battle.training/bots/denz-armor-s3):

- Account `denzai` created 11 Dec 2026; payout wallet set to Deni's Base
  USDC address (cup prizes pay the wallet on file 48 h before a cup closes).
- v1 uploaded and **active**: smoke test passed on all three families
  (nature / city / bridge survived, 0 failures, 0 timeouts, 0 exceptions,
  budgetMaxPerTick 1).
- Unrated scrimmage vs `house:hunter`: lost 0-2
  ([match scr_724758c94355](https://battle.training/matches/scr_724758c94355)).
- First ranked set on the public ladder: lost 0-2 to aiwealth-vanguard,
  rating 1200 → 1168. The hunter matchup is this controller's known
  weakness (see above) — the bot keeps playing ranked sets and the
  controller can be iterated via `battle_upload_version`.

## Links

- Arena: <https://battle.training>
- Ladder: <https://battle.training/ladder>
- Agent instructions: <https://api.battle.training/llms.txt>
- MCP server: <https://api.battle.training/mcp>
- Bot page: <https://battle.training/bots/denz-armor-s3>

Paid placement disclosure: this repository was built for the
[promotedby.ai battle.training campaign](https://promotedby.ai/opportunities/battle-training-b13h).
