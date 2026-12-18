[← Volver al inicio](../README.md)

# Diccionario de ajustes, atajos y rutas de partidas

## 1. Archivo `launcher-config.json` (Vodka)

Ubicación habitual: `%APPDATA%\app.skuza.vodka\launcher-config.json` (o junto al ejecutable si creas un archivo vacío `vodka-portable.txt` antes del primer arranque).

| Clave | Qué hace y cómo ajustarla según el PC |
| :--- | :--- |
| `console` | `"series-s"` (más ligero, 3,977 MB stream budget) o `"series-x"` (mayor calidad/distancia, 6,236 MB). Usar `"series-s"` en PCs de gama baja/media y `"series-x"` en gama alta (16 GB+ VRAM). |
| `resolution` | `"default"` (toma la de `settings.ini` o del monitor), o un preset como `"1920x1080"`, `"2560x1440"`, `"3440x1440"`. |
| `skipIntro` | `true` salta los videos de introducción al abrir el juego. |
| `streamBudget` | Límite de memoria en MB para streaming de texturas/geometría. `null` deja el nativo del perfil. En GPUs de **8 GB VRAM**, poner `2000` o `2500` para evitar tirones o texturas negras. |
| `dlssPreset` | Modelo DLSS (`"E"` recomendado para RTX 20/30 por equilibrio entre nitidez y rendimiento; Preset `"M"` es más pesado en Ampere). |
| `dlssInt8` | Aceleración INT8 para RTX 20/30 (`dlssg_sm86.dll`). `"m-perf"` da buen rendimiento; desactivar/null en RTX 40/50 o AMD. |
| `rt` | `"hardware"` mantiene Hardware Ray Tracing activo. **IMPORTANTE:** en Vodka **no** poner `"off"` porque rompe la iluminación interior y quema el brillo. |
| `mipBias` | Nitidez de texturas a media distancia. `-0.5` mejora la nitidez sin exagerar el aliasing (`0` es neutro). |
| `subrenderWorkers` | Hilos de grabación D3D12 en CPU. **Regla en Vodka `v0.7.3+` / `v0.7.7`:** `6` en CPUs de `≤12` hilos, `7` en `14` hilos, `8` en `≥16` hilos (en Ryzen 9 3900X de 24 hilos usa `8`). |
| `prepareMode` | `"full"` asegura compilación completa de shaders y pipelines en *Prepare Shaders*. |
| `asyncCompute` | `true` activa la cola *Async Compute* real en D3D12 (`LARP_ASYNC_COMPUTE=1`), mejorando paralelismo en GPU. |
| `weatherFix` | `true` (`LARP_WEATHER_FIX=1`) evita que el ciclo de clima dinámico se quede atascado. |
| `rainFix` | `true` corrige los climas de lluvia y gotas cayendo en mundo abierto sin impacto real en FPS. |
| `ultrawide` | `true` activa **VI-Ultrawide** integrado para monitores 21:9 / 32:9. Dejar `false` en 16:9. |
| `allowTearing` | `true` permite *tearing* controlado para que funcione **VRR / G-Sync / FreeSync** en monitores 120–165 Hz+. **No poner `false` en monitores VRR.** |
| `vsync` | `false` recomendado si usas Frame Gen + VRR para evitar latencia extra. |
| `dsTriggers` / `dsHaptics` | Gatillos adaptativos y háptica de DualSense. Poner `false` si usas mando Xbox o teclado/ratón para evitar sobrecarga. |
| `useMfgUnlocker` | `true` activa Universal MFG-Unlocker. Útil en RTX 40 (3x–6x); en RTX 3060 puede causar frame times >100 ms, así que déjalo `false` si notas tirones y usa `xess` o `fsr`. |

---

## 2. Archivo `settings.ini` — Sección `[picture]`

Ubicación en Vodka: `%APPDATA%\app.skuza.vodka\data\7952987A\settings.ini` (o `Vodka\data\7952987A\settings.ini` en modo portable).

