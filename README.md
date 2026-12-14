# Guía completa de configuración en PC: Vodka / LarpCity / Xiaohu (Capa Xbox Series)

> **Propósito de este documento:** Guía técnica y de referencia para pasársela directamente a una IA (o seguirla paso a paso) y configurar **el título de Xbox Series (build `1.0.2.1`)** en cualquier PC Windows, adaptando los ajustes automáticamente si el equipo es de gama más baja, media o alta.
>
> *Basado en pruebas reales sobre PC de referencia: AMD Ryzen 9 3900X + NVIDIA RTX 3060 12 GB + 24 GB RAM + Monitor 1080p 165 Hz + SSD NVMe.*

---

## 1. Instrucciones para la IA que va a configurar esta PC

Si el usuario te acaba de pasar este archivo para que le configures el juego, sigue este flujo en orden:

> **Regla de primera vez vs. sesiones siguientes:**
> - **Primera vez que usa este repo (OBLIGATORIO):** si aún no tienes estos datos, **NO modifiques archivos ni generes configuraciones todavía**. Hazle todas las preguntas del punto 1 primero en un solo mensaje claro (si tienes acceso local a su PC, detecta el hardware automáticamente y pregúntale solo lo que no puedas ver, como rutas y preferencias).
> - **Sesiones siguientes:** si el usuario ya respondió esto antes o ya tiene un archivo de contexto local (por ejemplo `MI_PC_CONTEXTO.md`), **no repitas el cuestionario**; pasa directo a optimizar, actualizar o resolver problemas.

1. **Cuestionario inicial (solo la primera vez):**
   - **Opción rápida (detección automática):**
     - **¿Prefieres que yo (la IA) busque las rutas y detecte tu PC automáticamente, o prefieres darme los datos a mano?** *(Si no sabes dónde está el juego, qué discos son SSD/HDD o qué hardware exacto tienes, solo dime "búscalo tú").*
   - **Rutas y estado actual de la instalación:**
     - **¿Dónde está instalado/descomprimido el juego?** (ruta exacta donde vive `game_scarlett_master.exe` y en qué tipo de disco está: SSD NVMe, SSD SATA o HDD).
     - **¿Dónde quieres instalar el launcher y la caché de shaders?** (siempre fuera de la carpeta del juego; idealmente en un SSD NVMe separado del disco del sistema operativo si hay dos SSDs).
     - **¿Ya tienes algún launcher instalado** (`Vodka`, `Xiaohu` o `LarpCity`) o empiezas desde cero?
     - **¿Tienes partidas guardadas (`saves`) previas** que haya que respaldar o migrar antes de configurar?
   - **Hardware y entorno:**
     - **CPU:** modelo, cantidad de núcleos/hilos y si tiene múltiples CCDs (ej. Ryzen 9 3900X/5900X/7900X tienen 2 CCDs; Ryzen 5/7 o Intel suelen tener 1 bloque unificado).
     - **GPU y VRAM:** modelo exacto (NVIDIA RTX 20/30/40/50, AMD Radeon RDNA 2/3/4 o Intel Arc), VRAM (`8 GB`, `10 GB`, `12 GB`, `16 GB+`) y versión de driver.
     - **RAM del sistema:** `16 GB`, `24 GB`, `32 GB+`.
     - **Discos y memoria virtual:** cuáles son **SSD NVMe / SATA**, cuáles son **HDD mecánicos**, y dónde/de qué tamaño está `pagefile.sys`.
     - **Monitor:** resolución nativa (ej. `1920x1080`, `2560x1440`, `3840x2160`, ultrawide `3440x1440`), tasa de refresco (`60 Hz`, `120 Hz`, `144 Hz`, `165 Hz`, etc.) y si tiene VRR/G-Sync/FreeSync.
     - **Sistema operativo:** Windows 10 o Windows 11 x64 (o Linux).
   - **Preferencias del jugador:**
     - **Prioridad:** ¿máximos FPS, nitidez/calidad visual o equilibrio? ¿Quieres Frame Generation y qué multiplicador (`2x`–`6x`)?
     - **Controles:** mando Xbox, DualSense (PlayStation) o teclado y ratón.
     - **Audio y overlays:** ¿usas capas de audio virtuales o grabadores en segundo plano (ej. *SteelSeries Sonar / Moments*, overlays)?
     - **Mods / Trainer:** ¿quieres instalar algún mod o trainer (ej. *WorldSmith*, *VISE*)?

   > **Si el usuario no sabe alguna ruta o elige detección automática:**
   > - **Si tienes acceso local a su PC** *(Antigravity, Cursor, Claude Code, etc.)*: busca automáticamente en modo **solo lectura** `game_scarlett_master.exe`, launchers existentes (`vodka.exe`, `larp.exe`, `victory.exe`), partidas (`saves`), CPU, GPU/VRAM, RAM, discos (SSD/HDD) y `pagefile.sys` antes de aplicar cambios.
   > - **Si estás en un chat web sin acceso local** *(ChatGPT, Gemini, Claude web, etc.)*: dale este comando de **PowerShell de solo lectura** para que lo pegue, copie el resultado y te lo envíe:
   >   ```powershell
   >   Get-CimInstance Win32_Processor | Select Name, NumberOfCores, NumberOfLogicalProcessors
   >   Get-CimInstance Win32_VideoController | Select Name, AdapterRAM, DriverVersion
   >   [math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory/1GB,1)
   >   Get-PhysicalDisk | Select FriendlyName, MediaType, Size
   >   Get-CimInstance Win32_PageFileUsage | Select Name, AllocatedBaseSize
   >   Get-PSDrive -PSProvider FileSystem | ForEach-Object { Get-ChildItem "$($_.Root)" -Depth 3 -Include game_scarlett_master.exe,vodka.exe,larp.exe,victory.exe -ErrorAction SilentlyContinue } | Select FullName
   >   ```
