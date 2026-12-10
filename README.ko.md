# hermes-lang-ko

> **Beemo95 포크 — Hermes v1.0.0 기본 카탈로그 번역 마무리(미릴리스, 실행 검증 전).** 기본 키 6,102개 중 5,995개(98.2%)를 번역했습니다. 기존 번역 이관 3,763개와 신규 번역 2,232개를 포함합니다. 미포함 107개는 원문 유지 73개, 배열·객체 반환 7개, 조건 분기 보존 27개입니다. [폴백 목록](TRANSLATION_FALLBACKS.md)을 참고하세요. 클래식과 리디자인 모두 동일한 언어팩을 사용하며 서로 다른 UI 명칭을 별도로 지정할 수 없습니다. 정적 검증 및 치환 모의 테스트를 수행했으나 공식 검증기·실제 앱 실행·설치는 아직 검증하지 않았습니다. 이 브랜치는 아래 방법 C로 시험할 수 있으며 Hermes v1.0.0 이상을 대상으로 합니다.

**Hermes Desktop 한국어 언어팩.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

English: [README.md](./README.md)

Hermes 에는 이미 CLI·메시징 게이트웨이(`locales/ko.yaml`)와 TUI(`ko.tui.yaml`) 한국어가 들어 있습니다. 한국어가 없는 곳은 Desktop 앱 하나입니다. 이 팩은 그 빈자리만 `locales/ko.desktop.yaml` 로 채우고, 나머지는 Hermes 에 내장된 한국어에 맡깁니다.

텍스트만 담은 언어팩입니다. YAML 파일 두 개와 `plugin.yaml`, 그리고 아무 일도 하지 않는 `register()` 만 든 `__init__.py` 로 이뤄져 있습니다(아래 참고). Hermes 백엔드가 `i18n.catalog` 로 Desktop 에 문구를 넘겨 주고, Desktop 은 이를 내장 영어 문구 위에 덮어씁니다. 팩에 없는 문구는 영어로 남습니다.

## 요구 사항

- 이 브랜치의 `plugin.yaml` 기준으로 백엔드와 Desktop 앱 모두 Hermes Agent 1.0.0 이상을 대상으로 합니다. v1.0.0 기본 키에 맞춘 언어팩입니다.

## 설치

이 포크의 작업 브랜치는 아직 릴리스하지 않았습니다. **방법 C로 `hermes-v1.0.0` 브랜치를 시험**하세요. 방법 A/B의 카탈로그·저장소 주소는 기존 업스트림 설치 예시이며, 이 브랜치를 설치한다는 뜻이 아닙니다.

### 방법 A — Hermes Desktop

Capabilities → Plugins → **Git에서 설치**(Install from Git)에 `https://github.com/dandacompany/hermes-lang-ko` 를 넣고 **Review repository** → **Install** 을 누릅니다. 그다음 언어를 한국어로 바꾸고(방법 B 의 마지막 줄 또는 Desktop 언어 선택) Desktop 을 다시 시작합니다.

### 방법 B — `hermes plugins install`

```bash
hermes plugins install hermes-lang-ko                # 플러그인 카탈로그에서 설치
hermes plugins install dandacompany/hermes-lang-ko   # 이 저장소에서 바로
hermes config set display.language ko
```

Desktop(그리고 실행 중인 게이트웨이·TUI)을 다시 시작하면 Desktop 언어 선택에 **한국어** 가 보입니다.

플러그인은 프로필마다 따로 설치됩니다. Desktop 백엔드가 쓰는 프로필에 설치하거나 `-p <프로필>` 을 붙이세요.

### 방법 C — 플러그인 없이 개인 덮어쓰기

이 브랜치에서 `locales/ko.desktop.yaml`을 내려받아 대상 프로필의 `<HERMES_HOME>/locales/ko.desktop.yaml`로 복사하고, `display.language`를 `ko`로 설정한 뒤 Desktop 및 게이트웨이를 재시작합니다. 기존 파일은 먼저 백업하세요. 플러그인 팩이 함께 있으면 플러그인 쪽이 우선합니다.

