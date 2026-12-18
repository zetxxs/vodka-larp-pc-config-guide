[← Volver al inicio](../README.md)

# Mods probados y Errores que NO debes repetir

## 1. Mods probados (compatibilidad verificada)

| Mod / Herramienta | Versión | Estado | Notas y reglas para evitar fallos |
| :--- | :--- | :--- | :--- |
| **WorldSmith Trainer VI** | `v2026.12.17` | ✅ Estable | Funciona en Vodka, LarpCity y Xiaohu (`F8`/`F4` o `RB + Cruceta Izquierda`). Repo oficial actual: `https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/releases`. En Vodka usar `worldsmith.asi` en `mods\` y dejar `DLL_Loader\dlls\` vacío. *(Si al abrir con mando se queda corriendo en el sitio, quédate quieto 1 s, evita tener doble XInput USB+Bluetooth, o abre por teclado).* |
| **VI-DLL-Loader (`winmm.dll` proxy)** | `v0.1.0` | ✅ Estable | Proxy limpio de 23 funciones hacia `System32\winmm.dll`. En Vodka `v0.7.x` ya no es necesario para WorldSmith porque `mods\` lo carga directo. |
| **VI-Ultrawide** | Integrado en Vodka | ✅ Integrado | Viene integrado dentro de `vodka.exe` para monitores 21:9 / 32:9. En monitores 16:9 dejar `ultrawide: false`. |
| **Universal MFG-Unlocker + Streamline** | `v1.7.3` | ⚠️ Depende de GPU | Útil en **RTX 40** (`3x–6x`). En **RTX 3060 12 GB** causó frame times `>100 ms` (~9 FPS); ahí conviene usar `XeSS FG 2x` o `FSR FG 2x`. |
| **OptiScaler** | `0.9.5+` | ℹ️ Opcional | Útil en **LarpCity** si quieres XeFG vía Streamline en RTX 20/30. En **Vodka** no hace falta porque ya trae `frame_generator = xess`. |

> **Regla de seguridad para mods:** No descargues `.dll` o `.asi` de fuentes desconocidas. Si algo crashea tras actualizar el launcher, desactiva primero todos los mods (`mods\`) para aislar el problema.

---

## 2. Errores ya probados que NO debes repetir

1. **No pongas `rt = "off"` en Vodka:** rompe la iluminación interior y quema los brillos. Déjalo en `"hardware"`.
2. **No bajes `water_reflection_ssr`, `global_illumination_quality` ni `volumetrics_quality`:** dañan el color turquesa del agua y crean artefactos en nubes/iluminación.
3. **No desactives `allowTearing` en monitores de 120–165 Hz+:** rompe VRR/G-Sync/FreeSync y empeora la fluidez percibida.
4. **No uses `Streamline + MFGUnlocker` si ves frame times >100 ms en RTX 20/30:** cambia a `frame_generator = xess` o `fsr` (`2x`).
5. **No uses `nvapi_cvv = on` en Windows 11 con Resizable BAR:** el sistema ya usa `D3D12 GPU_UPLOAD` nativo.
6. **No pongas `vehicle_hd_count = 2` en gama baja/media:** mete carga extra innecesaria frente al `0` nativo de Series S.
7. **No bajes a 720p nativo si tienes cuello de CPU:** se ve pixelado y apenas sube los FPS base si el límite lo pone el procesador; es mejor `1080p + DLSS/FSR Quality/Balanced`.
8. **Recuerda que Frame Generation no reduce el input lag:** si el juego rinde a 20 FPS base reales, se sentirá con respuesta de 20 FPS aunque el contador marque 60+.
9. **No uses `FSR FG 2x` si notas ghosting/artefactos al conducir en NVIDIA RTX 20/30:** cambia a **`XeSS FG 2x`** (`frame_generator = xess`).
10. **No actives Reflex 2 Frame Warp junto a `XeSS FG` o `FSR FG`:** en Vodka está bloqueado/es incompatible con esos generadores (usa `reflex = boost` clásico).
11. **No bajes `lod_scale`, `lighting_quality`, `small_cull_threshold` ni `imposter_quality`:** deforman modelos de coches cercanos y provocan pop-in de postes de farolas y luces de ciudad.
12. **No reinstales por el aviso de checksum de `shader-replace` en Vodka `v0.7.7`:** es un falso positivo conocido ([issue #3733](https://github.com/skuza-oss/vodka/issues/3733)); si los 183 archivos están presentes, déjalos tal cual.
