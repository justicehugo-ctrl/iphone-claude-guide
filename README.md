# 아이폰 & 클로드 연동 마스터 가이드

> 직접 삽질하면서 검증한 가이드입니다. 기존 가이드에서 빠진 내용과 실제 발생한 오류를 모두 포함했어요.

---

## 개요

iPhone에서 iMessage를 보내서 Mac의 Claude Code를 원격으로 제어하는 방법이에요.

- 외부 서버 불필요 — 모든 게 로컬에서 처리
- Mac의 `chat.db`를 직접 읽고 AppleScript로 메시지 전송
- Gmail, Notion, Figma 등 MCP 연결된 서비스도 iPhone으로 제어 가능

**준비물**
- Mac (필수)
- iPhone (iMessage 활성화 상태)
- Claude Code 설치됨 (`claude` 명령어 사용 가능 상태)

---

## Step 1. Full Disk Access 권한 부여

`chat.db`는 macOS에서 보호되고 있어요.

**System Settings → Privacy & Security → Full Disk Access → 터미널 앱 추가**

> ⚠️ 이 권한 없이는 chat.db에 접근할 수 없어서 플러그인이 즉시 종료돼요.

---

## Step 2. 플러그인 설치

### 2-1. 클로드 터미널 창 열기

터미널에서 아래 명령어로 Claude Code를 실행해요:

```
claude
```

캐릭터(픽셀 아트)가 있는 Claude Code 화면이 열리면 성공이에요.

> ⚠️ **주의:** VS Code 익스텐션이나 Claude 데스크탑 앱이 아닌, 반드시 터미널에서 `claude`를 실행한 클로드 터미널 창 안에서 입력해야 해요.

### 2-2. 플러그인 설치 명령어 입력

클로드 터미널 창 입력창에:

```
/plugin install imessage@claude-plugins-official
```

설치 화면이 뜨면 **"Install for you (user scope)"** 선택 → Enter

### 2-3. 플러그인 활성화

```
/reload-plugins
```

`Reloaded: 1 plugin · 1 plugin MCP server` 메시지 확인

---

## Step 3. 채널 플래그로 재시작

### 3-1. 클로드 터미널 창 종료

클로드 터미널 창 입력창에:

```
/exit
```

터미널 프롬프트(`sangmokim@Mac ~ %`)로 돌아오면 성공이에요.

### 3-2. 채널 플래그로 재시작

```
claude --channels plugin:imessage@claude-plugins-official
```

아래 메시지가 뜨면 성공이에요:

```
Listening for channel messages from: plugin:imessage@claude-plugins-official
```

---

## Step 4. iPhone에서 테스트

### 4-1. 반드시 iMessage(파란색)로 보내야 해요

iPhone 메시지 앱에서 자기 번호로 보낼 때 **국가코드를 포함**해야 iMessage로 전송돼요.

예: `+821012345678`

> ⚠️ **초록색(SMS)이면 작동 안 해요.** 반드시 파란색(iMessage)이어야 해요.
>
> ⚠️ 국가코드 없이 보내면 SMS로 전송될 수 있어요.

### 4-2. 첫 수신 시 권한 팝업

Mac에서 **"Terminal이 Messages를 제어하려고 합니다"** 팝업이 뜨면 **허용** 클릭

---

## Step 5. 서명 제거 (선택)

기본적으로 Claude 답장 끝에 `Sent by Claude` 서명이 붙어요. 끄려면:

`~/.claude/settings.json`에 추가:

```json
{
  "env": {
    "IMESSAGE_APPEND_SIGNATURE": "false"
  }
}
```

> ⚠️ **기존 가이드 오류:** "환경 변수 설정하면 됨"이라고만 되어 있는데, 실제로는 `~/.claude/settings.json`의 `env` 항목에 추가해야 해요. 터미널에서 `export`로 설정하면 적용 안 돼요.

---

## Step 6. 다른 사람 허용하기 (선택)

기본 정책은 자기 자신만 허용이에요. 다른 사람을 추가하려면 **클로드 터미널 창** 입력창에 자연어로:

```
allow +821012345678
```

또는

```
allow someone@gmail.com
```

> ⚠️ **기존 가이드 오류:** `/imessage:access allow +821012345678` 슬래시 명령어는 작동하지 않아요. 클로드 터미널 창에서 자연어로 입력해야 해요.

---

## Step 7. Mac 시동 시 자동 실행 설정

매번 수동으로 실행하기 번거로우면 터미널이 열릴 때 자동으로 시작되게 설정해요.

**Terminal 앱 → Settings → Profiles → 셀 탭 → "명령어 실행" 체크 → 입력:**

```
claude --channels plugin:imessage@claude-plugins-official
```

그리고 **System Settings → 일반 → 로그인 항목**에 터미널이 등록되어 있는지 확인해요.

> ⚠️ **launchd로 백그라운드 실행은 작동하지 않아요.** Claude Code는 인터랙티브 터미널이 필요한 프로그램이라 launchd 백그라운드 실행이 불가능해요. 터미널을 통해 실행해야 해요.

---

## 폴더 접근 제한 (보안)

Claude Code는 Mac 전체에 접근 가능하기 때문에 민감한 폴더는 차단하는 게 좋아요.

`~/.claude/settings.json`에 추가:

```json
{
  "permissions": {
    "deny": [
      "Read(/Users/yourname/Desktop/개인/*)",
      "Write(/Users/yourname/Desktop/개인/*)",
      "Read(/Users/yourname/Desktop/업무/*)",
      "Write(/Users/yourname/Desktop/업무/*)"
    ]
  }
}
```

---

## 완성 후 구조

```
iPhone
  ↓ iMessage
클로드 터미널 창 (Mac 로컬 전체 제어)
  ↓ MCP
Gmail / Notion / Figma 등 외부 서비스
```

Mac이 켜져 있고 터미널이 열려 있으면 iPhone 하나로 Mac과 연결된 모든 서비스를 원격으로 제어할 수 있어요.

---

## 자주 발생하는 오류

| 증상 | 원인 | 해결 |
|------|------|------|
| `/plugin install` 작동 안 함 | 클로드 터미널 창이 아닌 곳에서 실행 | 터미널에서 `claude` 실행 후 그 안에서 입력 |
| 메시지 보내도 반응 없음 | SMS(초록색)로 전송됨 | 번호 앞에 `+82` 국가코드 붙이기 |
| `Listening...` 메시지 안 뜸 | `--channels` 플래그 없이 실행 | `claude --channels plugin:imessage@claude-plugins-official` 로 실행 |
| 서명 제거 안 됨 | 터미널에서 `export`로 설정함 | `~/.claude/settings.json`의 `env` 항목에 추가 |
| `/imessage:access` 작동 안 함 | 슬래시 명령어로 인식 안 됨 | 클로드 터미널 창에서 자연어로 입력 |
