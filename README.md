**Español** · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# Guía de Configuración PC: Vodka · LarpCity · Xiaohu

> **Guía modular lista para usar con tu IA** (o paso a paso) y optimizar la capa de compatibilidad **Xbox Series (`1.0.2.1`)** en cualquier PC Windows (gama baja, media o alta — NVIDIA, AMD e Intel).

![Vodka v0.7.7](https://img.shields.io/badge/Launcher%20Principal-Vodka%20v0.7.7-4C00FF?style=flat-square)
![Moderación](https://img.shields.io/badge/Comunidad-Moderaci%C3%B3n%20Autom%C3%A1tica-22C55E?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-MIT-825CDB?style=flat-square)

---

## Cómo usar este repo con tu IA en 3 pasos

1. **Pásale este enlace a tu IA de confianza** y dile si quieres configurarlo desde cero o si ya tienes un launcher instalado.
2. **La IA detecta tu PC (o te hace un cuestionario rápido solo la primera vez)** siguiendo [Protocolo para tu IA](./docs/GUIA_IA.md): si no sabes dónde está instalado el juego o qué discos tienes, dile *"búscalo tú"* y ella lo localiza en modo solo lectura.
3. **Al terminar, tu IA te crea `REPORTE_MI_PC.md`:** pégalo en 1 clic en **[Subir reporte `.md` de tu IA](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** para que lo revisemos y sumemos tu PC y changelog a la guía comunitaria.

> *Nota multilingüe:* Cualquier IA puede leer las guías técnicas de `docs/` y responderte en tu propio idioma.

---

## Índice de guías y plantillas

| Sección | Qué vas a encontrar adentro | Link directo |
| :--- | :--- | :--- |
| **Protocolo para tu IA** | Cuestionario de primera vez, detección automática en PC, reglas de oro y generación de `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **Descargas y Launchers** | Links oficiales (Vodka, LarpCity, Xiaohu, runtimes), comparativa y novedades de Vodka `v0.7.7` | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Perfiles y Windows** | `pagefile.sys` en SSD, `nv-profile`, audio sin cortes y perfiles separados para **NVIDIA**, **AMD** e Intel | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Diccionario de Ajustes** | Para qué sirve cada opción de `launcher-config.json` y `settings.ini`, atajos (`F9`/`F10`/`F11`/`F7`) y rutas de `saves` | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Mods Probados y Errores** | Mods verificados (WorldSmith `v2026.12.17`, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) y trampas que NO debes repetir | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Plantillas Vodka (NVIDIA / AMD)** | Presets separados para **NVIDIA** (`presets/vodka/nvidia/`) y **AMD** (`presets/vodka/amd/`) | [presets/vodka/](./presets/vodka/) |
| **Comunidad y Changelogs** | Matriz real de PCs y gráficas probadas por la comunidad con sus changelogs | [community/README.md](./community/README.md) |

---

## Vista previa: Perfil de referencia (`RTX 3060 12 GB + Ryzen 9 3900X`)

> Infografías generadas con IA a partir de los ajustes reales y métricas medidas en **Vodka `v0.7.3`** (`1080p 165 Hz`; perfil actualizado a `v0.7.7`):

![Configuración Vodka v0.7.3](./community/assets/rtx-3060-12gb-ryzen-3900x/vodka-settings-card.jpg)
![Rendimiento FPS y Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/fps-changelog-card.jpg)

👉 **[Ver perfil completo, configs y mods probados de este PC](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Comunidad: sube tu PC, configuración y Changelog

¿Ya probaste la guía en tu PC? Ayuda a construir configuraciones verificadas para **todo tipo de PCs y gráficas**:

- **[Subir reporte `.md` generado por tu IA (1 solo pegar)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(la forma más rápida)*
- **[Llenar formulario campo por campo](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(si lo haces sin IA)*
- **[Ver Matriz de PCs Verificados](./community/README.md)** · **[Cómo contribuir por Pull Request](./CONTRIBUTING.md)**
