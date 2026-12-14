[← Volver al inicio](../README.md)

# Protocolo completo para tu IA

Si el usuario te acaba de pasar este repositorio para que le configures **Vodka / LarpCity / Xiaohu**, sigue este flujo en orden estricto:

> **Regla de primera vez vs. sesiones siguientes:**
> - **Primera vez que usa este repo (OBLIGATORIO):** si aún no tienes estos datos, **NO modifiques archivos ni generes configuraciones todavía**. Hazle todas las preguntas del punto 1 primero en un solo mensaje claro (si tienes acceso local a su PC, detecta el hardware automáticamente y pregúntale solo lo que no puedas ver, como rutas y preferencias).
> - **Sesiones siguientes:** si el usuario ya respondió esto antes o ya tiene un archivo de contexto local (por ejemplo `MI_PC_CONTEXTO.md`), **no repitas el cuestionario**; pasa directo a optimizar, actualizar o resolver problemas.

---

## 1. Cuestionario inicial (solo la primera vez)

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
  - **Monitor:** resolución nativa (`1920x1080`, `2560x1440`, `3840x2160`, ultrawide `3440x1440`), tasa de refresco (`60 Hz`, `120 Hz`, `144 Hz`, `165 Hz`, etc.) y si tiene VRR/G-Sync/FreeSync.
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

---

## 2. Reglas de oro (NO ROMPER)

- **NO modificar jamás** los archivos originales del juego en `<RUTA_DEL_JUEGO>` (`game_scarlett_master.exe`, archivos `.rpf`, etc.).
- **Instalar siempre el launcher en una carpeta separada**, fuera de `<RUTA_DEL_JUEGO>`.
- **Respaldar la carpeta `data\`** (donde viven las partidas guardadas) antes de actualizar launchers o cambiar configs.
- **Verificar integridad:** al descargar desde GitHub Releases, comprobar el hash con `SHA256SUMS.txt` usando PowerShell: `Get-FileHash -Algorithm SHA256 .\archivo.zip`.
- **Advertencia:** Ninguno de estos launchers incluye archivos del juego. El usuario debe contar con su propia copia descomprimida del build de Xbox Series (`1.0.2.1`).

---

## 3. Paso final obligatorio para la IA: crear `MI_PC_CONTEXTO.md` y `REPORTE_MI_PC.md`

1. **Contexto local (`MI_PC_CONTEXTO.md`):** Al terminar la primera configuración, crea un archivo local `MI_PC_CONTEXTO.md` con el hardware, rutas y ajustes aplicados para que en futuros chats el usuario no tenga que responder el cuestionario de nuevo.
2. **Reporte listo para GitHub (`REPORTE_MI_PC.md`):** Cuando el usuario pruebe el juego y mida sus FPS, **genera automáticamente el archivo `REPORTE_MI_PC.md`** siguiendo exactamente la plantilla [community/TEMPLATE_BUILD.md](../community/TEMPLATE_BUILD.md), con:
   - Hardware real (sin rutas privadas como `C:\Users\<nombre>\...` ni nombres comerciales protegidos).
   - Configuración final usada + mods probados.
   - FPS reales medidos y changelog (qué funcionó y qué no funcionó).
3. Dile al usuario que solo tiene que abrir **[Subir reporte `.md` generado por tu IA](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** y pegar el contenido de `REPORTE_MI_PC.md` en un solo clic. Así el mantenedor lo revisa y actualiza la guía comunitaria para todo tipo de PCs.
