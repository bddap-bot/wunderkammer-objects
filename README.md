# wunderkammer-objects

Objects for a Wunderkammer, each a binary glTF 2 file (`.glb`) built from source: a Python scene and, for objects that move, a small Rust program compiled to WebAssembly and carried in the file under the `VOICE_program` extension. The format is specified in [voice's `vr/OBJECTS.md`](https://github.com/bddap-bot/voice/blob/main/vr/OBJECTS.md); a viewer that ignores the program shows the still scene.

```sh
nix-build            # every object into result/<name>.glb
nix-shell --run 'python3 make.py out engine orrery'   # some of them, into out/
```

| object | what it shows | program |
|---|---|---|
| `engine` | a single-cylinder four-stroke engine, cut away; scrub through one 720° cycle | yes |
| `orrery` | the Sun to Saturn on true periods and eccentric orbits; data sets the date | yes |
| `replication` | a DNA replication fork with the leading strand and Okazaki fragments | yes |
| `escapement` | a Graham deadbeat escapement beating seconds; data sets the time of day | yes |
| `tesseract` | a 4D rotation projected to 3D; data picks the planes | yes |
| `workload` | GPU dial, fan, memory, queue and running jobs from live data | yes |
| `monitor` | the device it runs on, htop- and nvtop-like: CPU and GPU over 40 s with their temperatures, the first eight cores with their clocks, memory, the five busiest processes; fed by the host's device feed | yes |
| `docking` | caffeine docking into the A2A adenosine receptor, from RCSB PDB 5MZP | yes |
| `KVCrCN6` | the KV[Cr(CN)6] Prussian-blue magnet's cell with its opposed V and Cr spins | no |
| `turbofan` | a two-spool high-bypass turbofan laid out like the CFM56-7B; scrub its spools and its bypass and core air | yes |
| `atp_synthase` | ATP synthase in a membrane: protons turn the c-ring, and each turn the three β subunits make three ATP | yes |
| `latency` | a globe with round trips from home racing light in fibre; data gives home and the measured round trips | yes |
| `prussian_white` | a cell of the Prussian white sodium-ion cathode giving up its sodium and taking it back | yes |
| `differential` | a bevel-gear differential adding two shafts' turns, as in analogue fire-control computers; data sets the numbers | yes |
| `lorenz` | the Lorenz attractor with twin beads that start a hair apart; data sets how far | yes |

A program's `data` grows its memory to hold an update of any length and returns where to write it, or 0 when the host allows no more memory, and the host drops that update. A host takes its view of memory after `data` returns, since growing it may move or detach the old one.

## Holding one still

A host may hold an object's timeline at a time (voice's overlay does, from a reply's `hold`). With live data in the same reply, these pause where the data puts them:

| object | data | held at |
|---|---|---|
| `orrery` | a date, `2026-10-12` | 0 shows that date; each further second is a tenth of a year on |
| `escapement` | a time of day, `14:07:31` | any time shows it |
| `engine` | none | 0 intake, 1 compression, 2 power, 3 exhaust |

## Layout

- `objects/<name>.py` defines `scene()`, returning the root nodes, the program's duration and the numbers (or lists of numbers) the program shares with the geometry, sets `SPREADS = True` if its parts pull apart (`VOICE_spread`), and `FEED = "device"` if its program reads the host's device feed; `objects/<name>.rs`, if present, is the program. Inputs an object reads (`5mzp.pdb`, CIF files) sit beside it.
- Nodes that share one mesh and colour share a glTF mesh and material, so a host draws many of them in one call.
- `make.py` builds them: `python3 make.py [--objects DIR] OUT [name...]`. `default.nix` takes the same `objects` argument, so another directory of objects builds with this tooling.
- `glb.py` writes the file and the Rust header of node indices and rest transforms; `shapes.py` makes meshes; `common.rs` is the program prelude; `crystal.py` draws a crystal cell from a CIF and a magnetic CIF; `feed.test.mjs` feeds the built `monitor` device updates as a host would, and `nix-build` runs it.

Built files are not committed: `nix-build` makes all of them in under a minute.

## Sources

- `objects/5mzp.pdb`: an extract of RCSB PDB entry 5MZP, CC0.
- `objects/ne_110m_land.geojson`: [Natural Earth](https://www.naturalearthdata.com/) 1:110m land, public domain.
- `objects/KVCrCN6_*`: structures from [compensated-magnet-ledger](https://github.com/spicylemonade/compensated-magnet-ledger) @ 45551de, CC BY 4.0.

## License

Code is licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option. Third-party data keeps the license named above.
