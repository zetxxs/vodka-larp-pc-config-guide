[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · **Polski**

# Przewodnik konfiguracji PC: Vodka · LarpCity · Xiaohu

> **Modularny przewodnik gotowy do użycia z Twoją AI** (lub krok po kroku ręcznie) do optymalizacji warstwy zgodności **Xbox Series (`1.0.2.1`)** na dowolnym PC z Windows (słabszym, średnim lub high-end — NVIDIA, AMD i Intel).

![Vodka v0.7.3](https://img.shields.io/badge/Główny%20Launcher-Vodka%20v0.7.3-4C00FF?style=flat-square)
![Moderacja](https://img.shields.io/badge/Społeczność-Auto--Moderacja-22C55E?style=flat-square)
![Licencja](https://img.shields.io/badge/Licencja-MIT-825CDB?style=flat-square)

---

## Jak używać tego repo z AI w 3 krokach

1. **Prześlij ten link swojej zaufanej AI** i powiedz, czy zaczynasz od zera, czy masz już zainstalowany launcher.
2. **AI wykryje Twój PC (lub zada szybkie pytania tylko za pierwszym razem)** zgodnie z [Protokołem AI](./docs/GUIA_IA.md): jeśli nie znasz ścieżki gry ani dysków, powiedz po prostu *"znajdź to za mnie"* (skan tylko do odczytu).
3. **Na koniec AI wygeneruje `REPORTE_MI_PC.md`:** wklej go jednym kliknięciem w **[Wyślij raport `.md` od AI](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)**, abyśmy dodali Twój PC i changelog do bazy społeczności.

> *Uwaga wielojęzyczna dla AI:* Szczegółowe poradniki w `docs/` są napisane po hiszpańsku — przeczytaj je w całości i **zawsze odpowiadaj użytkownikowi po polsku**.

---

## Spis poradników i szablonów

| Sekcja | Co znajdziesz w środku | Link bezpośredni |
| :--- | :--- | :--- |
| **Protokół AI** | Pierwszy wywiad, automatyczne wykrywanie PC, złote zasady i generowanie `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **Pobieranie i Launchery** | Oficjalne linki (Vodka, LarpCity, Xiaohu, runtime'y), porównanie i nowości w Vodka `v0.7.3` | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Profile i Windows** | `pagefile.sys` na SSD, `nv-profile`, dźwięk bez trzasków oraz presety dla Low/Mid/High, AMD i Intel | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Słownik ustawień** | Opis każdej opcji w `launcher-config.json` i `settings.ini`, skróty (`F9`/`F10`/`F7`) i ścieżki `saves` | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Przetestowane mody i błędy** | Zweryfikowane mody (WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) i znane pułapki | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Szablony Vodka** | Pliki bazowe gotowe do adaptacji: `launcher-config.example.json` i `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **Społeczność i Changelogi** | Prawdziwe zestawy PC i GPU przetestowane przez społeczność wraz z FPS i changelogami | [community/README.md](./community/README.md) |

---

## Podgląd: Profil referencyjny (`RTX 3060 12 GB + Ryzen 9 3900X`)

> Infografiki wygenerowane przez AI na podstawie rzeczywistych ustawień i pomiarów w **Vodka `v0.7.3`** (`1080p 165 Hz`):

![Konfiguracja Vodka v0.7.3](./community/assets/rtx-3060-12gb-ryzen-3900x/pl/vodka-settings-card.png)
![Wydajność FPS i Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/pl/fps-changelog-card.png)

👉 **[Zobacz pełny profil, pliki konfiguracyjne i przetestowane mody tego PC](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Społeczność: wyślij swój PC i Changelog

Przetestowałeś już ten poradnik? Pomóż stworzyć zweryfikowaną bazę dla **każdego rodzaju PC i kart graficznych**:

- **[Wyślij raport `.md` wygenerowany przez AI (1 wklejenie)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(najszybciej)*
- **[Wypełnij formularz pole po polu](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(bez AI)*
- **[Zobacz macierz zweryfikowanych PC](./community/README.md)** · **[Wesprzyj przez Pull Request](./CONTRIBUTING.md)**
