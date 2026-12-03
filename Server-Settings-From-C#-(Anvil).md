# Server Settings From C# (Anvil)

An [Anvil](https://github.com/nwn-dotnet/Anvil) C# server plugin can hold and release Client Extender (CX) settings — such as volumetric fog, air & ground mist, or balance-sensitive controls — directly over CX's native `PolicySet` wire message (`0x36` / `0x47`), with no NUI window and zero visible UI. Unlike `cx_policy` in stock NWScript (which requires `cx_cap_policy >= 1`), `PolicySet` works on every CX client that advertises `cx_enabled = 1`.

Like `cx_policy`, holds applied via `PolicySet`:

- last only for the player's current session (CX clears all holds at the next login and on `*=` or key release),
- never overwrite `cx.cfg`, keeping the player's own choices underneath, and
- grey out held knobs in `/settings` and show under `/policy` alongside the player's stored values.

If part of your server uses stock NWScript or Lua scripts that do not call C# helpers directly, those scripts can use [Server Settings From NWScript](Server-Settings-From-NWScript) at the same time — both update the same `ServerPolicy` state on the client (last write wins).

## Keeping Vanilla Clients Untouched

Before sending any `PolicySet` message, check that the player's currently controlled creature advertises `cx_enabled = 1`:

```csharp
if (player.ControlledCreature is not { } pc
    || NWScript.GetPlayerDeviceProperty(pc.ObjectId, "cx_enabled") != 1)
    return;
```

- **Vanilla clients receive nothing:** A stock NWN:EE client returns `-1` for `cx_enabled`. Checking `== 1` ensures zero custom packets are sent to vanilla players.
- **Query `ControlledCreature`, not `LoginCreature`:** The engine looks up the client connection by the creature the player currently controls (`CServerExoAppInternal::GetClientObjectByObjectId`), so after character swaps or DM possession other creatures answer `-1`.
- **No client opt-out:** Like `cx_policy`, `PolicySet` holds stay server-authoritative and cannot be switched off by `nui.enabled` or `nui.cxjson`.

## A Simple Anvil Service

You can drop this self-contained Anvil service into a plugin. It validates lines, chunks large batches safely under CX's `512`-line limit, reserves the engine's 3-byte message header, and calls `CNWSMessage::SendServerToPlayerMessage` on the main thread:

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using Anvil.API;
using Anvil.Services;
using NWN.Core;
using NWN.Native.API;

namespace MyServer.Services;

[ServiceBinding(typeof(CxPolicyService))]
public sealed class CxPolicyService
{
    private const byte Major = 0x36;
    private const byte PolicySetMinor = 0x47;
    private const int HeaderBytes = 3;
    private const int MaxLinesPerMessage = 512;
    private const int TargetPayloadBytes = 4096;

    /// <summary>True while this player's controlled creature advertises CX presence.</summary>
    public bool IsRunning(NwPlayer player)
        => player.IsValid
        && player.ControlledCreature is { } pc
        && NWScript.GetPlayerDeviceProperty(pc.ObjectId, "cx_enabled") == 1;

    /// <summary>True when a capability such as cx_cap_card meets <paramref name="minimum"/>.</summary>
    public bool HasCapability(NwPlayer player, string property, int minimum = 1)
        => player.IsValid
        && player.ControlledCreature is { } pc
        && NWScript.GetPlayerDeviceProperty(pc.ObjectId, property) >= minimum;

    /// <summary>Applies key=value holds (or empty string values to release). Vanilla clients are skipped.</summary>
    public bool Apply(NwPlayer player, params (string Key, string Value)[] lines)
        => Apply(player, (IEnumerable<(string Key, string Value)>)lines);

    public bool Apply(NwPlayer player, IEnumerable<(string Key, string Value)> lines)
    {
        if (!IsRunning(player))
            return false;

        var payload = new StringBuilder();
        int count = 0;

        foreach (var (key, value) in lines)
        {
            ValidateLine(key, value);
            string line = key + "=" + value;

            if (count > 0 && (count >= MaxLinesPerMessage || payload.Length + 1 + line.Length > TargetPayloadBytes))
            {
                if (!SendFrame(player, payload.ToString()))
                    return false;
                payload.Clear();
                count = 0;
            }

            if (count > 0)
                payload.Append('\n');
            payload.Append(line);
            count++;
        }

        return count == 0 || SendFrame(player, payload.ToString());
    }

    public bool Release(NwPlayer player, params string[] keys)
    {
        var lines = new (string, string)[keys.Length];
        for (int i = 0; i < keys.Length; i++)
            lines[i] = (keys[i], "");
        return Apply(player, lines);
    }

    public bool ReleasePrefix(NwPlayer player, string prefix)
        => Apply(player, (prefix.TrimEnd('.') + ".*", ""));

    public bool ReleaseAll(NwPlayer player)
        => Apply(player, ("*", ""));

    private static void ValidateLine(string key, string value)
    {
        if (string.IsNullOrEmpty(key))
            throw new ArgumentException("Policy key cannot be empty.", nameof(key));
        foreach (char c in key)
            if (c is < ' ' or > '~' or '=')
                throw new ArgumentException($"Policy key '{key}' contains invalid character '{c}'.", nameof(key));
        foreach (char c in value)
            if (c is < ' ' or > '~')
                throw new ArgumentException($"Policy value for '{key}' contains control or non-ASCII characters.", nameof(value));
    }

    private static unsafe bool SendFrame(NwPlayer player, string utf8Lines)
    {
        byte[] text = Encoding.UTF8.GetBytes(utf8Lines);
        byte[] frame = new byte[HeaderBytes + text.Length];
        text.CopyTo(frame, HeaderBytes);

        var message = NWNXLib.AppManager().m_pServerExoApp?.m_pcExoAppInternal?.m_pMessage;
        if (message == null)
            return false;

        fixed (byte* ptr = frame)
            message.SendServerToPlayerMessage(player.PlayerId, Major, PolicySetMinor, ptr, (uint)frame.Length);
        return true;
    }
}
```

## Examples

### Set volumetric fog when entering an area

`PolicySet` lines are applied strictly in order, so put `("vfog.*", "")` first in the batch to clear any leftover fog dials from the previous area before applying the new ones:

```csharp
using Anvil.API;
using Anvil.API.Events;
using Anvil.Services;

namespace MyServer.Services;

[ServiceBinding(typeof(AreaAtmosphereService))]
public sealed class AreaAtmosphereService
{
    private readonly CxPolicyService _policy;

    public AreaAtmosphereService(CxPolicyService policy)
    {
        _policy = policy;
        foreach (NwArea area in NwModule.Instance.Areas)
            area.OnEnter += OnAreaEnter;
    }

    private void OnAreaEnter(AreaEvents.OnEnter args)
    {
        if (args.EnteringObject is not NwCreature { IsPlayerControlled: true, ControllingPlayer: { } player })
            return;

        // Example: mist-filled forest area vs. clearing fog in unstyled areas
        if (args.Area.Tag == "misty_woods")
        {
            _policy.Apply(player,
                ("vfog.*", ""),
                ("vfog.enabled", "1"),
                ("vfog.haze", "0.30"),
                ("vfog.sun", "0.70"),
                ("vfog.lights", "0.45"),
                ("vfog.top", "40.0"),
                ("vfog.wind", "2.0"));
        }
        else
        {
            _policy.ReleasePrefix(player, "vfog");
        }
    }
}
```

> **Tip:** Format floating-point numbers with `CultureInfo.InvariantCulture` (for example `FormattableString.Invariant($"{haze:0.###}")`) so locales using `,` as a decimal separator never emit unparseable values.

### Disable balance-sensitive features on login

CX clears all holds during login and advertises `cx_enabled = 1` over the device-property channel once the player is entering the game. That means `cx_enabled` may not yet be populated at the instant `OnClientEnter` fires.

Wait until the player has a valid controlled creature and advertises `cx_enabled` (or apply your server-wide holds on first character activation / first area enter), then send the login policy on every login:

```csharp
using System;
using System.Threading.Tasks;
using Anvil.API;
using Anvil.API.Events;
using Anvil.Services;

namespace MyServer.Services;

[ServiceBinding(typeof(ServerRulesPolicyService))]
public sealed class ServerRulesPolicyService
{
    private readonly CxPolicyService _policy;

    public ServerRulesPolicyService(CxPolicyService policy)
    {
        _policy = policy;
        NwModule.Instance.OnClientEnter += OnClientEnter;
    }

    private void OnClientEnter(ModuleEvents.OnClientEnter args)
    {
        _ = ApplyOnReadyAsync(args.Player);
    }

    private async Task ApplyOnReadyAsync(NwPlayer player)
    {
        // Wait briefly for the player creature + cx_enabled device advertisement to arrive.
        var deadline = DateTime.UtcNow + TimeSpan.FromSeconds(10);
        while (DateTime.UtcNow < deadline && player.IsValid)
        {
            if (_policy.IsRunning(player))
            {
                _policy.Apply(player,
                    ("hotkeys.enabled", "0"),
                    ("free.enabled", "0"),
                    ("interact.enabled", "0"),
                    ("tabtarget.enabled", "0"),
                    ("silhouette.enabled", "0"),
                    ("alloy.ghost", "1.0"));
                return;
            }
            await NwTask.Delay(TimeSpan.FromMilliseconds(250));
        }
    }
}
```

If your server supports **character swaps** or **mid-session capability changes**, track what was sent per `NwPlayer` (clearing on `NwModule.Instance.OnClientLeave`), wait after character swap readiness before re-sending holds, and optionally hook `CNWSMessage::HandlePlayerToServerDeviceMessage` (Anvil's device message event/hook) to react when the client re-advertises properties.

### Release holds selectively or all at once

```csharp
_policy.Release(player, "vfog.wind", "vfog.noise"); // release specific keys
_policy.ReleasePrefix(player, "vfog");              // sends vfog.*=
_policy.ReleaseAll(player);                         // sends *=
```

### Live weather / time-of-day updates

Because C# holds a direct `PolicySet` channel, pushing continuous updates needs no carrier NUI window — call `_policy.Apply(...)` with only the keys that changed:

```csharp
_policy.Apply(player,
    ("vfog.haze", FormattableString.Invariant($"{haze:0.###}")),
    ("vfog.sun", FormattableString.Invariant($"{sun:0.###}")));
```

## Debugging & Refusals

- **`PolicySet` is fire-and-forget:** CX does not send policy errors back over `0x36` / `0x47`.
- **In-game inspection (`/policy`, `/knobs`):** With chat commands enabled (`general.commands=1`), a connected player or local developer can type `/policy` to see every held knob beside their own underlying value (`(yours ...)`), and the `refused:` block listing invalid/out-of-range/non-holdable lines and why they were rejected. `/knobs` marks held knobs `[server; yours ...]`.
- **Component events (`UiEvent`):** Interactive component actions routed with `<action>.route=server` arrive back as client-to-server device messages on major `0x36`, minor `0x48` (`action;arg;arg...`), which an Anvil plugin can read from the client-to-server message hook (remember to mask `& ~0x80000000u` off client object IDs before resolving them server-side).

## Holdable Settings Reference

Servers can lock or change almost any **live** setting in **Graphics**, **Interface**, or **Controls**:

- **Graphics:** volumetric fog (`vfog.*`), air & ground mist (`air.*`), fog (`fog.*`), grass (`grass.*`), weather (`weather.*` except restart rows), shadows (`shadow.*`), lighting (`light.*`), post-processing (`post.*`), ambient occlusion (`ao.*`), depth of field (`dof.*`), particles (`particles.*`), water (`water.*`), animations (`anim.*`), selection highlight & invisibility thickness (`alloy.highlight`, `alloy.ghost`, `alloy.lod`, etc.), and out-of-sight silhouettes (`silhouette.enabled`).
- **Interface:** look, palette & fonts (`ui.look`, `ui.palette`, `ui.typeface`, `ui.weight`, `ui.style`, `<group>.typeface` / `weight` / `style`), inventory (`inventory.*`), dialog (`dialog.*`), chat/snippets (`chat.*`, `snippets.*`), quickbar (`quickbar.*`), nameplates (`nameplate.*`), combat text (`combattext.*`), radial menu (`radial.*`), FPS readout (`fps.*`), NUI (`nui.*`), plus component policy keys (`*.skin.*`, `daynight.server`).
- **Controls:** server hotkeys (`hotkeys.enabled=0` only — see below), free camera (`free.enabled=0` / `free.*`), Interact (`interact.*`), Tab-target (`tabtarget.*`), camera modes (`chase.*`, `topdown.*`, `driving.*`), and `actioncam.*`.

What stays the player's own (cannot be held by a server):

- **General** and **Audio** (`general.*`, `sound.*`),
- **Restart-only (`[restart]`)** knobs, hardware preset ladders (`quality.*`, `mdl.*`, `models.*`, `dbtiles.*`), hidden window coordinates/state (`*.x`, `*.y`, `*.placed`), and internal/local-file diagnostics (`nui.cardfile`, `ui.customname`, `hotkeys.keydiag`, etc.), and
- **Enabling hotkeys (`hotkeys.enabled=1`):** a server can hold `hotkeys.enabled` **off (`0`)** or release it, never force player hotkey consent on.

In-game, `/knobs` lists every key with its type, `[restart]` status, and allowed range.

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

Alongside knobs, Anvil servers can set UI component properties (`inventory.gold.visible=0`, `inventory.readonly=1`, `card.<key>=...`, custom component skins `*.skin.*`, `daynight.server`, etc.) through the exact same `CxPolicyService.Apply` helper.

For the full protocol specification, component property list, and stock NWScript carrier alternative, see the [UI policy contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md), [Using It From Your Server](Using-It-From-Your-Server), and [Server Settings From NWScript](Server-Settings-From-NWScript).
