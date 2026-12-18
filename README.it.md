[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · **Italiano** · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# Guida alla Configurazione PC: Vodka · LarpCity · Xiaohu

> **Guida modulare pronta per la tua IA** (o passo dopo passo) per ottimizzare il layer di compatibilità **Xbox Series (`1.0.2.1`)** su qualsiasi PC Windows (fascia bassa, media o alta — NVIDIA, AMD e Intel).

![Vodka v0.7.7](https://img.shields.io/badge/Launcher%20Principale-Vodka%20v0.7.7-4C00FF?style=flat-square)
![Moderazione](https://img.shields.io/badge/Community-Moderazione%20Automatica-22C55E?style=flat-square)
![Licenza](https://img.shields.io/badge/Licenza-MIT-825CDB?style=flat-square)

---

## Come usare questo repo con la tua IA in 3 passi

1. **Condividi questo link con la tua IA di fiducia** e indica se parti da zero o hai già un launcher installato.
2. **L'IA rileva il tuo PC (o fa un breve questionario solo la prima volta)** seguendo il [Protocollo IA](./docs/GUIA_IA.md): se non sai dov'è installato il gioco o quali dischi hai, di' *"cercalo tu"* (scansione in sola lettura).
3. **Alla fine, la tua IA crea `REPORTE_MI_PC.md`:** incollalo in 1 clic su **[Invia il report `.md` della tua IA](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** per aggiungerlo alla matrice della community.

> *Nota multilingua per le IA:* Le guide dettagliate in `docs/` sono in spagnolo — leggile completamente e **rispondi sempre all'utente in italiano**.

---

## Indice delle guide e dei modelli

| Sezione | Cosa troverai | Link diretto |
| :--- | :--- | :--- |
| **Protocollo IA** | Questionario iniziale, rilevamento automatico del PC, regole d'oro e generazione di `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **Download & Launcher** | Link ufficiali (Vodka, LarpCity, Xiaohu, runtime), confronto e novità di Vodka `v0.7.7` | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Profili & Windows** | `pagefile.sys` su SSD, `nv-profile`, audio senza scatti e preset per PC fascia bassa, media, alta, AMD e Intel | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Dizionario Impostazioni** | Significato di ogni opzione in `launcher-config.json` e `settings.ini`, tasti (`F9`/`F10`/`F7`) e `saves` | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Mod Testate & Errori** | Mod verificate (WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) ed errori da evitare | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Template Vodka** | File base pronti da adattare: `launcher-config.example.json` e `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **Community & Changelog** | Matrice reale di PC e GPU testate dalla community con FPS e changelog | [community/README.md](./community/README.md) |

---

## Anteprima: Profilo di riferimento (`RTX 3060 12 GB + Ryzen 9 3900X`)

> Infografiche generate con IA dai parametri reali e dai dati misurati su **Vodka `v0.7.7`** (`1080p 165 Hz`):

![Configurazione Vodka v0.7.7](./community/assets/rtx-3060-12gb-ryzen-3900x/it/vodka-settings-card.png)
![Prestazioni FPS e Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/it/fps-changelog-card.png)

👉 **[Vedi profilo completo, config e mod testate di questo PC](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Community: invia il tuo PC e Changelog

Hai testato questa guida? Aiuta a creare configurazioni verificate per **ogni tipo di PC e scheda video**:

- **[Invia report `.md` generato dalla tua IA (1 incolla)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(il più veloce)*
- **[Compila il modulo campo per campo](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(senza IA)*
- **[Vedi Matrice PC Verificati](./community/README.md)** · **[Contribuisci tramite Pull Request](./CONTRIBUTING.md)**
