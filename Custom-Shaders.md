# Custom Shaders

The Client Extender (CX) draws the game with Alloy, its own OpenGL 4.6 renderer. The shaders your module already ships keep working under it, written the way you write them for the stock client. On top of that, you can ship a **native version** of a shader that only CX players run. A native shader can keep its own textures on the graphics card from frame to frame, fill them with compute shaders, and hand back light brighter than white. A player on the stock client never loads it and sees your stock shader, unchanged.

## What You Can Do

- **Run your own shaders.** The shader pair a `.mtr` names, a sky material's shader and a fork of the post chain all run under Alloy. See [Your Shaders Under CX](#your-shaders-under-cx).
- **Ship a native version.** `cx_<name>.shd` beside `<name>.shd` runs in its place on CX. It can be a whole new shader, or a shim that includes your stock shader and replaces one part of it. See [Native Shaders](#native-shaders).
- **Restyle Alloy itself.** Every stage of Alloy's own pipeline, from the lit shader to the tone curve, can be replaced by a `.shd` of the same name. See [Replacing Alloy's Own Shaders](#replacing-alloys-own-shaders).

## Before You Start

- In `/settings`, under General, turn on **Enable chat commands**. The `/alloy` commands on this page need it.
- Under General, turn on **Write cx.log for bug reports** (an Advanced setting). CX then writes `cx.log`, in your home folder on Linux and beside `cx.cfg` on Windows. Every log line this page mentions is in that file.
- Ship shaders the way you ship them for the stock client, in a hak or through NWSync. The `override` folder works for single-player tests. On a server, the server's hak wins over your `override` folder.
- **Iterating without restarting:** Under Alloy, you can place shaders in a `development/` folder or linked git repository, turn on **Watch Dev Folders for Live Reload** (or press **Reload Dev Now** / type `/mods reload`), and see `.shd`, `.mtr`, texture, and model changes live inside a running module. See [Mod & Asset Manager](Mod-and-Asset-Manager#developer-live-hot-reload).
- Otherwise, restart the client after you change a shader.

## Your Shaders Under CX

### Material Shaders

A `.mtr` that names both a `customShaderVS` and a `customShaderFS` gets programs of its own under Alloy. Any pair runs: nothing is matched by name. The programs compile in the background the first time a part with that material is drawn, and are kept in the shader cache. Until they are ready, the part draws with Alloy's plain lit shader.

**The vertex half** runs after Alloy's own vertex work. Its outputs (`gl_Position`, `vPosWorld`, `vPosView`, `vVertexNormal` and the rest) start out holding Alloy's values, so a half that leaves one alone hands Alloy's back. Whatever you leave there is what Alloy draws and lights. A plant that sways in your vertex shader sways, and so does its shadow.

**The fragment half** changes the surface, and Alloy lights it. When your `main()` starts, Alloy has already done the stock setup: `FragmentColor` holds the texel, `vFragmentNormal` the shading normal, and `fSpecularity`, `fRoughness`, `fMetallicness` and `SpecularColor` the material. Your call to `ApplyStandardShader()` splits the shader in two:

- The code before the call shapes the surface: its colour, normal and material.
- The code after the call runs on the lit colour, in display space, as it does in the stock client.
- A shader that never calls `ApplyStandardShader()` lights itself, and Alloy draws its result as it leaves it.

A shader with code after the call, or one that reads the per-light arrays (`numLights`, `lightPosition`, `lightColor`), draws in Alloy's forward path only. The alpha you leave in `FragmentColor` is the part's coverage.

**What your shader can read** is what the engine gives it, under the engine's own names: the varyings, `texUnit0` to `texUnit10` with their `textureNBound` flags, the noise texture and the environment cube, the material, fog, camera, player and wind terms, the module calendar, the per-light arrays, the scriptable uniforms (`scriptableInt1`, `scriptableVec1` and the rest) and the stock helper functions. `CX_ALLOY` is defined, so code inside `#ifdef CX_ALLOY` compiles only under Alloy.

**Parameters** work as in the stock client. A uniform either half declares reads the `.mtr` `parameter` line with the same name, which is case-sensitive:

- One value feeds a `float`, two to four values feed a `vec4`, and `parameter int` feeds an `int`.
- A `vec2` or `vec3` is never fed, as in the engine, so it keeps its GLSL default.
- `SetMaterialShaderUniformInt` and `SetMaterialShaderUniformVec4` override a parameter on one object.
- A pair takes up to twelve parameters.

**What differs from the stock client:**

- UV sets 1 to 3 read UV set 0.
- The stock noise and hash helpers (`NoiseSimplex2D`, `Random` and the rest) behave the same but return different values, unless your shader includes the engine's own file for them.
- The vertex half can read `texUnit0` to `texUnit10`. The noise texture and the environment cube reach the fragment half only.

**Checking it.** `grep "mtr shader:" cx.log` lists every pair a material named and what Alloy did with it. `grep "Alloy content pair" cx.log` says which halves run and anything the translation could only approximate. A pair that cannot run says why, marked `NOT RUN`.

### Sky Shaders

A sky material's `customShaderFS` runs whole, as written for the stock client: the engine's names in, display-space colour out through `gl_FragColor`.

### The Post Chain

A fork of the game's post-processing shader, `fsfbpostpr.shd` or the `inc_postpr.shd` it includes, runs whole, `main()` and all. So an effect your chain draws over the frame from the scriptable uniforms, such as a spell's area on the ground, works under Alloy too. It works in display space, as the chain does in the stock client.

## Native Shaders

A native shader is a second version of one of your shaders. It is named `cx_` plus the shader's resref (its file name without `.shd`), so `cx_puddle_fs.shd` sits beside `puddle_fs.shd`. CX runs it in place of the stock one. The stock client never asks for a `cx_` file, so one module works for both. A resref is at most 16 characters with `cx_` included, so the shader it replaces can have 13 at most.

| Your shader | Its native version |
|---|---|
| Either half of the pair a `.mtr` names | `cx_<vs>` or `cx_<fs>`. A half with no native version runs as written |
| A sky material's `customShaderFS` | `cx_<fs>`. It hands back linear light, not display colour, so a sun can be 40 times white and bloom |
| The post chain, `fsfbpostpr` | `cx_fsfbpostpr`, in display space like the chain |

A native shader is compiled with `CX_NATIVE` defined, so a library both versions include can tell which one it is in. Beyond what the stock shader can do, a native shader can:

- keep **images**, textures your own code writes, on the graphics card from frame to frame;
- fill them with **passes**, compute shaders that CX runs once or every frame;
- name a **fog colour** for the area's fog to meet, and an **overlay** to add over the whole frame.

You declare these with `#pragma cx_` lines at the top of the native shader. A shader compiler skips pragmas it doesn't know, so the lines don't affect how the shader itself compiles.

### Example: Rain On A Puddle

A puddle that raindrops ripple. A pass simulates the water's surface in a 128 × 128 image, one step every frame, and the fragment shader tilts the surface by the water's slope. A stock client draws the same puddle, flat.

The material names a vertex and a fragment shader, since the engine needs both:

```
customshaderVS puddle_vs
customshaderFS puddle_fs
texture0 my_puddle_texture
parameter float vTint 0.55 0.60 0.65 1.0
```

`puddle_vs.shd` and `puddle_fs.shd` are the stock versions, the only ones a stock client sees:

```glsl
// puddle_vs.shd
#define SHADER_TYPE 1
#include "inc_standard"

void main()
{
    ApplyStandardShader();
}
```

```glsl
// puddle_fs.shd
#define SHADER_TYPE 2
#define LIGHTING 1
#include "inc_standard"

uniform vec4 vTint;

void main()
{
    FragmentColor = vec4(1.0);
    SetupStandardShaderInputs();
    FragmentColor.rgb *= vTint.rgb;
    ApplyStandardShader();
    gl_FragColor = FragmentColor;
}
```

`cx_puddle_fs.shd` is the native version. Its first two lines declare the image and the pass that fills it:

```glsl
// cx_puddle_fs.shd
#pragma cx_image waves tex2d 128 128 rg16f history
#pragma cx_pass frame puddle_rain waves

#define SHADER_TYPE 2
#define LIGHTING 1
#include "inc_standard"

uniform vec4 vTint;
uniform sampler2D waves;    // the image above, found by its name

void main()
{
    FragmentColor = vec4(1.0);
    SetupStandardShaderInputs();

    // One copy of the simulation covers 2 x 2 metres and repeats across the ground.
    vec2 uv = vPosWorld.xy * 0.5;
    vec2 t = 1.0 / vec2(textureSize(waves, 0));
    float dx = texture(waves, uv + vec2(t.x, 0.0)).r - texture(waves, uv - vec2(t.x, 0.0)).r;
    float dy = texture(waves, uv + vec2(0.0, t.y)).r - texture(waves, uv - vec2(0.0, t.y)).r;
    vFragmentNormal = normalize(vFragmentNormal - vec3(dx, dy, 0.0) * 2.0);

    FragmentColor.rgb *= vTint.rgb;
    ApplyStandardShader();
    gl_FragColor = FragmentColor;
}
```

`puddle_rain.shd` is the pass, a compute shader:

```glsl
// puddle_rain.shd: one step of a ripple simulation. r = the water's height now, g = its height a frame ago.
layout(local_size_x = 8, local_size_y = 8) in;

layout(rg16f) uniform writeonly image2D waves;   // this frame's copy: the pass writes it
uniform sampler2D waves_prev;                    // last frame's copy: the pass reads it
uniform int cxFrame;
uniform int cxFresh;

float HeightAt(ivec2 p, ivec2 size)
{
    return texelFetch(waves_prev, (p + size) % size, 0).r;
}

void main()
{
    ivec2 p = ivec2(gl_GlobalInvocationID.xy);
    ivec2 size = imageSize(waves);
    if (any(greaterThanEqual(p, size)))
        return;
    // A fresh image holds zeros, not last frame: start from still water.
    if (cxFresh != 0)
    {
        imageStore(waves, p, vec4(0.0));
        return;
    }
    vec2 last = texelFetch(waves_prev, p, 0).rg;
    float around = HeightAt(p + ivec2(1, 0), size) + HeightAt(p - ivec2(1, 0), size)
                 + HeightAt(p + ivec2(0, 1), size) + HeightAt(p - ivec2(0, 1), size);
    float h = (around * 0.5 - last.g) * 0.985;

    // A raindrop every fourth frame, each somewhere new.
    if ((cxFrame & 3) == 0)
    {
        uvec2 r = uvec2(uint(cxFrame) * 747796405u + 2891336453u, uint(cxFrame) * 2654435761u + 1013904223u);
        ivec2 drop = ivec2((r >> 8u) % uvec2(size));
        if (distance(vec2(p), vec2(drop)) < 1.5)
            h -= 0.6;
    }
    imageStore(waves, p, vec4(h, last.r, 0.0, 0.0));
}
```

Ship all four `.shd` files. How the pieces meet:

- `cx_image waves tex2d 128 128 rg16f history` makes a 128 × 128 image with two channels of half floats. `history` keeps a second copy holding last frame's contents, which a shader reads as `waves_prev`.
- `cx_pass frame puddle_rain waves` runs `puddle_rain.shd` at the start of every frame, once for each texel of `waves`, in work groups of the size its `local_size` line declares.
- Every shader finds the image by its name. A `sampler2D waves` reads it as a texture, an `image2D waves` writes it, and its `layout(rg16f)` must match the format the pragma declared.
- The pass runs before anything is drawn, so the fragment shader reads this frame's water.
- The simulation advances one step per frame, so its ripples spread faster at a higher frame rate. A real effect would scale its step by the frame time.

### Native Shims: Replacing One Part

The puddle's native version repeats its whole fragment shader. For a big shader, that's a second copy to keep in step: every fix has to be made in both. A **shim** avoids that. It includes the stock shader whole and replaces only the part it improves, so the stock shader stays the one copy of everything else, and the shim is a few lines long.

The stock shader marks the part a shim may replace with a hook. The stock code goes under `#else`, and a prototype, the function's first line with no body, goes under `#ifdef`. A stock client never defines the hook's macro, so it compiles the stock code exactly as before.

Here is the puddle again, written this way. The stock `puddle_fs.shd` now has two slow swells that drift with the clock, and marks the function that makes them as one a native version may replace:

```glsl
// puddle_fs.shd
#define SHADER_TYPE 2
#define LIGHTING 1
#include "inc_standard"

uniform vec4 vTint;

// The water's surface. A native version may supply its own: see cx_puddle_fs.shd.
#ifdef PUDDLE_SURFACE_ELSEWHERE
vec3 PuddleNormal(vec3 n);
#else
vec3 PuddleNormal(vec3 n)
{
    // Two slow swells that drift with the clock: cheap, and the same on every client.
    float t = float(worldtimerTimeOfDay) * 0.001;
    vec2 p = vPosWorld.xy;
    vec2 slope = 0.03 * vec2(cos(p.x * 3.0 + t * 1.7), cos(p.y * 2.3 - t * 1.3));
    return normalize(n - vec3(slope, 0.0));
}
#endif

void main()
{
    FragmentColor = vec4(1.0);
    SetupStandardShaderInputs();
    vFragmentNormal = PuddleNormal(vFragmentNormal);
    FragmentColor.rgb *= vTint.rgb;
    ApplyStandardShader();
    gl_FragColor = FragmentColor;
}
```

The native version is now only the part it replaces:

```glsl
// cx_puddle_fs.shd
#pragma cx_image waves tex2d 128 128 rg16f history
#pragma cx_pass frame puddle_rain waves

#define PUDDLE_SURFACE_ELSEWHERE
#include "puddle_fs"

uniform sampler2D waves;

// Raindrops instead of swells: the slope of the water the pass simulates.
vec3 PuddleNormal(vec3 n)
{
    vec2 uv = vPosWorld.xy * 0.5;
    vec2 t = 1.0 / vec2(textureSize(waves, 0));
    float dx = texture(waves, uv + vec2(t.x, 0.0)).r - texture(waves, uv - vec2(t.x, 0.0)).r;
    float dy = texture(waves, uv + vec2(0.0, t.y)).r - texture(waves, uv - vec2(0.0, t.y)).r;
    return normalize(n - vec3(dx, dy, 0.0) * 2.0);
}
```

`puddle_vs.shd` and `puddle_rain.shd` stay as they are above. How a shim works:

- The shim defines the hook's macro and then includes the stock shader, which leaves its own version of the function out.
- The replacement comes after the include. Everything the stock shader declares is in scope there: its uniforms, its helper functions and the engine's names.
- Don't give the shim a `main()`. The stock shader's `main()` runs and calls the replacement. A second `main()` fails to compile.
- The `#pragma cx_` lines go in the shim, since only a native shader's own text is read for them.
- Under CX the whole program compiles as GLSL 4.60, the stock part included, so the replacement can use anything OpenGL 4.6 offers. The stock client compiles your stock shader as it always has.
- A shim can also fix a part that behaves differently under Alloy (see [What differs from the stock client](#material-shaders)) without changing what stock players see.
- `CX_NATIVE` is defined while CX compiles a shim, so for a one-line difference the stock shader can test `#ifdef CX_NATIVE` itself.

A sky shim needs one more line. A native sky hands back linear light, and a stock sky's `main()` ends in display colour, so convert it at the end of the stock `main()`:

```glsl
#ifdef CX_NATIVE
    // A native sky hands back linear light: undo the display encoding, as CX does for a stock sky.
    gl_FragColor.rgb = pow(clamp(gl_FragColor.rgb, 0.0, 1.0), vec3(2.2));
#endif
```

That line clamps to white, so light brighter than white, such as an HDR sun, has to be added after it.

### The Declarations

```
#pragma cx_image   <name> tex2d <width> <height> <format> [flags]
#pragma cx_image   <name> tex3d <width> <height> <depth> <format> [flags]
#pragma cx_image   <name> view <divisor> <format> [flags]
#pragma cx_pass    once|frame <pass resref> <image>
#pragma cx_fog     <image> <x> <y>
#pragma cx_overlay <image>
```

- Every word on these lines is a name or a whole number, separated by spaces. Write `128 128`, never `128x128`: a shader compiler reads the pragma too, and some refuse that spelling and fail the whole shader.
- Only the native shader's own text is read for these lines. A pragma inside an included file doesn't count.
- `<name>` is the uniform name your shaders use for the image: up to 31 characters, and not starting with `gl_`.
- `tex2d` and `tex3d` sizes are in texels. A `view` image is the size of the game's view divided by the divisor (1 to 8, rounded up), so it follows the window.
- Formats: `rgba8`, `rgba16f`, `rgba32f`, `rg16f`, `rg8`, `r16f`, `r32f`, `r8`, `r11f_g11f_b10f`.
- A `once` pass runs when the images are made. A `frame` pass runs at the start of every frame the shader is in use. Passes run in the order you declare them.

| Flag | What it does |
|---|---|
| `history` | Keeps a second copy holding last frame's contents, read as `<name>_prev`. A `frame` pass has to write the image |
| `mips` | Gives the image a full mip chain, rebuilt after every pass that writes it |
| `clamp` | Clamps reads at the edges. `tex2d` and `tex3d` images repeat by default, and `view` images always clamp |

### Reading And Writing Images

A shader reaches an image by declaring a uniform with the image's name, and the uniform's type decides how:

- A **`sampler2D` or `sampler3D`** reads the image as a texture, with linear filtering and, if you declared `mips`, its mip chain. It works in every shader built from the native shader: both halves of a material pair, the passes, and every view the shader is drawn into, including shadows and reflections.
- An **`image2D` or `image3D`** reads and writes texels with `imageLoad` and `imageStore`. Its `layout(...)` format must be the one the pragma declared. A drawing shader can hold up to 6 of these and a pass up to 8.

A drawn shader can store into an image too. With `layout(early_fragment_tests) in;` it runs only where its surface is visible on screen, so a store there means "this pixel showed". The next frame's passes can read that, which is how a native sky can tell how much of the sun a roof hides and dim its lens flare.

### The Frame Uniforms

CX sets these by name in any shader that declares them. Declare the ones you read. A stock client leaves them at 0.

| Uniform | What it holds |
|---|---|
| `int cxFrame` | A frame counter that goes up by one every frame |
| `int cxMain` | 1 while drawing into the player's view, 0 while drawing into a reflection or the environment cube |
| `int cxFresh` | 1 when the images hold nothing from last frame: they were just made, or the shader wasn't in use last frame |
| `mat4 cxInvVp` | The player's view, clip space to world space, without the anti-aliasing jitter |
| `mat4 cxPrevVp` | Last frame's view, world space to clip space, for reprojecting a history image |
| `vec3 cxEye` | The camera's position in the world |
| `ivec2 cxView` | The size of the game's view, in pixels |
| `int cxOverlay` | 1 on a frame a native shader's overlay is added over the frame |

A pass also gets everything the stock shaders get: the module calendar (`moduleHour` and the rest), the weather, the scriptable uniforms, the fog, the time of day and the camera.

### When Things Run

1. At the start of each frame, before anything is drawn, CX makes any image that doesn't exist yet. It remakes a `view` image when the window's size changes. It runs the `once` passes after making images, so they also run again after a resize, a module change or a lost graphics context.
2. Then, for every native shader in use last frame or this one, CX swaps the two copies of each `history` image and runs the `frame` passes.
3. The frame is drawn.

A native shader nothing draws, such as a sky while you're indoors or a material with no part on screen, stops running its passes from the next frame on. When it comes back, `cxFresh` is 1 for one frame.

### Example: A Native Sky

A sky shows the rest: linear light out, the camera from `cxEye`, and a fog colour. The stock `mysky.shd`, the `customShaderFS` the sky material names:

```glsl
// mysky.shd
#include "inc_common"

void main()
{
    vec3 dir = normalize(vPosWorld - m_view_inv[3].xyz);
    float up = clamp(dir.z, 0.0, 1.0);
    gl_FragColor = vec4(mix(vec3(0.70, 0.76, 0.84), vec3(0.20, 0.38, 0.72), up), 1.0);
}
```

Its native version, and the pass that colours the sky by the hour:

```glsl
// cx_mysky.shd
#pragma cx_image skyBand tex2d 64 1 rgba16f clamp
#pragma cx_pass frame mysky_band skyBand
#pragma cx_fog skyBand 0 0

uniform sampler2D skyBand;
uniform vec3 cxEye;

void main()
{
    vec3 dir = normalize(vPosWorld - cxEye);
    vec3 sky = texture(skyBand, vec2(clamp(dir.z, 0.0, 1.0), 0.5)).rgb;
    // Linear light: a sun far brighter than 1 blooms, as a real one does.
    vec3 sunDir = normalize(vec3(0.3, 0.4, 0.6));
    float sun = smoothstep(0.9995, 0.9998, dot(dir, sunDir));
    gl_FragColor = vec4(sky + vec3(40.0, 37.0, 31.0) * sun, 1.0);
}
```

```glsl
// mysky_band.shd: the sky's colour by height, every frame. Texel 0 is the horizon, which the fog meets.
layout(local_size_x = 64) in;
layout(rgba16f) uniform writeonly image2D skyBand;

void main()
{
    int i = int(gl_GlobalInvocationID.x);
    if (i >= imageSize(skyBand).x)
        return;
    float up = (float(i) + 0.5) / float(imageSize(skyBand).x);
    float day = smoothstep(5.0, 8.0, float(moduleHour)) * (1.0 - smoothstep(18.0, 21.0, float(moduleHour)));
    vec3 c = mix(vec3(0.55, 0.62, 0.74), vec3(0.06, 0.18, 0.52), sqrt(up));
    imageStore(skyBand, ivec2(i, 0), vec4(c * mix(0.02, 1.0, day), 1.0));
}
```

### The Fog Colour

`#pragma cx_fog <image> <x> <y>` names one texel of a `tex2d` image that holds the colour the area's fog fades into, in linear light. Without it, fully fogged ground fades to the area's flat fog colour. Under a sky your shader draws, that shows as a band of the wrong colour along the horizon. Write the texel from a `frame` pass, since a sky changes over the day. CX reads it back every frame, so it reaches the fog two frames late. A module can have one fog colour.

### The Overlay

`#pragma cx_overlay <image>` names a `tex2d` or `view` image that CX adds over the whole frame, scene and sky alike: a lens flare, frost on the glass, a vignette. It is added as linear light after the tone curve, over sky and scene in the same way, so a lens ghost that crosses from sky to ground stays one ghost. A `frame` pass has to write it, and it's added only on frames its passes ran. A module can have one overlay.

If your post chain draws an effect of its own that the overlay replaces, it can step aside. Declare `uniform int cxOverlay;` inside `#ifdef CX_ALLOY` in the chain, and skip your effect while it is 1.

### When A Native Shader Fails

When a native shader fails anywhere, CX logs the reason once and runs your stock shader in its place. Failures include a malformed pragma, a pass that won't compile, an image that can't be made, a uniform whose type doesn't match its image, or a limit exceeded. The player sees your stock shader, not a broken frame. The failure sticks until the module changes or you switch `/alloy native` off and on, so a broken file costs one log line, not one every frame.

- `grep StageResources cx.log` shows everything CX did with your native shaders, and why it refused any it refused.
- The `[alloy]` line CX logs every few seconds has a `native stages:` part: each shader, how many passes it ran, how many frames it ran with no history (a still view has none), and how much image memory it holds. A shader that failed shows `FELL BACK:` and the reason.
- `/alloy native 0` runs your stock shaders everywhere, and `/alloy native 1` brings the native ones back. Use it to compare the two.

### Looking Inside

- `/alloy` prints how long the passes took on the GPU, as `native passes`.
- `/alloy snap` writes every image of every native shader into the `cx_snap` folder, beside `cx.cfg`, as `<set>_native_<image>.cxi`. It also logs, for every shader, what each frame uniform and image binding holds beside what it should.

A `.cxi` file is a text line `CXI <width> <height> <depth>`, then the texels as 32-bit floats, four channels each, the bottom row first. To read one in Python:

```python
import numpy as np

def load_cxi(path):
    head, _, body = open(path, "rb").read().partition(b"\n")
    _, w, h, d = head.split()
    return np.frombuffer(body, "<f4").reshape(int(d), int(h), int(w), 4)   # [depth][row][column][rgba]
```

If you build CX from source, its `check-shaders.py` compiles your native shaders and their passes the way CX builds them, and checks your pragmas against the same rules: `CX_CONTENT_STAGES=<your shader folder> ./check-shaders.py`.

### Limits

CX refuses a native shader past these limits and says so in `cx.log`:

| What | Limit |
|---|---|
| Native shaders in a module | 32 |
| Images per native shader | 32 |
| Passes per native shader | 32 |
| `tex2d` side | 4096 |
| `tex3d` side | 256 |
| Image memory, all native shaders together | 512 MiB |
| Fog colours and overlays in a module | one of each |

## Replacing Alloy's Own Shaders

Every stage of Alloy's own pipeline ships inside CX, and a `.shd` of the same name replaces it: the lit shader, water, grass, shadows, bloom, the tone curve and the rest. Each library a stage includes can also be replaced on its own.

1. Type `/alloy shaderdump`. CX writes every stage and library, exactly as this build compiles them, into the `cx_shader_dump` folder beside `cx.cfg`.
2. Edit the file you want to change.
3. Ship it in your hak or NWSync under the same name, or put it in `override` to test.
4. Restart the client. `cx.log` says `shader override: <name>.shd from resman` for a replacement it loaded.

Some rules keep a replacement working across CX updates:

- Leave the `$CAP$`-style tokens in the dumped files alone. CX fills them in when it compiles, so the file stays right when those sizes change.
- Keep the `//@cx-lib` and `//@cx-end` markers around each included library. A replaced library then still reaches your copy of the stage.
- Dump again after each CX update and compare it with your copy. The difference is what changed under you.
- A replacement that breaks one of Alloy's contracts is thrown away for the built-in stage, with a log line that names what to fix. The contracts cover the per-draw data layout, alpha cutouts, skinning and colour space. A replacement that doesn't compile falls back the same way.

The full list of stages, and every rule a replacement must keep, is in [the shader override contract](https://github.com/nwncxee/cx/blob/main/docs/shader-overrides.md).
