# Cómo contribuir con tu PC, Configuración y Changelog

¡Gracias por ayudar a construir una guía real para **todo tipo de PCs y tarjetas gráficas** (NVIDIA, AMD e Intel, desde 8 GB VRAM hasta gama entusiasta)!

Tienes **2 formas** de subir tu configuración y tu changelog de pruebas:

---

## Opción 1: Formulario web en GitHub (sin usar Git — 2 minutos)

1. Entra al formulario: **[Reportar PC, Configuración y Changelog](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)**
2. Rellena tus datos:
   - GPU, VRAM y driver
   - CPU, RAM y almacenamiento (SSD/HDD y `pagefile.sys`)
   - Launcher y versión (`Vodka`, `Xiaohu` o `LarpCity`)
   - FPS medidos (base y con Frame Generation)
   - Tu `launcher-config.json` / `settings.ini` / `user.ps1` / `victory-settings.txt`
   - **Tu Changelog:** qué cambios probaste, qué **sí funcionó** y qué **no funcionó**.
3. Envía el Issue. Con esos reportes se irán añadiendo perfiles verificados a `community/builds/` y a la tabla principal.

> **Tip:** Si estás configurando el juego con una **IA**, pídele: *"Genera mi reporte con `community/TEMPLATE_BUILD.md` usando mi hardware real y sin rutas privadas para subirlo a GitHub."*

---

## Opción 2: Pull Request directo (para usuarios con Git o IAs)

1. Haz un fork del repositorio y crea una rama nueva (`git checkout -b build/mi-gpu-mi-cpu`).
2. Copia `community/TEMPLATE_BUILD.md` a `community/builds/<gpu>-<cpu>.md` (ejemplo: `rx-7800-xt-ryzen-7600.md`).
3. Rellena todas las secciones incluyendo tu **Changelog de pruebas**.
4. Añade una fila con tu PC y enlace en `community/README.md` bajo la sección correspondiente (NVIDIA, AMD o Intel/Gama Entrada).
5. Abre un Pull Request.

---

## Reglas de seguridad (obligatorias)
- **NO** subas archivos originales del juego, ejecutables (`.exe`) ni librerías (`.dll` / `.asi`).
- **NO** dejes rutas privadas con tu nombre de usuario (reemplaza `C:\Users\<tu_usuario>\...` por `<USUARIO>` o `<RUTA_DEL_JUEGO>`).
- Sé honesto con los FPS base (sin Frame Generation) y con los problemas que encontraste: saber **qué NO funciona** ahorra horas a los demás.
- **Moderación automática:** este repositorio usa un bot de GitHub Actions que cierra o elimina automáticamente reportes/comentarios con enlaces de descarga del juego, nombres comerciales protegidos, spam, binarios o PRs que modifiquen archivos protegidos.
