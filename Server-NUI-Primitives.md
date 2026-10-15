# Server NUI Primitives

NUI is the window system Neverwinter Nights uses for its menus, journal and inventory. The Client Extender (CX) lets your server draw more in those windows: rich tooltips, live 3D paper dolls, icons that follow the pointer, and per-window fades. You decide how each one looks. A server that sends nothing gets the stock windows, and so does a player on the stock client.

![A spell card in a Baldur's Gate 3 style window](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-bg3.webp)

## What Is In The Set

- **Rich tooltips (cards).** Panels that open beside a NUI element. A card can have tabs, gradients, icons, sections and a footer, and you set its spacing, borders and placement. See [Rich Tooltips](Rich-Tooltips).
- **Model views.** `@model:<key>` images draw a live 3D doll of the player, or of any creature, model or item, in any pose and light. Players can turn and zoom them. See [Model Views](Model-Views).
- **Item icons.** `@item:<hex>` and `@look:<hex>` images draw an item's own icon, in its own colours. A hex value is a run of base-16 digits.
- **The held image.** `held.image` shows an image under the pointer while the player carries something between windows. `held.pick.*` shows it the moment they press, before a far-off server answers.
- **Window render keys.** `nui.<id>.opacity`, `background`, `fadein` and `fadeout` set a window's opacity, its stock frame and fill, and how it fades.

The window itself is plain stock NUI, so NWScript, the game's own scripting language, can build it, settings included. Add a `"cx"` member to the window or to an element, and CX reads it when the window opens. A server extension can send the same settings as policy lines instead. A policy line is a `key=value` text line that tells the client how to draw. See [Using It From Your Server](Using-It-From-Your-Server).

## The Held Image

Send `held.image` when the player picks something up in your window, and `held.image=` when they put it down:

```
held.image=iit_belt
held.size=160
held.opacity=1
```


- The image can be a texture (a picture file the client loads, by a resref of up to 16 characters), an `@item:` or `@look:` icon, or a `@model:` view.
- `held.pick.<id>=<image>` shows the image the moment the player presses the element, before your server answers. `held.confirm` is how long it waits.
- The image goes away on its own when the window it started in closes, so a lost line can't leave a stray image on screen.

| Line | What it does | Default |
|---|---|---|
| `held.image=<image>` | Shows the image under the pointer. Empty ends it | none |
| `held.size=<px>` | Size per inventory cell the art fills, 8-128 | `32` |
| `held.opacity=<0-1>` | How solid a confirmed hold is | `0.9` |
| `held.dx`, `held.dy` | Pixels right and down from the pointer, -256 to 256 | `0` |
| `held.cursor=<id>` | The cursor shown while holding (`cursors.2da`), or `none`. The stock Use cursor looks like the default arrow, so name another id, such as `7` (Attack), for a change the player sees. Ids run 0-293 | `25`, Use |
| `held.grace=<ms>` | How long a hold survives with no NUI drawing, 0-60000. `0` never drops it | `500` |
| `held.pick.<id>=<image>` | Shows the image the moment the element is pressed. `<prefix>*` covers a family of ids | none |
| `held.confirm=<ms>` | How long a pick waits for your `held.image` answer, 50-10000 | `1000` |
| `held.pickopacity=<0-1>` | How solid a pick still waiting for you is | `0.55` |

## Window Render Keys

The keys are per window, named by the id you gave `NuiCreate`. This window is `NuiCreate(oPC, jWin, "chr")`:

```
nui.chr.background=0
```

![A window with the stock frame hidden, beside the same window with it](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/window-background.webp)

`background=0` hides the stock title bar, frame and fill, so only your widgets and your own drawing (a draw list) show. The themed windows on [Rich Tooltips](Rich-Tooltips#themes) use this to bring their own frames. These keys need Alloy, the CX renderer (the part of CX that draws the game's graphics). The client says it can use them with `cx_cap_nuirender`.

Stock NUI hides part of this on every client. `transparent` hides the fill and `border=false` hides the frame around the body. The title bar stays while the window has a title, a close button or a collapse button. A window with none of them has no title bar, and the player can't move it. `background=0` hides the title bar and keeps the window movable. The hidden bar still takes drags and clicks where it was, so draw your own title over that strip, and put any close button where the hidden one sits.

| Line | What it does |
|---|---|
| `nui.<id>.opacity=<0-1>` | The whole window's opacity |
| `nui.<id>.background=<0-1>` | The stock title bar, frame and fill. `0` hides them |
| `nui.<id>.fadein=<ms>` | Fade from invisible when the window opens |
| `nui.<id>.fadeout=<ms>` | Fade away after it closes |
| `nui.<id>.*=` | Releases the window's keys |

## Session State

Policy lines last one session. The client drops them all at the next login, so send them again each time. The player's own settings sit underneath and come back untouched. A player with CX chat commands on (`general.commands`) can type `/policy` to list every key your server holds, and the lines CX refused. See [Using It From Your Server](Using-It-From-Your-Server#when-a-line-is-refused).

## Testing Without A Server

The live harness is our test run of the real client. It feeds policy lines to that client from a file, so you don't need a server to try them. Each picture on these pages is one of its showcases. Run one, change a line and see what happens. See [the live harness](https://github.com/nwncxee/cx/blob/main/docs/live-harness.md), under "Showcases".

The exact format of each line, and every limit, is in the [UI policy contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md).
