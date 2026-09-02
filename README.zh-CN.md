# PowerLit

[English](README.md) | [简体中文](README.zh-CN.md)

## 简介

这是一套面向 URP（通用渲染管线）的场景渲染着色器套件：天气特效（风 / 雪 / 雨 / 闪电）、雾效、GI/IBL 光照、平面反射，以及轻量与烘焙光照贴图变体。其中主着色器 `URP/PowerLit` 是功能完整的情景 PBR 渲染器，同时支持前向与延迟（UniversalGBuffer）渲染；`URP/FastLit` 提供面向高物体数量的轻量 PBR 渲染；`URP/BakedPbrLit`（含 Simple / Terrain）则针对烘焙光照场景。

相关文档（依赖的仓储及文档）见下方「参考仓库 / 依赖（Reference Gits）」章节：
- https://github.com/redcool/PowerUtilities.git
- https://github.com/redcool/PowerShaderLib.git

## 功能特性（Features）

### URP/PowerLit（主着色器）
`Shader "URP/PowerLit"` — `PowerLit/PowerLit.shader`，功能完整的情景 PBR 渲染器。

- **天气特效（Weather FX）** — 风 / 雪 / 雨 / 闪电，由 `PowerUtilities.PowerLitWeatherControl` 的全局参数驱动（见使用说明）：
  - 风：`_WIND_ON`（在着色器中定义），顶点风力动画（`WindAnimationVertex`），需要顶点颜色的 R 通道（vertex color.r）
  - 雪：`_SNOW_ON` 关键字，积雪累积（`ApplySnow`/MixSnow），优先边缘（`_ApplyEdgeOn`），基于噪声（`_SnowNoiseTiling`、`_SnowNoiseWeights`），可选法线压平 `_SnowNormalMask`
  - 雨：`_RAIN_ON` 关键字，雨流 UV 扭曲（`GetRainFlowUVOffset`），涟漪（`_RippleTex`、`CalcRipple`），雨水染色 + PBR 覆盖（`_RainColor`/`_RainMetallic`/`_RainSmoothness`），坡度/高度衰减
  - 闪电：通过天气控制组件中的 `AnimationCurve` + `Gradient` 驱动的动态光照，Additive/Replace 模式
- **雾效（Fog）** — `PowerUtilities.PowerLitFogControl` + `SphereFogData`；高度雾 + 深度雾 + 噪声（`_DEPTH_FOG_NOISE_ON`），通过结构化缓冲 `_SphereFogDatas` 及分离的 float/vector 数组（`SphereFogDataSplitter`）实现球体雾层，`SIMPLE_FOG` 后备方案
- **GI / IBL** — 光照贴图 + 球谐（LIGHTMAP_ON / SH），自定义 IBL 立方体贴图 `_IBL_ON`/_IBLCube 或 `unity_SpecCube0`，盒体投影 `_REFLECTION_PROBE_BOX_PROJECTION_1`，反射方向偏移，菲涅尔，`_LightmapColor` 染色
- **平面反射** — `_PLANAR_REFLECTION_ON`，以屏幕 UV（反向 U/V 选项）采样 `_ReflectionTexture`；辅助地面着色器 `Unlit/Floor`（`PowerLit/Scripts/PlanarReflection/Floor.shader`）
- **PBR 核心** — 金属度/光滑度/环境光遮蔽贴图（`_MetallicMaskMap` RGBA），法线贴图，视差（`_PARALLAX`），细节 PBR 遮罩叠加（`_DETAIL_ON`，世界投影/三平面映射），自发光（含世界高度自发光），地表下方着色（`_SURFACE_BELOW_ON`），楼层/窗户自发光（`_STOREY_ON`），弯曲世界，大阴影（`BigShadows`），自定义阴影偏移，模板缓冲，MRT 输出（法线 + 运动矢量 + 世界坐标），前向 + `UniversalGBuffer`（延迟） + ShadowCaster/DepthOnly/DepthNormals/Meta 通道
- **天空盒** — `Skybox/Sky1`（`Sky1.shader`）、`Skybox/Procedural FarClouds`（含远云修改）

### URP/FastLit（轻量变体）
`Shader "URP/FastLit"` — `FastLit/FastLit.shader`。面向高物体数量的更廉价 PBR 渲染；共享天气属性集（风 / 雪 / 雨 / 雾），同时支持前向与 `UniversalGBuffer` 通道，包含两个 LOD 子着色器，以及一个 `MIN_VERSION` 路径（`FastLit/Lib/PBRForwardPassMin.hlsl`），该路径会剔除大部分关键字。

- 高光模式：PBR（`_PBRMODE_PBR`）、各向异性（`_PBRMODE_ANISO`）、Charlie/布料（`_PBRMODE_CHARLIE`）
- 卡通（Toon）漫反射 `_CellDiffuseOn`，细节 PBR 遮罩，楼层自发光，自定义光照 + 自定义 IBL，平面反射，视差，弯曲世界，附加光源（可选阴影），DOTS 就绪输入（`FastLit/Lib/PBRInput.hlsl`）

