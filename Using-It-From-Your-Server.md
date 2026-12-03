# Using It From Your Server

Plain NWScript, the game's own scripting language, can drive everything on these pages: cards, model views, the held image and the window render keys. Put the settings in the window JSON you already build, in a `"cx"` member. A server extension, a plugin for the server such as Anvil or NWNX, can send the same settings as policy lines instead (see [Server Settings From C# (Anvil)](Server-Settings-From-C%23-%28Anvil%29)). If you only have stock NWScript and want to hold session settings like volumetric fog (`vfog.*`) or air (`air.*`) without opening a window, see [Server Settings From NWScript](Server-Settings-From-NWScript).

## Settings In The Window JSON

Add a `"cx"` member with `JsonObjectSet` before `NuiCreate`. A stock client ignores it and shows the window unchanged. CX reads it when the window opens and drops it when the window closes.

```c
// A doll of the player that turns with a bind, and a card on a label.
json jModel = JsonObject();
jModel = JsonObjectSet(jModel, "target", JsonString("player"));
jModel = JsonObjectSet(jModel, "yaw", JsonObjectSet(JsonObject(), "bind", JsonString("doll_yaw")));
json jDoll = NuiDrawListImage(JsonBool(TRUE), JsonString("@model:doll"), NuiRect(0.0, 0.0, 300.0, 420.0),
    JsonInt(NUI_ASPECT_STRETCH), JsonInt(NUI_HALIGN_CENTER), JsonInt(NUI_VALIGN_MIDDLE));
jDoll = JsonObjectSet(jDoll, "cx", JsonObjectSet(JsonObject(), "model", jModel));

json jCard = JsonObjectSet(JsonObject(), "blocks", JsonArrayInsert(JsonArray(),
    JsonObjectSet(JsonObjectSet(JsonObject(), "type", JsonString("text")), "text", JsonString("A card"))));
json jLabel = NuiId(NuiLabel(JsonString("Hover me"), JsonInt(NUI_HALIGN_CENTER), JsonInt(NUI_VALIGN_MIDDLE)), "tip");
jLabel = JsonObjectSet(jLabel, "cx", JsonObjectSet(JsonObject(), "card", jCard));

// Later: NuiSetBind(oPC, nToken, "doll_yaw", JsonInt(90));
```

| Where | Member | Becomes |
|---|---|---|
| An image named `@model:<key>` | `"model": {"target": "player", "yaw": 270}` | `model.<key>.<setting>` |
| Any element with an `id` | `"card": [ ... ]` | `card.<id>` |
| Any element with an `id` | `"pick": "<image>"` | `held.pick.<id>` |
| The window | `"background": 0`, `"fadein"`, `"fadeout"`, `"opacity"` | `nui.<window id>.<member>` |
| The window | `"cardstyle": { ... }` | `cardstyle` |
| The window | `"held": {"size": 40, "image": {"bind": "held"}}` | `held.<member>` |

- A setting may be a bind, `{"bind": "name"}`. It follows every `NuiSetBind` on that name. No element has to use it.
- A stock client sends your event script an `unknown-bind` event each time you set a bind only a `"cx"` member uses. Ignore it.
- CX reports a member it can't read as a NUI event with the element id `cx` and the type `refused`, if the window has an event script.
- A group sent later with `NuiSetGroupLayout` keeps the window's settings, but CX doesn't read `"cx"` members inside it.
- Use letters, digits and underscores in the window id.
- A player can switch `"cx"` members off with `nui.cxjson`. Their windows then draw as on a stock client, though the client still sends its `cx_cap_<name>` properties. Send the same settings as policy lines to reach that player.

## What NWScript Alone Can Do

- Build the window with the stock NUI functions (`NuiCreate`, `NuiSetBind` and the rest), and set every CX setting through `"cx"` members.
- Give an element an `id` with `NuiId`. A card finds its element by this id.
- Name images `@item:<hex>`, `@look:<hex>` and `@model:<key>` in a `NuiImage` or `NuiDrawListImage`. The hex of an `@item:` image is the item's `ObjectToString`, a function that turns an object into text. The client must already know the item. The server sends a backpack item to the client only while the player's inventory panel is open, so draw a backpack item with `@look:` at any other time.
- Read what a client can draw with `GetPlayerDeviceProperty`. A device property is a value the client reports about itself at login.

## Checking The Client

At login a CX client sends `cx_enabled`, `cx_version` and one `cx_cap_<name>` property for each thing it can draw. Each `cx_cap_<name>` is a capability, a number that says which version of a feature the client can draw. Read them as device properties, in lowercase:

```c
// Build the CX version of the window only for a client that draws cards.
if (GetPlayerDeviceProperty(oPC, "cx_enabled") == 1
    && GetPlayerDeviceProperty(oPC, "cx_cap_card") >= 6)
{
    // ids on the elements, and send the card lines
}
else
{
    // the vanilla window
}
```

A capability that is absent or `0` isn't drawn, so that client gets the stock window. Compare with `>=`, because a value only goes up as a feature grows. A player can switch a feature off mid-session, so read the property again when it matters.

| Property | Value | Draws |
|---|---|---|
| `cx_cap_itemicon` | 1 | `@item:<hex>` images |
| `cx_cap_lookicon` | 1 | `@look:<hex>` images |
| `cx_cap_card` | 9 | cards and `cardstyle`, and the `glowfalloff`, `glowstep`, `diagmix` and `pulseshape` style fields from 9 |
| `cx_cap_nuirender` | 1 | the `nui.<id>.*` render keys |
| `cx_cap_modelview` | 9 | `@model:<key>` images, and `vfx=all` from 9 |
| `cx_cap_heldimage` | 3 | `held.image` |
| `cx_cap_heldpick` | 2 | `held.pick.*` and `held.confirm` |
| `cx_cap_policy` | 1 | headless `{"cx_policy": ...}` session settings via `NuiCreate` without opening a window |

