# LOTRO Performance Guide

Sharp, readable picture and PvMP sight range. Cap FPS in the **driver**, then spend GPU on textures, materials, draw
distance, and lighting. Cut AA, stencil / Very High shadows, overbright bloom, and dense grass.

On a strong GPU, cap around **90 FPS** so there is headroom for own-choice extras (nicer picture, lower FPS): Post
Processing + Glow + AO, High Quality Lighting, DX10 Dynamic Shadows **High**, Surface Reflections **High**. Overbright
Bloom stays **Off**.

Copy a template over `Documents\The Lord of the Rings Online\UserPreferences64.ini` with LOTRO **closed**:

- [UserPreferences.low.ini](./UserPreferences.low.ini) — ~2 GB VRAM / 1080p (example: MSI GE70 / GTX 850M)
- [UserPreferences.high.ini](./UserPreferences.high.ini) — 6 GB+ VRAM / 1440p (example: G14 / RTX 3060 on Odyssey G5)

Ctrl+O = Options. Ctrl+F = FPS. Start Overall **Medium** or **High**, then override **Adv Graphics**.

---

## Setup

### Hygiene

Plugged in, Windows **High performance**, laptop intakes unobstructed. Close browsers/overlays. Install LOTRO on an
**SSD** (HDD makes streaming stalls last longer). Heat mid-session collapses FPS.

### Discrete GPU

On hybrid laptops, the iGPU loses both FPS and quality.

NVIDIA Control Panel → Manage 3D Settings → Program Settings → add `lotroclient64.exe` → Preferred graphics processor →
**High-performance NVIDIA**.

Windows → Graphics settings → add `lotroclient64.exe` → **High performance**.

Confirm Options → Graphics shows the NVIDIA adapter, not Intel/AMD. If it is still wrong, in the INI try
`DisplayAdapter=0`, then `1`, then `2`.

### Launcher (set before Play)

Launcher menu (caret next to Minimize/Close) → **Options**. These are not in-game Graphics. Changing them while the
client runs does nothing.

| Setting                           | What it does                                                                                                                                                                                                             | Low                             | High |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|------|
| **64-bit client**                 | Uses `lotroclient64.exe`. Needed for a large texture cache and for DXVK.                                                                                                                                                 | On                              | On   |
| **Use high resolution game data** | Downloads the HQ texture pack (multi-GB). Sharper world/character textures. Heavy on 2 GB VRAM. In-game **Texture Detail** can only sample HQ files if this is On. After toggling, let the launcher finish any download. | Off until walk hitching is gone | On   |

### Cap FPS in NVIDIA, not in LOTRO

Uncapped FPS wastes heat and GPU budget. In-game Sync / Triple Buffer / Max FPS stay Off / high so you do not
double-limit.

Program settings for `lotroclient64.exe`:

| Setting                      | What it does                                                           | Low                        | High                                           |
|------------------------------|------------------------------------------------------------------------|----------------------------|------------------------------------------------|
| Preferred graphics processor | Forces the dGPU on Optimus laptops                                     | High-performance NVIDIA    | High-performance NVIDIA                        |
| Maximum Frame Rate           | Caps GPU work. Stable cap > spiky uncapped FPS                         | **40–45**                  | **90** (141 / 162 only if you already hold 90) |
| Vertical Sync                | Stops tearing. Adaptive follows the cap inside the monitor’s VRR range | On / Adaptive              | Adaptive                                       |
| Power management             | Stops the laptop GPU from downclocking mid-fight                       | Prefer maximum performance | Prefer maximum performance                     |
| Antialiasing mode            | Lets the game control AA (keep AA Disabled in-game)                    | Application-controlled     | Application-controlled                         |
| Texture filtering - Quality  | Slightly nicer mips; cheap vs shadows                                  | Quality                    | Quality                                        |
| Threaded optimization        | Better CPU submission on multi-core                                    | On                         | On                                             |

---

## Settings

What each Options row does, and the value in each template. **Own choice** = nicer picture, lower FPS; drop these first
if the cap is missed.

### Graphics (main tab)