2. **Reglas de oro (NO ROMPER):**
   - **NO modificar jamás** los archivos originales del juego en `<RUTA_DEL_JUEGO>` (`game_scarlett_master.exe`, archivos `.rpf`, etc.).
   - **Instalar siempre el launcher en una carpeta separada**, fuera de `<RUTA_DEL_JUEGO>`.
   - **Respaldar la carpeta `data\`** (donde viven las partidas guardadas) antes de actualizar launchers o cambiar configs.
   - **Verificar integridad:** al descargar desde GitHub Releases, comprobar el hash con `SHA256SUMS.txt` usando PowerShell: `Get-FileHash -Algorithm SHA256 .\archivo.zip`.
3. **Advertencia:** Ninguno de estos launchers incluye archivos del juego. El usuario debe contar con su propia copia descomprimida del build de Xbox Series (`1.0.2.1`).
4. **Guarda contexto local y aporta tu resultado a la comunidad:** Una vez que termines la primera configuración, puedes crearle un archivo local `MI_PC_CONTEXTO.md` (con su hardware, rutas y ajustes aplicados) para que en futuros chats no tenga que responder el cuestionario de nuevo. Y cuando el usuario pruebe el juego, ofrécele generar un resumen limpio usando el formato de `community/TEMPLATE_BUILD.md` (con su hardware real, FPS y changelog de qué funcionó/falló, sin rutas privadas) para que pueda subirlo a GitHub y ayudar a otros con PCs similares.

---

## 2. Links oficiales de descarga

### Launchers / Capas de compatibilidad (elige uno principal)

| Proyecto | Para qué sirve / cuándo elegirlo | Link oficial de descarga |
| :--- | :--- | :--- |
| **VODKA** *(Recomendado)* | Launcher moderno con interfaz gráfica (GUI), descarga automática de runtimes en 1 clic, **PC Setup** automático, soporte integrado de **VI-Ultrawide** y controles nativos de teclado/ratón. | GitHub: https://github.com/skuza-oss/vodka/releases<br>Mirror oficial (si GitHub cae): https://git.gtahub.st/skuza/vodka<br>Comunidad (Fluxer): https://fluxer.gg/KWtkSeP9 |
| **LarpCity (`larp`)** | La capa de compatibilidad original. Ideal si buscas **MVFG integrado hasta 6x** directamente sin depender de herramientas externas o prefieres scripts `.cmd` + `user.ps1`. | GitHub: https://github.com/larpcity/larp/releases |
| **Xiaohu (`victory-xiaohu`)** | Excelente alternativa optimizada para **AMD Radeon (RDNA 2/3/3.5/4)** y **PCs ajustados (8 GB VRAM / 16 GB RAM)** gracias a sus perfiles automáticos (`PLAY_16GB.cmd`, `Mode 7 LOW SPEC`) y scripts `Get-*.cmd`. | GitHub: https://github.com/larpxiaohu/victory-xiaohu/releases |

### Runtimes y herramientas complementarias

> **Nota:** **Vodka** (pestaña *Runtimes*) y **Xiaohu** (`Get-D3D12.cmd`, `Get-NVIDIA-DLSS.cmd`, `Get-AMD-FSR.cmd`) descargan estos componentes automáticamente y verifican su SHA-256. Usa los enlaces manuales solo si instalas **LarpCity** o quieres actualizarlos a mano:

- **Microsoft Edge WebView2 Evergreen Runtime** *(solo si la GUI de Vodka indica que falta; `vodka.exe` por consola funciona sin él)*:  
  https://developer.microsoft.com/en-us/microsoft-edge/webview2/
- **NVIDIA Streamline** *(DLLs firmadas para DLSS Frame Generation)*:  
  https://github.com/NVIDIA-RTX/Streamline/releases
- **NVIDIA DLSS** *(DLLs de superresolución)*:  
  https://github.com/NVIDIA/DLSS
- **OptiScaler** *(opcional — permite usar XeFG en RTX 20/30 simulando DLSS-G en LarpCity)*:  
  https://github.com/optiscaler/OptiScaler/releases
- **Universal MFG-Unlocker** *(opcional — desbloquea 3x–6x en RTX 40 o multi-frame con OptiScaler en RTX 20/30)*:  
  https://github.com/dashdogy/MFG-Unlocker/releases
- **VI-Ultrawide** *(ya integrado nativamente dentro de Vodka; repo de referencia)*:  
  https://github.com/outcome/VI-Ultrawide

### Nota sobre Mods / Trainer (`WorldSmith Trainer VI`)
- El repositorio original (`worldsmithh/WorldSmithTrainerVI`) fue eliminado (404).
- Si se desea usar un trainer/mod menu (para quitar viñeta extra, dinero, estadísticas, etc.), debe colocarse el archivo `.dll` verificado dentro de `<CARPETA_LAUNCHER>\mods\`.
- **Importante en Vodka:** si se coloca `worldsmith.dll` en `Vodka\mods\`, dejar `Vodka\DLL_Loader\dlls\` vacío para evitar cargarlo dos veces.

---

## 3. ¿Qué launcher elegir? (Comparativa rápida)

| Característica | **Vodka** | **Xiaohu** | **LarpCity (`larp`)** |
| :--- | :--- | :--- | :--- |
| **Interfaz gráfica (GUI)** | Sí (Tauri/WebView2, muy completa) | Sí (`Xiaohu-Launcher.cmd`) + CLI | No (por scripts `.cmd` y `user.ps1`) |
| **Menú dentro del juego** | `F10` | `F1` | `F10` |
| **Overlay de rendimiento** | `F9` | Integrado | `F9` |
| **Frame Gen nativo** | DLSS, XeSS (2x), FSR (2x), MFG Unlocker | DLSS, FSR 3/4 (2x), MVFG (hasta 6x) | DLSS, FSR (2x), MVFG (hasta 6x) |
| **Asistente de PC automático** | **PC Setup** (*Apply all recommended*) | **This PC Readiness** + `Mode 7` / `PLAY_16GB` | Manual (`nv-profile` + scripts) |
| **Soporte AMD / Intel** | Experimental (RDNA 2+) | Muy afinado (incluye **Anti-Lag 2**) | Integrado (FSR 2x / MVFG) |
| **Ultrawide (21:9 / 32:9)** | Integrado (VI-Ultrawide) | Configurable | Manual / mods |

**Recomendación rápida:**
- **PC estándar o bueno con NVIDIA RTX (o monitor Ultrawide):** empieza por **Vodka**.
- **PC con 8 GB VRAM, 16 GB RAM o GPU AMD Radeon:** **Xiaohu** o **Vodka** (con perfil conservador).
- **Si quieres MVFG 3x–6x sin usar MFG-Unlocker en RTX 20/30:** **LarpCity** o **Xiaohu**.

> **Novedades clave de Vodka `v0.7.3` (recomendado):**
> - Incluye hotfix para tiles oscuros `16×16` en RTX 40, descompresión BCPack `2×` más rápida, planificación de CPU por demanda (`PriorityMode::Demand` + `WORKER_QUANTUM=1`) que reduce la latencia *p99*, y el fix de estabilidad de audio SMT (`#416`).
> - Asigna automáticamente valores por defecto según hilos de CPU en `subrenderWorkers`: `6` (≤12 hilos), `7` (14 hilos), `8` (≥16 hilos).
> - Añade soporte opcional/experimental de **DLSS 5 Neural Rendering** en todas las RTX (RTX 50 nativo NGX; RTX 20/30/40 mediante loader `openNR` verificado por SHA-256 desde *Get Runtimes*, requiere driver NVIDIA `610.88+`, apagado por defecto).

