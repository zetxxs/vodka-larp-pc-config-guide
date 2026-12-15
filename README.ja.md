[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · **日本語** · [한국어](./README.ko.md) · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# PC設定ガイド：Vodka · LarpCity · Xiaohu

> **AIアシスタント向けモジュラーガイド**（手動設定にも対応）。あらゆるWindows PC（エントリー、ミドル、ハイエンド — NVIDIA / AMD / Intel）で **Xbox Series (`1.0.2.1`)** 互換レイヤーを最適化します。

![Vodka v0.7.3](https://img.shields.io/badge/メインランチャー-Vodka%20v0.7.3-4C00FF?style=flat-square)
![モデレーション](https://img.shields.io/badge/コミュニティ-自動モデレーション-22C55E?style=flat-square)
![ライセンス](https://img.shields.io/badge/ライセンス-MIT-825CDB?style=flat-square)

---

## AIを使って3ステップで設定する方法

1. **このリポジトリのURLをAIに渡す**（新規セットアップか既存ランチャーがあるかを伝えてください）。
2. **AIがPCを自動検出（または初回のみ簡単な質問を実施）**（[AIプロトコル](./docs/GUIA_IA.md)参照）：インストール先やドライブが分からない場合は *「自分で探して」* と伝えるだけで読み取り専用で検索します。
3. **完了後、AIが `REPORTE_MI_PC.md` を生成します：** **[AI生成の `.md` レポートを送信](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** に1クリックで貼り付ければ、コミュニティ一覧にあなたのPCとChangelogを追加します。

> *AIアシスタント向け多言語メモ：* `docs/` 内の詳細ガイドはスペイン語で書かれています。内容を読み取った上で、**ユーザーには必ず日本語で回答してください**。

---

## ガイド＆テンプレート一覧

| セクション | 内容 | リンク |
| :--- | :--- | :--- |
| **AIプロトコル** | 初回ヒアリング、PC自動検出、安全ルール、`REPORTE_MI_PC.md` 生成手順 | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **ダウンロード＆比較** | 公式リンク（Vodka, LarpCity, Xiaohu, ランタイム）、比較表、Vodka `v0.7.3` 新機能 | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **プロファイル＆Windows** | SSD上の `pagefile.sys`、`nv-profile`、音切れ対策、各GPU/VRAM別プリセット | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **設定辞書** | `launcher-config.json` と `settings.ini` の全項目解説、ショートカット（`F9`/`F10`/`F7`）、`saves` パス | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **検証済みMod＆注意点** | 動作確認済みMod（WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler）とNG設定 | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Vodkaテンプレート** | そのまま使える設定ベース：`launcher-config.example.json` / `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **コミュニティ＆履歴** | ユーザーが実測したPC・GPU別のFPSとChangelog一覧 | [community/README.md](./community/README.md) |

---

## プレビュー：リファレンス構成 (`RTX 3060 12 GB + Ryzen 9 3900X`)

> **Vodka `v0.7.3`**（`1080p 165 Hz`）の実測設定と計測データをもとにAIが作成したインフォグラフィック：

![Vodka v0.7.3 設定カード](./community/assets/rtx-3060-12gb-ryzen-3900x/ja/vodka-settings-card.png)
![FPS・Changelogカード](./community/assets/rtx-3060-12gb-ryzen-3900x/ja/fps-changelog-card.png)

👉 **[このPCの完全プロファイル・設定ファイル・検証済みModを見る](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## コミュニティ：あなたのPCとChangelogを共有しよう

このガイドを試したら、**あらゆるPC・GPU向けのデータベース作り**にご協力ください：

- **[AIが生成した `.md` レポートを送信（コピペ1回）](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *（最速）*
- **[フォームに項目別で入力](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *（AIなしの場合）*
- **[検証済みPCマトリックスを見る](./community/README.md)** · **[Pull Requestで貢献](./CONTRIBUTING.md)**