```bash
git clone --branch hermes-v1.0.0 --single-branch https://github.com/Beemo95/hermes-lang-ko.git
```

위 명령은 브랜치를 받는 예시이며, 대상 프로필의 실제 `HERMES_HOME`을 확인한 뒤 카탈로그를 복사하세요.

### 확인

```bash
hermes plugins list                  # hermes-lang-ko, enabled
hermes config get display.language   # ko
```

## 번역 범위

| 화면 | 출처 | 상태 |
| --- | --- | --- |
| CLI·게이트웨이 응답·승인 프롬프트 | 내장 `locales/ko.yaml` | hermes-agent 에서 관리 |
| TUI | 내장 `locales/ko.tui.yaml` | hermes-agent 에서 관리 |
| Desktop | 이 팩 `locales/ko.desktop.yaml` | v1.0.0 기준 6,102개 중 5,995개(98.2%) |

기존 업스트림 0.2.4의 번역을 v1.0.0으로 이관한 뒤 바뀌거나 새로 추가된 문구를 번역하고 검수했습니다. 남은 107개는 [폴백 목록](TRANSLATION_FALLBACKS.md)에 사유별로 정리했습니다. 영어 값이 함수인 경우 위치 자리표시자 문자열로 치환되며, 조건에 따라 문장이나 반환 타입이 달라지는 경우는 일부 영어를 유지합니다. 번역한 함수도 원문의 숫자 서식, 대소문자 변환, 0건 생략 및 선택적 구두점이 달라질 수 있습니다.

번역률은 기본 카탈로그의 키 기준으로, 화면에 보이는 모든 문구의 비율이 아닙니다. 리디자인은 동일한 언어팩을 덮어쓰므로 클래식 용어를 공통으로 유지합니다. 별도 플러그인 화면, 기본 키 목록에 없는 리디자인 전용 문구 및 하드코딩된 문구는 범위 밖입니다.

`locales/ko.yaml` 은 일부러 비워 두었습니다. 내장 카탈로그가 이미 채우고 있고, 검증기가 파일의 존재만 요구합니다.

## 이 플러그인이 하는 일과 하지 않는 일

- 실행되는 코드가 없습니다. `__init__.py` 에는 바로 반환하는 `register()` 하나만 있습니다. Desktop 의 「Git에서 설치」 검사가 `plugin.yaml` 옆에 이 파일을 요구해서 둔 것이고, 번역 문구(`locales/`)는 `register()` 가 불리기 전에 백엔드가 매니페스트를 보고 등록합니다. JavaScript·네트워크 접속·셸 명령·백그라운드 프로세스·자격 증명 저장도 없습니다.
- 팩을 등록해도 `display.language` 는 바뀌지 않습니다. `hermes config set display.language ko` 로 직접 켭니다.
- 설치 스캐너가 `sudo` 비밀번호를 언급하거나 공식 한 줄 설치 명령을 보여 주는 화면 문구 몇 개를 `caution` 으로 표시합니다. 실행되는 내용이 아니라 영어 원문과 같은 뜻의 화면 문구입니다.

## 새 Hermes 버전에 맞추기

`locales/ko.desktop.yaml` 이 원본이고 직접 고칩니다. Desktop 키가 바뀌면 대상 버전의 키 목록에 맞춥니다.

```bash
node tools/sync-keys.mjs --keys <hermes-agent>/locales/_keys.desktop.json --missing missing.txt   # 보고만
node tools/sync-keys.mjs --keys <hermes-agent>/locales/_keys.desktop.json --fix                   # 사라진 키 제거
hermes plugins validate .
```

`missing.txt`에는 위에서 설명한 의도적인 폴백을 포함해 팩에 없는 모든 키가 나옵니다. 영어 원문을 확인하고 표현 가능한 항목을 직접 번역합니다. `--fix`는 구버전용 키도 삭제하므로, 구버전 호환을 유지하려면 생략하세요. 이전 점검 시점과 영어 값도 비교해야 합니다. 키가 같아도 문구의 의미는 바뀔 수 있습니다.

