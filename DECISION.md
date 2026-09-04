# Why generate nav files instead of replacing the bots

Recorded so this is not re-litigated. The question was put as: bot support on custom maps is bad because nav files are missing and authoring them is a long manual process - so is it better to

* **A.** drop the engine bots and bring Gladiator-lineage bots into the game DLL, gaining AAS files, which BSPC generates automatically; or
* **B.** write a tool that generates the engine's `.nav` files automatically, the way BSPC generates AAS?

**Decision: B**, and specifically *not* a from-scratch nav generator - a **BSPC -> AAS -> NAV3 converter**, reusing reachability computation that already exists rather than reinventing it.

That was carried out, and the [results](https://github.com/Niehztog/kexnav#results) are the retrospective on it. Every argument below still holds; what the work added was the size of the bill for B's one real weakness, which is that the pipeline inherits BSPC's blind spots along with its movement simulation.

## What decided it

**The format turned out to be tractable.** Decoded in well under an hour and proven by a byte-exact round trip on all 174 shipped files. Fixed-size records, no compression, no checksum, no BSP hash. See [FORMAT](https://github.com/Niehztog/kexnav/wiki/FORMAT).

**There is a ground-truth corpus.** 174 hand-authored nav files by the people who wrote the consuming AI. A generator can be checked against a known-good `q2dm1.nav` on the same map - structurally, and then in-game A/B. Path A has no equivalent oracle at any step.

**The AAS -> NAV3 mapping is natural.** AAS reachability travel types line up closely with the engine's on-disk link types, which mirror its internal `qxBotMoveState_*` set (ladder, elevator, teleport, pusher, barrier jump, long jump, rocket jump, walk-off-ledge). That correspondence is not coincidence - the KEX bot was designed by people who knew this lineage. Converting is down-sampling from a richer representation to a coarser one, which is the easy direction: q2dm1 is 343 nodes.

**Zero runtime risk.** An offline tool. Bad output is a file you delete. The engine AI, the DLL glue and any existing mod-side bot integration all keep working untouched.

**Everything else keeps working for free.** The engine bots already have goal selection, aiming models, skill tiers, chat, item and danger knowledge, team support, and an `addbot` UX. Path A discards all of that and has to rebuild it.

## What argued for A, and why it lost

The pull of A is real: AAS is auto-generated, BSPC is already built on this machine, and the author's sibling projects - `gladiator-bot-restored` (a binary-exact reconstruction of the original closed `gladiator.dll`, its README marks it feature-complete) and `q3a_bot_backport_for_q2` - mean the AI would not be starting from nothing.

Against that:

* **The rerelease has its own physics.** `p_move.cpp` is not 1997's pmove. AAS reachabilities bake in movement constants at BSPC time - jump distances, step heights, barrier heights. Mismatch produces exactly the "bot falls short and gets stuck" failures already being fought.
* **The fake-client trick does not transfer.** `game_q2/bl_spawn.c` in the backport calls `ClientConnect(ent, userinfo)` directly from the DLL, with a comment about Quake II stripping userinfo from fake clients. Under KEX, `ClientConnect` is an *export the engine calls*; the engine owns slot allocation (`ClientChooseSlot`, social IDs, a PlayFab lobby - every client shows as `##P0 connected from loopback` in the log), and `game_import_t` exposes no client-creation import.

Both paths need a per-map data file shipped regardless - `.aas` or `.nav`. The only real difference is how easily that file is produced, and B answers that without also rewriting the AI.

## If A is ever revisited

The fake-client problem is solvable and the escape hatch is worth recording:

1. `gi.AddCommandString("addbot ...")` - let the **engine** create a proper `SVF_BOT` client, with slot, name, skin and lobby bookkeeping handled.
2. `bot_input_disable 1` (documented as *"Bots Can't Apply Any Inputs To The Game"*) or `bot_pause 1` to silence the engine AI.
3. Overwrite the `usercmd_t` in the DLL's `ClientThink` export for `SVF_BOT` entities. The engine hands the cmd in; nothing stops replacing it. `Bot_BeginFrame`/`Bot_EndFrame` are already-wired empty hooks at exactly the right points.

That is a far smaller seam than fake clients, and it leaves the engine's client model intact.

## Known risk carried by B

The format is versioned and Nightdive has bumped it (2 -> 4 -> 5 -> 6). A future engine patch could in principle invalidate a generator.

Mitigating: across versions 2 to 6 there is exactly **one** layout change - the traversal's fourth vec3, added in v4. Every other bump changed interpretation only: which link types exist, and what bits 2 and 3 of the link flags mean. The engine still loads all of them. Bumps have precedent for being additive, and the response to one is to regenerate, not to rewrite. Accepted.

A second mitigation arrived after this decision was taken: q2pro-ng maintains an open-source loader covering versions 2 through 6, so a future bump would likely be decoded there too.
