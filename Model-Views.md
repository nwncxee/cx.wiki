# Model Views

A model view is a live, lit and animated 3D model, drawn into an image on a NUI window (NUI is the game's window system). Use one for a paper doll of the player, a creature, a bare model or an item. Up to eight can be live at once, spread over your windows, cards and the held image.

![Eight model views at once: creatures, a bare model and an item](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/dolls-gallery.webp)

Send `@model:<key>` only to a client with `cx_cap_modelview` 7 or more. Every other client gets a plain image, such as a portrait. Policy lines are sent with the helper on [Using It From Your Server](Using-It-From-Your-Server).

## A Paper Doll

Name an image `@model:<key>` and send `model.<key>.*` lines for it. The `<key>` is a name you pick, such as `me`. The window itself is stock NUI:

```c
json jDoll = NuiDrawList(NuiHeight(NuiWidth(NuiSpacer(), 340.0), 460.0), JsonBool(FALSE),
    JsonArrayInsert(JsonArray(), NuiDrawListImage(JsonBool(TRUE), JsonString("@model:me"),
        NuiRect(0.0, 0.0, 340.0, 460.0), JsonInt(NUI_ASPECT_STRETCH),
        JsonInt(NUI_HALIGN_CENTER), JsonInt(NUI_VALIGN_MIDDLE))));
json jWin = NuiWindow(NuiCol(JsonArrayInsert(JsonArray(), jDoll)), JsonString("Doll"),
    NuiRect(20.0, 20.0, 380.0, 520.0), JsonBool(FALSE), JsonBool(FALSE), JsonBool(FALSE), JsonBool(FALSE), JsonBool(TRUE));
NuiCreate(oPC, jWin, "doll");
```

```
model.me.target=player
model.me.size=340x460
model.me.yaw=270
model.me.bg=0.08,0.08,0.10,1
```

![The player's doll](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/doll-player.webp)

- Use `NUI_ASPECT_STRETCH`, and make the rectangle the same shape as `size`, so the doll isn't squashed.
- The camera frames the whole model unless you set `dist` and `height` yourself. Send `fit=0` for the old fixed camera.
- `yaw` turns the doll, and `270` faces it toward you.
- The doll copies the target's body, colours, armour, helmet and held items, and shows a change on the next frame.
- Until its lines arrive, the image shows `standin`, a placeholder picture such as a portrait. With no `standin`, the image is transparent.

## Creatures, Models And Items

`target` takes more than the player. The dolls in the gallery above use lines like these:

```
model.hound.target=app:179
model.hound.anim=ctaunt
model.hound.fit=1.3
model.ogre.target=app:127
model.ogre.anim=creadyr
model.merc.target=<the creature's ObjectToString>
model.wolf.target=model:c_hellhound
model.sword.target=item:@look:000100000001000100010000000000000000000000000000000000000000000000000000000000000000010101010101
```

- `app:<row>` builds a creature from an `appearance.2da` row, a line in the game's table of creature looks.
- An object id shows a creature the client knows, with its own gear.
- `model:<resref>` shows any model by name. The resref is the short resource name the game uses for the file.
- `item:<look>` shows an item on its own, from an `@look:` string or an item's id.
- `anim` plays any animation the model has, by name. `animspeed` and `animloop` set its rate and whether it repeats.
- `fit` above 1 leaves more room around the model, for a pose that reaches past it.

## Light

A doll is lit by the light the game uses on its character screen, unless you give it your own:

```
model.hound.light=server
model.hound.lightcolor=2.2,1.4,0.9
model.hound.lightdir=0.6,0.5,0.7
model.hound.lightambient=0.7,0.55,0.5
model.hound.bg=0.10,0.04,0.03,1
```

`lightdir` is the direction the light comes from. X runs to the right, Y is up, and Z points toward the viewer, so a negative Z puts the light behind the doll. Colours go up to 4, so a light can be brighter than white. `lightcolor` and `lightambient` also take a hex colour, `#RRGGBB`, but a hex channel stops at white. Use numbers for a brighter light, as the recipes below do. A server light needs Alloy, the CX renderer. With Alloy off, the doll gets the game's own light.

Every light value, `lightdir` included, belongs to the server, and it can change while the window is open. Send the key again and the doll updates.

Every picture below is the same player with the same framing. Only the light lines change. The engine's own light is the baseline:

![The player under the engine's character-screen light](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/light-engine.webp)

### Warm Key

A strong amber light from the front and right, brighter than white, over a dim blue fill. Skin goes amber and the armour picks up gold highlights:

```
model.recipe.light=server
model.recipe.lightcolor=3.4,1.9,0.7
model.recipe.lightdir=0.7,0.3,0.6
model.recipe.lightambient=0.02,0.03,0.08
model.recipe.bg=#14161C
```

![A doll lit by a warm key light from the front](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/light-warm.webp)

### Cold Rim

The light sits behind the doll and to its left, so the front stays dark and only the edges that face the light glow blue. Keep `lightambient` near black, or the rim washes out:

```
model.recipe.light=server
model.recipe.lightcolor=1.0,2.0,3.6
model.recipe.lightdir=-0.5,0.3,-0.8
model.recipe.lightambient=0.01,0.012,0.02
model.recipe.bg=#0B0D12
```

![A doll lit by a cold light from behind, with a blue rim](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/light-cold.webp)

### Torchlit

An orange light brighter than white, low and to the side, over almost no ambient light. Blues and greys in the armour turn green and brown, the way they do under a real torch:

```
model.recipe.light=server
model.recipe.lightcolor=2.4,1.2,0.4
model.recipe.lightdir=-0.7,0.1,0.6
model.recipe.lightambient=0.08,0.04,0.02
model.recipe.bg=#0C0806
```

![A doll lit by a low orange torch light from the side](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/light-torch.webp)

The full policy files are the `light-warm`, `light-cold` and `light-torch` showcases in `tools/live/showcase/`.

## Turning And Zooming

The player can turn a doll by dragging with the left mouse button, and zoom it with the scroll wheel. Both are off until you turn them on:

```
model.big.target=player
model.big.size=300x420
model.big.yaw=270
model.big.drag=1
model.big.dragrange=-60,60
model.big.zoom=1.5,6
model.small.target=player
model.small.size=120x160
model.small.yaw=270
model.small.fitzone=0.75,1
```

![A doll at two sizes, one turned and zoomed by the player](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/doll-turn-zoom.webp)

- `drag` sets how many degrees one pixel of drag turns the doll. A drag that starts on the doll keeps turning it until the button comes up, even when the pointer leaves the window.
- `dragrange` stops the turn at this many degrees either side of `yaw`. Leave it out for a turn with no limit.
- `zoom` is the nearest and farthest camera distance, in metres. `zoomstep` is how far one notch moves.
- `fitzone` frames a slice of a creature's height. `0.75,1` gives you head and shoulders, which suits a portrait.

## Previewing Gear

`wear` puts items on the doll that the target isn't wearing, such as armour, a helmet, a cloak, and weapons and shields in the hands. List up to 8. The rest are left out, and `/policy` lists them:

```
model.me.wear=@look:0010000000050005000500050005000500050005000500050005000500050005000500050005000500000a141e28323c @look:001100000003000000000000000000000000000000000000000000000000000000000000000000000000010203040506 @look:00500000000c000000000000000000000000000000000000000000000000000000000000000000000000c86496325a1e @look:003900000001000000000000000000000000000000000000000000000000000000000000000000000000010101010101
```

![A doll previewing armour, a helmet, a cloak and a weapon, beside the same doll with the preview released](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/doll-wear.webp)

Each item is an `@look:` string your server already builds for `@look:` icons, or an item's id. An item id the client does not know yet is looked up every half second. After 10 s it is listed by `/policy` and no longer looked for, until the line is sent again. Send `model.me.wear=` to put the target's own gear back. The real items are never touched, because the doll wears copies.

An armour part number the game has no model for leaves a gap in the doll's body at that part.

## Visual Effects

A doll shows no effects unless you list them as `visualeffects.2da` rows, which are lines in the game's table of visual effects. The client can't tell a permanent effect from a temporary one, so your server picks which ones to show:

```
model.me.vfx=147,408
model.me.bg=0.04,0.035,0.03,1
```

![A doll wearing a fire ring](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/doll-vfx.webp)

- `row:part` puts an effect on a body part. `vfxmute=1` silences their sounds.
- A list does not follow its target. Send the line again when the character's effects change, or use `all` below.
- A fire ring on a transparent `bg` shows only the flames, with Alloy on or off.

### Effects Without Resending

Set `vfx` to `all` and the doll copies what its target shows, and keeps copying it:

```
model.me.target=player
model.me.vfx=all
```

A buff put on the character while the window is open appears on the doll within a frame. When the buff ends, the doll drops it.

Only effects that last are copied. The client must be showing them, and they must not come from a beam off another creature, since a beam has no end on the doll. A one-shot burst is not copied, because it would replay on every hit. An effect added to the target is added to the doll. Any other change, such as an effect ending, puts the doll's effects on again, so the ones still running start over. `vfxmute=1` applies as it does to a list.

`all` needs a creature target (`player` or an object id). It does not work with `app:`. Check that the client advertises `cx_cap_modelview` 9 before you send it.

## In A Card Or The Held Image

`@model:<key>` also works as a card's image or icon, and as `held.image`:

```
held.image=@model:held
held.size=160
model.held.target=player
model.held.size=128x192
model.held.yaw=90
```

![Four dolls at once: two windows, a card and the held image](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/doll-card-held.webp)

The view takes its settings from the same `model.<key>.` lines. It has no `standin`, `drag` or `zoom`, because a card or the held image never takes the pointer. Its doll is taken down 1.5 s after the last frame that drew it, so a card that is off screen frees its doll.

## Example: A Character Creation Screen

Here's a whole MMO-style character creator: the doll fills the window, buttons over its left side change the look, and two more buttons swap between a full-body view and a close-up of the face. It's all stock NWScript plus the policy lines you send when the window opens.

![A character creation window with the doll behind a column of buttons](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/charcreate-body.webp)

The trick is that the doll follows the creature. Change the player's head, hair, skin or race with the normal NWScript functions and the doll updates by itself on the next frame. You never send a policy line after the window opens.

### The Two Views

Send these when the window opens. `body` shows the whole figure and the player can turn and zoom it. `head` frames the head and shoulders with `fitzone`:

```
model.body.target=player
model.body.size=880x580
model.body.yaw=270
model.body.bg=0.07,0.07,0.10,1
model.body.light=server
model.body.lightcolor=1.5,1.35,1.1
model.body.lightdir=0.4,0.5,0.8
model.body.lightambient=0.3,0.3,0.36
model.body.drag=1
model.body.dragrange=-90,90
model.body.zoom=1,3
model.head.target=player
model.head.size=880x580
model.head.yaw=270
model.head.bg=0.07,0.07,0.10,1
model.head.fitzone=0.75,1
model.head.light=server
model.head.lightcolor=1.5,1.35,1.1
model.head.lightdir=0.4,0.5,0.8
model.head.lightambient=0.3,0.3,0.36
```

### The Window

The doll is a draw-list image behind every other widget. Its image name is a bind called `view`, so a script can switch it between `@model:body` and `@model:head` at any time:

```c
json jDoll = NuiDrawListImage(JsonBool(TRUE), NuiBind("view"), NuiRect(0.0, 0.0, W - 20.0, H - 20.0),
    JsonInt(NUI_ASPECT_STRETCH), JsonInt(NUI_HALIGN_CENTER), JsonInt(NUI_VALIGN_MIDDLE), NUI_DRAW_LIST_ITEM_ORDER_BEFORE);
json jRoot = NuiDrawList(Column(), JsonBool(FALSE), JsonArrayInsert(JsonArray(), jDoll));
json jWin = NuiWindow(jRoot, JsonString("Create your character"), NuiRect(190.0, 60.0, W, H),
    JsonBool(FALSE), JsonBool(FALSE), JsonBool(FALSE), JsonBool(FALSE), JsonBool(TRUE));
int nToken = NuiCreate(oPC, jWin, "charcreate");
NuiSetBind(oPC, nToken, "view", JsonString("@model:body"));
```

`Column()` builds the buttons: `Head` and `Body` with the ids `focus_head` and `focus_body`, and a `<` and `>` pair for each of head, hair, skin and race, with ids such as `hair_prev` and `hair_next`.

### The Buttons

One NUI event script handles every button. Hook it up with `SetEventScript(GetModule(), EVENT_SCRIPT_MODULE_ON_NUI_EVENT, "charcreate_nui")`:

```c
// Steps nValue by nStep through 0..nCount-1, wrapping.
int Cycle(int nValue, int nStep, int nCount) { return (nValue + nStep + nCount) % nCount; }

void main()
{
    if (NuiGetEventType() != "mouseup") return;
    object oPC = NuiGetEventPlayer();
    int nToken = NuiGetEventWindow();
    string sId = NuiGetEventElement();
    int nStep = GetStringRight(sId, 4) == "next" ? 1 : -1;

    if (sId == "focus_head") NuiSetBind(oPC, nToken, "view", JsonString("@model:head"));
    else if (sId == "focus_body") NuiSetBind(oPC, nToken, "view", JsonString("@model:body"));
    else if (sId == "head_prev" || sId == "head_next")
        SetCreatureBodyPart(CREATURE_PART_HEAD, 1 + Cycle(GetCreatureBodyPart(CREATURE_PART_HEAD, oPC) - 1, nStep, 8), oPC);
    else if (sId == "hair_prev" || sId == "hair_next")
        SetColor(oPC, COLOR_CHANNEL_HAIR, Cycle(GetColor(oPC, COLOR_CHANNEL_HAIR), nStep * 8, 64));
    else if (sId == "skin_prev" || sId == "skin_next")
        SetColor(oPC, COLOR_CHANNEL_SKIN, Cycle(GetColor(oPC, COLOR_CHANNEL_SKIN), nStep * 8, 64));
    else if (sId == "race_prev" || sId == "race_next")
        SetCreatureAppearanceType(oPC, Cycle(GetAppearanceType(oPC), nStep, 7));
}
```

![After head >: a hooded head](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/charcreate-hood.webp)

![The same window after Head: a close-up of the face](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/charcreate-head.webp)

- A button reports `mouseup`, so check for that event type.
- `SetCreatureAppearanceType` cycling 0-6 walks through the player races in `appearance.2da`, and the doll rebuilds as the new race.
- Swapping `view` swaps which doll the image shows. Each key keeps its own settings, so the two views can differ in light, framing and background.
- The whole example is the `charcreate` showcase of the live harness, in `tools/live/showcase/`. Run it with `tools/live/run-live.sh --showcase charcreate`.

## Every Setting

Each one is a policy line, `model.<key>.<setting>=<value>`. An empty value puts the default back. Numbers use a point, never a comma.

`bg`, `lightcolor` and `lightambient` take a hex colour as well as numbers:

```
model.hero.bg=#10203080
model.hero.lightcolor=#FFB070
model.hero.lightambient=#202838
```

- `#102030` alone is opaque, and `#10203080` is about half opacity.
- Exactly six or eight hex digits follow the `#`. `#FFF`, `0xFFFFFF` and `#GGGGGG` are not colours. A malformed `bg` is clear, and a malformed light colour is the default.
- A light colour's alpha is ignored. Each channel is 0-1 as written, and the number form goes up to 4.
- A client below `cx_cap_modelview` 8 reads a hex colour as a bad number, so the default applies.

| Setting | What it does | Default |
|---|---|---|
| `target` | Who or what the doll shows: `player`, a creature's `ObjectToString`, `app:<row>` (an `appearance.2da` row), `model:<resref>` (any model by name) or `item:<look>` (an `@look:` string or an item's id) | nobody: the image shows `standin` |
| `size` | The view's pixel size, `<w>x<h>`, 1-1024 each. Read when the image loads | the stand-in's size, else `256x256` |
| `standin` | The picture shown until the doll is ready, a TGA texture such as a portrait | nothing: transparent |
| `standinrect` | `x,y,w,h`: show only this part of the stand-in, in its own pixels from the top left | the whole stand-in |
| `bg` | The background colour: `r,g,b,a`, each 0-1 (a missing one is 0), or `#RRGGBB` or `#RRGGBBAA`. A malformed value is clear | `0,0,0,0`, transparent |
| `yaw` | Degrees round the model. `0` sees its right side, `90` its back, `180` its left, `270` its front. Past a full turn it wraps | `0` |
| `pitch` | Degrees the camera tips down, -89 to 89. Negative looks up | `0` |
| `angle` | The camera's view angle in degrees, 1-170 | `30` |
| `dist` | Camera distance in metres, 0-1000. The starting distance when `zoom` is set | fitted to the model |
| `height` | Camera height above the feet in metres, -1000 to 1000 | fitted to the model |
| `fit` | How much room the framing leaves round the model, 0.1-10 when positive. `1.5` stands further back than `1`. `0` turns framing off, so an unset `dist` and `height` are `4` and `0.9` | `1` |
| `fitzone` | `lo,hi`: frame only this slice of a creature's height, 0 the floor and 1 the top. `0.75,1` is head and shoulders. `lo` must be below `hi` | the whole model |
| `rot` | `x,y,z` degrees: turns the model itself, apart from the camera's `yaw` and `pitch` | none |
| `clip` | `near,far`: the camera's clip distances in metres. Each end is clamped: `near` 0.001 or more, `far` 100000 or less. `near` must be below `far`, or the default stands and `/policy` lists it | `0.1,2000` |
| `drag` | Degrees the doll turns per pixel of left drag, up to `10`. `0` is off | `0` |
| `dragrange` | `min,max` degrees either side of `yaw` the turn stops at, -360 to 360 | turns freely |
| `zoom` | `min,max` metres the scroll wheel moves the camera between, 0.01-1000 | no zoom |
| `zoomstep` | Metres one scroll notch moves, 0.01-10 | `0.25` |
| `anim` | An animation name the model has, such as `creadyr` or `ctaunt`. `0` keeps the doll still. Anything else is the creature's own idle | `1`, the idle |
| `animspeed` | How fast a named animation plays, 0.05-8 times its own speed | `1` |
| `animloop` | `0` plays a named animation once | `1`, loops |
| `wear` | Items to preview, up to 8, split on spaces, commas or semicolons: `@look:` strings or item ids. See [Previewing Gear](#previewing-gear) | nothing |
| `vfx` | `row[:part],...`: up to 16 `visualeffects.2da` rows, each on a body part 0-255, or `all` to copy the target's effects. See [Visual Effects](#visual-effects) | none |
| `vfxmute` | `1` silences the effects' sounds | `0` |
| `light` | `engine` for the character-screen light, `server` for your own. Anything else is `engine`, and `/policy` lists it | `engine` |
| `lightcolor` | `r,g,b` of your light, each 0-4, or `#RRGGBB` or `#RRGGBBAA` | `1,1,1` |
| `lightdir` | `x,y,z` the light comes from: x right, y up, z toward the viewer. Made unit length | `0.35,0.5,0.8` |
| `lightambient` | `r,g,b` added to every surface, each 0-4, or a hex colour as in `lightcolor` | `0.25,0.25,0.25` |

## Limits

- Eight views at a time, counting cards and the held image. A ninth keeps its stand-in.
- Keep `size` to what the window needs. Each view is its own creature and texture.
- A model or appearance row the client doesn't have leaves the view on its stand-in. An effect row it doesn't have is skipped.
- A doll shows a cloak only while the player's cloak option is on.

Every setting, range and default is in the [UI policy contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md#model-views).