| Setting                                       | What it does                                                                                                         | Low             | High            | INI                                                       |
|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------|-----------------|-----------------|-----------------------------------------------------------|
| Detect Optimal Settings                       | Auto preset. Use once, then ignore — it is not tuned for PvMP sight range.                                           | ignore          | ignore          | —                                                         |
| Overall Graphics Quality                      | Bulk preset. Override Advanced after.                                                                                | Medium/High     | High            | —                                                         |
| Graphics Hardware Level                       | DX11 unlocks modern lighting, shadows, water, AO. DX9 looks flatter and lighter. Stay on DX11 unless it is unstable. | DirectX 11      | DirectX 11      | `GraphicsCore=D3D11`                                      |
| Full Screen Resolution                        | Pixel count. Native is the biggest clarity lever. Drop resolution last.                                              | 1920×1080       | 2560×1440       | `Resolution`                                              |
| Screen Mode                                   | Fullscreen usually has the steadiest pacing. Borderless if you alt-tab a lot.                                        | Fullscreen      | Fullscreen      | `ScreenMode` / `FullScreen`                               |
| Aspect Ratio                                  | Wrong values stretch or letterbox.                                                                                   | match panel     | 16x9            | `AspectRatio`                                             |
| Antialiasing                                  | Softens edges (MSAA-style). Expensive fill-rate; weak PvMP value. 1440p already softens edges.                       | Disabled        | Disabled        | `Antialiasing`                                            |
| Ambient Light / Brightness / Contrast / Gamma | Color grading only — no FPS cost. Nudge Brightness if nights are too dark; keep enemy silhouettes readable.          | defaults (~1.0) | defaults (~1.0) | `AmbientLightBoost` / `Brightness` / `Contrast` / `Gamma` |
| PvMP Performance Override                     | Auto-lowers graphics/UI in monsterplay. Can hide combat FX you need.                                                 | Off             | Off             | `PVMPPerformanceOverride`                                 |

### Advanced Graphics — Objects

| Setting                  | What it does                                                                                                                                                                               | Low      | High      | INI                  |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------|----------------------|
| **Object Draw Distance** | How far **players, NPCs, and placed objects** stay rendered. This is PvMP vision. Costs CPU/GPU as more entities draw. Never cut first. If crowds melt FPS, cut Crowd Quality before this. | VeryHigh | UltraHigh | `ObjectDrawDistance` |
| **Model Detail**         | How soon meshes drop to cheaper LODs with distance. Ultra + long draw distance streams many unique meshes — classic walk-hitch on 2 GB VRAM.                                               | High     | UltraHigh | `ModelDetail`        |
| **Material Detail**      | Quality of surface shaders (how solid materials look). Big visual upgrade; usually cheaper than shadows or AA.                                                                             | High     | High      | `MaterialDetail`     |

### Advanced Graphics — Scenery

| Setting                     | What it does                                                                                                                        | Low      | High     | INI                     |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------|----------|----------|-------------------------|
| **Landscape Draw Distance** | How far **terrain, hills, large scenery** draw. Keep/bridge/elevation reads in the Moors. Cheaper to cut than Object Draw Distance. | High     | VeryHigh | `LandscapeDrawDistance` |
| **Frill Distance**          | How far grass/flowers/ground clutter draw. Ultra grass at long range is pure cost.                                                  | Medium   | Medium   | `FrillDistance`         |
| **Frill Density**           | How much clutter spawns inside that distance. Updated zones spam foliage; mid values still look alive.                              | 0.40     | 0.40     | `FrillDensity`          |
| **Frill Terrain Color**     | Tints grass/clutter to match the terrain. Cheap.                                                                                    | On       | On       | `FrillTerrainColor`     |
| **Distance Imposters**      | Cheap far-away stand-ins for distant scenery. Keep On with high landscape distance.                                                 | On       | On       | `DistantImposters`      |
| **Atmospheric Detail**      | Rain, snow, haze intensity. Mood without Ultra particle spam.                                                                       | Medium   | Medium   | `AtmosphericsDetail`    |
| **DX11 Interactive Water**  | How advanced water looks and reacts. Fill-rate near rivers/coasts.                                                                  | Disabled | Low      | `InteractiveWater`      |
| **Landscape Shore Effects** | Soft water shorelines. Extra fill-rate near water.                                                                                  | Disabled | Disabled | `LandscapeShoreEffects` |

