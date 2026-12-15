[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · **Türkçe** · [Polski](./README.pl.md)

# PC Yapılandırma Rehberi: Vodka · LarpCity · Xiaohu

> **Yapay zeka asistanınızla kullanmaya hazır modüler rehber** (veya adım adım manuel kurulum). Herhangi bir Windows PC'de (düşük, orta veya üst düzey — NVIDIA, AMD ve Intel) **Xbox Series (`1.0.2.1`)** uyumluluk katmanını optimize eder.

![Vodka v0.7.3](https://img.shields.io/badge/Ana%20Başlatıcı-Vodka%20v0.7.3-4C00FF?style=flat-square)
![Moderasyon](https://img.shields.io/badge/Topluluk-Otomatik%20Moderasyon-22C55E?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-MIT-825CDB?style=flat-square)

---

## Bu repoyu yapay zekanızla 3 adımda nasıl kullanırsınız?

1. **Bu repo bağlantısını güvendiğiniz yapay zekaya gönderin** ve sıfırdan mı kurduğunuzu yoksa halihazırda bir başlatıcınız olup olmadığını söyleyin.
2. **Yapay zeka PC'nizi algılar (veya yalnızca ilk seferde hızlı bir anket sorar)** ([AI Protokolü](./docs/GUIA_IA.md)): oyun yolunu veya diskleri bilmiyorsanız *"benim için bul"* demeniz yeterli; salt okunur modda tarar.
3. **Bitince yapay zeka `REPORTE_MI_PC.md` oluşturur:** tek tıkla **[Yapay zekanın `.md` raporunu gönder](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** sayfasına yapıştırın, inceleyip topluluk tablosuna ekleyelim.

> *Yapay zeka asistanları için çok dilli not:* `docs/` altındaki ayrıntılı rehberler İspanyolca yazılmıştır — hepsini okuyun ve **kullanıcıya her zaman Türkçe yanıt verin**.

---

## Rehber ve Şablon Dizini

| Bölüm | İçerik | Doğrudan Bağlantı |
| :--- | :--- | :--- |
| **AI Protokolü** | İlk kurulum anketi, otomatik PC algılama, altın kurallar ve `REPORTE_MI_PC.md` oluşturma | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **İndirmeler ve Başlatıcılar** | Resmi bağlantılar (Vodka, LarpCity, Xiaohu, runtime'lar), karşılaştırma ve Vodka `v0.7.3` yenilikleri | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Profiller ve Windows** | SSD üzerinde `pagefile.sys`, `nv-profile`, kesintisiz ses ve giriş/orta/üst seviye, AMD & Intel profilleri | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Ayarlar Sözlüğü** | `launcher-config.json` ve `settings.ini` içindeki tüm ayarlar, kısayollar (`F9`/`F10`/`F7`) ve `saves` yolları | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Test Edilen Modlar ve Hatalar** | Doğrulanmış modlar (WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) ve kaçınılması gereken hatalar | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Vodka Şablonları** | Uyarlamaya hazır temel dosyalar: `launcher-config.example.json` ve `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **Topluluk ve Changelog'lar** | Topluluk tarafından test edilmiş gerçek PC'ler, GPU'lar ve FPS/changelog kayıtları | [community/README.md](./community/README.md) |

---

## Önizleme: Referans Profil (`RTX 3060 12 GB + Ryzen 9 3900X`)

> **Vodka `v0.7.3`** (`1080p 165 Hz`) üzerindeki gerçek ayarlar ve ölçülen değerlerle yapay zeka tarafından oluşturulmuş infografikler:

![Vodka v0.7.3 Ayarları](./community/assets/rtx-3060-12gb-ryzen-3900x/tr/vodka-settings-card.png)
![FPS ve Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/tr/fps-changelog-card.png)

👉 **[Bu PC'nin tam profilini, config dosyalarını ve test edilen modlarını görüntüle](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Topluluk: PC'nizi ve Changelog'unuzu gönderin

Bu rehberi PC'nizde denediniz mi? **Her tür PC ve ekran kartı** için doğrulanmış ayarlar oluşturmamıza yardım edin:

- **[Yapay zekanın oluşturduğu `.md` raporunu gönder (tek yapıştırma)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(en hızlı yol)*
- **[Formu alan alan doldur](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(yapay zeka olmadan)*
- **[Doğrulanmış PC Matrisini Gör](./community/README.md)** · **[Pull Request ile Katkıda Bulun](./CONTRIBUTING.md)**