---

## 4. Requisitos y configuración obligatoria de Windows / Drivers

Antes de abrir el juego por primera vez, la IA o el usuario debe verificar estos 6 puntos:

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

## 5. Perfiles adaptativos según el PC de tu amigo

Usa la tabla y el perfil que mejor encaje con el equipo que vas a configurar:

### Perfil A: PC ajustado / Gama entrada (`8 GB VRAM` y/o `16 GB RAM`)
- **Launcher sugerido:** **Xiaohu** (`PLAY_16GB.cmd` o `Mode 7 LOW SPEC`) o **Vodka** (con `PC Setup`).
- **Consola base:** `series-s` (3,977 MB stream budget nativo).
- **Resolución:** `1920x1080` (1080p).
- **Stream Budget (`streamBudget`):** `2000` o `2500` MB (evita desbordar la VRAM de 8 GB; en Xiaohu Mode 7 es automático).
- **NVIDIA Shader Heap:** `1024` MB (`nv-profile --mb 1024`).
- **Upscaler:** `dlss` (NVIDIA) o `fsr` (AMD/Intel), modo `balanced` o `performance`, sharpening `0.6–0.7`.
- **Frame Generation:** `off` si tiene 16 GB RAM y va justo de memoria (para no consumir VRAM extra), o máximo `2x` (`fsr` o `xess`).
- **Densidad y calidad:** `crowd_density = 0.25`, `traffic_density = 0.25`, `graphics_quality_preset = 0`, `vehicle_hd_count = 0`, todo en `low`/`off` **excepto** texturas y agua/nubes (mantener en `default`).

