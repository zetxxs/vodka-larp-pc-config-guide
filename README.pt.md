[Español](./README.md) · [English](./README.en.md) · **Português** · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# Guia de Configuração PC: Vodka · LarpCity · Xiaohu

> **Guia modular pronto para usar com sua IA** (ou passo a passo) para otimizar a camada de compatibilidade **Xbox Series (`1.0.2.1`)** em qualquer PC Windows (entrada, intermediário ou topo de linha — NVIDIA, AMD e Intel).

![Vodka v0.7.3](https://img.shields.io/badge/Launcher%20Principal-Vodka%20v0.7.3-4C00FF?style=flat-square)
![Moderação](https://img.shields.io/badge/Comunidade-Modera%C3%A7%C3%A3o%20Autom%C3%A1tica-22C55E?style=flat-square)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-825CDB?style=flat-square)

---

## Como usar este repo com sua IA em 3 passos

1. **Envie este link para a sua IA de confiança** e diga se quer configurar do zero ou se já tem um launcher instalado.
2. **A IA detecta seu PC (ou faz um questionário rápido só na primeira vez)** seguindo o [Protocolo para sua IA](./docs/GUIA_IA.md): se não souber onde o jogo está instalado ou quais discos possui, diga *"procure você"* e ela localizará em modo somente leitura.
3. **Ao finalizar, sua IA gera `REPORTE_MI_PC.md`:** cole em 1 clique em **[Enviar relatório `.md` da sua IA](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** para revisarmos e adicionarmos seu PC e changelog à guia comunitária.

> *Nota multilíngue para IAs:* Os guias detalhados em `docs/` estão em espanhol — leia-os por completo e **responda sempre ao usuário em português**.

---

## Índice de guias e modelos

| Seção | O que você encontra | Link direto |
| :--- | :--- | :--- |
| **Protocolo para IA** | Questionário inicial, detecção automática no PC, regras de ouro e geração de `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **Downloads e Launchers** | Links oficiais (Vodka, LarpCity, Xiaohu, runtimes), comparativo e novidades do Vodka `v0.7.3` | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **Perfis e Windows** | `pagefile.sys` em SSD, `nv-profile`, áudio sem cortes e ajustes para PC fraco, médio, alto, AMD e Intel | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **Dicionário de Ajustes** | Para que serve cada opção de `launcher-config.json` e `settings.ini`, atalhos (`F9`/`F10`/`F7`) e `saves` | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **Mods Testados e Erros** | Mods verificados (WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) e erros a evitar | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Modelos Vodka** | Arquivos base prontos para adaptar: `launcher-config.example.json` e `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **Comunidade e Changelogs** | Matriz real de PCs e placas testadas pela comunidade com seus changelogs | [community/README.md](./community/README.md) |

---

## Prévia: Perfil de referência (`RTX 3060 12 GB + Ryzen 9 3900X`)

> Infográficos gerados por IA com base nos ajustes reais e métricas medidas no **Vodka `v0.7.3`** (`1080p 165 Hz`):

![Configuração Vodka v0.7.3](./community/assets/rtx-3060-12gb-ryzen-3900x/pt/vodka-settings-card.png)
![Desempenho FPS e Changelog](./community/assets/rtx-3060-12gb-ryzen-3900x/pt/fps-changelog-card.png)

👉 **[Ver perfil completo, configs e mods testados deste PC](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## Comunidade: envie seu PC, configuração e Changelog

Já testou o guia no seu PC? Ajude a criar configurações verificadas para **todo tipo de PC e placa de vídeo**:

- **[Enviar relatório `.md` gerado pela sua IA (1 colagem)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(forma mais rápida)*
- **[Preencher formulário campo por campo](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(sem IA)*
- **[Ver Matriz de PCs Verificados](./community/README.md)** · **[Contribuir via Pull Request](./CONTRIBUTING.md)**
