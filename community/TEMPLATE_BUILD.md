# Perfil de Hardware: `<GPU>` + `<CPU>`

> **Plantilla para comunidad e IAs:** Copia este archivo a `community/builds/<gpu>-<cpu>.md`, rellena los datos reales (sin rutas privadas con tu usuario de Windows) y añade una fila en `community/README.md`.

---

## 1. Especificaciones del PC
- **GPU:** `<Modelo exacto + VRAM>` (Driver: `<versión>`)
- **CPU:** `<Modelo exacto>` (`<núcleos/hilos>`)
- **RAM:** `<GB + velocidad>`
- **Almacenamiento:** `<NVMe / SATA / HDD>` | **Pagefile (`pagefile.sys`):** `<tamaño y disco SSD>`
- **Monitor:** `<Resolución> @ <Hz>` (`<16:9 / 21:9 / etc.>`)
- **Sistema Operativo:** `<Windows 11 / Windows 10 / Linux>`

## 2. Launcher y Perfil Base
- **Launcher:** `<Vodka / Xiaohu / LarpCity>` (`<versión exacta>`)
- **Perfil de consola:** `<series-s / series-x>`
- **NVIDIA Shader Heap (`nv-profile`):** `<1024 / 2048 MB / N/A>`

## 3. Rendimiento Observado
- **Ciudad densa:** `<XX–XX FPS base>` / `<XX–XX FPS con Frame Gen>` (`<XX ms frame time>`)
- **Zonas abiertas / ligeras:** `<XX–XX FPS base>`
- **Uso de VRAM:** `<X.X GB / XX GB>`
- **Uso de RAM:** `<XX GB>`

## 4. Configuración Activa

### `launcher-config.json` (si usas Vodka) / `user.ps1` / `victory-settings.txt`
```json
{
  "console": "series-s",
  "subrenderWorkers": 6
}
```

### `settings.ini`
```ini
[picture]
frame_rate = 60
upscaler = dlss
upscaler_mode = quality
frame_generation = 2x
frame_generator = xess
```

## 5. Changelog de Pruebas (qué se cambió y resultado)
- **`[AAAA-MM-DD]`** — `<Cambio realizado>` → `<Resultado medido: FPS, estabilidad, errores resueltos>`.

## 6. Resumen: Qué SÍ funcionó y Qué NO funcionó
### Qué SÍ funcionó
- `<Ajuste o truco que dio mejora real en este hardware>`

### Qué NO funcionó (no repetir)
- `<Ajuste que causó crash, stutter, artefactos o pérdida de FPS>`

## 7. Mods probados
| Mod / Herramienta | Versión | Estado (`✅` / `⚠️` / `❌`) | Notas |
| :--- | :--- | :--- | :--- |
| `<Nombre del mod>` | `<versión>` | `<✅ / ⚠️ / ❌>` | `<Si funcionó, atajo, o si causó crash/conflictos>` |
