[← Volver al inicio](../README.md)

# Requisitos de Windows y Perfiles por Gama de PC

## 1. Requisitos y configuración obligatoria de Windows / Drivers

Antes de abrir el juego por primera vez, verifica estos 6 puntos:

1. **Requisitos mínimos de CPU y GPU:**
   - **CPU:** x86-64-v3 con soporte **AVX2**.
   - **GPU:** Direct3D 12 con **Enhanced Barriers**, **Shader Model 6.6**, **Resource Binding Tier 3** y soporte para **32-lane waves**. Hardware Ray Tracing requiere DXR.
   - **D3D12 Agility SDK (`1.620.2`):** en Windows 10/11 es obligatorio tenerlo junto al ejecutable (Vodka lo descarga en *Runtimes*; Xiaohu con `Get-D3D12.cmd`).
2. **Almacenamiento y Memoria Virtual (`pagefile.sys`):**
   - Instala tanto el juego como la carpeta del launcher (especialmente `cache\`) en un **SSD NVMe** (si tienes dos SSDs distintos, poner el sistema en `C:` y el juego/caché en `E:` reduce competencia de I/O).
   - **NUNCA pongas el archivo de paginación (`pagefile.sys`) en un HDD mecánico:** provoca tirones severos y crashes.
   - **Tamaño recomendado del `pagefile.sys` en SSD:**
     - Con **16 GB RAM:** fijar **24–32 GB** (`24576` – `32768` MB) y cerrar navegadores pesados antes de jugar.
     - Con **24 GB RAM:** fijar **32–48 GB** (`32768` – `49152` MB).
     - Con **32 GB+ RAM:** **16–32 GB** en SSD es suficiente.
3. **NVIDIA Shader Heap (OBLIGATORIO en tarjetas NVIDIA):**
   - Por defecto, el driver de NVIDIA limita el heap de shaders D3D12 a 512 MiB, causando crashes `0x887A0005` (`Device Removed`) tras la pantalla de carga.
   - En **Vodka**, abre **PC Setup → Apply all recommended** (pide permisos de administrador).
   - O ejecútalo una sola vez en **PowerShell como Administrador**:
     - Tarjetas de **12 GB+ VRAM**: `.\vodka.exe nv-profile --mb 2048` (o `larp.exe` / `victory.exe`)
     - Tarjetas de **8–10 GB VRAM**: `.\vodka.exe nv-profile --mb 1024`
4. **Preferencia de GPU y HAGS en Windows:**
   - En laptops o PCs con gráfica integrada + dedicada, asigna `vodka.exe` / `larp.exe` / `victory.exe` a **Alto rendimiento** en *Configuración de Windows → Sistema → Pantalla → Gráficos*.
   - Activa **Programación de GPU acelerada por hardware (HAGS)** si usas DLSS Frame Generation.
5. **Primera compilación de shaders (¡NO CERRAR!):**
   - El primer arranque (o tras actualizar versión del traductor) compila la caché de shaders en la pantalla inicial con una barra de progreso arriba.
   - Tarda **15 a 60 minutos** dependiendo del CPU. **No lo cierres a la mitad.** Los siguientes arranques serán rápidos.
6. **Audio sin cortes ni chasquidos:**
   - Si notas cortes/chasquidos de audio tras jugar un rato, usa una salida de audio directa (**Realtek** o **USB Audio** a **48,000 Hz**) en lugar de dispositivos virtuales (como *SteelSeries Sonar*), y desactiva capturas automáticas en segundo plano (*SteelSeries Moments*, etc.).

---

## 2. Perfiles adaptativos según el PC (NVIDIA vs AMD)

### 2A. Perfiles NVIDIA GeForce RTX
> Plantilla base recomendada: [`presets/vodka/nvidia/`](../presets/vodka/nvidia/)

#### Perfil NVIDIA A: Gama entrada (`8 GB VRAM` y/o `16 GB RAM`)
- **Launcher sugerido:** **Vodka** (con `PC Setup` + `nv-profile --mb 1024`) o **Xiaohu** (`PLAY_16GB.cmd` / `Mode 7 LOW SPEC`).
- **Consola base:** `series-s` (`3,977 MB` stream budget nativo).
- **Resolución:** `1920x1080` (1080p).
- **Stream Budget (`streamBudget`):** `2000` o `2500` MB (evita desbordar la VRAM de 8 GB).
- **NVIDIA Shader Heap:** `1024` MB (`nv-profile --mb 1024`).
- **Upscaler:** `dlss`, modo `balanced` o `performance`, Preset `E`, `upscaler_sharpening = 0.6–0.7`.
- **Frame Generation:** `off` si tienes 16 GB RAM y vas justo de memoria, o `2x` con `frame_generator = xess` (o `fsr`).
- **Densidad y calidad:** `crowd_density = 25%`, `traffic_density = 25%` (o `65%` si tu CPU va sobrado), `graphics_quality_preset = 0`, `vehicle_hd_count = 0`, sombras/reflejos secundarios en `low`/`off` **excepto** texturas, agua, volumétricos, `lod_scale`, `lighting_quality`, `small_cull_threshold` e `imposter_quality` (mantener en `default`).

#### Perfil NVIDIA B: Gama media (`10–12 GB VRAM`, `24–32 GB RAM` — *ej. RTX 3060 12 GB / 3060 Ti / 3070 / 4060 Ti*)
- **Launcher sugerido:** **Vodka `v0.7.7`** (o **LarpCity** si quieres `mvfg 3x` nativo).
- **Consola base:** `series-s`.
- **Resolución:** `1920x1080` (o `2560x1440` usando `balanced`).
- **Stream Budget:** `null` / `default` (usa los `3,977 MB` nativos sin recortar texturas).
- **NVIDIA Shader Heap:** `2048` MB (`nv-profile --mb 2048`).
- **Upscaler:** `dlss`, modo `quality` (renderiza a 720p y reconstruye a 1080p con gran nitidez), Preset `E`, `upscaler_sharpening = 0.7`, `dlssInt8 = "m-perf"` (en RTX 20/30).
- **Frame Generation:**
  - En **Vodka con RTX 20/30:** `frame_generator = xess` a `2x` (`frame_rate = 60`, `reflex = boost`). *(Mejor calidad visual y menos ghosting al conducir que `fsr`; no usar `useMfgUnlocker = true` en RTX 3060 si causa frame times >100 ms, ni activar Reflex 2 Frame Warp porque es incompatible con XeSS/FSR FG).*
  - En **Vodka con RTX 40:** `frame_generator = dlss` a `2x`.
  - En **LarpCity/Xiaohu con monitor 120–165 Hz:** `mvfg` a `3x` funciona muy bien.
- **Calidad:** `crowd_density = 25%`, `traffic_density = 65%` (equilibrio entre calles vivas y CPU; bajar a `25%` para máximos FPS), `graphics_quality_preset = 0`, `vehicle_hd_count = 0`, sombras/reflejos secundarios en `low`/`off`, **texturas, color del agua, volumétricos, `lod_scale`, `lighting_quality`, `small_cull_threshold` e `imposter_quality` en `default`** + `manual_mip_bias = -0.5`.

#### Perfil NVIDIA C: Gama alta / Entusiasta (`16 GB+ VRAM`, `32 GB+ RAM`, *RTX 4080/4090/5070 Ti/5080/5090*, CPU moderna *X3D / i7 / i9*)
- **Launcher sugerido:** **Vodka `v0.7.7`**.
- **Consola base:** `series-x` (perfil de `6,236 MB` stream budget nativo y mayor fidelidad base).
- **Resolución:** `2560x1440` o `3840x2160` (o `3440x1440` con `ultrawide: true`).
- **Stream Budget:** `null` / `default`.
- **NVIDIA Shader Heap:** `2048` MB (`nv-profile --mb 2048`).
- **Upscaler:** `dlss`, modo `quality` (o `native` / DLAA en 1080p/1440p si sobra GPU).
- **Frame Generation:**
  - **RTX 50:** `dlss` nativo `2x` a `4x` (o `6x` en 12 GB+ si el monitor es 240 Hz+).
  - **RTX 40:** `dlss` nativo `2x` (o `3x`–`4x` activando `MFG Unlocker`).
- **Calidad:** `ray_reconstruction = on` (opcional en RTX 40/50 si no penaliza mucho), `crowd_density` y `traffic_density` en `75%` o `default`, `graphics_quality_preset = 1` o `default`, sombras/reflejos en `default`.

---

### 2B. Perfiles AMD Radeon (RX 6000 / 7000 / 9000 — RDNA 2/3/4)
> Plantilla base recomendada: [`presets/vodka/amd/`](../presets/vodka/amd/)

- **Launcher sugerido:** **Xiaohu** *(muy afinado en Radeon con **AMD Radeon Anti-Lag 2**)* o **Vodka `v0.7.7`** (con el preset `amd/` y `LARP_ALIAS_SHARE=1` opcional si buscas ahorrar VRAM).
- **Regla clave en AMD:** dejar desactivadas todas las opciones de NVIDIA (`dlssPreset: ""`, `dlssInt8: null`, `useMfgUnlocker: false`, `reflex = off`, `ray_reconstruction = off`).
- **Fix si se congela compilando shaders de cristales (RX 6000 / RX 9000):** añadir la variable de entorno `LARP_AMD_GLASS_PREPASS=0`.

#### Perfil AMD A: Gama entrada (`8 GB VRAM` y/o `16 GB RAM` — *ej. RX 6600 / 6600 XT / 7600*)
- **Consola base:** `series-s`, `streamBudget = 2000` o `2500` MB (`1920x1080`).
- **Upscaler y Frame Gen:** `upscaler = fsr`, `upscaler_mode = balanced` o `performance`, `upscaler_sharpening = 0.7`; `frame_generator = off` (si vas justo con 16 GB RAM) o `fsr` `2x`.
- **Densidad y calidad:** `crowd_density = 25%`, `traffic_density = 25%` (o `50%`–`65%` si sobra CPU), `graphics_quality_preset = 0`, `vehicle_hd_count = 0`, mantener texturas, agua, volumétricos, `lod_scale`, `lighting_quality`, `small_cull_threshold` e `imposter_quality` en `default`.

#### Perfil AMD B: Gama media (`10–12 GB VRAM`, `24–32 GB RAM` — *ej. RX 6700 XT / 6750 XT / 7700 XT*)
- **Consola base:** `series-s`, `streamBudget = null` / `default` (`1920x1080` o `2560x1440`).
- **Upscaler y Frame Gen:** `upscaler = fsr`, `upscaler_mode = quality`, `upscaler_sharpening = 0.7`; `frame_generator = fsr` `2x` (o `mvfg` en Xiaohu/LarpCity; en **Xiaohu** activar **Anti-Lag 2** en menú `F1`).
- **Densidad y calidad:** `crowd_density = 25%`, `traffic_density = 65%`, `graphics_quality_preset = 0`, `vehicle_hd_count = 0`, sombras/reflejos secundarios en `low`/`off`, texturas y agua/nubes en `default` + `manual_mip_bias = -0.5`.

#### Perfil AMD C: Gama alta (`16 GB+ VRAM`, `32 GB+ RAM` — *ej. RX 6800 XT / 7800 XT / 7900 XT / 7900 XTX / 9070 XT*)
- **Consola base:** `series-x` (`2560x1440` o `3840x2160` / `3440x1440` ultrawide).
- **Upscaler y Frame Gen:** `upscaler = fsr`, `upscaler_mode = quality` (o `native`); `frame_generator = fsr` `2x` (o `mvfg` en Xiaohu/LarpCity).
- **Calidad:** `crowd_density` y `traffic_density` en `75%` o `default`, `graphics_quality_preset = 1` o `default`, sombras/reflejos en `default`.

---

### 2C. Notas para Intel Arc (Serie A / B)
- **Intel Arc:** usar `series-s`, `upscaler = fsr` (o `xess` si el launcher lo soporta como upscaler), `frame_generator = xess` o `fsr` (`2x`) o `mvfg` en Xiaohu/LarpCity, sin opciones específicas de NVIDIA.