`cx_cap_nuirender` is only sent while Alloy, the CX renderer, is drawing NUI.

## One Window For Both Clients

Build one window and change only the parts a stock client would draw wrong. The `"cx"` members can go to every player, because a stock client ignores them. Three things need a choice per player:

- **An `@model:`, `@item:` or `@look:` image.** A stock client can't draw these names, and shows its missing-image icon for a `@model:` one. Give it the plain image you would show without CX, such as the portrait or the item's own icon.
- **A tooltip.** CX doesn't hide the stock NUI tooltip, so an element with both shows both. Put a card on the element for a CX client and a `NuiTooltip` on it for anyone else.
- **Policy lines.** Send them only to a client with `cx_enabled` 1.

This doll replaces the portrait for a CX client and keeps the portrait for everyone else:

```c
// TRUE when this player's client draws the capability at nVersion or above.
int CxDraws(object oPC, string sCapability, int nVersion = 1)
{
    return GetPlayerDeviceProperty(oPC, sCapability) >= nVersion;
}

json DollOrPortrait(object oPC)
{
    string sPortrait = GetPortraitResRef(oPC) + "h";
    int bDoll = CxDraws(oPC, "cx_cap_modelview", 9);

    json jImage = NuiImage(JsonString(bDoll ? "@model:doll" : sPortrait),
        JsonInt(NUI_ASPECT_FIT), JsonInt(NUI_HALIGN_CENTER), JsonInt(NUI_VALIGN_MIDDLE));
    jImage = NuiId(jImage, "doll");

    // The portrait shows until the doll has drawn.
    json jModel = JsonObjectSet(JsonObject(), "target", JsonString("player"));
    jModel = JsonObjectSet(jModel, "standin", JsonString(sPortrait));
    return JsonObjectSet(jImage, "cx", JsonObjectSet(JsonObject(), "model", jModel));
}

json CardOrTooltip(object oPC, json jElement, json jCard, string sTooltip)
{
    if (CxDraws(oPC, "cx_cap_card", 9))
        return JsonObjectSet(jElement, "cx", JsonObjectSet(JsonObject(), "card", jCard));
    return NuiTooltip(jElement, JsonString(sTooltip));
}
```

- Ask for the version of each capability that the fields you use need. The [contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md) lists what each value added. A player on an older CX then gets the vanilla version, not a broken one.
- Choose the layout when the window opens. Check the capability again before you send something new to an open window, such as a fresh card, because the player can switch a feature off at any time.
- Pass `GetPlayerDeviceProperty` the creature the player controls right now. The client is found by that creature, so any other creature answers -1.

## The Send Helper

The other pages show policy lines as plain text. To send them, use a helper like this one. It is written for Anvil (see [Server Settings From C# (Anvil)](Server-Settings-From-C%23-%28Anvil%29) for a full service with area fog and login-hold examples):

```csharp
using System.Text;
using Anvil.API;
using NWN.Native.API;

public static class CxPolicy
{
    private const byte Major = 0x36;
    private const byte PolicySet = 0x47;

    /// Sends key=value lines to one player. Only call it for a client with cx_enabled = 1.
    public static unsafe bool Send(NwPlayer player, params string[] lines)
    {
        var payload = Encoding.UTF8.GetBytes(string.Join('\n', lines));
        var frame = new byte[3 + payload.Length];
        payload.CopyTo(frame, 3);

        var message = NWNXLib.AppManager().m_pServerExoApp?.m_pcExoAppInternal?.m_pMessage;
        if (message == null)
            return false;

        fixed (byte* p = frame)
            message.SendServerToPlayerMessage(player.PlayerId, Major, PolicySet, p, (uint)frame.Length);
        return true;
    }
}
```

An NWNX server does the same with a plugin that calls the engine's `CNWSMessage::SendServerToPlayerMessage`: major `0x36`, minor `0x47`, and the lines from byte 3 on. The major and minor numbers are the two message codes that tell the client what kind of message it is.

- Send at most 512 lines per message. The client refuses a bigger one whole.
- Send as many messages as you like. Their lines add up.
- The client holds at most 4096 properties, and refuses a new key past that.
- The client drops every line at the next login, so send them again each time.
- Send card and model lines when the window opens, never on hover.

## Hearing Back From The Client

A component action is something the player does on an element, like a click. Route it to your server with `<action>.route=server`, and it comes back as a `UiEvent` message: major `0x36`, minor `0x48`, and ASCII (plain letters and digits) in the form `action;arg;arg...`. Reading it needs an extension too.

- Every object id in it is the client's id, which is the server's id with `0x80000000` set. Clear that bit before you turn it into an object.
- Check the object is the player's and the action is allowed before you act on it, as with any player input.

## When A Line Is Refused

CX does not tell the server when it turns a policy line down, but the player can see it. With chat commands on (`general.commands`), the player types `/policy` in chat. The last block, `refused:`, lists each key with the value you sent and the reason: a card with a colour that does not parse, a `model.<key>.zoom` that was not two numbers, a knob your server may not hold. Fix the line and send it again. The row goes away when the key takes a good value. The list holds 64 rows, and says how many older ones it dropped. Settings are read when a window uses them, so a bad model setting shows up after the image loads, not when the line arrives.

## Try It Before You Build It

The live harness feeds policy lines to a real client from a file, with no server and no extension. Design your cards and dolls there first. See [the live harness](https://github.com/nwncxee/cx/blob/main/docs/live-harness.md), under "Showcases". Every NUI window and policy line on this wiki comes from one of its showcases or test windows.

The format of each line, and every limit, is in the [UI policy contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md).