### URP/BakedPbrLit（+ Simple / Terrain）— 烘焙光照贴图变体
`Baked/BakedPbrLit.shader`、`Baked/BakedPbrLit_Simple.shader`、`Baked/BakedPbrLit_Terrain.shader`（共享 `Baked/BakedPbrLitInput.hlsl`，支持 DOTS 实例化）。

- **URP/BakedPbrLit** — 烘焙光照 PBR：可选 GI 漫反射（`CALC_GI_DIFF` 光照贴图/SH）与 GI 高光（`CALC_GI_SPEC`），自定义 IBL `_IBL_ON`，可选主光源照明（`_MainLightOn`）+ 阴影，法线贴图（`NORMAL_MAP_ON`），纹理数组 + UDIM（`MAIN_TEX_ARRAY`），预乘 alpha / RGBM，可选 UV 通道（`_UseUV`）
- **URP/BakedPbrLit_Simple** — 简化的「简单输出颜色」变体（同样的烘焙 GI/光照选项，额外功能极少）
- **URP/BakedPbrLit_Terrain** — 地形变体：4 张拼接（splat）贴图（`_Splat0..3`）+ 控制贴图（`_Control`，非 sRGB）+ 基础贴图，splat 边缘混合与混合权重，可选法线贴图，烘焙 GI/IBL + 主光源

### pbr1 变体（延迟光照 / 地形）
- `pbr1_DeferedLighting/pbr1_DeferedLighting.shader` → `Shader "Hidden/URP/pbr1_DeferedLighting"` — 延迟光照叠加通道（LightMode `DeferedLighting`），采样 GBuffer（`Lib/PBRInput.hlsl`、`Lib/PBRPass.hlsl`、`Lib/Lights.hlsl`）并应用 PBR 光照 + 雾效；附材质 `pbr1_DeferedLighting.mat`
- `pbr1_Terrain/Terrain_pbr1.shader` → `Shader "URP/Terrain/pbr1"` — 前向地形着色器（基础贴图 / 法线 / PBR 遮罩，`_PBRMODE_*` 高光模式，视差，薄膜干涉，附加光源，雾效；`Lib/PBRForwardPass.hlsl`）；附材质 `Terrain_pbr1.mat`

### 编辑器 / 检查器
着色器使用自定义检查器 `PowerUtilities.PowerShaderInspector`（来自 PowerShaderLib 仓储），其中 `Profiles/`（Layout.json、Helps.txt、Colors.txt、i18n.txt）定义了检查器布局；`PowerLitWeatherControlEditor` 与 `PowerLitFogControlEditor` 是控制组件的自定义编辑器。天气设置可通过 `PowerLitWeatherSettings`（ScriptableObject）进行覆盖。

## 目录结构（Folder structure）

    PowerLit/
    ├─ PowerLit/                        # 主包 (asmdef: PowerLit, 引用 URP + PowerUtilities)
    │  ├─ PowerLit.shader               # 着色器 "URP/PowerLit"
    │  ├─ Lib/                          # PowerLitInput / PowerLitCore / PowerLitForwardPass /
    │  │                                #   DeferedPass / DepthNormalsPass / GI / PowerLitCommon(.hlsl)
    │  ├─ Scripts/
    │  │  ├─ Control/                   # PowerLitWeatherControl(.cs), PowerLitWeatherSettings(.cs),
    │  │  │                             #   PowerLitFogControl(.cs), SphereFogData(.cs)
    │  │  └─ PlanarReflection/          # Floor.shader (Unlit/Floor) + Floor.mat + controlMap.png
    │  ├─ Prefabs/                      # WeatherControl.prefab (PowerLitWeatherControl + PowerLitFogControl)
    │  ├─ Particles/Ultimate VFX/       # Rain.prefab、SnowStorm.prefab VFX（精灵图/纹理/材质）
    │  ├─ Profiles/                     # PowerShaderInspector UI 检查器配置 (Layout/Helps/Colors/i18n)
    │  ├─ Arts/                         # 示例资源 (Palm, NoiseTex, storeyLightsMask.png ...)
    │  ├─ Scenes/  Test/                # 示例场景及材质 (URP_PowerLit(.mat), Skybox_*.mat ...)
    │  ├─ Sky1.shader                   # 天空盒着色器 Skybox/Sky1
    │  ├─ Skybox-Procedural FarClouds.shader   # 天空盒着色器 Skybox/Procedural FarClouds
    │  └─ PowerLit.asmdef
    ├─ FastLit/                         # 着色器 "URP/FastLit" (+ Lib/, Profiles/, Test/)
    ├─ Baked/                           # BakedPbrLit(.shader/.hlsl)、BakedPbrLit_Simple、BakedPbrLit_Terrain
    ├─ pbr1_DeferedLighting/            # 着色器 Hidden/URP/pbr1_DeferedLighting (+ Lib/)
    └─ pbr1_Terrain/                    # 着色器 URP/Terrain/pbr1 (+ Lib/)

## 使用说明（Usage）

### 1 场景天气设置（Render Whether）

    1 在层级面板（Hierarchy）中创建空物体
    2 添加组件（PowerLitWeatherControl），
        控制风、雪、雨、闪电
    3 添加组件（PowerLitFogControl），
        控制雾效
    4 创建材质（使用着色器 URP/PowerLit）并赋给物体
        4.1 设置 Wind、Snow、Fog、Rain

