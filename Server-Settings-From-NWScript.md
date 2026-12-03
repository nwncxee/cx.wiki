# Server Settings From NWScript

Plain NWScript can hold and release Client Extender (CX) settings — such as volumetric fog and air — without a server extension (Anvil or NWNX) and without showing any NUI window. Send a JSON object carrying `"cx_policy"` to `NuiCreate`; CX recognizes it as a policy update rather than a UI layout and keeps it invisible.

Like `PolicySet` lines, holds applied this way:

- last only for the player's current session (and end on explicit release or logout),
- never overwrite `cx.cfg`, leaving the player's own choices underneath, and
- grey out held knobs in the player's CX settings panel and show under `/policy`.

## Keeping Vanilla Clients Untouched

Always check the `cx_cap_policy` device property **right before calling `NuiCreate`**:

```c
if (GetPlayerDeviceProperty(oPC, "cx_cap_policy") < 1)
    return;
```

- A vanilla NWN:EE client (and any older CX client without headless policy support) returns `-1` or `0` for `cx_cap_policy`. Skipping `NuiCreate` sends nothing over the wire and leaves their game untouched. CX players cannot opt out of `cx_policy` (like `PolicySet`, server policy stays authoritative).
- Never send `"cx_policy"` without this check. Because it contains no NUI `"root"` layout, a vanilla client tries to open it as a window and displays an NUI `"Error"` popup.
- Pass `GetPlayerDeviceProperty` the creature the player currently controls; any other object answers `-1`.

## A Simple Helper

This function uses only built-in `nwscript.nss` commands (no `#include` needed). You can put it in an include file or directly in your area scripts:

```c
// Apply one or more CX policy settings to oPC, if their client supports cx_policy.
// Vanilla clients (and CX clients without the capability) receive nothing.
void CxApplyPolicy(object oPC, json jSettings)
{
    if (GetPlayerDeviceProperty(oPC, "cx_cap_policy") < 1)
        return;

    json jMsg = JsonObjectSet(JsonObject(), "cx_policy", jSettings);
    int nTok = NuiCreate(oPC, jMsg, "cx_policy");
    NuiDestroy(oPC, nTok);
}
```

Calling `NuiDestroy` right away keeps the server's window list clean. Unlike visual `"cx"` window settings (which release when the window closes), `"cx_policy"` holds stay active for the rest of the session until you release them.

## Examples

### Set volumetric fog when entering an area

Add this to your area's `OnEnter` script. Resetting `vfog.*` with `JsonNull()` (or `JsonString("")`) in the same object ensures no leftover fog dials carry over from a previous area — CX applies `*` and `<prefix>.*` wildcard releases before individual keys, regardless of order in the object:

```c
void main()
{
    object oPC = GetEnteringObject();
    if (!GetIsPC(oPC))
        return;

    json jFog = JsonObject();
    jFog = JsonObjectSet(jFog, "vfog.*", JsonNull());
    jFog = JsonObjectSet(jFog, "vfog.enabled", JsonInt(1));
    jFog = JsonObjectSet(jFog, "vfog.haze", JsonFloat(0.30));
    jFog = JsonObjectSet(jFog, "vfog.sun", JsonFloat(0.70));
    jFog = JsonObjectSet(jFog, "vfog.lights", JsonFloat(0.45));
    jFog = JsonObjectSet(jFog, "vfog.top", JsonFloat(40.0));
    jFog = JsonObjectSet(jFog, "vfog.wind", JsonFloat(2.0));

    CxApplyPolicy(oPC, jFog);
}
```

### Release fog back to the player's own settings

When the player enters an unstyled area (or on area exit), release the group with `JsonNull()` or an empty string `""`:

```c
json jRelease = JsonObjectSet(JsonObject(), "vfog.*", JsonNull());
CxApplyPolicy(oPC, jRelease);
```

Use `"*"` in place of `"vfog.*"` to release every hold your server has set for that player.

### Disable balance-sensitive features on login (`OnClientEnter`)

