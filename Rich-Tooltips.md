# Rich Tooltips

A card is a panel that pops up beside a NUI element when the player rests the pointer on it. Use one for an item's details, a side-by-side comparison, a spell, an active effect, or any text and icons you want shown. You choose every colour, size, gap and border, and where the card sits. CX adds no design of its own.

![An item card on a fantasy character sheet](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/card-solasta.webp)

A client without `cx_cap_card` draws no cards. CX doesn't hide the stock hover text (NUI's own tooltip) when it draws a card, so a server that sends both gets both. Policy lines are sent with the helper on [Using It From Your Server](Using-It-From-Your-Server).

## A Card

Start with the element, and give it an `id` with `NuiId`. This one is a 52 px gear slot (px is pixels) with the `id` `eq1`, showing the icon `sIcon`:

```c
json jSlot = NuiImage(JsonString(sIcon), JsonInt(NUI_ASPECT_FIT), JsonInt(NUI_HALIGN_CENTER), JsonInt(NUI_VALIGN_MIDDLE));
jSlot = NuiId(NuiWidth(NuiHeight(jSlot, 52.0), 52.0), "eq1");
```

Then send its card when the window opens. A card is one `card.<id>` line, with the card written as JSON (a text format for structured data):

```
card.eq1=[{"width":300,"tab":"Rare","blocks":[{"type":"text","size":1.3,"text":"Pink Diamond","color":"#f2e6c8"},{"type":"text","dim":true,"text":"Gem, carried"},{"type":"divider"},{"type":"status","icon":"is_light","text":"Focus for <c=#8fd0c0>Arcane Ward</c>","px":22},{"type":"status","icon":"ir_cast","text":"Once per rest, cast <c=#f2e6c8>Shield</c> without a slot","px":22},{"type":"text","italic":true,"dim":true,"text":"It hums when spells are cast nearby."},{"type":"footer","left":"Weight 0.1","right":"<c=#e9c46a>500 gp</c>"}]}]
```

- Send cards when the window opens. Never send them on hover.
- A list of up to four cards, in square brackets, draws them side by side, for a comparison.
- `card.<id>=[]` says the element has no card. An empty value releases the key, and `card.*=` releases every card.

### Blocks

A card is built from blocks, drawn top to bottom:

| Type | Draws |
|---|---|
| `text` | wrapped text |
| `status` | an icon beside wrapped text |
| `divider` | a thin rule |
| `icons` | a wrapping row of icons |
| `section` | blocks on a tinted band |
| `footer` | a band at the foot with `left` and `right` text |

A `text` block takes `size`, `color`, `dim`, `italic` and `pulse`. Its text can also carry markup, which is a few tags written inside the text: `<c=#RRGGBB>` or `<c=#RRGGBBAA>` for colour (six or eight hex digits), `<s=1.3>` for size, `<i>` for italic, `<icon=NAME>` for an inline icon and `<br>` for a line break. `{item.name}` and `{item.stack}` fill in what the client knows about the card's item.

### Images

`images` puts up to four pictures against the card's corners and edges. A picture can be a texture, an item's `@item:` icon, a `@look:` icon or a live [model view](Model-Views):

```
card.img=[{"width":260,"bg":"#101418f2","images":[{"src":"@model:card","w":120,"h":150,"at":"tr","dx":10,"dy":10}],"blocks":[{"type":"text","size":1.3,"text":"A card with a doll","color":"#ffd24a"},{"type":"text","text":"The doll is drawn by the card."}]}]
```

## Styling Every Card

One `cardstyle` line sets the look of every card. A card's own fields beat it. Set only what you want to change, and everything else keeps its default:

```
cardstyle={"bg":"#14171d","border":"#a58a52","pad":12,"color":"#e8dcc0","dimcolor":"#9a9078","tabcolor":"#a58a52","tabtext":"#14171d","divider":"#a58a5266","footerband":"#a58a5222"}
```

The style covers:

- **Colours:** text, background (flat, or a gradient down, across or corner to corner), border, dividers, footer band, tab, icon frames and dimmed text.
- **Spacing:** padding, the gaps after each kind of block, icon and divider spacing, line height and the footer's split.
- **Frames:** border thickness and which edges it draws, a second inner border, corner brackets, a glow (its spread, ring width and how fast it fades) and a text shadow.
- **Sizes:** the width range, the text size ladder and default icon and image sizes.
- **Pulse:** how faint a `pulse` line gets, how long one fade takes, and its wave: `sine`, `triangle` or `square`.