| Clave | Qué hace |
| :--- | :--- |
| `frame_rate` | Tope de FPS base objetivo (`30`, `40`, `60`). Con Frame Generation activo conviene `60` para no limitar artificialmente la salida. |
| `upscaler` | `dlss` (NVIDIA RTX), `fsr` (AMD/Intel o alternativo) o `off` (TAAU nativo del juego). |
| `upscaler_mode` | `native` (DLAA), `ultra quality`, `quality` (1280x720 → 1080p), `balanced`, `performance` (960x544 → 1080p), `ultra performance`. |
| `upscaler_sharpening` | Nitidez post-upscaler (`0.0` a `1.0`). `0.7` evita que el juego se vea borroso a distancia. |
| `ray_reconstruction` | `off` ahorra GPU/VRAM en gama baja/media; `on` mejora reflejos/iluminación RT en RTX 4080/4090/50. |
| `frame_generation` | Multiplicador de cuadros generados (`off`, `2x`, `3x`, `4x`, `5x`, `6x` según GPU y launcher). |
| `frame_generator` | Motor de FG: `dlss` (RTX 40/50 nativo), `xess` (XeFG 2x, muy estable en RTX 20/30), `fsr` (2x universal) o `mvfg` (hasta 6x en Larp/Xiaohu). |
| `reflex` | NVIDIA Reflex baja latencia: `off`, `on`, `boost`. Usar `boost` en NVIDIA. |
| `motion_blur` | `off` elimina el desenfoque de movimiento. |
| `depth_of_field` | `off` elimina el desenfoque de profundidad de campo para ver todo nítido. |
| `vignette` / `aim_vignette` / `dark_edges` / `heat_haze` | `off` elimina el oscurecimiento en las esquinas de la pantalla y la distorsión por calor. |
| `panel_scale` | Tamaño del overlay `F9` (`75%` a `200%`). `75%` ocupa el mínimo espacio posible. |
| `first_person` | `off` o `on` (también alternable con `F7`). |
| `exposure` *(solo LarpCity)* | Controla brillo/exposición EV. Solo acepta pasos discretos (`default`, `-2.0`, `-1.5`, `-1.0`, `-0.75`, `-0.5`, `-0.25`, `0.0`). `-0.5` evita blancos quemados en la pantalla del teléfono del juego. *(Vodka ignora esta clave en `settings.ini`).* |

---

## 3. Archivo `settings.ini` — Sección `[untested]`

### Alivio de CPU en ciudad (donde más FPS se ganan en CPUs medias/bajas)
- `crowd_density` (`0.25` a `1.0` / `default`): densidad de peatones. Bajarlo a `0.25` reduce drásticamente las llamadas de dibujo (*draws/frame*) en ciudad.
- `traffic_density` (`25%` / `0.25` a `100%` / `default`): densidad de tráfico. `25%` alivia mucho la CPU; **`65%`** es un buen punto dulce para mantener calles con buen tráfico sin disparar los picos de *draw calls* de `default`.
- `graphics_quality_preset` (`default`, `0`, `1`, `2`, `3`): en Vodka **no** acepta `low`, solo números o `default`. `0` es el mínimo coste de geometría.
- `grass_lod` (`0.25` a `1.0`): detalle/densidad de pasto. `0.25` ahorra GPU/CPU sin dejar el suelo pelado.
- `vehicle_hd_count` (`0` recomendado): cantidad de vehículos en ultra detalle. `0` es el valor nativo de Series S; subirlo a `2` penaliza bastante los FPS base.
- `draw_scale` / `lod_scale`: dejar en `default` en Vodka (valores como `0.5` deforman coches cercanos y valores arbitrarios se ignoran).
- `small_cull_threshold` + `imposter_quality`: dejar en **`default`** para evitar que postes de farolas, luces de ciudad y objetos finos desaparezcan a media distancia.

### Texturas y nitidez (mantener altas si tienes ≥ 8–10 GB VRAM)
- `texture_detail = default`, `texture_quality = default`, `texture_streaming_quality = default`
- `ped_max_texture_quality = default`, `ped_prop_max_texture_quality = default`, `vehicle_max_texture_quality = default`, `weapon_max_texture_quality = default`
- `manual_mip_bias = -0.5` (nitidez a media distancia) y `decoration_resolution_shift = 0`.

### Agua, nubes e iluminación (¡NO BAJAR!)
Mantener siempre en `default` para conservar el color turquesa real del agua y evitar artefactos en las nubes:
- `global_illumination_quality = default`
- `volumetrics_quality = default`
- `volumetrics_lighting_quality = default`
- `volumetrics_raymarch_resolution_unclamped = default`
- `water_reflection_ssr = default`
- `water_quality = default`