### Advanced Graphics — Texturing

| Setting                        | What it does                                                                                                                                                   | Low         | High        | INI                  |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|----------------------|
| **Texture Detail**             | Resolution of world/character textures. Main “sharp world” lever. Needs launcher HQ pack On to have the high-res files. Drop one step if hitching after loads. | High        | VeryHigh    | `TextureDetail`      |
| **Texture Filtering**          | How textures are sampled at glancing angles. Anisotropic = best angled clarity.                                                                                | Anisotropic | Anisotropic | `TextureFiltering`   |
| **Anisotropic Filter Quality** | Strength of that filtering. Diminishing returns past 8x.                                                                                                       | 4x          | 8x          | `AnisotropicQuality` |

### Advanced Graphics — Lighting

| Setting                             | What it does                                                                                                                                            | Low      | High | INI                           |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|----------|------|-------------------------------|
| **High Quality Lighting**           | Extra lighting pass (normal maps, richer light). Own choice.                                                                                            | Off      | On   | `MultiPassLighting`           |
| **Per Pixel Lighting Attenuation**  | Softer light falloff / consistent specular. Known flicker/strobe on some GPUs (caves, rock, Bree paths) — uncheck if you see it.                        | On       | On   | `PerPixelLightingAttenuation` |
| **Specular Lighting**               | Highlights on metal and wet surfaces. Cheap relative to shadows.                                                                                        | On       | On   | `SpecularLighting`            |
| **Surface Reflections**             | Reflections on water and shiny surfaces. Needs **Post Processing Effects On**. High is a large picture change. Skip Very High / Ultra High. Own choice. | Disabled | High | `SurfaceReflections`          |
| **Landscape Lighting Quality**      | How richly the landscape is lit. High is the usual sweet spot.                                                                                          | Medium   | High | `LandscapeLightingQuality`    |
| **DX10 Distant Landscape Lighting** | Better lighting on far terrain. Turn Off if distant hills hitch.                                                                                        | Off      | On   | `FarLandscapeNormalMaps`      |

### Advanced Graphics — Shadows

| Setting                         | What it does                                                                                                                                                                               | Low            | High       | INI                                                                 |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|------------|---------------------------------------------------------------------|
| **Landscape Shadows**           | Soft shadows from buildings/props onto terrain. Expensive fill-rate.                                                                                                                       | Disabled       | Low        | `LandscapeStaticObjectShadows`                                      |
| **Blob Shadows**                | Oval blobs under characters when detailed shadows are off. Tiny visual, small cost.                                                                                                        | Off            | Off        | `BlobShadows`                                                       |
| **Stencil Shadows**             | Character / indoor prop shadow-volume distance. Separate from Blob and Dynamic. Usually not worth it.                                                                                      | Disabled       | Disabled   | `StencilShadows`                                                    |
| **Environment Stencil Shadows** | Extra stencil shadows for indoor props. Fluff.                                                                                                                                             | Off            | Off        | `EnvironmentStencilShadows`                                         |
| **DX10 Dynamic Shadows**        | Real-time outdoor shadow maps (characters/trees onto the ground). Biggest DX10/11 FPS sink. High is the picture win; Very High adds terrain as casters and is rarely worth it. Own choice. | Disabled (`0`) | High (`2`) | `ShadowMapQuality` (`0` Disabled, `1` Low, `2` High, `3` Very High) |
| **DX11 Ambient Occlusion**      | Darkens creases and contact points. Lives in **Shadows**, not Post-processing. Own choice. Uncheck if hair/flicker bugs.                                                                   | Off            | On         | `AmbientOcclusion`                                                  |

### Advanced Graphics — Particle Effects