Send `cardstyle=` to restore the defaults.

## Placement And Timing

The same style sets where a card sits and how quickly it shows. This one sits to the right, 6 px off the element, shows at once and fades in 50 ms:

```
cardstyle={"bg":"#07070af6","border":"#fcee09","borderw":2,"corners":"#00f0ff","cornerlen":16,"cornerw":3,"pad":12,"color":"#e8e8ee","dimcolor":"#8a8a96","tabcolor":"#fcee09","tabtext":"#07070a","divider":"#fcee0988","footerband":"#fcee0922","side":"right","offset":6,"delay":0,"fadein":0.05,"fadeout":0.05,"leading":1.05}
```

![A card with corner brackets that shows at once](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/card-cyberpunk.webp)

- `side` is `right`, `left`, `above` or `below`. With `flip` on, the card goes to the other side when it has no room.
- `align` lines it up with the element's `start`, `center` or `end`. `dx` and `dy` nudge it further.
- `delay` is seconds before it shows. `0` is at once. Leave it out to follow the player's own tooltip delay.
- A card always stays on screen.

| Field | What it does | Default |
|---|---|---|
| `side` | Which edge of the element the cards sit against: `right`, `left`, `above`, `below` | `right` |
| `flip` | Go to the opposite side when this one has no room | `true` |
| `offset` | Pixels between the element and the card, -256 to 256 | `8` |
| `cardgap` | Pixels between side-by-side cards, -256 to 256 | `8` |
| `align` | Along that edge: `start`, `center` or `end` | `start` |
| `dx`, `dy` | A further shift right and down, -1000 to 1000 | `0` |
| `delay` | Seconds before a card shows, up to 30. `0` is at once | the player's tooltip delay |
| `fadein`, `fadeout` | Seconds for the fades, up to 10 | the player's |

The look fields (`pad`, the gaps, every colour, `borderw`, `sides`, `border2`, `corners`, `glow`, `glowfalloff`, `glowstep`, `diagmix`, `pulseshape`, `shadow`, `leading`, `slant`, the tab and the size ladder) each have their range and default in the contract's [Style](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md#style) table.


## Lists And Late Data

A list builds its row once, so every row shares one `id`. To give each row its own card, use `card.<id>#<row>`, counting rows from 0.

Sometimes the data is slow. A server a long way off may send its cards after the window has opened. So send one stand-in for a whole run of ids when the window opens, then the real cards once they're ready:

```
card.row*=[{"width":260,"tab":"ITEM","blocks":[{"type":"text","size":1.3,"text":"Stash item","color":"#fcee09"},{"type":"text","dim":true,"text":"Select it to see the full spec."}]}]
```

The longest matching prefix wins, and an exact `id` beats any prefix. A card on screen changes in place when its real one arrives. A `pulse` line can mark what is still on its way.

## Themes

The same keys build very different looks. Each of these is one showcase of the live harness, with its window script and policy lines in `tools/live/showcase/`:

| | |
|---|---|
| ![Baldur's Gate 3 style spell card](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-bg3.webp) | ![Diablo style inventory card](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-diablo.webp) |
| ![Dragon Age style dialogue card](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-dragonage.webp) | ![Mass Effect style codex card](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-masseffect.webp) |
| ![Pathfinder style spellbook card](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-pathfinder.webp) | ![SWTOR style gear comparison](https://raw.githubusercontent.com/wiki/nwncxee/cx/images/theme-swtor.webp) |

The Solasta and Cyberpunk looks are the two examples further up this page.

## Limits

A line over a limit is refused whole and written to the log, and its key ends up with no card. A size outside its range is clamped, which means pulled back to the nearest allowed value.

- 4 cards per key, 256 keys, 96 bytes per key and 12,000 bytes per line.
- 48 blocks per card, sections nested two deep, 400 characters per text.
- 16 icons per `icons` block and 4 images per card.
- 64 distinct `@look:` images and 24 text sizes across all the cards a client holds. A card that would go past either is refused.
- An icon or image that is a texture takes a resref of up to 16 characters. A longer one refuses its card.

A refused card shows up in `/policy` with its reason.

Every field, range and default is in the [UI policy contract](https://github.com/nwncxee/cx/blob/main/docs/ui-policy-contract.md#cards).
