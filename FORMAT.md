# The NAV3 nav file format

The record *layout* here was recovered by inspecting the 174 nav files shipped in the retail `baseq2/pak0.pak`, and is proven by a byte-exact round trip on all of them (see [Confidence](#confidence)).

The *names and semantics* come from [q2pro-ng](https://github.com/skullernet/q2pro-ng)'s open-source loader, `src/server/nav.c` - an independent implementation that has to read this format correctly for its pathing to work. Two of its claims were re-verified against the shipped corpus rather than taken on trust, and both came back exact.

## Where the engine looks

```
<basedir>/<gamedir>/bots/navigation/<mapname>.nav
```

Built from the format string `{}/{}/bots/navigation/{}.nav` in `quake2ex_steam.exe`, loaded through the ordinary pak filesystem, so a mod gamedir's copy wins over `baseq2`. Missing file, per the engine log:

```
Nav Manager: Couldn't Open Navigation File 'bots/navigation/<mapname>.nav' For Map <mapname>!
```

## Layout

Little-endian throughout. Fixed-size records, no compression, no alignment padding, no checksum, and **no reference to the BSP it was built for** - a nav file is not tied to a particular compile of its map.

```
header      24B  char magic[4]      'NAV3'
                 u32  version       2..6
                 u32  numNodes
                 u32  numLinks
                 u32  numTraversals
                 f32  heuristic     0.8 in 171 of 174 files, 0.95 in 3

node[numNodes]       8B   u16 flags        nav_node_flags_t
                          u16 numLinks     count in the link array
                          u16 firstLink    index into the link array
                          u16 radius

origin[numNodes]    12B   vec3             parallel array, not interleaved

link[numLinks]       6B   u16 target       node index
                          u8  type         nav_link_type_t
                          u8  flags        nav_link_flags_t
                          u16 traversal    index, or 0xFFFF for none

traversal[numTrav]  48B   vec3 funnel      a run-up point; unset as 1e30 in
                                           each component, or as all zero
                          vec3 start
                          vec3 end
                          vec3 ladderPlane unit normal, version 4 and up only;
                                           record is 36B below that

                     4B   u32 numEdicts

edict[numEdicts]    30B   u16  link        index of the link this belongs to
                          u32  model       inline brush model index + 1
                          vec3 mins, vec3 maxs
```

Despite the name this is a **waypoint graph, not a navmesh**. q2dm1 is 343 nodes with radius 32.

Three things a parser has to notice:

* **The origins are a parallel array**, not a field of the node record: all `numNodes` node records, *then* all `numNodes` origins.
* **The edict count is not in the header.** It sits between the traversals and the edicts, and nothing announces it.
* **Links are directional.** A two-way connection is two records.

Nothing is optional and nothing is padded, so the layout predicts the file size exactly - which is what pinned the record sizes in the first place, and is still the cheapest sanity check on a writer:

```
size = 24 + 20*numNodes + 6*numLinks + T*numTraversals + 4 + 30*numEdicts
       where T = 48, or 36 below version 4
```

That is exact on all 174 shipped files: q2dm1 v6 is 19260 bytes, base64 v5 is 65590, q64/bio v2 is 9638.

## Versions

| version | files | difference |
|--------:|------:|------------|
| 6 | 144 | current |
| 5 | 9 | link flag bits 2 and 3 are the removed yellow and green teams |
| 4 | 3 | as 5 |
| 3 | 0 | none shipped; link flags present but pre-v6 team layout |
| 2 | 18 | traversals are **36 bytes** - no ladder plane; link flags ignored entirely |

The only *layout* change in the whole range is the traversal's fourth vec3, added in version 4. Everything else the version gates is interpretation:

* Below version 4, traversals are 36 bytes (`funnel`, `start`, `end`).
* Below version 3, link flags are meaningless - the engine forces them to `AllTeams`. Every v2 file in the corpus stores `0xFF`.
* Below version 6, link flag bits 2 and 3 are the yellow and green teams, which were removed; the engine strips them. Every v4 and v5 file in the corpus stores `15` (all four teams) on every link.

Link types also accumulate with the version - v2 files use values up to 10, v6 up to 13 - so **version bumps have been additive**, which lowers the risk that a future one invalidates a generator.

`kexnav.nav3` models 2 through 6 and round-trips all of them.

## Structural invariants

Verified across all 174 files. A generator can rely on these:

* **Node link ranges are contiguous and in node order.** `firstLink` is the running sum of preceding `numLinks` - a CSR layout - so links are emitted grouped by node and the field is derived, never authored.
* Every `link.target`, `link.traversal` and `edict.link` is in range.
* **Every traversal is referenced by exactly one link.** Never shared, never orphaned.
* **The ladder plane is non-zero exactly for traversals a `LADDER` link points at**, and zero for every other traversal. No exceptions in the corpus.

`kexnav.nav3.dumps` writes `firstLink` as stored rather than recomputing it, so a file that broke contiguity would still round-trip. Generators should just emit them in order. The checks themselves live in `kexnav/validate.py`, which both `python3 -m tests.roundtrip` and the generator run - so a generated file is held to the rules the corpus meets, rather than to a second implementation of them.

Note also the **format limits**: `numLinks`, `firstLink`, `radius` and every `link.target` are u16. No hand-authored file comes close - the largest is `base64.nav` at 1167 nodes and 4138 links - but a generated graph is finer, so `kexnav.validate.check_format_limits` fails loudly rather than truncating.

## Field profile

Whole corpus, 174 files, complete counts.

### `link.type`: `nav_link_type_t`

| value | `nav_link_type_t` | with traversal | without | total |
|------:|-------------------|---------------:|--------:|------:|
| 0 | `WALK` | 0 | 210502 | 210502 |
| 1 | `LONG_JUMP` | 1008 | 0 | 1008 |
| 2 | `TELEPORT` | 0 | 54 | 54 |
| 3 | `WALK_OFF_LEDGE` | 9111 | 1329 | 10440 |
| 4 | `PUSHER` | 0 | 10 | 10 |
| 5 | `BARRIER_JUMP` | 1098 | 0 | 1098 |
| 6 | `ELEVATOR` | 513 | 1 | 514 |
| 7 | `TRAIN` | 56 | 0 | 56 |
| 8 | `MANUAL_LONG_JUMP` | 206 | 0 | 206 |
| 9 | `CROUCH` | 0 | 410 | 410 |
| 10 | `LADDER` | 264 | 8 | 272 |
| 11 | `MANUAL_BARRIER_JUMP` | 233 | 0 | 233 |
| 12 | `PIVOT_AND_JUMP` | 0 | 11 | 11 |
| 13 | `ROCKET_JUMP` | 22 | 0 | 22 |
| 14 | `UNKNOWN` | - | - | not used |

Reading that table:

* `WALK` is 94% of all links and **never** carries a traversal.
* Types that need geometry to describe the move always carry one: the jumps, `LADDER`, `ELEVATOR`, `TRAIN`.
* Types that need no geometry never do: `TELEPORT`, `PUSHER`, `CROUCH`, `PIVOT_AND_JUMP`.
* `WALK_OFF_LEDGE` is genuinely mixed - 87% carry one.
* The 8 `LADDER` links without a traversal are all in v2 files, which predate the ladder plane.

So "non-walk implies traversal" is **not** an invariant. The rule is per-type.

### `link.flags`: `nav_link_flags_t`

`TEAM_RED 1, TEAM_BLUE 2, EXIT_AT_TARGET 4, WALK_ONLY 8, EASE_INTO_TARGET 16, INSTANT_TURN 32, DISABLED 64`

Per version, because the meaning of bits 2 and 3 changed:

| version | observed |
|--------:|----------|
| 6 | `3` (AllTeams) x191714, then `7`, `11`, `19`, `27`, `35` in ones and tens |
| 5 | `15` on all 19906 links |
| 4 | `15` on all 1351 links |
| 2 | `0xFF` on all 11800 links - ignored by the engine |

`3` = `TEAM_RED|TEAM_BLUE` = available to both teams. It is **not** a `PathFlags` mask - the low bits happen to line up with one, and reading them as `Water|Walk` is the wrong answer that fits.

### `node.flags`: `nav_node_flags_t`

`TELEPORTER 1, PUSHER 2, ELEVATOR 4, LADDER 8, UNDER_WATER 16, CHECK_FOR_HAZARD 32, CHECK_HAS_FLOOR 64, CHECK_IN_SOLID 128, NO_MONSTERS 256, CROUCH 512, NO_POI 1024, CHECK_IN_LIQUID 2048, CHECK_DOOR_LINKS 4096, DISABLED 8192`

`0` on 62735 of 66424 nodes. The commonest non-zero is `UNDER_WATER` (2060), then `ELEVATOR` (338), `CHECK_IN_SOLID` (332), `LADDER` (277). q2pro-ng groups `CHECK_DOOR_LINKS | CHECK_FOR_HAZARD | CHECK_HAS_FLOOR | CHECK_IN_LIQUID | CHECK_IN_SOLID` as a *conditional mask* - nodes it re-evaluates at runtime rather than trusting statically. `DISABLED` is not used in any shipped file.

`LADDER` is worth reading precisely, because it is narrower than it sounds: **277 nodes carry it, one per ladder, and all of them are the node a climb starts from**. It does not mark the places a climb passes through - there are no nodes there at all - and 246 of the 272 ladder *targets* carry no flag whatever. q2pro-ng's `nav.c` excludes a `LADDER` node from its node searches alongside `CROUCH`, `PUSHER` and `TELEPORTER`, so the flag costs the node ordinary duty.

### `node.radius`

`32` on 63593 of 66424 nodes. The rest are hand-tightened or widened, always a multiple of 4, ranging 4..160 - consistent with an editor that snaps.

One group of them is not hand-tuning but a rule: **every `LADDER`-flagged node is radius 4** (276 of 277, the odd one out at 12). `Nav_NodeReached` tests `Vector2Length(node->origin - pos) > node->radius`, so this is the difference between a bot having to be at the ladder and a bot being allowed to think it has arrived a lattice cell away.

### traversal

`ladder_plane` is non-zero in exactly 264 - the `LADDER` traversals - zero in 11655, and absent in the 592 belonging to v2 files. It is a **unit vector** in all 264, horizontal in all of them (x- or y-aligned in 249, oblique in 15), so it is the ladder's surface normal rather than a plane equation.

**Which way it points is fixed too**, and it is the opposite of the way AAS orients the same face. On all 237 corpus ladder traversals whose two nodes differ horizontally, the dot product of the plane with the horizontal `start`->`end` direction is `+1.00` - 165 of them exactly, 43 at 0.99, none below 0.8. The plane points out of the wall, the way the climber steps off at the top. On `mgu3m1`, the corpus's one ladder written in both directions, the *same* vector appears on both links: +1.0 against the climb, -1.0 against the descent. So the field describes the ladder and not the move.

A `LADDER` traversal is also the clearest case of the rule below: its `start` is the source node's origin and its `end` the target's, bit for bit, in **272 of 272**.

#### `start` and `end`

For most types these are the reachability's own endpoints and sit near, but not on, the two nodes. For `LADDER` they *are* the two nodes: 272 of 272 match to the bit. A reader can treat a ladder traversal as carrying no new geometry beyond the plane.

#### `funnel`: a run-up point

`funnel` has **two spellings of unset**: `1e30` in every component on 8353 traversals, and an *all-zero vector* on 1412. The zero form is not a point at the world origin - all 98 of `badlands.nav`'s ledge funnels read `(0,0,0)`, and it accounts for every `WALK_OFF_LEDGE` traversal in the corpus that looked like it carried a funnel. 2746 traversals carry a real point.

Where it is a real point, it is a **run-up position**, and the rule is exact. For every jump-family link the funnel lies on the reverse of the horizontal `start`->`end` axis, at `start`'s own height, a whole number of units behind it:

| link type | distance behind `start` | on-axis | `funnel.z == start.z` |
|-----------|------------------------:|--------:|----------------------:|
| `LONG_JUMP` | 32 (915), 16 (93) | 1008/1008 | 1008/1008 |
| `BARRIER_JUMP` | 8 (959), 32 (78), 16 (61) | 1064/1098 | 1098/1098 |
| `ROCKET_JUMP` | 48 (21), 32 (1) | 22/22 | 22/22 |
| `TRAIN` | 16 (56) | 56/56 | 56/56 |
| `MANUAL_LONG_JUMP` | 32 (20), 16 (7) | 27/27 | 27/27 |
| `MANUAL_BARRIER_JUMP` | 16 (12), 32 (10) | 22/22 | 22/22 |

So the bot backs up and runs at the jump. Two types behave differently:

* **`ELEVATOR`** - the funnel is *another node's origin*, in 510 of 513, and always a **neighbour of the link's source node**, never the source or the target itself. Presumably where to wait for the lift. Which neighbour is not established.
* **`LADDER`** and **`WALK_OFF_LEDGE`** never carry one.

### `edict[]`

1120 records across the corpus, 27 files having none. Each ties a link to a mover's inline brush model and bounding box, so the engine can find the door, plat or train that a link rides.

**`model` is the inline brush model index plus one**, so `0` would mean "no model". All 1120: `model - 1` is an index owned by a brush entity in the matching BSP, every time, and the owner is always a mover or interactive brush - `func_button` 361, `func_plat` 203, `func_plat2` 199, `func_door` 168, `func_explosive` 79, `func_train` 77, `func_door_rotating` 14, then a handful of `trigger_*`, `func_rotating`, `func_wall`, `func_water`.

The box is the mover's brush bounds **grown by 2 units on every axis** - 972 of the 987 measurable records match at exactly 2, and 15 at 1. It is the box at the entity's *live* position, not its brush position: 685 of 987 sit exactly on the brush bounds, and the rest are displaced, because a `func_plat` spawns lowered and a `func_train` spawns at its first `path_corner`.

Edicts are **not** confined to mover link types. By link type: `ELEVATOR` 514, `WALK` 480, `TRAIN` 55, `WALK_OFF_LEDGE` 20, `LONG_JUMP` 20, `CROUCH` 9, `MANUAL_LONG_JUMP` 7, `MANUAL_BARRIER_JUMP` 7, `BARRIER_JUMP` 4, `PIVOT_AND_JUMP` 2, `PUSHER` 2. The 480 on `WALK` links are doors and buttons standing in the path - which is what the `CHECK_DOOR_LINKS` node flag is for.

### `node.origin` spacing

Not a field, but a property a generator has to respect. Nightdive keeps its nodes apart: the closest pair on q2dm1, base64 and q2ctf1 is 33.8, 38.7 and 46.2 units, and **158 of the 174 files keep every pair at 32 or more** - one node radius. The remaining 16 go tighter, down to 17.18 on `security.nav`, so it is a strong convention rather than an invariant.

## Confidence

The layout is not a hypothesis. Four independent checks back it:

1. **The engine's own log agrees.** Loading a nav prints its record counts, and they match the header:
   ```
   Nav Manager: Attempting To Load Version 6 Navigation File bots/navigation/q2dm1.nav
   Nav Manager: Loading 343 Nav Nodes
   Nav Manager: Loading 1100 Nav Links
   Nav Manager: Loading 119 Nav Traversals
   Nav Manager: Using Nav Heuristic of 0.8
   Nav Manager: Loading 2 Nav Edicts
   ```
2. **Round trip is byte-exact on the whole corpus.** `python3 -m tests.roundtrip` parses and re-serialises every file and compares bytes: **174/174 identical**, across 66424 nodes, 224836 links, 12511 traversals and 1120 nav edicts.
3. **An independent implementation reaches the same layout.** q2pro-ng's loader reads the same field order and widths, and MuffMode's `docs-dev/nav-file-format.md` reverse-engineered the same v6 layout separately.
4. **Files generated from scratch pass the same gate**, which is the strongest of the four because it exercises the *writer* against data no hand-authored file produced. `python3 -m tests.roundtrip --dir out/` on a 28-map generated set: 28/28 byte-identical, invariants clean.

The semantic cross-checks, run against the corpus rather than assumed:

* **Ladder plane.** Traversals reached by a `LADDER` link: 264. Traversals with a non-zero fourth vec3: 264. Overlap: 264. All 264 are unit vectors.
* **Team bits.** Flags value `15` occurs in every v4 and v5 file and in no v6 file, exactly as the "yellow and green teams were removed" comment predicts.
* **Edict model.** `model - 1` is a brush model index owned by a mover entity in the matching BSP, on 1120 of 1120 records.
* **Funnel.** The run-up rule above holds on-axis and at `start`'s height for every jump-family traversal in the corpus - 2199 of 2233 on-axis, 2233 of 2233 on height.

Re-run checks 2 and 4 with `python3 -m tests.roundtrip` and `python3 -m tests.roundtrip --dir out/`.

## How this was decoded

Recorded because the same method extends to a future v7:

1. Get ground truth for the counts from the engine log (above).
2. Read the first bytes: magic and version are obvious; the next three u32s match the logged node/link/traversal counts, the following f32 the logged heuristic.
3. Guess a record size for the next array and check the derived fields behave - `firstLink` accumulating by `numLinks` gave the 8-byte node record at once.
4. **Demand that the layout predicts total file size exactly**, on several files with different counts. That pinned the 6-byte link, 48-byte traversal and 30-byte edict records, and later the 36-byte v2 traversal.
5. Generalise to the corpus and round-trip.
6. Only then reach for someone else's implementation to name what you have, and re-verify at least one of its claims against your own data.