详细信息：

- **PowerLitWeatherControl**（天气控制器，可在编辑模式下运行）。它每帧写入全局着色器参数：
  - 风向 = `transform.forward` → `_GlobalWindDir`（xyz 方向 + w 分量强度）、`_GlobalWindIntensity`
  - `_GlobalFogIntensity`、`_IsGlobalFogOn`；`_GlobalRainIntensity`、`_IsGlobalRainOn`；`_GlobalSnowIntensity`/雪颜色、`_IsGlobalSnowOn`；天空曝光 `_GlobalSkyExposure`
  - `_WeatherNoiseTexture`（雾效/雨使用的噪声纹理）、`_SceneMatCap` + `_SceneMatCap_ST`
  - 闪电：用 `AnimationCurve`（强度）+ `Gradient`（颜色）在 `thunderTime` 时间内驱动一个 `Light`，并以随机 `thunderInvervalTime` 间隔重复；`ThunderMode.Additive / Replace`
  - 粒子跟随相机：指定 `Rain.prefab` / `SnowStorm.prefab`（Ultimate VFX）；它们以 `followSpeed` 跟随 `followTarget`（默认为 Camera.main），并根据全局强度与开关显示/隐藏
  - 云阴影：可选 `FX/Others/BoxCloudShadow` 盒子挂到相机上（`_CloudShadowOn` 等）
  - 现成预制体：`PowerLit/Prefabs/WeatherControl.prefab` 已同时包含 PowerLitWeatherControl 与 PowerLitFogControl。
- **PowerLitFogControl**（雾效控制器）。以全局着色器变量发布高度雾 + 深度雾参数（`_HeightFogMin/_HeightFogMax/_HeightFogMinColor/_HeightFogMaxColor`、`_FogNearColor/_FogFarColor`、`_FogDistance`、`_FogNoiseTilingOffset`、`_FogNoiseParams` ...），同步 Unity 的 `RenderSettings.fog`，并通过结构化缓冲 `_SphereFogDatas` 与逐属性数组上传 `sphereFogDatas`（`SphereFogData` 列表）；第一项为默认/全局雾。材质着色器的 `_SphereFogId` 决定表面使用哪一层雾。
- **天气关键字（v2.1.1+）** — 着色器检查器内逐材质的 `shader_feature` 开关：`_SNOW_ON`、`_WIND_ON`、`_RAIN_ON`（风通过 `#define _WIND_ON` 编译加入）。每个特效仅在材质关键字与对应的全局开关（`_IsGlobalWindOn` / `_IsGlobalSnowOn` / `_IsGlobalRainOn`）同时开启时才渲染。

### 2 FastLit（轻量版）

创建使用 **URP/FastLit** 的材质以获得更廉价的着色效果。它暴露相同的风 / 雪 / 雨 / 雾属性，外加高光模式（PBR / Aniso / Charlie）、卡通漫反射、细节、楼层自发光与平面反射。两个子着色器（LOD 600 完整版、LOD 300 精简版）自动选择特性集；`MIN_VERSION` 使用 `PBRForwardPassMin.hlsl`，该文件会剔除大部分关键字。

### 3 Baked 变体

创建使用 **URP/BakedPbrLit**（或 **URP/BakedPbrLit_Simple**）的材质用于烘焙光照贴图物体：启用 `CALC_GI_DIFF` / `CALC_GI_SPEC` 以使用光照贴图 + 球谐（SH），`_IBL_ON` 使用自定义 IBL，`_MainLightOn` 保留受光主光源；`MAIN_TEX_ARRAY` 启用纹理数组 / UDIM。地形请使用 **URP/BakedPbrLit_Terrain**，带 4 张拼接（splat）贴图 + 控制贴图（+ 可选基础贴图）。这些变体不使用天气系统。

### 4 pbr1 变体

- `Hidden/URP/pbr1_DeferedLighting` 是延迟光照通道着色器（放在延迟光照通道材质 `pbr1_DeferedLighting.mat` 上），在 GBuffer 之上应用 PBR 光照/雾效。
- `URP/Terrain/pbr1`（Terrain_pbr1.shader）是前向地形着色器，支持 PBR/Aniso/Charlie 高光、视差、薄膜干涉、附加光源与雾效。

## 参考仓库 / 依赖（Reference Gits）

https://github.com/redcool/PowerUtilities.git
https://github.com/redcool/PowerShaderLib.git

请将它们放在同一目录下。

（这两个仓库提供了着色器 `#include`（`../../PowerShaderLib/...`）所需的共享库，以及 `PowerLit.asmdef` 与自定义编辑器 `PowerUtilities.PowerShaderInspector` 所引用的 `PowerUtilities.*` 编辑器/运行时辅助类。）

## 备注 / 更新记录（Notes / Changelog）

* v2.1.1
优化 PowerLit
新增关键字（shader_feature）

1 天气特效关键字
_SNOW_ON
_WIND_ON
_RAIN_ON

2
视差移动 vs
