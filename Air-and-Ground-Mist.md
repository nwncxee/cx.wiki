# Air and Ground Mist

**Air** (`air`) adds per-area atmospheric layers and wind/spell reactivity under **Alloy**: crypt floor dust, night mist over water, forest canopy haze, lamplit dust motes, daytime meadow pollen and seed fluff, falling leaves, wind ribbons, and spindrift streaks.

- **Off by default:** `air.enabled` starts **off** (`0`). Turn it on under **Options > NWNCX:EE Settings > Graphics > World > Air**, in `cx.cfg`, per area via module variables, or per server via policy lines.
- **Works with or without Volumetric fog:** Draws independently of `vfog.enabled`.
- **Absorbs stock ground-fog emitters:** When Air is on, stock ground-fog emitters (such as `tnp_gmist` and `silm_fog_*`) feed into the smooth ground-mist field rather than spawning overlapping vanilla particle cards. Switching Air off immediately restores stock puffs.

## Presets by Place

Each area resolves to a **place** (`crypt`, `forest`, `meadow`, `city`, `desert`, `frost`, `ash`, `swamp`, `coastal`, or `none`) plus `winter` and `water` modifiers:

| Place | Ground layer | Air particles & atmosphere | Outdoor wind effects |
| --- | --- | --- | --- |
| `crypt` | Floor dust (gathers along walls, scales with area fog amount) | Fine dust motes illuminated inside lamp radii | — |
| `forest` | Night mist near outdoor water at night | Tree-canopy haze; falling and skittering leaves (stopped in winter) | Wind ribbons & spindrift (`Medium`/`High`) |
| `meadow` | Night mist near outdoor water at night | Daytime golden pollen specks and seed fluff (stopped at night and in winter) | Wind ribbons & spindrift (`Medium`/`High`) |
| `city` | Night mist near outdoor water at night | — | Wind ribbons & spindrift (`Medium`/`High`) |
| `desert` | Warm low wind-skimmed sand veil | Drifting sand grains and ochre dust flecks | Low sand spindrift (`wind >= 0.20 m/s`) & warm ribbons |
| `frost` | Cool low snow spindrift veil | 6-point tumbling frost crystals and icy glints | Low snow spindrift (`wind >= 0.20 m/s`) & cool ribbons |
| `ash` | Smoky ash haze with warm low cinder glow | Rising incandescent embers and slow falling ash flakes | Ash-tinted spindrift & ribbons (`Medium`/`High`) |
| `swamp` | Persistent damp bog mist all day and night (thickens near water) | Floating olive spores by day + blinking fireflies outdoors at night | Damp sage spindrift & ribbons (`Medium`/`High`) |
| `coastal` | Light sea-mist haze near the deck/ground | Glistening sea-spray droplets | Salt-spray spindrift (`wind >= 0.20 m/s`) & cool ribbons |
| `none` | None | None | — |

At **Medium** or **High** `Air detail`, outdoor wind above `0.20 m/s` spawns curling wind ribbons that follow walkmesh slopes and steer around walls, while stronger wind (`>= 0.40 m/s`) or wind changes spawn spindrift streaks and gust fronts that tear streaks through floor dust.

## Settings (`cx.cfg` and Options)

| Key | Label | Kind | Default | Tier | What it does |
| --- | --- | --- | --- | --- | --- |
| `air.enabled` | Air | Toggle | `off` | User | Master switch for Air and ground mist (takes effect immediately). |
| `air.quality` | Air detail | Dropdown | `Medium` (`Low` / `Medium` / `High`) | Advanced | Scales particle density (`Low` 0.35×, `Medium` 0.75×, `High` 1.0×). At `Low`, air drifts slowly and gusts, blasts, and walkers no longer stir it. Ladders on `quality.effects`. |
| `air.dust` | Dust | Slider | `1` (`0–2`, step `0.05`) | Advanced | Scales how much floor dust lies where an area lays it (`0` lays none). |
| `air.place` | Place | Dropdown | `auto` (`auto`, `none`, `crypt`, `city`, `forest`, `meadow`, `desert`, `frost`, `ash`, `swamp`, `coastal`) | ChatOnly | Overrides the area's detected place (`auto` reads the area). Ignored unless set by an area hold or server `PolicySet`. |

- Older `cx.cfg` files with `vfog.mist` automatically migrate their value into `air.enabled` on load (unless `air.enabled` is already present) and drop `vfog.mist` on the next save.

## How an Area Chooses Its Place

When an area loads, CX resolves `AirLook` in this order:

