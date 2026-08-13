# sky-chrome-screenshot

`node_repl`에서 `@oai/sky`만 사용해 macOS의 실제 Google Chrome 창을 조작하고, 요청한 URL을 연 뒤 현재 화면을 스크린샷 이미지로 전달하는 Agent Skill입니다.

![workflow](docs/workflow.png)

## 동작 흐름

```text
사용자 요청 → node_repl → @oai/sky → Chrome → 실제 화면 캡처 → 이미지 전송
```

- DOM 렌더링이나 헤드리스 브라우저 캡처가 아닙니다.
- `sky.get_app_state()`가 반환한 **현재 Chrome 창의 실제 스크린샷**을 사용합니다.
- Playwright, Chrome DevTools, AppleScript, 다른 브라우저 자동화 도구로 대체하지 않습니다.

## 요구 사항

- macOS
- Google Chrome (`com.google.Chrome`)
- `node_repl`에서 import 가능한 `@oai/sky`
- Accessibility, Automation, Screen Recording 권한
- 스크린샷을 외부 메신저로 보낼 경우 첨부 가능한 로컬 경로

## 설치

### Codex / OpenClaw 스킬 폴더

```bash
git clone https://github.com/jkf87/sky-chrome-screenshot-skill.git
cp -R sky-chrome-screenshot-skill ~/.codex/skills/sky-chrome-screenshot
```

OpenClaw의 에이전트별 Codex 스킬 홈을 쓰는 환경에서는 해당 `skills/` 디렉터리 아래에 복사하세요. 설치 후 새 세션에서 스킬을 다시 로드합니다.

폴더를 열었을 때 `SKILL.md`가 바로 보여야 합니다.

```text
sky-chrome-screenshot/
├── SKILL.md
├── README.md
├── agents/openai.yaml
└── docs/workflow.png
```

## 사용법

에이전트에게 도구 제한과 목적을 명시합니다.

```text
node_repl/@oai/sky만 사용해서 Chrome 새 창을 활성화하고,
https://example.com을 연 다음 현재 화면을 실제 스크린샷 이미지로 보내줘.
다른 브라우저 도구는 사용하지 마.
```

스킬은 다음 순서로 실행합니다.

1. `com.google.Chrome`에 `super+n`을 보내 표준 Chrome 창을 엽니다.
2. `sky.get_app_state({ disableDiff: true })`로 화면 상태를 확인합니다.
3. `super+l` → URL 입력 → `Return`으로 이동합니다.
4. 페이지 렌더링 후 다시 `get_app_state()`를 호출합니다.
5. `state.screenshot.url`의 JPEG를 `nodeRepl.emitImage()`로 내보냅니다.
6. 메신저가 임시 경로를 거부하면 작업공간으로 복사한 뒤 이미지로 첨부합니다.

## 핵심 예제

```js
globalThis.sky = globalThis.sky ?? (await import("@oai/sky")).sky;
await sky.press_key({ app: "com.google.Chrome", key: "super+n" });

var state = await sky.get_app_state({
  app: "com.google.Chrome",
  disableDiff: true,
});

var targetUrl = "https://example.com/";
await sky.press_key({ app: "com.google.Chrome", key: "super+l" });
await sky.type_text({ app: "com.google.Chrome", text: targetUrl });
await sky.press_key({ app: "com.google.Chrome", key: "Return" });
await new Promise(resolve => setTimeout(resolve, 2500));

state = await sky.get_app_state({
  app: "com.google.Chrome",
  disableDiff: true,
});

var fs = await import("node:fs/promises");
var { fileURLToPath } = await import("node:url");
if (!state.screenshot) throw new Error("No screenshot returned");

var shotPath = fileURLToPath(state.screenshot.url);
await nodeRepl.emitImage({
  bytes: await fs.readFile(shotPath),
  mimeType: "image/jpeg",
});
```

## 주의할 점

- 단축키는 `key: "super+l"`처럼 한 문자열로 전달합니다. `modifiers` 배열을 사용하지 않습니다.
- Enter 키는 정확히 `Return`으로 씁니다.
- 첫 캡처에서 `cgWindowNotFound`가 나오면 `super+n`을 한 번 보내고 같은 번들 ID로 재시도합니다.
- 화면을 확인하지 않고 성공했다고 가정하거나 스크린샷을 만들어내지 않습니다.
- 웹사이트가 요구하는 로그인, 결제, 메시지 전송 등 위험한 UI 작업은 적용되는 Computer Use 확인 정책을 따릅니다.

## 제작 배경

이 워크플로우는 Telegram에서 `https://example.com`을 실제 Chrome 새 창으로 열고 현재 화면 JPEG를 전송하는 작업으로 검증했습니다. README의 안내 이미지는 [handdrawn-ppt](https://github.com/moongiadventures-dev/handdrawn-ppt)의 clean 모드 원칙을 참고해 생성했습니다.

## 라이선스

MIT