### Perfil B: PC gama media (`10–12 GB VRAM`, `24–32 GB RAM` — *ej. RTX 3060 12 GB / 3060 Ti / 3070 / 4060 Ti*)
- **Launcher sugerido:** **Vodka** (o **LarpCity** si quieres `mvfg 3x` nativo).
- **Consola base:** `series-s`.
- **Resolución:** `1920x1080` (o `2560x1440` usando `balanced`).
- **Stream Budget:** `null` / `default` (usa los 3,977 MB nativos sin recortar texturas).
- **NVIDIA Shader Heap:** `2048` MB (`nv-profile --mb 2048`).
- **Upscaler:** `dlss`, modo `quality` (renderiza a 720p y reconstruye a 1080p con gran nitidez), Preset `E`, `upscaler_sharpening = 0.7`, `dlssInt8 = "m-perf"` (en RTX 20/30).
- **Frame Generation:**
  - En **Vodka con RTX 20/30:** `frame_generator = xess` o `fsr` a `2x` (`frame_rate = 60`, `reflex = boost`). *(Nota: no usar `useMfgUnlocker = true` en RTX 3060 si causa frame times >100 ms).*
  - En **Vodka con RTX 40:** `frame_generator = dlss` a `2x`.
  - En **LarpCity/Xiaohu con monitor 120–165 Hz:** `mvfg` a `3x` funciona muy bien.
- **Calidad:** `crowd_density = 0.25`, `traffic_density = 0.25`, `graphics_quality_preset = 0`, `vehicle_hd_count = 0`, sombras/reflejos secundarios en `low`/`off`, **texturas y color del agua/nubes en `default`** + `manual_mip_bias = -0.5`.