| Setting                          | What it does                                                                                                      | Low | High | INI                          |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------|-----|------|------------------------------|
| **Dynamic Particle Rendering**   | Which skill/world particles render. Keep **All** so you see CC, heals, corruptions. Drop only if combat hitching. | All | All  | `DynamicParticles`           |
| **Precipitation Effects**        | Rain and snow particles. Off in huge fights if weather hitching.                                                  | On  | On   | `PrecipitationEffects`       |
| **Static Environmental Objects** | Particle FX on immobile props (torches, waterfalls). Off for a small save in dense towns.                         | On  | On   | `StaticEnvironmentalObjects` |

### Advanced Graphics — Post-processing

| Setting                     | What it does                                                                                                                                           | Low  | High | INI                     |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|------|------|-------------------------|
| **Post Processing Effects** | Master toggle for glow, bloom, and the full reflection path. Off = flatter, cheaper picture. Glow and reflections do nothing without this. Own choice. | Off  | On   | `VideoPostEffects`      |
| **Volumetric Sun Light**    | Extra sun shafts / fog lighting. Fill-rate for little PvMP value.                                                                                      | Off  | Off  | `VolumetricLight`       |
| **Glow Mapping**            | Glow on lamps, eyes, magic. This is the pretty glow, **not** Overbright Bloom. Needs Post Processing On. Own choice.                                   | Off  | On   | `GlowMapping`           |
| **Overbright Bloom Filter** | Extra light bleed that washes out contrast. Leave Off even when post-FX is On.                                                                         | Off  | Off  | `OverbrightBloomFilter` |
| **Blur Filter Quality**     | Dreamy blur strength. Keep Low so combat stays readable.                                                                                               | Low  | Low  | `BlurFilterQuality`     |
| **Bloom Intensity**         | Bloom strength. Slide down in hazy zones (Lothlórien). Do not confuse with Glow Mapping.                                                               | 1.00 | 1.00 | `BloomIntensity`        |

### Advanced Graphics — Performance

Near the **bottom** of Adv Graphics.

| Setting                        | What it does                                                                                                                       | Low         | High        | INI                        |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|----------------------------|
| **Player Mesh Combining**      | Batches distant player meshes. Helps Moors/Bree crowds. Off only if memory-pressure hitching.                                      | On          | On          | `MeshCombining`            |
| **Avatar Update Visible**      | Shows updated hobbit/dwarf avatar meshes. Only relevant for those races. Not an FPS lever.                                         | Off         | Off         | `AvatarUpdateVisible`      |
| **Avatar Texture Compositing** | Composites layered face/outfit textures. Off reduces facial detail and helps crowds on 2 GB. On is the pretty-characters choice.   | Off         | On          | `AvatarTextureCompositing` |
| **3D Object Portraits**        | Renders 3D heads in the portrait UI. Heavy FPS sink for almost no gain.                                                            | Off         | Off         | `EnablePortraits`          |
| **Texture Cache Size**         | How much **system RAM** LOTRO reserves to keep textures loaded. Higher = fewer reload stutters. Keep max if you have a lot of RAM. | Max (~0.95) | Max (~0.95) | `MemoryUsage`              |
| **Player Crowd Quality**       | Slider **0.00–2.00** (same kind of control as Texture Cache Size). Quality of nearby players in crowds. Higher = nicer avatars, more cost in keeps/zergs. `0.50` is a readable middle. Drop toward `0.00` only in zergs. | 0.50        | 0.50        | `PlayerCrowdQuality`       |

### Advanced Graphics — Display

| Setting                  | What it does                                                             | Low   | High                                      | INI               |
|--------------------------|--------------------------------------------------------------------------|-------|-------------------------------------------|-------------------|
| **Refresh Rate**         | Monitor refresh in fullscreen. Wrong values can flicker or black-screen. | 60 Hz | 144 Hz (or 165 if Windows is set to that) | `RefreshRate`     |
| **Sync to Refresh Rate** | In-game VSync. Prefer the driver cap + Adaptive.                         | Off   | Off                                       | `SyncToRefresh`   |
| **Triple Buffering**     | Extra back buffer with VSync. Avoid stacking with the driver.            | Off   | Off                                       | `TripleBuffering` |

### Troubleshoot tab

