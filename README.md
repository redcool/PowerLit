# PowerLit

[English](README.md) | [简体中文](README.zh-CN.md)


A scene-rendering shader suite for URP: weather FX (wind / snow / rain / thunder), fog, GI/IBL, planar reflection, plus lightweight and baked-lightmap variants.


Docs: see Reference Gits below (dependent repos & docs):
- https://github.com/redcool/PowerUtilities.git
- https://github.com/redcool/PowerShaderLib.git

========================================================
## Features

### URP/PowerLit (main shader)
`Shader "URP/PowerLit"` — `PowerLit/PowerLit.shader`, full-featured scene PBR renderer.

- **Weather FX** — wind / snow / rain / thunder, driven by global params from `PowerUtilities.PowerLitWeatherControl` (see Usage):
  - Wind: `_WIND_ON` (defined in the shader), vertex wind animation (`WindAnimationVertex`), needs vertex color.r
  - Snow: `_SNOW_ON` keyword, snow accumulation (`ApplySnow`/MixSnow), edge-first (`_ApplyEdgeOn`), noise-based (`_SnowNoiseTiling`, `_SnowNoiseWeights`), optional normal flattening `_SnowNormalMask`
  - Rain: `_RAIN_ON` keyword, rain flow UV distortion (`GetRainFlowUVOffset`), ripple (`_RippleTex`, `CalcRipple`), rain tint + PBR override (`_RainColor`/`_RainMetallic`/`_RainSmoothness`), slope/height attenuation
  - Thunder: animated light via `AnimationCurve` + `Gradient` in the weather control, Additive/Replace modes
- **Fog** — `PowerUtilities.PowerLitFogControl` + `SphereFogData`; height fog + depth fog + noise (`_DEPTH_FOG_NOISE_ON`), sphere fog layers via structured buffer `_SphereFogDatas` and split float/vector arrays (`SphereFogDataSplitter`), `SIMPLE_FOG` fallback
- **GI / IBL** — lightmap + SH (LIGHTMAP_ON), custom IBL cube `_IBL_ON`/_IBLCube or `unity_SpecCube0`, box projection `_REFLECTION_PROBE_BOX_PROJECTION_1`, reflection dir offset, fresnel, `_LightmapColor` tint
- **Planar reflection** — `_PLANAR_REFLECTION_ON`, samples `_ReflectionTexture` with screen UV (reverse U/V options); helper floor shader `Unlit/Floor` (`PowerLit/Scripts/PlanarReflection/Floor.shader`)
- **PBR core** — metallic/smoothness/occlusion mask (`_MetallicMaskMap` RGBA), normal map, parallax (`_PARALLAX`), detail PBR mask overlay (`_DETAIL_ON`, world-projected/triplanar), emission incl. world-height emission, surface-below tint (`_SURFACE_BELOW_ON`), storey/window emission (`_STOREY_ON`), curved world, big shadows (`BigShadows`), custom shadow bias, stencil, MRT outputs (normal + motion vectors + world pos), forward + `UniversalGBuffer` (deferred) + ShadowCaster/DepthOnly/DepthNormals/Meta passes
- **Skyboxes** — `Skybox/Sky1` (`Sky1.shader`), `Skybox/Procedural FarClouds` (with far-clouds modifications)

### URP/FastLit (lightweight variant)
`Shader "URP/FastLit"` — `FastLit/FastLit.shader`. Cheaper PBR rendering for high object counts; shares the weather property set (Wind / Snow / Rain / Fog) and supports both forward and `UniversalGBuffer` passes, with two LOD subshaders and a `MIN_VERSION` path (`FastLit/Lib/PBRForwardPassMin.hlsl`) that strips most keywords.

- Specular modes: PBR (`_PBRMODE_PBR`), Aniso (`_PBRMODE_ANISO`), Charlie/cloth (`_PBRMODE_CHARLIE`)
- Cell (toon) diffuse `_CellDiffuseOn`, detail PBR mask, storey emission, custom light + custom IBL, planar reflection, parallax, curved world, additional lights w/ optional shadows, DOTS-ready input (`FastLit/Lib/PBRInput.hlsl`)

### URP/BakedPbrLit (+ Simple / Terrain) — baked-lightmap variants
`Baked/BakedPbrLit.shader`, `Baked/BakedPbrLit_Simple.shader`, `Baked/BakedPbrLit_Terrain.shader` (shared `Baked/BakedPbrLitInput.hlsl`, DOTS instancing support).

