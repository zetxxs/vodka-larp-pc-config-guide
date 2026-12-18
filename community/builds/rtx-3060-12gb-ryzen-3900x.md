# Perfil Verificado: NVIDIA RTX 3060 12 GB + AMD Ryzen 9 3900X

Primer perfil de referencia del repositorio, probado en sesiones reales comparando **LarpCity**, **Xiaohu** y **Vodka**.

> *Tarjetas visuales generadas con IA a partir de los ajustes reales y métricas medidas en este equipo:*
>
> ![Configuración Vodka v0.7.3](../assets/rtx-3060-12gb-ryzen-3900x/vodka-settings-card.jpg)
> ![Rendimiento FPS y Changelog](../assets/rtx-3060-12gb-ryzen-3900x/fps-changelog-card.jpg)

---

## 1. Especificaciones del PC
- **GPU:** NVIDIA GeForce RTX 3060 12 GB (Ampere, Driver `621.47`, Resizable BAR activo, soporte nativo `D3D12 GPU_UPLOAD`)
- **CPU:** AMD Ryzen 9 3900X (12 núcleos / 24 hilos, arquitectura Zen 2 multi-CCD)
- **RAM:** 24 GB DDR4-3200 (`23.91 GB` útiles)
- **Almacenamiento:** SSD NVMe para sistema operativo (`pagefile.sys` fijado en `32–48 GB`) + segundo SSD NVMe separado para juego y caché de shaders (nunca usar HDD mecánico para paginación)
- **Monitor:** `1920×1080 @ 165 Hz` (16:9, VRR activo)
- **Sistema Operativo:** Windows 11 26H2 (`10.0.26300`)
- **Mando:** Xbox XInput

## 2. Launcher y Perfil Base
- **Launcher principal:** **Vodka `v0.7.7`** (probado también en LarpCity `v1.3.1` y Xiaohu `v3.2.4`)
- **Perfil de consola:** `series-s` (3,977 MB stream budget nativo)
- **NVIDIA Shader Heap (`nv-profile`):** `2048 MiB` (`0x80000000`)

## 3. Rendimiento Observado
- **Ciudad densa (tráfico `65%`):** **20–26 FPS base** (`~44–52 FPS` con `XeSS FG 2x`, 0 pausas en XeLL). *(Con `traffic_density = default` sube a `5,000–15,352` draw calls/frame por cuello de CPU en 3900X: `20.4–25.8 FPS` base).*
- **Zonas ligeras / exteriores:** **28–30 FPS base** (topado por perfil / CPU).
- **Uso de VRAM:** **5.85–7.5 GB / 11.35 GB** disponibles (sin saturación de VRAM).
- **Pipelines:** `0 dropped without a host pipeline` una vez completada la caché de shaders (`25,758` shaders/pipelines listos).

## 4. Configuración Activa (Vodka `v0.7.7`)

### `launcher-config.json` (sección `launch`)
```json
{
  "console": "series-s",
  "resolution": "default",
  "skipIntro": true,
  "streamBudget": null,
  "cardBudget": null,
  "keptMipsMb": null,
  "ultimateEdition": true,
  "viceCityPack": true,
  "dlssPreset": "E",
  "dlssInt8": "m-perf",
  "rt": "hardware",
  "mipBias": -0.5,
  "subrenderWorkers": 8,
  "lazyPipelines": false,
  "prepareMode": "full",
  "perfOverlay": false,
  "hidePipelineBanner": false,
  "autoMinimize": true,
  "gameLanguage": "auto",
  "ultrawide": false,
  "disableNativeMods": false,
  "allowTearing": true,
  "vsync": false,
  "asyncCompute": true,
  "weatherFix": true,
  "rainFix": true,
  "gpuCrashDiagnostics": false,
  "dsInput": "auto",
  "dsTriggers": false,
  "dsHaptics": false,
  "dstorageCacheGb": null,
  "useMfgUnlocker": false,
  "mfgUnlocker": ""
}
```

### `settings.ini`
```ini
[picture]
frame_rate = 60
upscaler = dlss
upscaler_mode = quality
ray_reconstruction = off
frame_generation = 2x
frame_generator = xess
reflex = boost
motion_blur = off
depth_of_field = off
vignette = off
aim_vignette = off
dark_edges = off
heat_haze = off
upscaler_sharpening = 0.7
panel_scale = 75%
first_person = off
traffic_density = 65%

[untested]
manual_mip_bias = -0.5
decoration_resolution_shift = 0
graphics_quality_preset = 0
crowd_density = 25%
grass_lod = 0.25
vehicle_hd_count = 0
directional_screen_space_shadow_quality = 0
local_shadow_quality = low
mirror_quality = low
particle_quality = low
reflection_quality = low
subsurface_scatter_quality = low
tessellation = low
alpha_transmission = low
bvh_quality = low
damage_models_enabled = off
decal_quality = low
deepsurface_quality = low
pom_quality = low
fur_display_quality = low
hair_simulation_quality = low
hair_gpu_memory_budget = low
rt_directional_shadows = low
rt_local_shadows = low
rt_lod_light_shadows = off
rt_dynamic_shadows = off
shadow_alpha_shadow_quality = low
shadow_alpha_tinted_shadows = off
shadow_grass_shadows = low
shadow_long_shadows = off
shadow_particle_shadows = off
world_height_shadow_quality = 0
ssro_sample_count = 1
map_msaa = off
tree_quality = low
tree_tessellation_enabled = off
water_simulation_quality = low
water_surface_wave_sim_quality = low
water_tessellation_quality = low
water_reflection_res_x = 256
water_reflection_res_y = 128
vrs_enabled = on
```

