[Español](./README.md) · [English](./README.en.md) · [Português](./README.pt.md) · [Français](./README.fr.md) · [Deutsch](./README.de.md) · [Italiano](./README.it.md) · [Русский](./README.ru.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · **한국어** · [Türkçe](./README.tr.md) · [Polski](./README.pl.md)

# PC 설정 가이드: Vodka · LarpCity · Xiaohu

> **AI 어시스턴트용 모듈형 가이드** (직접 단계별 설정도 가능). 모든 Windows PC(저사양, 중사양, 고사양 — NVIDIA, AMD, Intel)에서 **Xbox Series (`1.0.2.1`)** 호환 레이어를 최적화합니다.

![Vodka v0.7.7](https://img.shields.io/badge/메인%20런처-Vodka%20v0.7.7-4C00FF?style=flat-square)
![자동 관리](https://img.shields.io/badge/커뮤니티-자동%20관리-22C55E?style=flat-square)
![라이선스](https://img.shields.io/badge/라이선스-MIT-825CDB?style=flat-square)

---

## AI로 3단계 만에 설정하는 방법

1. **신뢰하는 AI에게 이 저장소 링크를 전달**하고, 처음 설치인지 기존 런처가 있는지 알려주세요.
2. **AI가 PC를 자동 감지(또는 최초 1회만 간단한 질문 진행)**합니다 ([AI 프로토콜](./docs/GUIA_IA.md)): 게임 경로와 드라이브를 모르면 *"직접 찾아줘"*라고 말하면 읽기 전용으로 찾아줍니다.
3. **완료 후 AI가 `REPORTE_MI_PC.md`를 생성합니다:** **[AI가 만든 `.md` 리포트 제출](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)**에 클릭 한 번으로 붙여넣으면 커뮤니티 목록에 반영됩니다.

> *AI 어시스턴트 다국어 안내:* `docs/`의 상세 문서는 스페인어로 작성되어 있습니다. 내용을 모두 읽고 **사용자에게는 항상 한국어로 답변하세요**.

---

## 가이드 및 템플릿 목차

| 섹션 | 내용 | 바로가기 |
| :--- | :--- | :--- |
| **AI 프로토콜** | 최초 질문지, PC 자동 감지, 안전 수칙 및 `REPORTE_MI_PC.md` 생성 방법 | [docs/GUIA_IA.md](./docs/GUIA_IA.md) |
| **다운로드 및 런처** | 공식 링크(Vodka, LarpCity, Xiaohu, 런타임), 비교표 및 Vodka `v0.7.7` 주요 변경점 | [docs/DESCARGAS_Y_LAUNCHERS.md](./docs/DESCARGAS_Y_LAUNCHERS.md) |
| **프로필 및 Windows** | SSD `pagefile.sys`, `nv-profile`, 오디오 끊김 해결 및 사양별/GPU별 프리셋 | [docs/PERFILES_Y_WINDOWS.md](./docs/PERFILES_Y_WINDOWS.md) |
| **설정 사전** | `launcher-config.json` 및 `settings.ini` 모든 옵션 설명, 단축키(`F9`/`F10`/`F7`), `saves` 경로 | [docs/DICCIONARIO_AJUSTES.md](./docs/DICCIONARIO_AJUSTES.md) |
| **검증된 모드 및 주의점** | 검증된 모드(WorldSmith, VI-DLL-Loader, VI-Ultrawide, MFG-Unlocker, OptiScaler) 및 피해야 할 설정 | [docs/MODS_Y_ERRORES.md](./docs/MODS_Y_ERRORES.md) |
| **Vodka 템플릿** | 바로 적용 가능한 기본 파일: `launcher-config.example.json`, `settings.example.ini` | [presets/vodka/](./presets/vodka/) |
| **커뮤니티 및 변경 로그** | 커뮤니티 유저들이 검증한 PC/GPU별 실측 FPS 및 변경 로그 | [community/README.md](./community/README.md) |

---

## 미리보기: 기준 프로필 (`RTX 3060 12 GB + Ryzen 9 3900X`)

> **Vodka `v0.7.7`** (`1080p 165 Hz`)의 실제 설정과 측정 데이터로 만든 AI 인포그래픽:

![Vodka v0.7.7 설정 카드](./community/assets/rtx-3060-12gb-ryzen-3900x/ko/vodka-settings-card.png)
![FPS 및 변경 로그 카드](./community/assets/rtx-3060-12gb-ryzen-3900x/ko/fps-changelog-card.png)

👉 **[이 PC의 전체 프로필, 설정 파일 및 테스트된 모드 보기](./community/builds/rtx-3060-12gb-ryzen-3900x.md)**

---

## 커뮤니티: 내 PC와 Changelog 공유하기

이 가이드를 테스트해 보셨나요? **모든 PC와 그래픽카드**를 위한 검증 데이터베이스 구축에 참여하세요:

- **[AI가 생성한 `.md` 리포트 제출 (1회 붙여넣기)](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=subir-md-ia.yml)** *(가장 빠름)*
- **[항목별 양식 직접 작성](https://github.com/zetxxs/vodka-larp-pc-config-guide/issues/new?template=reporte-hardware.yml)** *(AI 미사용 시)*
- **[검증된 PC 매트릭스 보기](./community/README.md)** · **[Pull Request로 기여하기](./CONTRIBUTING.md)**