### Perfil C: PC gama alta / Entusiasta (`16 GB+ VRAM`, `32 GB+ RAM`, *RTX 4080/4090/5070 Ti/5080/5090 o RX 7900 XTX / 9070 XT*, CPU moderna *X3D / i7 / i9*)
- **Launcher sugerido:** **Vodka** (o **Xiaohu** en AMD).
- **Consola base:** `series-x` (perfil de 6,236 MB stream budget nativo y mayor fidelidad base).
- **Resolución:** `2560x1440` o `3840x2160` (o `3440x1440` con `ultrawide: true` en Vodka).
- **Stream Budget:** `null` / `default`.
- **NVIDIA Shader Heap:** `2048` MB (`nv-profile --mb 2048`).
- **Upscaler:** `dlss` (NVIDIA) o `fsr` (AMD), modo `quality` (o `native` / DLAA en 1080p/1440p si sobra GPU).
- **Frame Generation:**
  - **RTX 50:** `dlss` nativo `2x` a `4x` (o `6x` en 12 GB+ si el monitor es 240 Hz+).
  - **RTX 40:** `dlss` nativo `2x` (o `3x`–`4x` activando `MFG Unlocker`).
  - **AMD RX 7900 / 9070:** `fsr` `2x` (o `mvfg` en Larp/Xiaohu).
- **Calidad:** `ray_reconstruction = on` (opcional en NVIDIA 40/50 si no penaliza mucho), `crowd_density` y `traffic_density` en `0.75` o `1.0` (`default`), `graphics_quality_preset = 1` o `default`, sombras/reflejos en `default`.

### Notas específicas para AMD Radeon (RDNA 2/3/4) e Intel Arc
- **AMD Radeon:** usa `upscaler = fsr` y `frame_generator = fsr` (`2x`), y deja todas las opciones de NVIDIA (`dlss`, `reflex`, `dlssInt8`, `useMfgUnlocker`) desactivadas. En **Xiaohu** puedes activar **AMD Radeon Anti-Lag 2** (`antilag2 = on` o en menú `F1`). Si una RX 6000 o RX 9000 se congela compilando shaders de cristales de autos, añade la variable de entorno `LARP_AMD_GLASS_PREPASS=0`.
- **Intel Arc (serie A / B):** usa `series-s`, `upscaler = fsr` y `frame_generator = fsr` (`2x`) o `mvfg`.

---

## 6. Diccionario completo: para qué sirve CADA ajuste

### A) Archivo `launcher-config.json` (Vodka)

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
| `subrenderWorkers` | Hilos de grabación D3D12 en CPU. **Regla en Vodka `v0.7.3`:** `6` en CPUs de `≤12` hilos, `7` en `14` hilos, `8` en `≥16` hilos (en el PC de referencia Ryzen 9 3900X de 24 hilos usa `8`). |
| `asyncCompute` | `true` activa la cola *Async Compute* real en D3D12 (`LARP_ASYNC_COMPUTE=1`), mejorando paralelismo en GPU. |
| `weatherFix` | `true` (`LARP_WEATHER_FIX=1`) evita que el ciclo de clima dinámico se quede atascado. |
| `ultrawide` | `true` activa **VI-Ultrawide** integrado para monitores 21:9 / 32:9. Dejar `false` en 16:9. |
| `allowTearing` | `true` permite *tearing* controlado para que funcione **VRR / G-Sync / FreeSync** en monitores 120–165 Hz+. **No poner `false` en monitores VRR.** |
| `vsync` | `false` recomendado si usas Frame Gen + VRR para evitar latencia extra. |
| `dsTriggers` / `dsHaptics` | Gatillos adaptativos y háptica de DualSense. Poner `false` si usas mando Xbox o teclado/ratón para evitar sobrecarga. |
| `useMfgUnlocker` | `true` activa Universal MFG-Unlocker. Útil en RTX 40 (3x–6x); en RTX 3060 puede causar frame times >100 ms, así que déjalo `false` si notas tirones y usa `xess` o `fsr`. |

---

### B) Archivo `settings.ini` — Sección `[picture]`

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
| `vignette` / `aim_vignette` / `dark_edges` | `off` elimina el oscurecimiento en las esquinas de la pantalla al caminar, apuntar o conducir rápido. |
| `panel_scale` | Tamaño del overlay `F9` (`75%` a `200%`). `75%` ocupa el mínimo espacio posible. |
| `first_person` | `off` o `on` (también alternable con `F7`). |
| `exposure` *(solo LarpCity)* | Controla brillo/exposición EV. Solo acepta pasos discretos (`default`, `-2.0`, `-1.5`, `-1.0`, `-0.75`, `-0.5`, `-0.25`, `0.0`). `-0.5` evita blancos quemados en la pantalla del teléfono del juego. *(Vodka ignora esta clave en `settings.ini`).* |