## 5. Changelog de Pruebas
- **`[2026-12-08]`** — Comparación inicial en LarpCity `v1.2.6-rc.2` y Xiaohu `v3.1.2`: bajar `vehicle_hd_count` de `2` a `0` subió los FPS base en ciudad a `22.5–24.2 FPS`. Se fijó `DLSS Preset E` + `upscaler_sharpening = 0.7` y `manual_mip_bias = -0.5` para mantener nitidez a distancia.
- **`[2026-12-09 / 12-12]`** — Actualización a LarpCity `v1.3.1` y Xiaohu `v3.2.4`, alineando ajustes gráficos: recortar `crowd_density` y `traffic_density` a `0.25` redujo draws/frame en el Ryzen 3900X; mantener agua/volumétricos/GI en `default` conservó el color turquesa del agua.
- **`[2026-12-13]`** — Migración a **Vodka `v0.7.0`** como launcher principal (`series-s`, `rt: "hardware"`, `asyncCompute: true`, `weatherFix: true`, `dlssInt8: "m-perf"`). Se cambió de `FSR FG 2x` a **`XeSS FG 2x`** por mejor estabilidad visual en RTX 3060 sin usar `MFGUnlocker`.
- **`[2026-12-14]`** — Actualización a **Vodka `v0.7.3`**: se subió `subrenderWorkers` de `6` a `8` siguiendo el nuevo perfil por hilos (`≥16T = 8`) con planificación por demanda (`PriorityMode::Demand`), mejorando suavidad y latencia de cola.
- **`[2026-12-16 / 12-18]`** — Actualización a **Vodka `v0.7.7`** (`prepareMode: "full"`, `rainFix: true`) y **WorldSmith `v2026.12.17`** (`worldsmith.asi`). Se ajustó `traffic_density = 65%` (equilibrio entre calles vivas y CPU del 3900X) y se restauraron `small_cull_threshold`, `imposter_quality`, `lighting_quality`, `lod_scale`, `volumetrics_*`, `directional_shadow_quality` y `shadow_soft_shadows` a `default` para eliminar el pop-in de farolas/luces en puentes, deformación de coches cercanos y sombras cuadriculadas.

## 6. Resumen: Qué SÍ funcionó y Qué NO funcionó

### Qué SÍ funcionó
- Usar **Vodka `v0.7.7`** con perfil `series-s`, `asyncCompute: true`, `weatherFix: true`, `rainFix: true`, `dlssInt8: "m-perf"` y `XeSS FG 2x` (`frame_rate = 60`, `reflex = boost`).
- Recortar carga CPU/secundaria (`crowd_density = 25%`, `traffic_density = 65%`, `vehicle_hd_count = 0`, `graphics_quality_preset = 0`, sombras/reflejos secundarios en `low`/`off`, `vrs_enabled = on`) dejando **texturas, agua, volumétricos, iluminación global, `lod_scale`, `small_cull_threshold` e `imposter_quality` en `default`**.
- Mantener `allowTearing: true` para VRR en monitor de `165 Hz`.
- Usar salida de audio directa (USB/Realtek a `48,000 Hz`) en lugar de capas virtuales (como *SteelSeries Sonar*) para reducir cortes/chasquidos de audio.

### Qué NO funcionó (no repetir)
- **`rt = "off"` en Vodka:** rompe la iluminación interior y quema los brillos.
- **`Streamline + MFGUnlocker` en RTX 3060:** generó frame times `>100 ms` (~9 FPS) por buffers extra y competencia de VRAM/cómputo.
- **Bajar `water_reflection_ssr`, `global_illumination_quality` o `volumetrics_quality` a `low`/`off`:** daña el color turquesa del agua y crea artefactos en nubes.
- **Bajar resolución a `1280×720` o `1664×936`:** en ciudad el cuello sigue siendo CPU (3900X) y la imagen se ve pixelada.
- **`DLSS Preset M` en SR estándar:** mete más carga y artefactos en Ampere (RTX 30) que el Preset `E`.
- **`nvapi_cvv = on`:** innecesario en Windows 11 con ReBAR, donde ya funciona `D3D12 GPU_UPLOAD` nativo.
- **`$env:LARP_NO_TEARING = '1'`:** rompe VRR/G-Sync/FreeSync en 165 Hz.

## 7. Mods probados

| Mod / Herramienta | Versión | Estado | Notas en este hardware |
| :--- | :--- | :--- | :--- |
| **WorldSmith Trainer VI** | `v2026.12.17` | ✅ Estable | Funciona en Vodka, LarpCity y Xiaohu (`F8`/`F4` o `RB + Cruceta Izquierda`). Repo oficial actual: `git.gtahub.st/WorldSmith/WorldSmithTrainerVI`. En Vodka usar `worldsmith.asi` dentro de `mods\` y dejar `DLL_Loader\dlls\` vacío. |
| **VI-DLL-Loader (`winmm.dll` proxy)** | `v0.1.0` | ✅ Estable | Proxy limpio de 23 funciones hacia `System32\winmm.dll`. Ya no hace falta para WorldSmith en Vodka `v0.7.x` porque `mods\` lo carga directo. |
| **VI-Ultrawide** | Integrado en Vodka | ✅ Integrado | Viene dentro de `vodka.exe` para monitores 21:9 / 32:9. En 16:9 dejar apagado (`ultrawide: false`). |
| **Universal MFG-Unlocker + Streamline** | `v1.7.3` | ❌ Descartado en RTX 3060 | Causó frame times `>100 ms` (~9 FPS) en RTX 3060 12 GB por buffers extra y competencia de VRAM/cómputo. Recomendado solo en RTX 40+. |
| **OptiScaler** | `0.9.5+` | ℹ️ No necesario en Vodka | Vodka ya integra `frame_generator = xess` directamente sin necesitar proxy `dxgi.dll`. |
