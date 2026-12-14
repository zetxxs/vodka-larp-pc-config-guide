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

### Recomendación rápida
- **PC estándar o bueno con NVIDIA RTX (o monitor Ultrawide):** empieza por **Vodka**.
- **PC con 8 GB VRAM, 16 GB RAM o GPU AMD Radeon:** **Xiaohu** o **Vodka** (con perfil conservador).
- **Si quieres MVFG 3x–6x sin usar MFG-Unlocker en RTX 20/30:** **LarpCity** o **Xiaohu**.

> **Novedades clave de Vodka `v0.7.3` (recomendado):**
> - Incluye hotfix para tiles oscuros `16×16` en RTX 40, descompresión BCPack `2×` más rápida, planificación de CPU por demanda (`PriorityMode::Demand` + `WORKER_QUANTUM=1`) que reduce la latencia *p99*, y el fix de estabilidad de audio SMT (`#416`).
> - Asigna automáticamente valores por defecto según hilos de CPU en `subrenderWorkers`: `6` (≤12 hilos), `7` (14 hilos), `8` (≥16 hilos).
> - Añade soporte opcional/experimental de **DLSS 5 Neural Rendering** en todas las RTX (RTX 50 nativo NGX; RTX 20/30/40 mediante loader `openNR` verificado por SHA-256 desde *Get Runtimes*, requiere driver NVIDIA `610.88+`, apagado por defecto).
