# Hermes v1.0.0 한국어 언어팩 — 의도적 폴백 목록

대상: `locales/_keys.desktop.json` (v1.0.0), 기본 키 6,102개. 번역 5,995개, 미포함 107개. 현재 브랜치는 미릴리스이며 실제 앱 실행 및 공식 플러그인 검증기는 미실행 상태입니다.

## 1. 원문 유지 (71개)

브랜드명, 예시 URL, 기술 식별자, 단위 및 값 전달/조합 전용 함수입니다. 동일한 문자열을 중복 등록하지 않습니다. 리디자인의 `promptNotices.desktopCommands.historyHermes`는 Agent로 달라지지만 클래식에서는 Hermes이므로 공통 언어팩에 등록하지 않습니다.

```text
artifacts.colLocationLink
artifacts.zero
assistant.catalogInstall.requiresHermes
assistant.tool.titleTemplates.prefixedDone
commandCenter.maintenance.bytes
composer.urlPlaceholder
composer.voiceEngineLiveShort
connectorsPage.add.authOauth
connectorsPage.add.pastePlaceholder
connectorsPage.add.typeHttp
connectorsPage.add.typeStdio
connectorsPage.add.url
cron.deliveryLabels.discord
cron.deliveryLabels.slack
cron.deliveryLabels.telegram
desktop.yoloTitle
freeTier.providerName
freeTier.statusLabel
install.remoteUrlPlaceholder
messaging.fieldCopy.MATRIX_HOMESERVER.placeholder
messaging.fieldCopy.MATRIX_USER_ID.placeholder
messaging.fieldCopy.MATTERMOST_URL.placeholder
messaging.fieldCopy.SIGNAL_HTTP_URL.placeholder
modelPicker.pro
onboarding.pro
profiles.fleet.onGateway
profiles.remoteOverride.urlPlaceholder
promptNotices.desktopCommands.historyHermes
prompts.vaultSaveIdentifierPlaceholder
rightSidebar.folderTip
sendDiagnostics.links.discord
settings.appearance.installPlaceholder
settings.billing.state.autoRefill.notAvailablePill
settings.billing.state.paymentMethod.provenance.suffix
settings.config.attachmentSizeUnit
settings.connections.kindCloud
settings.connections.kindSsh
settings.customEndpoints.namePlaceholder
settings.gateway.cloudTitle
settings.gateway.userDevice.status
settings.gateway.webappOauthPaste.placeholder
settings.localModels.downloadSpeed
settings.managedUpdates.receiptVersions
settings.model.tasks.mcp.label
settings.nav.mcp
settings.notifications.testTitle
settings.plugins.installModal.repoPlaceholder
settings.vault.cvcField
settings.vault.identifierShown
settings.vault.originPlaceholder
settings.vault.originPlaceholderCheckout
shell.modelOptions.daybreak
shell.statusbar.connectionCloudTooltip
shell.statusbar.connectionSsh
shell.statusbar.connectionSshTooltip
shell.statusbar.contextUsagePanel.categories.mcp
shell.statusbar.desktopVersion
shell.statusbar.providerModelTitle
shell.statusbar.systemResources.ram
sidebar.filter.pr
skills.plugins.halfDesktop
skills.plugins.kindDesktop
updates.appName
updates.pidLabel
updates.versionDetailsDistributionStore
webhooks.deliverOptions.discord
webhooks.deliverOptions.slack
webhooks.deliverOptions.telegram
webhooks.signatureOptions.github
webhooks.signatureOptions.gitlab
webhooks.signatureOptions.linear
```

## 2. 배열·객체 반환 (7개)

문자열을 덮어쓰면 반환 타입 또는 UI 동작이 달라질 수 있으므로 보존합니다.

```text
composer.followUpPlaceholders
composer.newSessionPlaceholders
composer.portalPlaceholders
intro.custom
settings.backup.keeps
settings.backup.replaces
sidebar.projects.branchOff
```

## 3. 조건 분기 보존 (29개)

원문 함수의 실제 조건이 필요한 문구입니다. 평문 YAML은 위치 자리표시자 치환만 지원하므로 아래 항목은 영어를 유지합니다. 단순 단복수·0건 표시처럼 의미를 보존할 수 있는 일부 함수는 이미 번역했습니다.

### 켜기/끄기, 표시/숨기기 등 반대 동작이 동일 함수의 인자에 따라 달라짐

```text
commandCenter.pets.toggleFailed
desktop.yoloSystem
settings.model.moaReferenceToggle
sidebar.projects.toggle
skills.toggleToolset
ui.sidebar.toggle
webhooks.toggleFailed
```

### 결제 금액, 요금제 및 초기화 시각이 없을 때 다른 문장이 필요함

```text
freePlanLimit.body
freePlanLimit.status
settings.billing.charge.added
settings.billing.errors.rateLimited.message
settings.billing.errors.stripeUnavailable.message
settings.billing.plan.effectScheduled
shell.modelMenu.limitedTip
shell.modelMenu.priceTitle
shell.modelMenu.usageLeft
shell.modelMenu.usageWindow
shell.statusbar.planUsageTitle
```

### 조건에 따른 상태·단위·세부 정보의 생략 또는 배열 길이 계산을 보존해야 함

```text
messaging.waitingSince
preview.noInlineBody
promptNotices.sessionCommands.titleSet
settings.mcp.capabilitySummary
settings.plugins.installModal.skillsReady
skills.hub.installBlockedMessage
skills.hub.resultCount
skills.plugins.catalogProvenance
statusStack.control.gateLastExit
```

### 플러그인 설치 경고: 커밋 정보와 설치 전·후 상태가 다름

```text
settings.plugins.installModal.partialInstall
settings.plugins.installModal.sourceMoved
```

`sourceMoved`는 커밋 SHA 유무에 따라 새 버전 읽기 진행 중 또는 설치 전 재검토를 안내합니다. `partialInstall`은 에이전트 설치 커밋 정보를 선택적으로 표시합니다. 원래 조건부 안내를 유지합니다.

## 4. 리디자인 UI 제한

공식 [registry.ts](https://github.com/NousResearch/hermes-agent/blob/v1.0.0/apps/desktop/src/i18n/registry.ts)는 기본 카탈로그 → 리디자인 문구 → 언어팩 순으로 합칩니다. 같은 키에 클래식/리디자인별 서로 다른 한국어를 넣을 수 없으므로 기존 공통 용어를 유지합니다. 리디자인에만 있는 `composer.commandDescs./heartbeat`는 공식 기본 키 목록에 없으므로 추가하지 않았습니다. 별도의 플러그인 카탈로그와 직접 하드코딩된 문구는 이 팩의 범위 밖입니다.

## 5. 검증 범위

키 집합·중복·문자열 값·신규 문구 원문 및 위치 자리표시자·조합 문구 순서·치환 모의 테스트를 확인했습니다. 원문 숫자 서식과 선택적 구두점은 일부 달라질 수 있습니다. 모델명 생략 시 문장 내부의 이중 공백을 피하도록 모델명을 문장 앞에 배치했으나 선행 공백이 남을 수 있습니다. 게이트웨이 버전이 없으면 후행 공백이 남을 수 있으며 업데이트 대기 작업은 0개도 표시합니다. 실제 런타임 UI, 공식 `hermes plugins validate .` 및 설치는 별도 검증이 필요합니다.