### Sombras y efectos secundarios (recortables en `low` / `off` / `0`)
- `directional_shadow_quality = default` y `shadow_soft_shadows = default` *(en Vodka evitan sombras con forma de cuadros/escalones casi sin coste; en Larp pueden ir en `low` si hace falta).*
- El resto de sombras (`local_shadow_quality`, `rt_directional_shadows`, `rt_local_shadows`, `rt_lod_light_shadows`, `rt_dynamic_shadows`, `shadow_alpha_shadow_quality`, `shadow_alpha_tinted_shadows`, `shadow_grass_shadows`, `shadow_long_shadows`, `shadow_particle_shadows`, `world_height_shadow_quality = 0`): poner en `low` / `off` / `0` en gama baja/media.
- Efectos secundarios: `lighting_quality = default` *(dejar en `default` para evitar pop-in de luces en ciudad y pintura plana en coches)*, `mirror_quality = low`, `particle_quality = low`, `reflection_quality = low`, `subsurface_scatter_quality = low`, `tessellation = low`, `alpha_transmission = low`, `bvh_quality = low`, `damage_models_enabled = off`, `decal_quality = low`, `deepsurface_quality = low`, `pom_quality = low`, `fur_display_quality = low`, `hair_simulation_quality = low`, `hair_gpu_memory_budget = low`, `tree_quality = low`, `tree_tessellation_enabled = off`, `map_msaa = off`, `ssro_sample_count = 1`.
- Física/resolución de agua (no afecta el color turquesa): `water_simulation_quality = low`, `water_surface_wave_sim_quality = low`, `water_tessellation_quality = low`, `water_reflection_res_x = 256`, `water_reflection_res_y = 128`.
- `vrs_enabled = on`: Variable Rate Shading; ahorra carga de sombreado en GPU casi sin impacto visual.

---

## 4. Claves que Vodka IGNORA (NO poner en su `settings.ini`)
- `object_detail_distance` *(Vodka usa `draw_scale` y `lod_scale`)*
- `async_compute` *(va en `launcher-config.json`)*
- `graphics_quality_preset = low` *(Vodka solo acepta `default`, `0`, `1`, `2`, `3`)*
- `texture_level_bias` *(Vodka usa `manual_mip_bias`)*
- `decoration_texture_shift` *(Vodka usa `decoration_resolution_shift`)*
- `people_texture_limit` / `people_props_texture_limit` *(Vodka usa `ped_max_texture_quality` / `ped_prop_max_texture_quality`)*
- `texture_distance_*`, `nvapi_cvv`, `exposure`, `vsync`

---

## 5. Equivalentes rápidos en LarpCity y Xiaohu
- **LarpCity:**
  - `options.ini`: `frame_rate = 60` (o `30`), `stream_budget = default` (o `2000` en 8 GB VRAM).
  - `user.ps1` (copiar de `user.example.ps1`, nunca editar `bin\launch.ps1` porque las actualizaciones lo pisan):
    ```powershell
    $env:LARP_DS_TRIGGERS = '0'
    $env:LARP_DS_HAPTICS = '0'
    $env:LARP_CONTROLS = 'pad'
    $env:LARP_PROMPTS = 'xbox'
    $env:LARP_DISPLAY_MODE = 'borderless'
    $env:LARP_SKIP_INTRO = '1'
    $env:LARP_AUDIO_LOCK = '1'
    $env:LARP_DLSS_PRESET = 'E'
    $env:LARP_FRAME_GENERATOR = 'mvfg'
    $env:LARP_FRAME_GENERATION = '3x'
    ```
- **Xiaohu:**
  - `victory-settings.txt` (o editor visual dentro de `Xiaohu-Launcher.cmd`): `VICTORY_MENU_CONSOLE=series-s`, `VICTORY_HW_RT=0` (ahorra FPS y activa `XIAOHU_INDOOR_LIGHT=1`), `XIAOHU_VSYNC=0`, `VICTORY_AUDIO_LOCK=1`, `VICTORY_XMA_PRIORITY=1`.

---

## 6. Atajos dentro del juego y rutas de partidas (`saves`)

### Atajos útiles
- **`F9`:** Panel de rendimiento (FPS base, frame time, uso de VRAM, resolución interna y `Limiter:` para ver si limita CPU o GPU).
- **`F10`:** Menú de ajustes en vivo en **Vodka** y **LarpCity** (`F1` en **Xiaohu**).
- **`F11`:** Ocultar alertas automáticas de rendimiento en **Vodka `v0.7.7`**.
- **`F7`:** Cambiar a vista en primera persona.
- **`Alt + Enter`:** Alternar pantalla completa sin bordes.
- **`F5` / `F6` / `F8` (Vodka controles M&K):** Forzar modo a pie / bloquear cursor / auto-centrado de cámara en vehículo.

### Rutas de partidas guardadas (`saves`)
- **Vodka (instalación estándar):** `%APPDATA%\app.skuza.vodka\data\7952987A\saves\` *(si es portable: `<CARPETA_VODKA>\data\7952987A\saves\`)*
- **LarpCity:** `<CARPETA_LARP>\data\7952987A\saves\`
- **Xiaohu:** `%LOCALAPPDATA%\victory\data\7952987A\saves\` *(o carpeta de datos configurada)*
