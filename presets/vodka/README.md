[← Volver al inicio](../../README.md)

# Plantillas base de Vodka (`v0.7.7`)

Elige la carpeta correspondiente a tu tarjeta gráfica:

| Fabricante | Upscaler y Frame Gen base | Carpeta |
| :--- | :--- | :--- |
| **NVIDIA GeForce RTX** | `DLSS Quality` (Preset `E` / `dlssInt8: "m-perf"` en RTX 20/30) + `XeSS FG 2x` + `reflex = boost` | [nvidia/](./nvidia/) |
| **AMD Radeon (RDNA 2/3/4)** | `FSR Quality` + `FSR FG 2x` (sin claves NVIDIA) | [amd/](./amd/) |

> Los archivos en la raíz (`launcher-config.example.json` y `settings.example.ini`) se mantienen sincronizados con el preset **NVIDIA** por compatibilidad con enlaces previos.
> Antes de copiarlos, revisa los ajustes específicos para tu gama de VRAM/RAM en [docs/PERFILES_Y_WINDOWS.md](../../docs/PERFILES_Y_WINDOWS.md).