Servers can disable Controls, Interface, or Graphics features that affect gameplay balance or server style rules — for example turning off hotkeys, interact keys, tab-targeting, out-of-sight silhouettes, or see-through invisibility thickness:

```c
void OnClientEnter()
{
    object oPC = GetEnteringObject();
    if (!GetIsPC(oPC))
        return;

    json jRules = JsonObject();
    jRules = JsonObjectSet(jRules, "hotkeys.enabled", JsonInt(0));
    jRules = JsonObjectSet(jRules, "free.enabled", JsonInt(0));
    jRules = JsonObjectSet(jRules, "interact.enabled", JsonInt(0));
    jRules = JsonObjectSet(jRules, "tabtarget.enabled", JsonInt(0));
    jRules = JsonObjectSet(jRules, "silhouette.enabled", JsonInt(0));
    jRules = JsonObjectSet(jRules, "alloy.ghost", JsonFloat(1.0));

    CxApplyPolicy(oPC, jRules);
}
```

### Live updates with a bound carrier (optional)

If you update values often (for example, shifting fog with time of day or weather) and want to avoid calling `NuiCreate`/`NuiDestroy` every tick, keep a single hidden carrier window open with a `"bind"` payload and update it with `NuiSetBind`:

```c
void CxPushLivePolicy(object oPC, json jChanges)
{
    if (GetPlayerDeviceProperty(oPC, "cx_cap_policy") < 1)
        return;

    int nTok = NuiFindWindow(oPC, "cx_policy");
    if (nTok == 0)
    {
        json jCarrier = JsonObjectSet(JsonObject(), "cx_policy",
            JsonObjectSet(JsonObject(), "bind", JsonString("policy")));
        nTok = NuiCreate(oPC, jCarrier, "cx_policy");
    }
    NuiSetBind(oPC, nTok, "policy", jChanges);
}
```

A bound carrier also delivers `"refused"` NUI events (if your module sets an `OnNuiEvent` script or passes an event script to `NuiCreate`) whenever a key is not holdable or a value is out of range: `NuiGetEventType() == "refused"`, `NuiGetEventElement() == "cx"`, and `NuiGetEventPayload()` is `[kind, key, value, reason]`.

You can also pass a `PolicySet`-style newline-separated string instead of a JSON object — either inside `"cx_policy"` (`"vfog.*=\nvfog.enabled=1\nvfog.haze=0.3\n"`) or to `NuiSetBind`.

## Holdable Settings Reference

Servers can lock or change almost any **live** setting in **Graphics**, **Interface**, or **Controls**:

- **Graphics:** volumetric fog (`vfog.*`), air & ground mist (`air.*`), fog (`fog.*`), grass (`grass.*`), weather (`weather.*` except restart rows), shadows (`shadow.*`), lighting (`light.*`), post-processing (`post.*`), ambient occlusion (`ao.*`), depth of field (`dof.*`), particles (`particles.*`), water (`water.*`), animations (`anim.*`), selection highlight & invisibility thickness (`alloy.highlight`, `alloy.ghost`, `alloy.lod`, etc.), and out-of-sight silhouettes (`silhouette.enabled`).
- **Interface:** look, palette & fonts (`ui.look`, `ui.palette`, `ui.typeface`, `ui.weight`, `ui.style`, `<group>.typeface` / `weight` / `style`), inventory (`inventory.*`), dialog (`dialog.*`), chat/snippets (`chat.*`, `snippets.*`), quickbar (`quickbar.*`), nameplates (`nameplate.*`), combat text (`combattext.*`), radial menu (`radial.*`), FPS readout (`fps.*`), NUI (`nui.*`), plus component policy keys (`*.skin.*`, `daynight.server`).
- **Controls:** server hotkeys (`hotkeys.enabled=0` only — see below), free camera (`free.enabled=0` / `free.*`), Interact (`interact.*`), Tab-target (`tabtarget.*`), camera modes (`chase.*`, `topdown.*`, `driving.*`), and `actioncam.*`.

