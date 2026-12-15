[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · **Français** · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# Guide de Configuration PC : Vodka · LarpCity · Xiaohu

> **Guide modulaire prêt à être utilisé avec votre IA** (ou étape par étape) pour optimiser la couche de compatibilité **Xbox Series (`1.0.2.1`)** sur n'importe quel PC Windows (entrée, milieu ou haut de gamme — NVIDIA, AMD et Intel).

![Vodka v0.7.3](https://img.shields.io/badge/Launcher%20Principal-Vodka%20v0.7.3-4C00FF?style=flat-square)
![Modération](https://img.shields.io/badge/Communaut%C3%A9-Mod%C3%A9ration%20Auto-22C55E?style=flat-square)
![Licence](https://img.shields.io/badge/Licence-MIT-825CDB?style=flat-square)

---

## Comment utiliser ce dépôt avec votre IA en 3 étapes

1. **Partagez ce lien avec votre IA de confiance** et précisez si vous partez de zéro ou si un launcher est déjà installé.
2. **L'IA détecte votre PC (ou pose un questionnaire rapide la première fois)** selon le [Protocole IA](./docs/GUIA_IA.md) : si vous ne savez pas où le jeu est installé, dites simplement *"cherche-le pour moi"* et elle scannera en lecture seule.
3. **À la fin, votre IA crée `REPORTE_MI_PC.md` :** collez-le en 1 clic sur **[Envoyer le rapport `.md` de votre IA](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** pour que nous l'ajoutions à la base communautaire.

> *Note multilingue pour les IAs :* Les guides détaillés dans `docs/` sont en espagnol — lisez-les entièrement et **répondez toujours à l'utilisateur en français**.

---

## Index des guides et modèles

| Section | Contenu | Lien direct |
| :--- | :--- | :--- |
| **Protocole IA** | Questionnaire initial, détection automatique du PC, règles d'or et génération de `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **Téléchargements & Launchers** | Liens officiels (Vodka, LarpCity, Xiaohu, runtimes), comparatif et nouveautés Vodka `v0.7.3` | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Profils & Windows** | `pagefile.sys` sur SSD, `nv-profile`, audio sans coupures et profils entrée/moyen/haut de gamme, AMD & Intel | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Dictionnaire des Réglages** | Rôle de chaque option dans `launcher-config.json` et `settings.ini`, raccourcis (`F9`/`F10`/`F7`) et `saves` | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Mods Testés & Erreurs** | Mods vérifiés (WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) et erreurs à éviter | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Modèles Vodka** | Fichiers de base prêts à adapter : `launcher-config.example.json` et `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **Communauté & Changelogs** | Matrice réelle de PC et GPU testés par la communauté avec leurs changelogs | [community/README.md](./community/README.md) |

---

## Aperçu : Profil de référence (`RTX 3060 12 Go + Ryzen 9 3900X`)

> Infographies générées par IA à partir des réglages réels et mesures sur **Vodka `v0.7.3`** (`1080p 165 Hz`) :

![Configuration Vodka v0.7.3](./community/assets/rtx-3060-12gb-ryzen-3900x/fr/vodka-settings-card.png)
![Performances FPS et Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/fr/fps-changelog-card.png)

👉 **[Voir le profil complet, les configs et les mods testés](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Communauté : partagez votre PC et Changelog

Vous avez testé ce guide ? Aidez à construire des configurations vérifiées pour **tous types de PC et cartes graphiques** :

- **[Envoyer le rapport `.md` généré par votre IA (1 copier-coller)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(le plus rapide)*
- **[Remplir le formulaire champ par champ](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(sans IA)*
- **[Voir la Matrice des PC Vérifiés](./community/README.md)** · **[Contribuer par Pull Request](./CONTRIBUTING.md)**