## 번역과 출처

한국어 문구는 단테랩스가 영어 Desktop 카탈로그만 보고 AI 도움을 받아 독립적으로 번역했습니다. 어색한 번역은 이슈나 PR 로 알려 주세요.

0.1.1 까지의 릴리스는 [@dalgme](https://github.com/dalgme) 와 기여자들이 [NousResearch/hermes-agent#40716](https://github.com/NousResearch/hermes-agent/pull/40716) 에서 제안한 Desktop 한국어로 만들었고, 그 출처 표기를 유지합니다. 0.2.0 부터는 그 문구를 하나도 쓰지 않습니다. 이 팩은 #40716 을 대신하지 않습니다. Desktop 에 한국어가 내장되면 빠진 문구만 남기거나 팩을 정리합니다. [NOTICE](./NOTICE) 참조.

### 한국어 용어 기준 (v1.0.0)

신규 번역 전에 기존 `locales/ko.desktop.yaml`의 동일 원문과 복합 용어를 대조한다. 같은 기능과 의미에는 동일한 표현을 사용하고, 실제 명령어·변수·프로필 ID 및 브랜드명은 원문 그대로 유지한다.

| English | 한국어 |
| --- | --- |
| Default / default value | 기본 / 기본값 |
| Default profile / default model | 기본 프로필 / 기본 모델 |
| Profile | 프로필 |
| Profile rail | 프로필 표시줄 |
| Verified / Unverified (catalog) | 검증됨 / 검증되지 않음 |
| Revoke (access permission) | 권한 철회 |
| Chat / voice chat | 채팅 / 음성 채팅 |
| Conversation / session (chat UI) | 대화 / 대화 |
| Session (technical runtime or authentication) | 세션 |
| Authentication session / browser session | 인증 세션 / 브라우저 세션 |
| Connector | 커넥터 |
| Provider | 제공업체 |
| Tool / toolset | 도구 / 도구 모음 |
| Agent / subagent | 에이전트 / 하위 에이전트 |
| Main agent / main model | 메인 에이전트 / 메인 모델 |
| Fast / Ultrafast (model speed) | 빠르게 / 초고속 |
| Skill / plugin | 스킬 / 플러그인 |
| Context / memory | 컨텍스트 / 메모리 |
| Gateway / backend / endpoint | 게이트웨이 / 백엔드 / 엔드포인트 |
| Scheduled job / cron job | 예약 작업 |
| Missed runs (scheduled jobs) | 놓친 작업 |
| Appearance | 화면 |
| Most used (sort option) | 많이 사용한 순 |
| Custom / preview | 사용자 지정 / 미리보기 |
| Restart / startup setting | 재시작 / 자동 실행 |
| Free tier | 무료 요금제 |
| Reset to defaults | 기본값으로 초기화 |
| AI, API, MCP, OAuth, SSH, CLI, GPU, 2FA | 원문 유지 |

예외: 상태를 표시하는 Off는 '꺼짐', 동작·선택 항목은 '끄기'로 쓸 수 있다. 대화 세션과 인증 세션은 구분한다. `"default"`가 실제 프로필 ID일 때는 번역하지 않으며 `cron` 표현식, 명령어, 파일 경로 및 모델 이름도 보존한다. 동일 영문이라는 이유만으로 서로 다른 의미의 문구를 일괄 치환하지 않는다.

## 라이선스

[MIT](./LICENSE)

---
Built by [Dante Labs](https://dante-labs.com) · [YouTube @dante-labs](https://youtube.com/@dante-labs) · [dante@dante-labs.com](mailto:dante@dante-labs.com) · [Discord](https://discord.com/invite/rXyy5e9ujs) · [Buy Me a Coffee](https://buymeacoffee.com/dante.labs)
