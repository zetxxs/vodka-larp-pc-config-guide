[← Volver al inicio](../README.md)

# Descargas oficiales y comparativa de Launchers

## 1. Launchers / Capas de compatibilidad (elige uno principal)

| Proyecto | Para qué sirve / cuándo elegirlo | Link oficial de descarga |
| :--- | :--- | :--- |
| **VODKA** *(Recomendado)* | Launcher moderno con interfaz gráfica (GUI), descarga automática de runtimes en 1 clic, **PC Setup** automático, soporte integrado de **VI-Ultrawide** y controles nativos de teclado/ratón. | GitHub: https://github.com/skuza-oss/vodka/releases<br>Mirror oficial (si GitHub cae): https://git.gtahub.st/skuza/vodka<br>Comunidad (Fluxer): https://fluxer.gg/KWtkSeP9 |
| **LarpCity (`larp`)** | La capa de compatibilidad original. Ideal si buscas **MVFG integrado hasta 6x** directamente sin depender de herramientas externas o prefieres scripts `.cmd` + `user.ps1`. | GitHub: https://github.com/larpcity/larp/releases |
| **Xiaohu (`victory-xiaohu`)** | Excelente alternativa optimizada para **AMD Radeon (RDNA 2/3/3.5/4)** y **PCs ajustados (8 GB VRAM / 16 GB RAM)** gracias a sus perfiles automáticos (`PLAY_16GB.cmd`, `Mode 7 LOW SPEC`) y scripts `Get-*.cmd`. | GitHub: https://github.com/larpxiaohu/victory-xiaohu/releases |

---

## 2. Runtimes y herramientas complementarias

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

---

## 3. Comparativa rápida: ¿qué launcher elegir?

| Característica | **Vodka** | **Xiaohu** | **LarpCity (`larp`)** |
| :--- | :--- | :--- | :--- |
| **Interfaz gráfica (GUI)** | Sí (Tauri/WebView2, muy completa) | Sí (`Xiaohu-Launcher.cmd`) + CLI | No (por scripts `.cmd` y `user.ps1`) |
| **Menú dentro del juego** | `F10` | `F1` | `F10` |
| **Overlay de rendimiento** | `F9` | Integrado | `F9` |
| **Frame Gen nativo** | DLSS, XeSS (2x), FSR (2x), MFG Unlocker | DLSS, FSR 3/4 (2x), MVFG (hasta 6x) | DLSS, FSR (2x), MVFG (hasta 6x) |
| **Asistente de PC automático** | **PC Setup** (*Apply all recommended*) | **This PC Readiness** + `Mode 7` / `PLAY_16GB` | Manual (`nv-profile` + scripts) |
| **Soporte AMD / Intel** | Experimental (RDNA 2+) | Muy afinado (incluye **Anti-Lag 2**) | Integrado (FSR 2x / MVFG) |
| **Ultrawide (21:9 / 32:9)** | Integrado (VI-Ultrawide) | Configurable | Manual / mods |

### Recomendación rápida (NVIDIA vs AMD)
- **NVIDIA GeForce RTX (o monitor Ultrawide):** empieza por **Vodka `v0.7.7`** usando el preset [`presets/vodka/nvidia/`](../presets/vodka/nvidia/). *(Si quieres `MVFG 3x–6x` en RTX 20/30 sin MFG-Unlocker, usa **LarpCity** o **Xiaohu**).*
- **AMD Radeon (RDNA 2/3/4):** **Xiaohu** (incluye **Anti-Lag 2**) o **Vodka `v0.7.7`** usando el preset [`presets/vodka/amd/`](../presets/vodka/amd/).
- **PC ajustado (8 GB VRAM / 16 GB RAM):** **Xiaohu** (`PLAY_16GB.cmd` / `Mode 7`) o **Vodka** con perfil conservador.

> **Novedades clave de Vodka `v0.7.7` (recomendado):**
> - **Memoria y GPU:** slabs reutilizables de 4 MiB, compactación automática de BLAS en NVIDIA, mejoras de streaming al conducir rápido y hotfix para tiles oscuros `16×16`.
> - **CPU y fluidez:** compilación PGO, planificador *Dynamic LPT* (portado de `larp-more-better`) + planificación por demanda (`subrenderWorkers`: `6` ≤12 hilos, `7` en 14 hilos, `8` ≥16 hilos) y fix de audio SMT.
> - **Clima y utilidades:** incluye `rainFix` (corrige lluvia en mundo abierto), indicador `Limiter:` en `F9`/`F10` para ver si limita CPU o GPU, y tecla `F11` para ocultar alertas de rendimiento.
> - **Opciones experimentales (dejar apagadas en gama media):** *DLSS 5 Neural Rendering* (`openNR`, requiere driver `610.88+`) y *NVIDIA Reflex 2 Frame Warp* (incompatible/bloqueado en Vodka cuando usas `XeSS FG` o `FSR FG`).
> - **Nota en `v0.7.7`:** el launcher puede mostrar un falso positivo de checksum en `shader-replace` ([issue #3733](https://github.com/skuza-oss/vodka/issues/3733)) aunque los 183 archivos estén completos; no reinstalar ni aplicar workarounds.