| Setting                | What it does                                                                                                                                                   | Low                              | High                   | INI                |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|------------------------|--------------------|
| **Engine Speed**       | How hard the client pushes simulation/render updates. Too high can hitch on weak CPUs; too low feels sluggish. Try High if FPS looks fine but motion hitching. | Very High (try High if hitching) | Very High              | `EngineSpeed`      |
| **Maximum Frame Rate** | In-game limiter. Feels worse than a driver cap. Leave high.                                                                                                    | leave high (NVIDIA 40–45)        | leave high (NVIDIA 90) | `MaximumFrameRate` |

### UI / Combat / Chat

Keep skill FX that telegraph CC, heals, and corruptions.

| Setting                                          | What it does                                                          | Low / High             |
|--------------------------------------------------|-----------------------------------------------------------------------|------------------------|
| Combat Options → Play Optional Combat Animations | Extra flair on your character. Costs CPU in big fights.               | Off                    |
| Chat → Profanity Filter                          | Can hitch when parsing busy Moors chat.                               | Off                    |
| Character → Cosmetics                            | Hide cloak / disable cosmetic pets in Moors for fewer skinned meshes. | optional               |
| UI Special Effects (non-essential)               | Extra UI particle chrome.                                             | Off what you can spare |

---

## If FPS or hitching is bad

Cut in this order so you keep sight range and picture as long as possible:

1. Overbright Bloom is already Off. Next: Surface Reflections **Disabled**, DX10 Dynamic Shadows **Low** then
   **Disabled**, High Quality Lighting Off, AO Off, Glow Off, Post Processing Off
2. Landscape Shadows / Stencil Shadows → Disabled
3. Frill Density → ~0.40
4. Player Crowd Quality → toward 0.00 (zerg only)
5. Model Detail / Interactive Water → one step down
6. Atmospheric Detail → Low
7. Texture Detail one step, or launcher HQ pack Off, if VRAM hitching
8. Resolution one step (last resort)
9. **Never first:** Object Draw Distance (PvMP blindness)
10. **Do not cut first:** Texture Cache Size (keep high if you have RAM)

Then Landscape Draw Distance one step — still not Object Draw Distance.

| Pattern                                                                     | What it is                                                                                                                                                                                           | What to do                                                                                                                     |
|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| FPS stays high (e.g. 50–60) but the world freezes 0.5–3s while walking      | Streaming / **VRAM thrash** — assets load or get evicted as you move. Texture Cache is **system RAM**; it does not fix 2 GB VRAM. HQ + Ultra models + UltraHigh object distance is the usual recipe. | LOTRO on SSD. HQ pack Off or Texture Detail down. Model Detail down. Object DD one step (not first). Keep `MemoryUsage` ~0.95. |
| Same freezes when players first appear, then ease while they stay on screen | Mesh/texture upload spikes                                                                                                                                                                           | Same as above; Crowd Quality toward 0.00 in zergs                                                                              |
| Freezes when combat starts / particles dump                                 | CPU / Engine Speed / particles                                                                                                                                                                       | Engine Speed High; Dynamic Particles down only if needed                                                                       |
| World freezes, UI/chat still moves, FPS “looks fine”                        | Often **server sync** (Ettenmoors)                                                                                                                                                                   | Not a graphics fix                                                                                                             |
| Continuous low FPS everywhere, no freezes                                   | GPU bound, **wrong GPU**, or fill-rate too high                                                                                                                                                      | Force dGPU. Then cut own-choice extras (reflections, dynamic shadows, HQ lighting, AO, glow)                                   |
| Soft / blurry picture, OK FPS                                               | Resolution / textures / materials too low                                                                                                                                                            | Native resolution, HQ pack + Texture Detail up (if VRAM allows), Material High                                                 |
| Cannot see players far enough                                               | Object Draw Distance too low                                                                                                                                                                         | Raise to High+                                                                                                                 |
| Missing buff/combat visuals in Moors                                        | PvMP Performance Override                                                                                                                                                                            | Off                                                                                                                            |
| DXVK worse than native / black screens                                      | Wrong Vulkan device, or old GPU + new DXVK                                                                                                                                                           | HUD must show the NVIDIA GPU; else remove DXVK                                                                                 |
| RAM climbing / system lag                                                   | Cache + browsers                                                                                                                                                                                     | Close Chrome; only then slightly lower Texture Cache                                                                           |

