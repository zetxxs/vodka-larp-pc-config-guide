# Cómo contribuir con tu PC, Configuración y Changelog

¡Gracias por ayudar a construir una guía real para **todo tipo de PCs y tarjetas gráficas** (NVIDIA, AMD e Intel, desde 8 GB VRAM hasta gama entusiasta)!

Tienes **3 formas** de subir tu configuración y tu changelog de pruebas:

---

## Opción 1 (La más rápida): Subir el `.md` que generó tu IA

1. Cuando termines de configurar y probar el juego con tu IA, pídele que genere tu archivo `REPORTE_MI_PC.md` siguiendo [community/TEMPLATE_BUILD.md](./community/TEMPLATE_BUILD.md) (sin rutas privadas ni nombres comerciales protegidos).
2. Entra aquí: **[Subir reporte `.md` generado por tu IA](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)**
3. Pega todo el contenido de `REPORTE_MI_PC.md` y envíalo. Nosotros lo revisamos y actualizamos la tabla comunitaria.

---

## Opción 2: Formulario web campo por campo (sin usar IA ni Git)

1. Entra al formulario: **[Reportar PC, Configuración y Changelog](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)**
2. Rellena tu GPU, CPU, RAM/discos, launcher, FPS medidos, configuración, mods probados y tu changelog (qué **sí funcionó** y qué **no funcionó**).

---

## Opción 3: Pull Request directo (para usuarios con Git)

1. Haz un fork del repositorio y crea una rama nueva (`git checkout -b build/mi-gpu-mi-cpu`).
2. Copia `community/TEMPLATE_BUILD.md` a `community/builds/<gpu>-<cpu>.md` (ejemplo: `rx-7800-xt-ryzen-7600.md`).
3. Rellena todas las secciones incluyendo tu **Changelog de pruebas** y **Mods probados**.
4. Añade una fila con tu PC y enlace en `community/README.md` bajo la sección correspondiente (NVIDIA, AMD o Intel/Gama Entrada).
5. Abre un Pull Request.

---

## Reglas de seguridad (obligatorias)
- **NO** subas archivos originales del juego, ejecutables (`.exe`) ni librerías (`.dll` / `.asi`).
- **NO** dejes rutas privadas con tu nombre de usuario (reemplaza `C:\Users\<tu_usuario>\...` por `<USUARIO>` o `<RUTA_DEL_JUEGO>`).
- Sé honesto con los FPS base (sin Frame Generation) y con los problemas que encontraste: saber **qué NO funciona** ahorra horas a los demás.
- **Moderación automática:** este repositorio usa un bot de GitHub Actions que cierra o elimina automáticamente reportes/comentarios con enlaces de descarga del juego, nombres comerciales protegidos, spam, binarios o PRs que modifiquen archivos protegidos.