---

### C) Archivo `settings.ini` — Sección `[untested]`

#### 1. Alivio de CPU en ciudad (donde más FPS se ganan en CPUs medias/bajas)
- `crowd_density` (`0.25` a `1.0` / `default`): densidad de peatones. Bajarlo a `0.25` reduce drásticamente las llamadas de dibujo (*draws/frame*) en ciudad.
- `traffic_density` (`0.25` a `1.0` / `default`): densidad de tráfico. `0.25` alivia mucho la CPU.
- `graphics_quality_preset` (`default`, `0`, `1`, `2`, `3`): en Vodka **no** acepta `low`, solo números o `default`. `0` es el mínimo coste de geometría.
- `grass_lod` (`0.25` a `1.0`): detalle/densidad de pasto. `0.25` ahorra GPU/CPU sin dejar el suelo pelado.
- `vehicle_hd_count` (`0` recomendado): cantidad de vehículos en ultra detalle. `0` es el valor nativo de Series S; subirlo a `2` penaliza bastante los FPS base.
- `draw_scale` / `lod_scale`: dejar en `default` en Vodka (valores arbitrarios como `0.35` se ignoran y `default` mantiene limpia la distancia de visión sin casi pérdida de FPS).
- `small_cull_threshold` (`2` o `4`) + `imposter_quality` (`default` o `low`): controlan cuándo desaparecen objetos pequeños lejanos; en `2` y `default` evita pop-in molesto cerca.

#### 2. Texturas y nitidez (mantener altas si tienes ≥ 8–10 GB VRAM)
- `texture_detail = default`, `texture_quality = default`, `texture_streaming_quality = default`
- `ped_max_texture_quality = default`, `ped_prop_max_texture_quality = default`, `vehicle_max_texture_quality = default`, `weapon_max_texture_quality = default`
- `manual_mip_bias = -0.5` (nitidez a media distancia) y `decoration_resolution_shift = 0`.

#### 3. Agua, nubes e iluminación (¡NO BAJAR!)
Mantener siempre en `default` para conservar el color turquesa real del agua y evitar artefactos en las nubes:
- `global_illumination_quality = default`
- `volumetrics_quality = default`
- `volumetrics_lighting_quality = default`
- `volumetrics_raymarch_resolution_unclamped = default`
- `water_reflection_ssr = default`
- `water_quality = default`

#### 4. Sombras y efectos secundarios (recortables en `low` / `off` / `0` para ganar FPS)
- `directional_shadow_quality = default` y `shadow_soft_shadows = default` *(en Vodka evitan sombras con forma de cuadros/escalones casi sin coste; en Larp pueden ir en `low` si hace falta).*
- El resto de sombras (`local_shadow_quality`, `rt_directional_shadows`, `rt_local_shadows`, `rt_lod_light_shadows`, `rt_dynamic_shadows`, `shadow_alpha_shadow_quality`, `shadow_alpha_tinted_shadows`, `shadow_grass_shadows`, `shadow_long_shadows`, `shadow_particle_shadows`, `world_height_shadow_quality = 0`): poner en `low` / `off` / `0` en gama baja/media.
- Efectos secundarios: `lighting_quality = low`, `mirror_quality = low`, `particle_quality = low`, `reflection_quality = low`, `subsurface_scatter_quality = low`, `tessellation = low`, `alpha_transmission = low`, `bvh_quality = low`, `damage_models_enabled = off`, `decal_quality = low`, `deepsurface_quality = low`, `pom_quality = low`, `fur_display_quality = low`, `hair_simulation_quality = low`, `hair_gpu_memory_budget = low`, `tree_quality = low`, `tree_tessellation_enabled = off`, `map_msaa = off`, `ssro_sample_count = 1`.
- Física/resolución de agua (no afecta el color turquesa): `water_simulation_quality = low`, `water_surface_wave_sim_quality = low`, `water_tessellation_quality = low`, `water_reflection_res_x = 256`, `water_reflection_res_y = 128`.
- `vrs_enabled = on`: Variable Rate Shading; ahorra carga de sombreado en GPU casi sin impacto visual.