- **URP/BakedPbrLit** — baked-lighting PBR: optional GI diffuse (`CALC_GI_DIFF` lightmap/SH) and GI specular (`CALC_GI_SPEC`), custom IBL `_IBL_ON`, optional main-light lit (`_MainLightOn`) + shadows, normal map (`NORMAL_MAP_ON`), texture arrays + UDIM (`MAIN_TEX_ARRAY`), premul alpha / RGBM, selectable UV channel (`_UseUV`)
- **URP/BakedPbrLit_Simple** — simplified "simple output color" variant (same baked GI/lighting options, minimal extras)
- **URP/BakedPbrLit_Terrain** — terrain variant: 4 splat maps (`_Splat0..3`) + control map (`_Control`, non-sRGB) + base map, splat edge blending and blend weights, optional normal map, baked GI/IBL + main light

### pbr1 variants (deferred lighting / terrain)
- `pbr1_DeferedLighting/pbr1_DeferedLighting.shader` → `Shader "Hidden/URP/pbr1_DeferedLighting"` — deferred lighting overlay pass (LightMode `DeferedLighting`) that samples the GBuffer (`Lib/PBRInput.hlsl`, `Lib/PBRPass.hlsl`, `Lib/Lights.hlsl`) and applies PBR lighting + fog; material `pbr1_DeferedLighting.mat` included
- `pbr1_Terrain/Terrain_pbr1.shader` → `Shader "URP/Terrain/pbr1"` — forward terrain shader (base map / normal / PBR mask, `_PBRMODE_*` specular modes, parallax, thin film, additional lights, fog; `Lib/PBRForwardPass.hlsl`); material `Terrain_pbr1.mat` included

### Editor / inspector
Shaders use the custom inspector `PowerUtilities.PowerShaderInspector` (from the PowerShaderLib repo) with `Profiles/` (Layout.json, Helps.txt, Colors.txt, i18n.txt) defining the inspector layout; `PowerLitWeatherControlEditor` and `PowerLitFogControlEditor` are custom editors for the control components. The weather settings are overridable through `PowerLitWeatherSettings` (ScriptableObject).

========================================================
## Folder structure

    PowerLit/
    ├─ PowerLit/                        # main package (asmdef: PowerLit, refs URP + PowerUtilities)
    │  ├─ PowerLit.shader               # Shader "URP/PowerLit"
    │  ├─ Lib/                          # PowerLitInput / PowerLitCore / PowerLitForwardPass /
    │  │                                #   DeferedPass / DepthNormalsPass / GI / PowerLitCommon(.hlsl)
    │  ├─ Scripts/
    │  │  ├─ Control/                   # PowerLitWeatherControl(.cs), PowerLitWeatherSettings(.cs),
    │  │  │                             #   PowerLitFogControl(.cs), SphereFogData(.cs)
    │  │  └─ PlanarReflection/          # Floor.shader (Unlit/Floor) + Floor.mat + controlMap.png
    │  ├─ Prefabs/                      # WeatherControl.prefab (PowerLitWeatherControl + PowerLitFogControl)
    │  ├─ Particles/Ultimate VFX/       # Rain.prefab, SnowStorm.prefab VFX (sprites/textures/materials)
    │  ├─ Profiles/                     # PowerShaderInspector UI profiles (Layout/Helps/Colors/i18n)
    │  ├─ Arts/                         # sample assets (Palm, NoiseTex, storeyLightsMask.png ...)
    │  ├─ Scenes/  Test/                # sample scenes & materials (URP_PowerLit(.mat), Skybox_*.mat ...)
    │  ├─ Sky1.shader                   # Skybox/Sky1
    │  ├─ Skybox-Procedural FarClouds.shader   # Skybox/Procedural FarClouds
    │  └─ PowerLit.asmdef
    ├─ FastLit/                         # Shader "URP/FastLit" (+ Lib/, Profiles/, Test/)
    ├─ Baked/                           # BakedPbrLit(.shader/.hlsl), BakedPbrLit_Simple, BakedPbrLit_Terrain
    ├─ pbr1_DeferedLighting/            # Hidden/URP/pbr1_DeferedLighting (+ Lib/)
    └─ pbr1_Terrain/                    # URP/Terrain/pbr1 (+ Lib/)

========================================================
## Usage

### 1 Render Whether (scene weather setup)

    1 create empty in hierarchy
    2 add component(PowerLitWeatherControl),
        control wind,snow,rain,thunder
    3 add component(PowerLitFogControl),
         control fog
    4 create material (use shader URP/PowerLit) assign to object
        4.1 set Wind,Snow,Fog,Rain

