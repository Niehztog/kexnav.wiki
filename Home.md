# kexnav

The reference documentation for [kexnav](https://github.com/Niehztog/kexnav), which generates **NAV3** bot navigation files for Quake II (the KEX rerelease engine).

The engine's closed-source bot AI loads one `.nav` file per map from `bots/navigation/<mapname>.nav`, and a map without one gets no bot navigation at all. Nightdive Studios shipped nav files for the stock maps only, hand-authored a node at a time in the engine's built-in nav editor. `kexnav.py generate` builds one for any Quake II BSP instead, by compiling the map's AAS and converting it:

```
BSP  -->  bspc -bsp2aas  -->  .aas  -->  kexnav.convert  -->  .nav
```

To *use* the tool, the [README](https://github.com/Niehztog/kexnav#readme) is enough: it covers installation, the two commands, the flags, the measured results and the known limitations. These four pages are the reasoning underneath it - what was measured, what was inferred from another implementation, and what is still missing.

## Index

| page | what it covers | when you need it |
|------|----------------|------------------|
| [GENERATING](https://github.com/Niehztog/kexnav/wiki/GENERATING) | how the converter works and why each decision was made; the AAS -> NAV3 mapping; the known gaps | changing the converter, or judging its output |
| [FORMAT](https://github.com/Niehztog/kexnav/wiki/FORMAT) | the NAV3 file format, field by field, and the evidence for it | writing another reader or writer |
| [BACKGROUND](https://github.com/Niehztog/kexnav/wiki/BACKGROUND) | how bots work in the rerelease, and what is and is not moddable | orientation; not needed to use the tool |
| [DECISION](https://github.com/Niehztog/kexnav/wiki/DECISION) | why this generates nav files rather than replacing the bots | before proposing a different approach |

Two things are worth knowing before reading any of them:

* A nav file is a **waypoint graph, not a navmesh**, despite the format's name. q2dm1 is 343 nodes, and links are directional.
* The record *layout* is proven - a byte-exact round trip on all 174 shipped files - while several field *meanings* come from [q2pro-ng](https://github.com/skullernet/q2pro-ng)'s `src/server/nav.c`. [FORMAT](https://github.com/Niehztog/kexnav/wiki/FORMAT) marks which is which, and the converter's genuinely inferred decisions are listed in `kexnav.convert.GAPS`, which `kexnav.py check` prints.