1. **Area variable or server policy:** An enforced `cx.air.place` or `PolicySet` `air.place=...` value (other than `auto`).
2. **Tileset table:** Built-in overrides merged with an optional content `cx_airplace.2da`.
3. **Automatic detection from area flags & tiles:**
   - **Any `Lava` tile corner (indoors or outdoors):** -> `ash`
   - **Interior / underground:** -> `crypt`
   - **Outdoor with >= 50% `Trees` or `Forest` corners:** -> `forest`
   - **Outdoor with >= 50% `Desert` corners:** -> `desert`
   - **Outdoor with >= 50% `Swamp`, `Marsh`, `Bog`, or `Mire` corners:** -> `swamp`
   - **Other outdoor areas:** -> `meadow`

Alongside the place, CX detects:
- **Winter:** `winter` table entry or any tile corner tagged `Snow` (suppresses daytime pollen and leaves).
- **Water:** Any outdoor `Water` corner or `Stream`, `River`, `Dock`, or `Sandbank` tile edge (enables night mist over `city`, `forest`, `meadow`, and `coastal` areas; `swamp` holds mist all day).

### Built-in Tileset Defaults & Custom `cx_airplace.2da`

CX ships overrides for stock tilesets whose geometry or flags would otherwise misclassify:

- **`city`:** `tcn01` (City Exterior), `tcm02` (Medieval City 2)
- **`desert`:** `ttd01` (Desert)
- **`frost`:** `tti01` (Frozen Wastes)
- **`ash`:** `tii01` (Hell / Inferno)
- **`swamp`:** `tds01` (Sewers)
- **`coastal`:** `tss13` (Sea Ships)
- **`none`:** `tin01` / `tni01` (City Interiors), `tic01` / `tni02` (Castle Interiors), `twc03` (Fort Interior), `tsw01` (Steamworks), `dag01` (Lizardfolk Interior)
- **`winter`:** `trs02` (Early Winter 2 — marks winter while letting tiles pick `forest`, `meadow`, or `city`)

Custom content (hak or NWSync) can supply **`cx_airplace.2da`** with `Tileset` and `Place` columns to override or add tilesets (`none`, `crypt`, `city`, `forest`, `meadow`, `desert`, `frost`, `ash`, `swamp`, `coastal`, or `winter`):

```text
2DA V2.0

   Tileset  Place
0  ttr01    forest
1  tin01    none
```

CX merges `cx_airplace.2da` over the built-in rows, so modules without the 2DA keep defaults with no missing-resource log noise.

## Walkers, Projectiles, and Spell Shockwaves

When `Air detail` is **Medium** or **High**:

- **Walkers:** Creatures moving across floor dust or night mist part a path through it and leave fading wake trails that gradually close back in.
- **Projectiles:** Traveling `Explosion` emitters (models prefixed `vpr_` such as `vpr_fireball`, or sustained fast motion) carve smooth slipstream wakes without firing an impact blast.
- **Detonations / Shockwaves:** Stationary `Explosion` emitters with `blastRadius > 0` (such as Fireball's `vff_explfire`) launch a GPU shockwave ring that pushes a rolling crest rim outward, clears an expanding cavity behind it, tints the glowing mist rim from the spell's light/particles, stops cleanly against nearby walls via an 8-sector walkmesh check, and kicks surrounding motes/dust outward.

## Area Variables and Server Policy

- **Single-player / hosted modules (area `.git` `VarTable`):** Set local variables `cx.air.enabled` (`int` `0`/`1`), `cx.air.place` (`string`), and `cx.air.dust` (`float` `0..2`). Naming any `cx.air.*` variable holds the group's settings for that area (switching `Air` on unless `cx.air.enabled` is `0`, and holding unspecified dials at defaults; `air.quality` remains unlocked unless named).
- **Multiplayer servers (`PolicySet` or stock NWScript `cx_policy`):** Send `air.*=` on area entry to clear the previous area's holds, followed by `air.enabled=1`, `air.place=crypt`, or `air.dust=0.5` — either via `PolicySet` (`0x36` / `0x47`) or from stock NWScript gated on `cx_cap_policy >= 1`. Held `air.*` changes take effect on the next area entry while the player's own toggle acts live. See [Server Settings From NWScript](Server-Settings-From-NWScript), [Server Settings From C# (Anvil)](Server-Settings-From-C%23-%28Anvil%29), and [Using It From Your Server](Using-It-From-Your-Server).

For the full technical specification, see [`docs/area-settings.md`](https://github.com/nwncxee/cx/blob/main/docs/area-settings.md) and [`docs/spec/unified-settings.md`](https://github.com/nwncxee/cx/blob/main/docs/spec/unified-settings.md).