Details:

- **PowerLitWeatherControl** (weather controller, runs in edit mode). It writes global shader params every frame:
  - Wind direction = `transform.forward` → `_GlobalWindDir` (xyz dir + intensity in w), `_GlobalWindIntensity`
  - `_GlobalFogIntensity`, `_IsGlobalFogOn`; `_GlobalRainIntensity`, `_IsGlobalRainOn`; `_GlobalSnowIntensity`/snow color, `_IsGlobalSnowOn`; sky exposure `_GlobalSkyExposure`
  - `_WeatherNoiseTexture` (noise texture used by Fog/Rain), `_SceneMatCap` + `_SceneMatCap_ST`
  - Thunder: drive a `Light` with an `AnimationCurve` (intensity) + `Gradient` (color) over `thunderTime`, repeated at random `thunderInvervalTime`; `ThunderMode.Additive / Replace`
  - Particles flow camera: assign `Rain.prefab` / `SnowStorm.prefab` (Ultimate VFX); they follow `followTarget` (defaults to Camera.main) at `followSpeed` and are shown/hidden by global intensity and on/off
  - Cloud shadow: optional `FX/Others/BoxCloudShadow` box attached to the camera (`_CloudShadowOn` etc.)
  - Ready-made prefab: `PowerLit/Prefabs/WeatherControl.prefab` already contains both PowerLitWeatherControl and PowerLitFogControl.
- **PowerLitFogControl** (fog controller). Publishes height fog + depth fog params as shader globals (`_HeightFogMin/_HeightFogMax/_HeightFogMinColor/_HeightFogMaxColor`, `_FogNearColor/_FogFarColor`, `_FogDistance`, `_FogNoiseTilingOffset`, `_FogNoiseParams` ...), syncs Unity `RenderSettings.fog`, and uploads `sphereFogDatas` (list of `SphereFogData`) via a structured buffer `_SphereFogDatas` and per-property arrays; the first item is the default/global fog. Mat shader's `_SphereFogId` picks which fog layer a surface uses.
- **Weather keywords (v2.1.1+)** — per-material `shader_feature` toggles inside the shader inspector: `_SNOW_ON`, `_WIND_ON`, `_RAIN_ON` (Wind is compiled in via `#define _WIND_ON`). Each effect only renders when BOTH the material keyword and the matching global toggle (`_IsGlobalWindOn` / `_IsGlobalSnowOn` / `_IsGlobalRainOn`) are on.

### 2 FastLit (lightweight)

Create a material with **URP/FastLit** for cheaper shading. It exposes the same Wind / Snow / Rain / Fog properties plus specular mode (PBR / Aniso / Charlie), cell diffuse, details, storey emission and planar reflection. Two subshaders (LOD 600 full, LOD 300 reduced) pick the feature set automatically; `MIN_VERSION` uses `PBRForwardPassMin.hlsl` which strips most keywords.

### 3 Baked variants

Create a material with **URP/BakedPbrLit** (or **URP/BakedPbrLit_Simple**) for baked-lightmap props: enable `CALC_GI_DIFF` / `CALC_GI_SPEC` to use lightmap + SH, `_IBL_ON` for custom IBL, `_MainLightOn` to keep a lit main light; `MAIN_TEX_ARRAY` enables texture arrays / UDIM. For terrain use **URP/BakedPbrLit_Terrain** with 4 splat maps + a control map (+ optional base map). These variants do not use the weather system.

### 4 pbr1 variants

- `Hidden/URP/pbr1_DeferedLighting` is a deferred lighting pass shader (place it on the deferred lighting pass material `pbr1_DeferedLighting.mat`), applying PBR lighting/fog on top of the GBuffer.
- `URP/Terrain/pbr1` (Terrain_pbr1.shader) is a forward terrain shader with PBR/Aniso/Charlie specular, parallax, thin film, additional lights and fog.

========================================================
## Reference Git

https://github.com/redcool/PowerUtilities.git
https://github.com/redcool/PowerShaderLib.git

put them into same folder.

(These two repos provide the shared libraries the shaders `#include` (`../../PowerShaderLib/...`) and the `PowerUtilities.*` editor/runtime helpers referenced by `PowerLit.asmdef` and the custom editor `PowerUtilities.PowerShaderInspector`.)

========================================================
## Changelog

* v2.1.1
optimise PowerLit
add keywords(shader_feature)

1 weather fx keywords
_SNOW_ON
_WIND_ON
_RAIN_ON

2
parallax move vs