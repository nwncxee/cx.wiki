# MTR Additions

One `.mtr` works for both vanilla NWN:EE and CX (Alloy). Vanilla ignores unknown `parameter` lines; CX reads the additions below. Parameter names are case-insensitive.

## Weather Opt-Outs

By default, Alloy covers exposed upward-facing surfaces with snow and wets/puddles surfaces during rain. Add either or both lines to a `.mtr` to opt that material out independently:

```text
parameter int CxSnowCover 0
parameter int CxRainWetness 0
```

| Line | Default | What it does |
| --- | --- | --- |
| `parameter int CxSnowCover 0` | `1` (allowed) | Disables weather snow cover on surfaces using this material. |
| `parameter int CxRainWetness 0` | `1` (allowed) | Disables rain wetting, standing puddles, and puddle ripples on surfaces using this material. |

- **Syntax:** `parameter float` (`0` / `1`) is also accepted. When stated more than once, the last line wins.
- **NWScript override:** Toggle either per object at runtime via `SetMaterialShaderUniformInt(oObj, "CxSnowCover", 0)` or `SetMaterialShaderUniformInt(oObj, "CxRainWetness", 0)` (`1` re-enables; clearing/resetting restores `.mtr` defaults).
- **Independent of PBR:** Applies regardless of `light.brdf` and does not turn a stock material into a physical (`Cx*`) PBR material.
- **Surface-only:** Shadows and shelter (`weather.cover`) remain intact. Static ground decals with either opt-out stay out of the deferred decal layer so weather on the ground underneath does not cover them.

## Modern Material & Cut-Out Parameters

CX also reads glTF-style PBR parameters and alpha-to-coverage for fine cut-outs alongside stock `.mtr` fields:

| Line | Range | Default | What it does |
| --- | --- | --- | --- |
| `parameter float CxMetallic 1.0` | 0–1 | 0 | Physical metalness. Marks the material physical. |
| `parameter float CxRoughness 0.4` | 0–1 | stock roughness | Perceptual glTF/Substance roughness (`CxRoughness 0.5` ≈ stock `0.25`). Marks the material physical. |
| `parameter int CxOrm 1` | 0/1 | 0 | Reads `texture11` as glTF-packed **R** occlusion, **G** roughness, **B** metalness. Marks the material physical. |
| `parameter float CxClearcoat 1.0` | 0–1 | 0 | Glossy clear coat layer (varnish, lacquer, wet stone). |
| `parameter float CxClearcoatRoughness 0.15` | 0–1 | 0.15 | Perceptual roughness of the clear coat. |
| `parameter float CxSheenColor 0.6 0.5 0.7` | 0–1 each | black (off) | Grazing-angle cloth rim colour (linear RGB). |
| `parameter float CxSheenRoughness 0.5` | 0–1 | 0.5 | Spread of the sheen rim. |
| `parameter float CxEmissiveStrength 8` | 0–100 | 1 | HDR multiplier on the self-illumination map (`texture5`). |
| `parameter int NWN_ALPHA_MODE 2` | `2` | — | Draws cut-out textures with alpha-to-coverage instead of a hard 0.2 alpha cut (hair cards, fur, chains). |

For full behaviour, examples, and interaction with stock slots, see [`docs/spec/materials.md`](https://github.com/nwncxee/cx/blob/main/docs/spec/materials.md).
