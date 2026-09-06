# Generating nav files

How `kexnav.py generate` turns a Quake II BSP into a NAV3 nav file, why each decision was made, and what it still does not reproduce.

```
BSP  -->  bspc -bsp2aas  -->  .aas  -->  kexnav.convert  -->  .nav
```

BSPC does the hard part. It decomposes the map's empty space into convex areas and runs a **movement simulation** over them - `AAS_PredictClientMovement` and `AAS_HorizontalVelocityForJump` are called at ten sites in `be_aas_reach.c` - to work out which pairs of areas a player can actually get between, and how. The result is a *reachability* per possible move, tagged with a travel type. That classification is the thing floor sampling cannot produce, and it is the whole reason this pipeline exists rather than a tracing one.

Everything after the `.aas` is Python, and deliberately so. The `.aas` is a stable cacheable intermediate: compiling one costs seconds to minutes, converting it costs about a second, so the tuning iterates at Python speed. (Measured over the 28-map arena set: 36 s to convert all of them, of which 14 s is the push-trajectory search - against roughly a minute per map to compile.) It also keeps the C tree unforked - see [Teaching BSPC about Quake II](#teaching-bspc-about-quake-ii-without-patching-bspc).

See the [README](https://github.com/Niehztog/kexnav#usage) for the basic commands, and `python3 kexnav.py generate -h` for every flag.

## The flags that change what comes out

Four flags change the graph itself rather than where it is written. Each default was chosen by measuring it, and each row links to that measurement:

| flag | what passing it does | cost | default, and why |
|------|----------------------|------|------------------|
| `--no-lift-links` | stops describing `func_plat2` and vertical `func_door` / `func_water` to BSPC as `func_plat` | - | **on**, because that one rewrite is where most `ELEVATOR` links come from - [lifts](#func_door-func_plat2-and-func_water-lifts-translated-to-func_plat-on-by-default) |
| `--seed-flood` | seeds BSPC's inside/outside flood from the BSP's own empty leaves | a second compile | **off**: it recovers discarded regions as waypoints but not as routes - [flood seeding](#bspcs-flood-seeding-improved-not-fixed) |
| `--train-links` | describes each `func_train` as a `func_bobbing`, so BSPC computes ride links | a second compile | **off**: about 25 `TRAIN` links emitted per region of connectivity recovered - [`func_train`](#func_train-translated-to-func_bobbing-and-off-by-default) |
| `--door-movers` | presents `func_door_rotating` as `func_door`, so its volume stops being a wall | a second compile | **off**: it opens real passages, yet the nav graph comes out no better connected - [rotating doors](#func_door_rotating-a-real-wall-that-should-not-be-and-it-still-does-not-pay) |

`--spacing` (default 128) and `--min-separation` (default 64) tune node density instead; both are argued for under [Node placement](#node-placement).

A flag that compiles a second variant scores the two and keeps the better, so the output is never worse *by that score* - which is grounded areas and then reachabilities. That is not the same as a better nav graph, and [rotating doors](#func_door_rotating-a-real-wall-that-should-not-be-and-it-still-does-not-pay) is where the difference showed up.

## Coordinate spaces

The one thing that has to be right, and it is a single constant.

BSPC expands every map brush by the player bounding box (`AAS_ExpandMapBrush`, `aas_map.c`), whose `mins.z` is -24. So **AAS space is player-origin space**: a point lies in an open area exactly when a player's origin can be there, and a grounded area's floor face sits at real floor + 24.

**NAV3 space is floor space.** Measured against Nightdive's files, a node origin is **23.47 below the AAS ground face** - 216 of 222 locatable nodes on q2dm1, 138 of 140 on q2dm3, to the hundredth. Corpus-wide, 88% of node origins have a z fractional part of exactly 0.53: floor, plus half a unit, plus a trace epsilon. Traversal `start`/`end` share that space - 21064 of 22528 have the same 0.53 fraction.

```
node.origin.z = aas_ground_face.z - 23.47 = floor + 0.53
```

Every position crossing from AAS to NAV3 loses 23.47 in z, and nothing else changes.

Two consequences worth holding on to:

* **AAS space is already inset from the walls.** A point inside an area is by construction somewhere a player's origin fits, so a node placed inside a ground face needs no clearance test. This is what makes the node placement below sound without a single trace.
* **An entity origin is usually already in AAS space.** A `misc_teleporter`'s origin is a player-origin position, not a floor position: xdm2's three pads at z 128/344/184 have Nightdive nodes at 104.53/320.53/160.53. Which also means the origin lands *on* an area's ground face, where `AAS_PointAreaNum` resolves to the solid side - hence the epsilon in the probe.

## Node placement

### One node per area is not enough

AAS areas are convex, so a flat room is a **single area however large**. Nightdive's own `mals_box` test map is one 320-unit area, and Nightdive gave it 9 nodes. On the real maps this is not an edge case: 51% of q2dm1's floor area and 52% of q2ctf1's sits in areas whose longer horizontal extent exceeds 256 units. Leaving those as one node each puts a single waypoint in the middle of every arena.

So each area's ground face gets a **lattice** at `--spacing` (default 128) laid out on a *global* grid, so adjacent areas' nodes stay aligned. Grid points inside the polygon become nodes; an area too small to contain one falls back to the area-weighted centroid of its ground face. Areas with no ground face at all - liquid areas, and the mover areas a plat's top surface becomes - get a single node at the area centre.

Two properties make this sound with no tracing:

* A grid point inside a ground face is already clear of the geometry, because AAS space is inset by the player box.
* Two points inside one **convex** area have a walkable straight line between them, so the intra-area lattice links (8-neighbour) are correct by construction rather than by assumption.

On `mals_box` this reproduces Nightdive exactly: 9 nodes against 9.

Spacing of 128 rather than a rounder number because it is Nightdive's own density - 343 nodes over q2dm1's 4699305 square units of floor is one node every ~117 units. MuffMode's sampler defaults to 96 and allows 48-256.

### AAS also *over*-segments, so nodes get merged

The opposite problem is just as real. A BSP split leaves slivers of floor - 238 of q2dm1's 588 grounded areas are 64 units or less across and together hold 3.7% of the floor. One node per sliver put 25% to 51% of a generated map's nodes within 32 units of another, some **1.2 units** apart. A bot would dither between them.

Nightdive does not do this. The closest pair of nodes on q2dm1, base64 and q2ctf1 is 33.8, 38.7 and 46.2 units, and **158 of the 174 shipped files keep every pair at 32 or more** - one node radius. (The other 16 go tighter, down to 17.18 on `security.nav`, so it is a strong convention rather than an invariant.)

Hence two merge rules, with two separate justifications. One radius could not carry both:

| rule | radius | why it is safe |
|------|-------:|----------------|
| merge only into a **walk-connected** area | 64 (`--min-separation`) | a `WALK` or `CROUCH` reachability *is* BSPC's finding that a player can get between the two areas, so borrowing its node is sound at any distance |
| merge regardless of connectivity | 32 | below 32 the two points **cannot** be separated by solid: AAS clears every solid surface by the player box - 16 horizontally, 24 above a floor, 32 below a ceiling - so two AAS points with solid between them are at least 32 apart plus its thickness |

The second rule is what actually guarantees the floor on spacing. With only the walk-gated rule, two areas sharing no walk reachability still landed nodes **0.0 units** apart on city64.

64 was chosen by sweeping it against the oracle rather than by taste. Moving from 32 to 64 costs at most 0.7% of the Nightdive nodes covered within one spacing, and cuts node count by a third:

| map | Nightdive nodes | generated at 32 | at 64 | at 96 |
|-----|----------------:|----------------:|------:|------:|
| base64 | 1167 | 2798 | 2040 | 1270 |
| city64 | 1233 | 2463 | 1831 | 1084 |
| q2ctf1 | 435 | 900 | 717 | 483 |

96 started to bite - the share of Nightdive nodes with a generated node within 64 units fell from ~78% to ~63%.

### Which areas get a node at all

Grounded areas are the backbone. Liquid areas come too - Nightdive's files carry 2060 `UNDER_WATER` nodes, so swimming is navigated.

And **any area BSPC gave a reachability to or from**, whatever its flags say. That is not a loosening: BSPC's movement simulation established that a player gets there, which is a stronger statement than a flag. It is also small and it pays. Over the 28-map arena set it adds 55 areas to 53721 and recovers 119 reachabilities that previously had nowhere to attach - **62 of them `ELEVATOR` rides**, because the standing spot on a raised plat is frequently a mover area with no ground face of its own, plus 22 `JUMP`.

What is deliberately left out is the area a climb only *passes through*: flagged `LADDER`, with no ground face and no liquid, it is a slice of mid-air held up by a ladder brush, and a node there is a waypoint no bot can stand on. Nightdive has none - 277 `LADDER` nodes in 66424, one per ladder, every one of them at a foot. The climb over them is put back whole; see [Ladders](#ladders-one-climb-not-a-chain-of-rungs).

An area with no ground face puts its node at the area centre, `mins.z` less 23.47 - which for a raised plat is the plat's own top surface.

### Node flags

Set from what the *place* is: `UNDER_WATER` from the area's contents, `TELEPORTER` and `PUSHER` likewise, `ELEVATOR` where an elevator reachability delivers, and `CROUCH` where `presencetype` lacks `PRESENCE_NORMAL`. `LADDER` is *not* one of them: it goes on the single node at a ladder's foot, set by the climb rather than by the area, because that is what the corpus does and because q2pro-ng's `nav.c` excludes a `LADDER` node from its node searches.

The `CHECK_*` bits are deliberately not set. q2pro-ng groups `CHECK_DOOR_LINKS | CHECK_FOR_HAZARD | CHECK_HAS_FLOOR | CHECK_IN_LIQUID | CHECK_IN_SOLID` as a mask of things the engine re-evaluates at runtime, so there is nothing static for a generator to compute. `DISABLED` is not used by any shipped file.

### Radius

Constant 32, and that is an answer rather than a shrug. Tested for correlation with AAS area extents and there is none: radius-32 nodes sit in areas whose smaller horizontal extent runs from **8 to 336 units**, and q2dm1's four radius-16 nodes sit in a **480-unit-wide** area. It is a hand-tightened editor value. 32 is the value on 63593 of 66424 corpus nodes and the only value MuffMode's generator emits.

One exception, and it is not a guess: **a ladder's foot node gets radius 4**, which every one of Nightdive's 277 `LADDER`-flagged nodes has (276 at 4, one at 12). `Nav_NodeReached` compares the radius against the horizontal distance to the node, so 4 is the engine being told the bot must be *at* the ladder before the climb counts as begun, and 32 is it being told a spot half a lattice cell away will do.

## Links

One reachability becomes one link, with the travel type mapped:

| AAS travel type | NAV3 link type | traversal | note |
|-----------------|----------------|-----------|------|
| `WALK` | `WALK` | no | |
| `CROUCH` | `CROUCH` | no | |
| `WALKOFFLEDGE` | `WALK_OFF_LEDGE` | yes | |
| `JUMP` | `LONG_JUMP` | yes | funnel 32 back |
| `BARRIERJUMP` | `BARRIER_JUMP` | yes | funnel 8 back |
| `ROCKETJUMP` | `ROCKET_JUMP` | yes | funnel 48 back |
| `ELEVATOR` | `ELEVATOR` | yes | plus a nav edict |
| `FUNCBOB` | `TRAIN` | yes | plus a nav edict. Only reached with `--train-links`, which is what makes BSPC emit this travel type on a Quake II map |
| `LADDER` | `LADDER` | yes | not one for one: the whole chain becomes one link, [below](#ladders-one-climb-not-a-chain-of-rungs) |
| `TELEPORT` | `TELEPORT` | no | |
| `JUMPPAD` | `PUSHER` | no | BSPC never emits this one on a Quake II map; the links are synthesised in the converter, [below](#quake-iis-push-triggers) |
| `SWIM` | `WALK` | no | NAV3 has no swim type; Nightdive joins underwater nodes with `WALK` and marks them `UNDER_WATER` |
| `WATERJUMP` | `BARRIER_JUMP` | yes | "jump out of the water" is a barrier climb |
| `BFGJUMP`, `GRAPPLEHOOK`, `DOUBLEJUMP`, `RAMPJUMP`, `STRAFEJUMP` | - | - | dropped: Q3 moves with no NAV3 type and no Quake II move behind them |

Whether a type carries a traversal is **per type, not "anything but WALK"** - see [FORMAT](https://github.com/Niehztog/kexnav/wiki/FORMAT#linktype-nav_link_type_t). Endpoints snap to the node nearest the reachability's own `start`/`end` within each area, so a link lands on the right node in an area holding several.

Where two reachabilities collapse onto the same node pair, the cheaper wins, using BSPC's own `traveltime`. The corpus has no duplicate node pair.

Link flags are `TEAM_RED|TEAM_BLUE` - the value on 179776 of 191714 v6 links, and the plurality for every type. AAS carries team restrictions as `NOTTEAM1`/`NOTTEAM2` exclusions in the top byte of `traveltype`, and those clear the corresponding bit; the correspondence (AAS team 1 = red) is inferred, but only arises on team-locked doors.

### Traversals and the funnel

`start` and `end` come straight from the reachability, less 23.47 in z. The funnel is the interesting one, and it was an open question until it was measured: for the whole jump family it is a **run-up point**, a whole number of units behind `start` along the reverse of the horizontal `start`->`end` axis, at `start`'s own height. Exact in the corpus - 1008/1008 on-axis for `LONG_JUMP`, 1064/1098 for `BARRIER_JUMP`, 22/22 for `ROCKET_JUMP`, 56/56 for `TRAIN`, with `funnel.z == start.z` every time. The full table is in [FORMAT](https://github.com/Niehztog/kexnav/wiki/FORMAT#funnel-a-run-up-point).

`LADDER` and `WALK_OFF_LEDGE` funnels are left unset, which is what Nightdive does. `ELEVATOR`'s is left unset too, and that one *is* a gap: Nightdive points it at an adjacent node's origin in 510 of 513 cases, but which neighbour is not established.

A `LADDER` traversal is the exception to "`start` and `end` come straight from the reachability" - see the next section.

### Ladders: one climb, not a chain of rungs

BSPC reports a ladder as a **chain**: `AAS_Reachability_Ladder` walks pairs of ladder areas that share a face edge and writes one reachability per pair, 64 units of climb each, in both directions, plus a `TRAVEL_JUMP` onto the bottom rung and a `TRAVEL_WALKOFFLEDGE` off the top. Taken one for one that produced 1244 `LADDER` links over the stock maps against Nightdive's 272, with 40% of them pointing *down* and some pointing sideways.

The corpus says the format wants something else. Over all 272 shipped ladder links:

* **`traversal.start` equals the source node's origin and `traversal.end` the target's, to the last bit, in 272 of 272.** The traversal is not an independent path; it restates the two nodes.
* the source node carries `LADDER` in 254 and the target does not in 246, at radius 4 and 32 respectively;
* 269 of 272 go **up**, 268 of 270 source nodes have exactly one ladder link, and 262 have no reverse link at all.

That first one is why bots got stuck. A chunk boundary is a position in mid-air on the ladder, so snapping it to the nearest node put the traversal's `start` a median 50 to 80 units - and up to 368 - from the node the bot is standing on when the link is taken. A climb that begins somewhere the bot is not cannot be executed.

So the chain is collapsed. Reachabilities are grouped into one **column** per physical ladder - same wall plane, endpoints within 48 units horizontally - and each column yields exactly one link:

* the **foot** is the lowest `start` of the column dropped to the floor beneath it, and the **top** is the highest `end` dropped to the floor it steps onto. Both scans probe sideways off the ladder face first, at 0, +-4, +-8, +-16, +-24 units, because the endpoints BSPC hands over sit *on* the face and `AAS_PointAreaNum` asked about a boundary plane answers with the solid side. Both signs, because which side of the face is open is not knowable from the plane: on q2dm2 the free space is on the normal's far side, on badlands the near one.
* the two ends become **dedicated nodes** unless an existing one is already within 16 units at the foot or 64 at the top. Nightdive's own foot nodes are dedicated in the same way - the nearest other node is a median 80 units off, minimum 17.2 - and 126 of the 270 have no link but the climb and one walk back.
* the foot gets `LADDER` and radius 4; the traversal is written as the two node origins.

Measured against Nightdive over the 193 stock maps: 476 columns resolve, and **181 of Nightdive's 272 ladder links have a generated foot within 96 units of theirs, at a median of 19**. The surplus is real ladder surface BSPC found and a hand author skipped. The shortfall is mostly a column whose foot or top has no floor anywhere in the AAS, counted with its reason in `Stats.ladders_unresolved`.

**The plane is the field the climb is steered by, and AAS hands it over backwards.** Nightdive's convention is measured: on all 237 corpus ladder traversals whose two nodes differ horizontally, the plane's dot product with the horizontal `start`->`end` direction is `+1.00` - it points the way the climber steps off, out of the wall. `AAS_Reachability_Ladder` orients the same face the other way, reaching its step-off with `VectorMA(end, -15, plane1->normal, end)`, and measured against BSPC's own reachabilities the dot product comes back `-1.0` on 619 of 621 upward ones. So the face normal is signed here from the two resolved points rather than taken as AAS gives it.

**Getting back down** is left to the map, again following the corpus: a bot descends by walking off the top, and on 268 of the 272 shipped ladders the foot is still reachable from the top by some other route. Where it is not, one reverse link goes in - 24 of the arena set's 324 climbs, both times on a map whose shaft has no stairs. `mgu3m1` is the corpus's one bidirectional ladder and settles how to write it: both source nodes flagged `LADDER` at radius 4, and **the same plane vector on both**, its dot product with the direction of travel +1.0 going up and -1.0 coming down. The field describes the ladder, not the move.

Over the 28-map arena set the reshaping takes 1433 `LADDER` links to 348, every one of which round-trips, and takes the number of disjoint islands in the graph **down by 24** - the mid-air rungs were forming small components of their own. The largest mutually reachable component moves by -53 nodes in 41139, and all but a handful of those are the rungs themselves.

### Nav edicts

Emitted for `ELEVATOR` and `TRAIN` links. The model number comes straight out of the reachability - BSPC packs the mover's inline brush model into `facenum` for exactly those two travel types - plus one, and the box is the brush bounds grown by 2 units. See [FORMAT](https://github.com/Niehztog/kexnav/wiki/FORMAT#edict).

## Teaching BSPC about Quake II, without patching BSPC

The roadmap expected two C patches. Neither was needed: every gap turned out to be solvable by rewriting the BSP that BSPC is handed, which is why BSPC itself is unmodified. Six such rewrites live in `kexnav/bsp.py`, all going through one repacker so they compose.

| rewrite | what it gets BSPC to see | default | why |
|---------|--------------------------|---------|-----|
| `strip_for_bspc` | maps whose lightmaps exceed its 1997 limits | always | [lump limits](#bspcs-1997-lump-limits-stripped-in-python) |
| `drop_nofill` | maps its entity flood leaks out of | always | [`_nofill`](#_nofill-entities-dropped-because-bspc-floods-from-them-anyway) |
| `add_movers(lifts=True)` | `func_plat2` and vertical `func_door` / `func_water` as `func_plat` | on | [lifts](#func_door-func_plat2-and-func_water-lifts-translated-to-func_plat-on-by-default) |
| `add_movers(trains=True)` | `func_train` as `func_bobbing` | `--train-links` | [`func_train`](#func_train-translated-to-func_bobbing-and-off-by-default) |
| `mark_doors_as_movers` | `func_door_rotating` / `func_door_secret` as `func_door` | `--door-movers` | [rotating doors](#func_door_rotating-a-real-wall-that-should-not-be-and-it-still-does-not-pay) |
| `add_flood_seeds` | disjoint volumes its entity flood misses | `--seed-flood` | [flood seeding](#bspcs-flood-seeding-improved-not-fixed) |

The pattern generalises, and why it works is worth stating: BSPC's gaps are nearly all *recognition* gaps rather than capability gaps. It already simulates the movement; it just matches on Quake III's classnames. Presenting a Quake II entity in Quake III's vocabulary reuses that simulation instead of reimplementing it, and BSPC's own filters then reject whatever the geometry does not support.

Neither `add_movers` rewrite adds an `origin` key, so neither can seed `FloodEntities` and neither can change BSPC's inside/outside decision - the area graph comes out identical to the plain compile with only the reachability count moving, verified on twelve maps. That is what lets `kexnav.py generate` take the first rewrite that compiles rather than compiling twice and comparing, so a map costs one compile. The other two rewrites *do* change the area graph on purpose, so they are compiled alongside and scored.

The trap to know about: **never give a synthetic entity an `origin` key.** `FloodEntities` (`portals.c:843`) seeds from any entity that has one, so a key holding a geometric offset seeds from the void and BSPC reports `**** leaked ****` and writes nothing at all. Encode the offset in a duplicate brush model's bounds instead.

### `func_door`, `func_plat2` and `func_water` lifts: translated to `func_plat`, on by default

`AAS_Reachability_Elevator` compares the classname against `"func_plat"` with `strcmp`. Three very common Quake II movers are the same thing geometrically and get no ride reachability because of that one comparison:

* **`func_plat2`**, the Rogue variant. `pos1` is the brush position, `pos2` is below it - identical to `func_plat` except that its `lip` defaults to 0 rather than 8, and when `height` is given it subtracts the lip where `func_plat` does not. Nightdive's own files hang **199 `ELEVATOR` links** off one. (It never calls `G_SetMovedir`, so its `angle` key is decorative and it always drops straight down.)
* **a vertical `func_door`**, which is how Quake II builds a great many lifts. `angle` -1 opens upward from the brush position, -2 downward; the travel is `size.z - lip` with `lip` defaulting to 8. Nightdive hangs **78 `ELEVATOR` links** and 7 `TRAIN` links off one.
* **a vertical `func_water`**, which `SP_func_water` builds as a door in every respect that matters here - same `G_SetMovedir`, same `|movedir . size| - lip` travel - differing only in that its `lip` defaults to 0. **78 of the retail pak's 117** are vertical, and 2 of the arena set's 4; Nightdive's own nav edicts name a `func_water` too.

Every vertical mover in both corpora selects its direction with the `angle` key rather than `angles` - 1345 `func_door`, 78 `func_water`, 49 `func_plat2`, none the other way - so reading `angle` alone is not a shortcut, it is the whole population.

`kexnav.bsp.plat_lift_entities` works out each mover's travel and top position, and `add_movers` emits a `func_plat` describing it - referencing a duplicate brush model where the bounds need raising (a door that opens upward) or correcting (a mover whose walkable face is not its box top, the same ride surface the train section explains).

**Most vertical doors are doors, not lifts** - 1345 of the pak's 2557 are vertical while Nightdive treats about 85 as ridable - and nothing here tries to tell them apart, because BSPC already does. Its elevator pass wants a grounded or swimmable area near *both* plat positions, and a door that retracts into a ceiling has nothing walkable at the top.

**Why this one is on by default.** Measured on 25 maps where Nightdive hangs a ride link off one of these movers:

| | before | after |
|---|---:|---:|
| Nightdive `ELEVATOR`/`TRAIN` links reproduced, of 216 | 12 | **136** |
| otherwise-unreachable regions recovered, of 136 | - | **69** |
| ride links generated | 20 | 250 |

Agreement with Nightdive goes from 6% to 63%, half the unreachable regions come back, and the link count lands *near* Nightdive's 216 rather than several times it. On one 28-map community set it adds 97 `ELEVATOR` links - 390 to 487 - with the node count and every other link type unchanged. Turn it off with `--no-lift-links`.

### `func_door_rotating`: a real wall that should not be, and it still does not pay

`AAS_PositionBrush` (`aas_map.c:705`) assigns `CONTENTS_MOVER` - which *replaces* `CONTENTS_SOLID`, so the volume stops being a wall and becomes an ordinary area flagged as occupied by a mover - to exactly one classname: `func_door`. Every other brush entity keeps its solid contents, so BSPC bakes it into the AAS as a permanent wall wherever the compiler left it.

For `func_door_rotating` that is plainly wrong. It swings out of its own volume; it is a doorway, and there are **448 of them across 106 maps** (plus 13 `func_door_secret`, and more again across community maps). Renaming the classname to `func_door` - a byte substitution on the exact pair `"classname" "func_door_rotating"`, which every one of the 477 occurrences in the two corpora uses - gets BSPC to treat their volume the way it already treats a sliding door's.

**And it opens real passages.** Compiled both ways over seven maps:

| map | grounded areas | reachabilities |
|-----|---------------:|---------------:|
| `xsewer1` | 1110 -> **1272** | 5952 -> **7001** |
| `jail4` | 1759 -> **1802** | 8404 -> **8950** |
| `rhangar2` | 1343 -> **1394** | 5425 -> **5712** |
| `boss1` | 754 -> 750 | 3089 -> 3061 |

**But it does not pay off at the nav level, so it is off by default.** Those extra areas and reachabilities are largely *inside* the door volumes, and once the converter has merged nodes the graph that comes out is no better connected:

| | off | on |
|---|---:|---:|
| connected components over seven maps | 60 | 64 |
| Nightdive node pairs mutually reachable | 53.2% | 52.5% |
| `rsewer2` largest component | 370 | 321 |

Node coverage of Nightdive's own nodes stayed flat or slipped by a node or two, and spawn coverage did not move. The rewrite is kept behind `--door-movers` because the underlying finding is real and someone testing in-game could judge it properly, but nothing measured here justifies turning it on blind.

It also exposed a limit of how the variants are scored. `compile_best_aas` ranks them on grounded areas then reachabilities, both of which the door rewrite improves - so on `rsewer2` and `rhangar2` it *selected* the variant that made the nav worse. An AAS-level score is a poor proxy for nav quality, and closing that gap needs the converter in the loop.

**What is still out of reach.** A rotating door's own travel is an arc about an origin brush, and neither `func_plat` (straight down) nor `func_bobbing` (straight along one axis) describes an arc - so the 2 `ELEVATOR` and 1 `TRAIN` link Nightdive hangs off one cannot be generated. Nor can `func_button` used as a lift (8 and 2 links), or the *horizontal* movers `q64/core` rides nine times.

### `_nofill` entities: dropped, because BSPC floods from them anyway

`_nofill` is the key a mapper sets on an entity that sits **outside** the sealed world, telling the compiler not to decide what is inside the map from it. Quake II's own qbsp honours it. BSPC's `FloodEntities` (`portals.c:843`) does not - it floods from every entity with a non-zero origin, full stop - so one such entity is enough to make it report

```
------ FloodEntities -------
WARNING: entity reached from outside
**** leaked ****
```

and write no `.aas` at all. `ware1` carries ten `path_corner`s marked this way: the plain compile leaks, and only the `-nocsg` retry produces anything.

Dropping those ten entities lets it compile plainly, which is the point - `-nocsg` is a fallback that costs about 10% of the grounded areas:

| ware1 | nodes | links | usable areas | coverage |
|-------|------:|------:|-------------:|---------:|
| before, via `-nocsg` | 885 | 3315 | 1340 of 3321 | 98.3% |
| after, plain compile | 814 | 2986 | 1232 of 2958 | **98.7%** |

A small gain in coverage and a real one in not depending on the fallback. Three maps in the retail pak carry `_nofill` at all: `ware1`, `rmine1`, `q2dm5`.

The rewrite is textual, so every other byte of the entity lump survives: the converter reads this same rewritten BSP back for its edicts and its train segments.

### BSPC's 1997 lump limits: stripped in Python

`Q2_LoadBSPFile` copies every lump into a fixed-size array and calls `Error()` on overflow, so 46 of the rerelease's maps are refused outright:

```
ERROR: Q2_LoadBSPFile: exceeded max size for lump 7 size 7763148 > maxsize 3276800
```

Lump 7 is the lightmaps, against `MAX_MAP_LIGHTING` of 0x320000 - a 1997 budget against a 2023 remaster. Nothing in AAS generation reads lightmaps or vis, so `kexnav.bsp.strip_for_bspc` empties those lumps and repacks the file before handing it over. **BSPC goes from 153 to 199 of the 222 rerelease maps, with no C change.**

What is left out is genuine: the 12 `QBSP`-ident maps (all `mgu*`), and 11 over the `texinfo`/`brushsides`/`brushes` limits - all stock rerelease maps, not community ones.

Those 199 are the maps BSPC will *load*. 193 come out the far end with a usable `.aas`, which is the number `kexnav.py check --all` reports; the six that do not fail later in the compile.

### BSPC's flood seeding: improved, not fixed

BSPC decides which of its leaves are "outside" by flooding from **entity origins** (`FloodEntities`, `portals.c:843`) and filling whatever the flood did not reach. It floods the *expanded* brush tree, where an entity close to a surface sits inside solid and places no seed - so a region whose only entities are lights on its walls can be discarded wholesale.

`mals_ladder_test` shows it plainly. Its rooms are joined only by teleporters and are therefore disjoint volumes; BSPC keeps one and fills the other, 57 of 110 non-solid leaves filled, producing an AAS that covers x -416..16 of a map spanning -432..400. Compile the same map with `-nocsg` and it keeps the *other* volume, x -416..304.

`kexnav.py generate --seed-flood` adds a point entity at each of the BSP's own empty leaf centres before handing it over - authoritative "inside" positions, since Quake II's compiler already ran its own fill. Because seeding can also *break* a compile (on `q2dm3` a seed reaches the outside node and BSPC reports a leak), the option compiles both ways and keeps whichever AAS has more grounded areas, so the result is never worse than the plain compile.

Measured: `mals_ladder_test` 10 grounded areas -> 19, `q2dm1` 588 -> 611 with 60 more reachabilities, `q2ctf1` 849 -> 854, `q2dm3` unchanged (the plain compile wins).

Measured where it counts. On the twelve worst-covered stock maps, coverage of Nightdive's nodes goes from **85.2% to 90.9%**; over a wider sample of 40 - those 24 worst plus 16 already at or near 100% as a control - from **91.8% to 94.2%**, **never worse on any map**, for 2.6% more nodes and one extra compile each. Spawn coverage over the same 40 goes 93.1% to 93.5%, also never worse.

**But the recovered geometry comes back disconnected**, and that is the reason it is still off by default:

| | 40 stock maps | 28 arena maps |
|---|---|---|
| Nightdive-node coverage | 91.8% -> **94.2%** | no oracle |
| spawn coverage | 93.1% -> 93.5% | 885/919 -> **885/919** |
| nodes | 25707 -> 26377 | 41340 -> 41821 |
| islands | 250 -> **340** | 263 -> **301** |
| largest mutually reachable component | 9340 -> **9340** | 12331 -> **12331** |

The largest component is identical on **all 68 maps measured**, and the extra nodes arrive as new islands. That follows from the mechanism: a region BSPC's flood could not reach is a region its reachability pass cannot join to the rest either, so seeding restores the waypoints without restoring the route. A bot already inside such a region gains navigation - four more stock spawn points do - but a bot in the main graph still cannot path there.

On the arena set it buys nothing measurable at all: not one spawn, not one node in the reachable component. So the arena files are generated without it.

That is the honest shape of the option. It raises the number this project is measured by, and on the evidence so far it does not raise what a bot can do.

### `func_train`: translated to `func_bobbing`, and off by default

BSPC has no idea what a `func_train` is. It handles Quake III's `func_bobbing` - a brush oscillating along one axis - and computes the ride reachabilities for it in `AAS_Reachability_FuncBobbing`, using the same movement simulation it uses everywhere else. A two-corner Quake II `func_train` *is* that. So `--train-links` describes each train to BSPC in those terms and lets BSPC decide, rather than reimplementing the ride.

**The translation.** BSPC takes the mover's box as `model.mins/maxs` plus the entity's `origin`, calls its centre `mid`, and oscillates `mid` by `height` along the axis `spawnflags` selects - 1 for x, 2 for y, neither for z. So a segment between two `path_corner`s becomes a `height` of half the distance travelled and a box whose centre is the travel midpoint. A train with more than two corners becomes one segment per consecutive pair plus the pair that closes the loop; 85% of the 4242 segments in the retail pak are axis-aligned and translate, and a diagonal or curving move is dropped because there is no `func_bobbing` equivalent.

Two things had to be got right, and both were found by measuring against Nightdive's files rather than by reading code.

**The offset cannot go in an `origin` key.** That is how a real `func_bobbing` would express it, but `FloodEntities` (`portals.c:843`) seeds BSPC's inside/outside decision from *any* entity with a non-zero `origin`, and a bobbing entity's origin is a geometric offset rather than a position in the map - so it seeds from the void, and BSPC reports `**** leaked ****` and writes nothing at all. With the `origin` form the compile failed on `badlands`, `boss1`, `cool1`, `fact1` and `fact2` - five of the first six maps tried. The offset therefore goes into the bounds of an **appended duplicate brush model** that shares `headnode`, `firstface` and `numfaces` with the original, so the entity needs no `origin` key at all and seeds nothing. `kexnav.bsp.canonical_model` maps a duplicate back to the real model, which is what a nav edict has to carry.

**The rider does not stand on `maxs.z`.** BSPC puts them 24 above it, which for a Quake II train is often the roof of a *car* - a hollow box whose walkable floor is a face well inside it. `kexnav.bsp.model_ride_surface` reads the model's faces and takes the **lowest upward-facing** one, the floor you walk in onto; a plain slab platform has only its top and is unaffected. That single substitution is what makes the links land where Nightdive's are: q2dm2's train spans z 616..792 with upward faces at 636, 648, 752 and 792, and 636 + its spawn offset of 4 + the player's 24 - 23.47 = **640.53**, Nightdive's node z for that train to the hundredth. Before the fix the same links came out 150 units high, and q2dm3's closest generated pair went from 1038 units away to 55.

**Why it is off by default.** Measured against Nightdive's own files on the 19 maps with `TRAIN` links that compile:

| | |
|---|---|
| Nightdive `TRAIN` links examined | 54 |
| reproduced within 192 units | 13 |
| unreachable without a `TRAIN` link | 35 |
| ... of those, recovered | 6 |
| `TRAIN` links generated | 334 |
| joining otherwise-separate components | 4 |

And on one 28-map community set, the eight maps with a `func_train`: 26 links across two of them, one component joined on one map, and **no change to spawn coverage on any of them**.

So it emits about 25 links per region of connectivity recovered, reproduces a quarter of Nightdive's, and buys the target maps almost nothing. Every link is gated by BSPC's own geometry - it requires a real ledge at the ride surface's height at *both* extremes of the travel, which is why `fact2`'s 326 translatable segments yield zero links - so the links are not arbitrary. But a `TRAIN` link the bot cannot actually execute means it waits for a mover that never arrives, and nothing here has been tested in the running game. Given that, and given the 6:334 ratio, the flag stays off.

Nightdive was far more selective for what looks like the same reason: 88 of the corpus's maps have a `func_train` and **68 of them have no `TRAIN` link at all**.

**What it does not cover.** `TRAIN` is not a `func_train`-only link type in Nightdive's files - of the 56, 45 belong to a `func_train`, 7 to a `func_door`, 2 to a `func_button` and 1 to a `func_door_rotating`, and one map, `q2dm6`, has a `TRAIN` link with no `func_train` in it anywhere. Doors and buttons used as lifts are described by `angle`/`lip`/`distance` rather than by path corners and would need their own translation.

## What the converter simulates instead

Two Quake II entities cannot be described to BSPC at all, and both fail the same way: the rewrite they would need carries an `origin` key, and an `origin` on a synthetic entity seeds `FloodEntities` from the void, the trap [the previous section](#teaching-bspc-about-quake-ii-without-patching-bspc) warns about. So the converter does their work itself, in Python, after the compile.

That is affordable because of the coordinate identity: **AAS space is player-origin space**, so stepping a point through it and asking `AAS_PointAreaNum` where it is amounts to a swept box test that BSPC has already paid for. Neither of these needs a trace and neither needs the BSP's collision hulls.

### Quake II's teleporters

`AAS_Reachability_Teleport` looks for Q3's `trigger_teleport`, or a `trigger_multiple` aimed at a `target_teleporter`, and additionally requires the source area to carry `AREACONTENTS_TELEPORTER` - which comes from a *brush's* contents. Quake II's teleporter is the **point** entity `misc_teleporter`: no brush at all, its trigger spawned at runtime. BSPC therefore reports **zero** teleport reachabilities wherever one is used - including the stock maps q2ctf1 and q2ctf4. Across one 28-map community set built almost entirely around teleporters, 346 `misc_teleporter` entities lose their reachability this way.

But a teleport needs no physics. It is an entity lookup plus two `AAS_PointAreaNum` calls, and a NAV3 `TELEPORT` link carries **no traversal at all** - 0 of the corpus's 54 do. So the converter does it, from the BSP's own entity lump: `misc_teleporter` or `trigger_teleport`, `target` matched to a `targetname`, the pad's area for the source and the landing point for the destination. `teleporter_touch` puts the player at `dest->s.origin` with `origin[2] += 10`, so that is where the landing probe starts, falling until it finds a grounded area the way BSPC's own code traces down 64 units.

Measured against Nightdive on 15 stock maps: **34 links against Nightdive's 42, 33 of them matching Nightdive at both ends within 128 units.**

Teleporters land outside AAS space often enough to matter - a pad in a recess under 32 units wide vanishes when the brushes are expanded, and a `misc_teleporter_dest` is routinely placed in open air. For those a node is **synthesised at the entity origin**, which is exactly where Nightdive's own node is: q2ctf1's pad at (-320, 288, -56) is solid at every height in AAS, and Nightdive's node 249 sits at (-320.69, 281.90, -79.47) - the pad less 23.47, to the unit. The node is then walk-linked to its nearest neighbour, and *that* link is inferred rather than derived, since nothing here can trace. The count is reported.

Some mods also resolve a fraction of their teleporters through game-mode-specific logic at runtime rather than a fixed `target`, so no offline tool can pair them - one 28-map set left 73 of 349 teleporters this way. Those are counted, not warned about.

### Quake II's push triggers

The same shape of problem as the teleporters, and the larger one. BSPC *does* recognise `trigger_push` - `aas_map.c` gives its brush `CONTENTS_JUMPPAD`, so the pad's areas come out correctly flagged and the nav nodes on them already get `PUSHER` - but `AAS_GetJumpPadInfo` then derives the launch velocity from a **target entity's origin**, the way Quake III builds a jump pad. Quake II's `trigger_push` has no target: `trigger_push_touch` sets `other->velocity = movedir * (speed * 10)`, with `movedir` from the direction `angle` selects. So BSPC prints *"trigger_push without target entity"* and emits nothing - on all **80** push triggers of the 28-map arena set and all **76** in the retail pak.

The BSP rewrite that would fix it is precisely the one that cannot be made: BSPC reads the target's position with `AAS_VectorForBSPEpairKey(ent2, "origin", ...)`, and that `origin` key is what leaks the compile. So the trajectory is stepped here instead - 8-unit steps, against the 32 units of clearance AAS guarantees around any solid.

Two models, because Quake II has two push idioms and `AAS_Reachability_JumpPad` already distinguishes them:

* **Aimed.** While the origin is still inside the trigger's volume the push is re-applied every frame, so a tall shaft carries a player up at a constant speed rather than launching them; outside it, only gravity acts, because Quake II's air acceleration does nothing for a player not pressing a direction. The landing is where the point stops being in an area.
* **Steered.** A pad within `PUSH_AIR_CONTROL_MAX_HORIZONTAL` = 100 of vertical does not go anywhere on its own - Quake II's push *replaces* the velocity, so a straight-up pad drops you back on itself. Nightdive's own `mgdm1` nonetheless hangs four `PUSHER` links off three vertical pads, two of them from one pad to two different ledges. The player steers. So for those, `AAS_HorizontalVelocityForJump` is reproduced exactly (`be_aas_move.c:1034`) and asked, of every ground face above the pad, what horizontal speed reaching it would need; anything under 150 - BSPC's own bound at `be_aas_reach.c:3714` - is then re-simulated with that steering and kept only if it really lands there.

  Air control is real in Quake II despite `sv_airaccelerate` defaulting to 0: `PM_AirMove` falls through to `PM_Accelerate(wishdir, wishspeed, 1)` (`p_move.cpp:919`), which reaches 150 units/s well inside a pad's flight.

The source node is found by walking the pad's column in 4-unit steps for the first area that can hold one - not a fixed ladder of probes, because on `mgdm1` one pad's only standable slice is eight units thick and an 8-unit walk stepped straight over it - and falling to the floor beneath the trigger when the volume itself holds none, which is how a shaft's is usually built.

A shaft has two useful answers and both are taken: where the *ride* ends, and where the flight after it does. On a thin pad they are the same place and the node-level check drops the duplicate; on a tall one they are 350 units apart.

Measured: **47 links across the 28-map arena set** from 80 triggers, and 13 on `mgdm1` alone against Nightdive's 4, two of which land within 50 and 83 units of Nightdive's own. What does not resolve is counted with its reason in `Stats.pushers_unresolved` rather than warned about: of the arena set's 80 triggers, 8 have a volume BSPC lost entirely, 1 lands nowhere at all, 1 sits too far from any node, and 42 move a player less than one node apart - a wind effect, not a route.

One shape stays out of reach, and it is a node-placement limit rather than a push one: **a shaft that is a single AAS area gets a single node**, because the lattice is horizontal and a 350-unit updraft is one convex volume with one ground face. `hangar2` and `rhangar2` are both that, and both come out with the ride landing where it started. The connection is not lost - BSPC's own reachabilities out of that area still hang off the same node - but it is described as a rocket jump rather than a ride.

## BSPC operational quirks

All three cost time to rediscover, so they are handled in `kexnav/cli/generate.py` and recorded here. The first two are harmless once you know them:

* **A long filename argument smashes the stack.** It goes into a fixed-size buffer and BSPC dies before printing anything, so it is always invoked as `cd <dir> && bspc -bsp2aas <basename>`.
* **The 64-bit build aborts at exit** with a stack-protector failure *after* writing a complete, byte-identical `.aas`. The return code is not evidence of anything; whether the file appeared is.

And one real failure with a workaround:

* **Brush chopping can fake a leak.** At least one real, long-shipped map aborts with `WARNING: entity reached from outside` / `ERROR: **** leaked ****` on a plain compile, and compiles cleanly with `-nocsg`. So `compile_aas` retries with `-nocsg` rather than giving up. It stays a fallback because it costs coverage - on maps that compile cleanly either way, the plain pass measures about 10% more grounded areas and reachabilities than `-nocsg` does.

## Map names keep their directory, and the cache keys on it

Not a BSPC problem - this one was ours. `maps/q64/command.bsp` is loaded as `q64/command`, and the engine looks for its navigation at `bots/navigation/q64/command.nav`; **33 of Nightdive's own 174 nav files sit in a subdirectory** for exactly that reason. Both CLIs used to key their `.aas` cache, and `generate` its output file, on the *basename*.

Six basenames in the retail pak belong to two different maps:

```
command -> command, q64/command      fact2 -> fact2, old/fact2
lab     -> lab,     q64/lab          fact3 -> fact3, old/fact3
ware1   -> ware1,   old/ware1        fact1 -> fact1, old/fact1
```

One of each pair overwrote the other's cache entry, so `check` graded a generated file against the *other* map's hand-authored one - which is how `ware1` once measured 61.5% coverage on `old/ware1`'s area graph. Worse, `generate --deploy` wrote `bots/navigation/command.nav` for `q64/command`, which the engine would never load and which shadows `baseq2`'s own `command.nav`.

Both now carry the pak-relative name through, and the cache mirrors the pak's layout.

## How a generated file is checked

Three gates, in increasing strength:

1. **`kexnav.validate`** - the structural rules all 174 shipped files satisfy, run on every generated file before it is written. One implementation, shared with `python3 -m tests.roundtrip`, so a generator cannot be held to a weaker standard than the corpus.
2. **`python3 -m tests.roundtrip --dir out/`** - the generated files fed back through the reader and writer. On a 28-map set generated from scratch: 28/28 byte-identical, invariants clean. This is a dev-only gate (see `tests/`) that exercises the *writer* against data no hand-authored file produced.
3. **`kexnav.py check`** - the oracle. Coverage, density, link-degree and link-type comparison against Nightdive's file for the same map, plus the gaps listed below.

## One nav file in the corpus is not an oracle

`bots/navigation/mgu1m3.nav` was built for a **different revision** of `maps/mgu1m3.bsp`. 126 of its 263 nodes sit outside the BSP's own world bounds - they reach x 1535 and y 3188 where the map itself stops at 160 and 2864 - so no generator could ever cover them. It is the only such pair: checked across all 174 shipped files against the BSP of the same name, every other one has zero nodes outside.

Left in, it was the single worst map in the coverage ranking at 27.4% and contributed 191 of the corpus's 2227 missed nodes, which is a measurement artefact rather than a result. `kexnav.py check` now detects the condition and reports the map separately instead of grading it. See `kexnav.cli.check.ORACLE_TOLERANCE`.

## Known gaps

Kept as data in `kexnav.convert.GAPS`, so `kexnav.py check` prints them and the list cannot quietly rot.

| field or behaviour | what Nightdive does instead |
|--------------------|----------------------|
| `node.radius` | constant 32; Nightdive hand-tightens 4% of nodes, and the value does not correlate with anything in the AAS |
| `ELEVATOR` `traversal.funnel` | left unset; Nightdive points it at an adjacent node's origin (510 of 513), which node being unexplained |
| nav edicts on `WALK` links | not emitted; Nightdive has 480. The AAS *does* say which mover a link crosses - a `func_door`'s volume becomes an area whose contents carry its brush model number - but that is not what Nightdive's records are. Measured over the corpus: 40 of 43 `WALK` edicts name an entity the link never passes through, and the owners are `func_button` 27 and `func_explosive` 8 rather than doors. They mark the thing to press or shoot, which needs route reasoning a converter does not do |
| `TRAIN` links | not emitted unless `--train-links`; see above for the measured cost and benefit |
| push triggers outside the AAS | a `trigger_push` whose volume BSPC lost, or whose landing has no node, yields nothing. Counted with the reason in `Stats.pushers_unresolved` |
| push links up a shaft that is one AAS area | not emitted; the node lattice is horizontal, so a 350-unit updraft holds a single node and the ride has nowhere to land but where it started. The connection survives as BSPC's own reachabilities off that node |
| teleport pads outside AAS space | a node is synthesised at the entity origin and walk-linked to its nearest neighbour. The position matches Nightdive's to the unit; the walk link is inferred |
| `PIVOT_AND_JUMP`, `MANUAL_*` link types | not emitted; they are editor-authored variants of moves BSPC reports as the plain type, and the corpus offers no rule separating them. `MANUAL_BARRIER_JUMP`'s geometry is `BARRIER_JUMP`'s (horizontal median 98 against 77, height 34 against 32), and `MANUAL_LONG_JUMP`'s p10-p90 spread sits inside `LONG_JUMP`'s. 450 links across 174 maps |
| `node.flags` `CHECK_*` bits | not emitted; a runtime re-evaluation mask, so there is nothing static to compute. Measured rather than assumed for `CHECK_FOR_HAZARD`, the one that looks derivable: of Nightdive's 27 in a 40-map sample only 6 sit in a lava area, and 13 sit in an area with no hazard contents at all - against 1764 lava and slime areas in those maps |
| nodes inside lava and slime | emitted like any other liquid area - 266 of the arena set's 41340 nodes, 154 of 33906 over 40 stock maps. The nodes carry `UNDER_WATER` and the AAS knows the contents, but NAV3 has no equivalent of the travel-flag avoidance weight BSPC's own router applies, and dropping the areas would cut reachability rather than add it |