---

### D) Claves que Vodka IGNORA (NO poner en su `settings.ini`)
Si vienes de LarpCity o Xiaohu, **no** metas estas claves en el `settings.ini` de Vodka porque las ignora o generan advertencias:
- `object_detail_distance` *(Vodka usa `draw_scale` y `lod_scale`)*
- `async_compute` *(va en `launcher-config.json`)*
- `graphics_quality_preset = low` *(Vodka solo acepta `default`, `0`, `1`, `2`, `3`)*
- `texture_level_bias` *(Vodka usa `manual_mip_bias`)*
- `decoration_texture_shift` *(Vodka usa `decoration_resolution_shift`)*
- `people_texture_limit` / `people_props_texture_limit` *(Vodka usa `ped_max_texture_quality` / `ped_prop_max_texture_quality`)*
- `texture_distance_*`, `nvapi_cvv`, `exposure`, `vsync`

---

### E) Equivalentes rápidos en LarpCity y Xiaohu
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

## 7. Errores ya probados que NO debes repetir

1. **No pongas `rt = "off"` en Vodka:** rompe la iluminación interior y quema los brillos. Déjalo en `"hardware"`.
2. **No bajes `water_reflection_ssr`, `global_illumination_quality` ni `volumetrics_quality`:** dañan el color turquesa del agua y crean artefactos en nubes/iluminación.
3. **No desactives `allowTearing` en monitores de 120–165 Hz+:** rompe VRR/G-Sync/FreeSync y empeora la fluidez percibida.
4. **No uses `Streamline + MFGUnlocker` si ves frame times >100 ms en RTX 20/30:** cambia a `frame_generator = xess` o `fsr` (`2x`).
5. **No uses `nvapi_cvv = on` en Windows 11 con Resizable BAR:** el sistema ya usa `D3D12 GPU_UPLOAD` nativo.
6. **No pongas `vehicle_hd_count = 2` en gama baja/media:** mete carga extra innecesaria frente al `0` nativo de Series S.
7. **No bajes a 720p nativo si tienes cuello de CPU:** se ve pixelado y apenas sube los FPS base si el límite lo pone el procesador; es mejor `1080p + DLSS/FSR Quality/Balanced`.
8. **Recuerda que Frame Generation no reduce el input lag:** si el juego rinde a 20 FPS base reales, se sentirá con respuesta de 20 FPS aunque el contador marque 60+.

---

## 8. Atajos dentro del juego y dónde se guardan las partidas

### Atajos útiles
- **`F9`:** Panel de rendimiento (FPS base, frame time, uso de VRAM, resolución interna).
- **`F10`:** Menú de ajustes en vivo en **Vodka** y **LarpCity** (`F1` en **Xiaohu**).
- **`F7`:** Cambiar a vista en primera persona.
- **`Alt + Enter`:** Alternar pantalla completa sin bordes.
- **`F5` / `F6` / `F8` (Vodka controles M&K):** Forzar modo a pie / bloquear cursor / auto-centrado de cámara en vehículo.

