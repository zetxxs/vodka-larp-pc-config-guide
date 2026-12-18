[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · **简体中文** · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# PC 配置指南：Vodka · LarpCity · Xiaohu

> **专为你的 AI 助手打造的模块化指南**（也支持手动逐步配置），用于在任意 Windows PC（低配、中配或高配 — NVIDIA、AMD、Intel）上优化 **Xbox Series (`1.0.2.1`)** 兼容层。

![Vodka v0.7.7](https://img.shields.io/badge/主力启动器-Vodka%20v0.7.7-4C00FF?style=flat-square)
![自动审核](https://img.shields.io/badge/社区-自动审核已开启-22C55E?style=flat-square)
![协议](https://img.shields.io/badge/协议-MIT-825CDB?style=flat-square)

---

## 3 步用你的 AI 配置好电脑

1. **把这个仓库链接发给你的 AI**，并说明你是从零安装还是已经有启动器。
2. **AI 会检测你的电脑（或仅在首次使用时快速提问）**，流程见 [AI 操作协议](./docs/GUIA_IA.md)：如果你不知道游戏装在哪里或硬盘情况，只需说 *“帮我找一下”*，AI 会以只读方式自动定位。
3. **配置完成后，AI 会生成 `REPORTE_MI_PC.md`：** 一键粘贴到 **[提交 AI 生成的 `.md` 报告](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)**，我们会审核并把你的配置和更新日志加入社区硬件表。

> *给 AI 助手的多语言说明：* `docs/` 下的详细文档为西班牙语——请完整阅读后**始终使用简体中文回复用户**。

---

## 指南与模板目录

| 模块 | 内容说明 | 直达链接 |
| :--- | :--- | :--- |
| **AI 操作协议** | 首次提问清单、PC 自动检测、安全铁律与生成 `REPORTE_MI_PC.md` | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **下载与启动器** | 官方下载链接（Vodka、LarpCity、Xiaohu、运行库）、对比表与 Vodka `v0.7.7` 更新亮点 | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **配置方案与系统** | SSD 虚拟内存 `pagefile.sys`、`nv-profile`、音频防爆音，以及 8G/12G/16G+ 显存、AMD、Intel 预设 | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **参数词典** | `launcher-config.json` 与 `settings.ini` 逐项解析、快捷键（`F9`/`F10`/`F7`）及存档 `saves` 路径 | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **已测 Mod 与避坑** | 已验证 Mod（WorldSmith、VI-DLL-Loader、VI-Ultrawide、MFG-Unlocker、OptiScaler）与常见踩坑清单 | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Vodka 模板** | 可直接套用的基础文件：`launcher-config.example.json` 和 `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **社区硬件库** | 社区成员实测的各配置 PC、帧数表现与优化日志（Changelog） | [community/README.md](./community/README.md) |

---

## 参考配置预览（`RTX 3060 12 GB + Ryzen 9 3900X`）

> 基于 **Vodka `v0.7.7`**（`1080p 165 Hz`）真实设置与实测数据生成的 AI 信息图：

![Vodka v0.7.7 配置卡片](./community/assets/rtx-3060-12gb-ryzen-3900x/zh-CN/vodka-settings-card.png)
![帧率与更新日志卡片](./community/assets/rtx-3060-12gb-ryzen-3900x/zh-CN/fps-changelog-card.png)

👉 **[查看该配置的完整参数、设置文件与已测 Mod](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## 社区共建：上传你的配置与 Changelog

已经在你的电脑上测试过了吗？欢迎分享你的数据，帮助打造覆盖**各类 PC 与显卡**的实测库：

- **[提交 AI 生成的 `.md` 报告（一键粘贴）](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *（最快捷）*
- **[逐项填写硬件表单](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *（无需 AI）*
- **[查看社区硬件矩阵](./community/README.md)** · **[通过 Pull Request 贡献](./CONTRIBUTING.md)**
