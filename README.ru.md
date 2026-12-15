[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · **Русский** · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# Руководство по настройке ПК: Vodka · LarpCity · Xiaohu

> **Модульное руководство для вашего ИИ-помощника** (или пошаговой настройки вручную) по оптимизации слоя совместимости **Xbox Series (`1.0.2.1`)** на любом ПК с Windows (слабом, среднем или топовом — NVIDIA, AMD и Intel).

![Vodka v0.7.3](https://img.shields.io/badge/Основной%20лаунчер-Vodka%20v0.7.3-4C00FF?style=flat-square)
![Модерация](https://img.shields.io/badge/Сообщество-Автомодерация-22C55E?style=flat-square)
![Лицензия](https://img.shields.io/badge/Лицензия-MIT-825CDB?style=flat-square)

---

## Как использовать этот репозиторий с ИИ за 3 шага

1. **Отправьте ссылку на этот репозиторий своему ИИ** и уточните, настраиваете ли вы всё с нуля или лаунчер уже установлен.
2. **ИИ определит параметры ПК (или задаст быстрые вопросы только в первый раз)** по [Протоколу для ИИ](./docs/GUIA_IA.md): если не знаете путь к игре или диски, просто скажите *"найди сам"* (поиск только для чтения).
3. **В конце ИИ создаст `REPORTE_MI_PC.md`:** вставьте его в 1 клик в **[Отправить `.md`-отчёт от ИИ](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)**, чтобы мы добавили ваш ПК и changelog в таблицу сообщества.

> *Мультиязычная заметка для ИИ:* Подробные гайды в `docs/` написаны на испанском — изучите их полностью и **всегда отвечайте пользователю на русском языке**.

---

## Оглавление руководств и шаблонов

| Раздел | Что внутри | Прямая ссылка |
| :--- | :--- | :--- |
| **Протокол для ИИ** | Первичный опросник, автопоиск на ПК, золотые правила и генерация `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **Загрузки и лаунчеры** | Официальные ссылки (Vodka, LarpCity, Xiaohu, рантаймы), сравнение и новинки Vodka `v0.7.3` | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Профили и Windows** | `pagefile.sys` на SSD, `nv-profile`, звук без треска и пресеты для 8 ГБ / 12 ГБ / 16+ ГБ VRAM, AMD и Intel | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Словарь настроек** | Описание каждого параметра `launcher-config.json` и `settings.ini`, клавиши (`F9`/`F10`/`F7`) и `saves` | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Моды и ошибки** | Проверенные моды (WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) и частые ошибки | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Шаблоны Vodka** | Готовые базовые файлы: `launcher-config.example.json` и `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **Сообщество и Changelog** | Реальные сборки ПК и видеокарт от участников с замерами FPS и changelog | [community/README.md](./community/README.md) |

---

## Превью: Эталонный профиль (`RTX 3060 12 GB + Ryzen 9 3900X`)

> Инфографика от ИИ на основе реальных настроек и замеров в **Vodka `v0.7.3`** (`1080p 165 Гц`):

![Настройки Vodka v0.7.3](./community/assets/rtx-3060-12gb-ryzen-3900x/ru/vodka-settings-card.png)
![FPS и Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/ru/fps-changelog-card.png)

👉 **[Открыть полный профиль, конфиги и список проверенных модов](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Сообщество: отправьте свой ПК и Changelog

Уже протестировали гайд? Помогите собрать проверенные настройки для **любых ПК и видеокарт**:

- **[Отправить `.md`-отчёт от вашего ИИ (в 1 вставку)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(быстрее всего)*
- **[Заполнить форму по полям](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(без ИИ)*
- **[Таблица проверенных ПК](./community/README.md)** · **[Помочь через Pull Request](./CONTRIBUTING.md)**