### Rutas de partidas guardadas (`saves`)
- **Vodka (instalación estándar):** `%APPDATA%\app.skuza.vodka\data\7952987A\saves\` *(si es portable: `<CARPETA_VODKA>\data\7952987A\saves\`)*
- **LarpCity:** `<CARPETA_LARP>\data\7952987A\saves\`
- **Xiaohu:** `%LOCALAPPDATA%\victory\data\7952987A\saves\` *(o carpeta de datos configurada)*

---

## 9. Plantillas base listas para adaptar (Vodka)

La IA puede tomar estas plantillas como punto de partida y ajustar `console`, `streamBudget`, `subrenderWorkers`, `upscaler`, `upscaler_mode`, `frame_generator` y `frame_generation` según el **Perfil A, B o C** del usuario.

### Plantilla `launcher-config.json` (ejemplo base Gama Media NVIDIA)
```json
{
  "paths": {
    "gameDir": "<RUTA_DEL_JUEGO>",
    "larpExe": "<CARPETA_VODKA>\\vodka.exe",
    "dataDir": "<CARPETA_DATOS_VODKA>\\data",
    "cacheDir": "<CARPETA_DATOS_VODKA>\\cache",
    "bindings": "",
    "shaderReplace": ""
  },
  "launch": {
    "console": "series-s",
    "resolution": "default",
    "skipIntro": true,
    "streamBudget": null,
    "cardBudget": null,
    "keptMipsMb": null,
    "dlssPreset": "E",
    "dlssInt8": "m-perf",
    "rt": "hardware",
    "mipBias": -0.5,
    "subrenderWorkers": 8,
    "lazyPipelines": false,
    "perfOverlay": false,
    "hidePipelineBanner": false,
    "autoMinimize": true,
    "gameLanguage": "auto",
    "ultrawide": false,
    "allowTearing": true,
    "vsync": false,
    "asyncCompute": true,
    "weatherFix": true,
    "dsTriggers": false,
    "dsHaptics": false,
    "dstorageCacheGb": null,
    "useMfgUnlocker": false,
    "mfgUnlocker": ""
  }
}
```

### Plantilla `settings.ini` (ejemplo base Gama Media NVIDIA — 1080p nítido, agua/texturas intactos)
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
upscaler_sharpening = 0.7
panel_scale = 75%
first_person = off

[untested]
manual_mip_bias = -0.5
decoration_resolution_shift = 0
graphics_quality_preset = 0
crowd_density = 0.25
traffic_density = 0.25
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

---

## 10. Resumen visual de referencia y Mods probados

### Tarjetas visuales del perfil de referencia (`RTX 3060 12 GB + Ryzen 9 3900X`)
> *Infografías generadas con IA a partir de los ajustes reales y métricas medidas en Vodka `v0.7.3`:*

![Configuración Vodka v0.7.3](./community/assets/rtx-3060-12gb-ryzen-3900x/vodka-settings-card.jpg)
![Rendimiento FPS y Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/fps-changelog-card.jpg)

### Mods probados (compatibilidad verificada)
| Mod / Herramienta | Versión | Estado | Notas y reglas para evitar fallos |
| :--- | :--- | :--- | :--- |
| **WorldSmith Trainer VI** | `v2026.12.11` | ✅ Estable | Funciona en Vodka, LarpCity y Xiaohu (`F8` / `RB + Cruceta Izquierda`). Colocar el `.dll` solo en `mods\`; en Vodka dejar `DLL_Loader\dlls\` vacío para no cargarlo dos veces. *(Repo original eliminado / 404).* |
| **VI-DLL-Loader (`winmm.dll` proxy)** | `v0.1.0` | ✅ Estable | Proxy limpio de 23 funciones hacia `System32\winmm.dll`. En Vodka `v0.7.x` ya no es necesario para WorldSmith porque `mods\` lo carga directo. |
| **VI-Ultrawide** | Integrado en Vodka | ✅ Integrado | Viene integrado dentro de `vodka.exe` para 21:9 / 32:9. En monitores 16:9 dejar `ultrawide: false`. |
| **Universal MFG-Unlocker + Streamline** | `v1.7.3` | ⚠️ Depende de GPU | Útil en **RTX 40** (`3x–6x`). En **RTX 3060 12 GB** causó frame times `>100 ms` (~9 FPS); ahí conviene usar `XeSS FG 2x` o `FSR FG 2x`. |
| **OptiScaler** | `0.9.5+` | ℹ️ Opcional | Útil en **LarpCity** si quieres XeFG vía Streamline en RTX 20/30. En **Vodka** no hace falta porque ya trae `frame_generator = xess`. |

---

## 11. Comunidad: sube tu PC y Changelog

¿Probaste esta guía en tu PC (NVIDIA, AMD o Intel, gama baja, media o alta)? Comparte tus resultados y tu **changelog** (qué cambiaste, qué funcionó y qué falló) para ayudar a otros jugadores y a sus IAs:

- **Subir mi PC y Changelog (Formulario web en 2 minutos):** [Reportar PC, Configuración y Changelog](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)
- **Ver PCs y gráficas ya verificadas por la comunidad:** [Matriz Comunitaria de Hardware](./community/README.md)
- **Cómo aportar mediante Pull Request o con tu IA:** [Guía de contribución](./CONTRIBUTING.md) y [Plantilla de perfil](./community/TEMPLATE_BUILD.md)