What stays the player's own (cannot be held by a server):

- **General** and **Audio** (`general.*`, `sound.*`),
- **Restart-only (`[restart]`)** knobs, hardware preset ladders (`quality.*`), hidden window coordinates/state (`*.x`, `*.y`, `*.placed`), and internal/local-file diagnostics (`nui.cardfile`, `ui.customname`, `hotkeys.keydiag`, etc.), and
- **Enabling hotkeys (`hotkeys.enabled=1`):** a server can hold `hotkeys.enabled` **off (`0`)** or release it, never force player hotkey consent on.

In-game, `/knobs` lists every key with its type, `[restart]` status, and allowed range, and `/policy` lists all active server holds and any refused keys.

### Volumetric fog (`vfog.*`)

| Key | Type & range | Default | What it sets |
| --- | --- | --- | --- |
| `vfog.enabled` | bool (`0` / `1`) | `0` | Enables volumetric fog (replaces classic fog ramp) |
| `vfog.haze` | float `0` – `0.9` | `0` | Near-air haze catching sun shafts and lamp glow |
| `vfog.sun` | float `0` – `1` | `0.5` | Contrast of sunlight shafts through the fog |
| `vfog.lights` | float `0` – `4` | `0.15` | Brightness of point lights / torches in fog |
| `vfog.reach` | float `0` – `1` | `0.1` | Reach-based light intensity falloff weighting |
| `vfog.sky` | float `0` – `1` | `0.5` | Mix from area fog colour (`0`) toward sky colour (`1`) |
| `vfog.aniso` | float `0` – `0.9` | `0.4` | Forward scattering toward light sources |
| `vfog.height` | float `0` – `0.2` | `0.08` | Vertical density falloff (`/m`) |
| `vfog.floor` | float `-20` – `50` | `0` | Height relative to player feet where haze begins thinning (`m`) |
| `vfog.noise` | float `0` – `1` | `0.6` | Patchiness of fog density |
| `vfog.noisesize` | float `2` – `64` | `16` | Patch scale (`m`) |
| `vfog.wind` | float `0` – `8` | `1.5` | Drift speed along area wind (`m/s`) |
| `vfog.top` | float `2` – `100` | `15` | Top height above camera where fog thins into sky (`m`) |
| `vfog.temporal` | float `0` – `0.98` | `0.9` | Temporal smoothing blend factor |
| `vfog.lightshadows` | bool (`0` / `1`) | `1` | Lamp shadow casting through volumetric fog |
| `vfog.quality` | `low` / `medium` / `high` / `ultra` | `medium` | Froxel grid resolution (usually left to the player) |

### Air & Ground Mist (`air.*`)

| Key | Type & range | Default | What it sets |
| --- | --- | --- | --- |
| `air.enabled` | bool (`0` / `1`) | `0` | Enables Air particles and ground mist |
| `air.place` | `auto`, `none`, `crypt`, `city`, `forest`, `meadow`, `desert`, `frost`, `ash`, `swamp`, `coastal` | `auto` | Atmospheric preset for the area |
| `air.dust` | float `0` – `2` | `1` | Floor dust density multiplier |
| `air.quality` | `low` / `medium` / `high` | `medium` | Particle/wind detail level (usually left to the player) |

Note: server-held `air.*` changes take effect on the **next area entry**, while the player's own `air.enabled` toggle applies immediately. See [Air and Ground Mist](Air-and-Ground-Mist).

### Component properties

Alongside knobs, servers can set UI component properties (such as `inventory.gold.visible=0`, `inventory.readonly=1`, custom component skins `*.skin.*`, and `daynight.server`) using the same keys as `PolicySet`.

For the full specification of `cx_policy`, `"cx"` window members, capability properties, and component properties, see the [UI policy contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md), [Using It From Your Server](Using-It-From-Your-Server), and — if you run an Anvil C# plugin — [Server Settings From C# (Anvil)](Server-Settings-From-C%23-%28Anvil%29).