---

## Low-end (~2 GB VRAM)

Example: MSI **GE70 2PL-096** — i7-4710HQ, 16 GB DDR3L, **GTX 850M 2 GB** + Intel HD 4600, 17.3" 1080p 60 Hz, 512 GB
SSD + 1 TB HDD.

**What limits this class:** 2 GB VRAM (walk hitching with “good” FPS), HDD streaming if LOTRO is not on the SSD. 16 GB
RAM is enough for max texture cache — do not cut `MemoryUsage` first.

| Situation                     | Target                                      |
|-------------------------------|---------------------------------------------|
| Open world / light combat     | 35–50 FPS                                   |
| Ettenmoors small fights       | 30–40 FPS                                   |
| Moors zerg / Bree / festivals | 20–30 FPS (zergs are often also server lag) |

NVIDIA cap **40–45**. Force the **850M**, not Intel. LOTRO on the **SSD**. HQ pack **Off** until Bree-land walking is
clean, then retest On.

Copy [UserPreferences.low.ini](./UserPreferences.low.ini). If walk hitching remains: HQ already Off → Texture Detail
High (already) → Model Detail Medium → Object Draw Distance High → Landscape High → Engine Speed High → Dynamic
Particles lower.

---

## High-end (6 GB+ VRAM, 1440p)

Example: ASUS ROG Zephyrus G14 **GA401QM-HZ282T** (Ryzen 9 5900HS, **RTX 3060 6 GB**, 60–80 W) + Samsung Odyssey **G5
G52A** 27" **2560×1440** 144 Hz (FreeSync Premium / G-Sync Compatible). Laptop lid is 1080p — not the play display.

**What limits this class:** fill-rate at 1440p (about 1.78× the pixels of 1080p), CPU/engine in zergs, Moors server
sync, Optimus using the **AMD iGPU**, thermals / Silent / battery. 6 GB VRAM is enough for HQ textures — do not copy the
low-end cuts unless something is actually hitching. Do not run 1080p on this 27" panel; it looks soft.

| Situation                 | Target at 1440p                   |
|---------------------------|-----------------------------------|
| Open world / light combat | Hold the **90** cap               |
| Ettenmoors small fights   | 50–80 FPS                         |
| Moors zerg / keep fights  | 35–60 FPS (often also server lag) |
| Bree / festivals          | 45–75 FPS                         |

Force **RTX 3060** (NVIDIA + Windows). Armoury Crate: plugged in, **Turbo** or **Performance**, GPU mode **Ultimate** /
MUX if the SKU has it. Odyssey at 2560×1440, 144 Hz, 100% scaling; USB-C/DP preferred (HDMI 2.0 is usually fine for
1440p 144 Hz). NVIDIA cap **90** + Adaptive; enable **G-SYNC Compatible** if NVIDIA lists the Odyssey.

Copy [UserPreferences.high.ini](./UserPreferences.high.ini). If 1440p still feels heavy, cut using the order above —
reflections and dynamic shadows first, not textures or Object Draw Distance.

---

## DXVK (optional)

DXVK replaces Direct3D 9/11 with **Vulkan**. It does **not** raise texture quality. It can reduce CPU draw-call overhead
in crowds (useful in PvMP) and can add first-visit shader hitching. Native **DirectX 11** is the baseline.

Inject into the folder that contains `lotroclient64.exe`. Keep LOTRO on DX11 (D3D11→Vulkan). Enable the HUD once
(`DXVK_HUD=1` or `fps,devinfo`) and confirm it shows the **NVIDIA** GPU, not Intel/AMD.

A/B the same Ettenmoors fight. Keep DXVK only if 1% lows clearly win.

- **850M (Maxwell):** often neutral or worse on new DXVK. Try an older build or skip it.
- **3060 (Ampere):** more likely to help crowds than fill-rate. First session in a new zone can hitch while shaders
  compile; that is expected.
