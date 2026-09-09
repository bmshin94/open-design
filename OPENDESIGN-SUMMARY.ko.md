# OpenDesign 완전 정리 (한국어)

> 이 문서는 OpenDesign 레포를 처음 접한 사람이 **"이게 뭔지 → 어떻게 쓰는지 → 어떻게 돈을 버는지 → 어떻게 내 제품에 붙이는지"** 순서로 이해할 수 있게 정리한 요약본입니다.

## 🔗 관련 링크

| 항목 | 주소 |
|---|---|
| **원본 저장소 (upstream)** | https://github.com/nexu-io/open-design |
| **내 포크 (this fork)** | https://github.com/bmshin94/open-design |
| 공식 웹사이트 | https://open-design.ai |
| 릴리즈 다운로드 | https://github.com/nexu-io/open-design/releases |
| Discord 커뮤니티 | https://discord.gg/mHAjSMV6gz |
| 한국어 문서 (레포 내부) | `docs/i18n/README.ko.md`, `docs/i18n/QUICKSTART.ko.md`, `docs/i18n/CONTRIBUTING.ko.md` |

- **버전:** v0.22.1 (개발 매우 활발)
- **라이선스:** Apache-2.0 (상업적 이용 가능)

---

## 1. 이게 뭔데?

### 한 줄 요약

> **"AI한테 디자인 잘 시키는 법"을 폴더로 정리해둔 프로그램**

`package.json`의 공식 설명:

> *Local-first design product: detects your installed code-agent CLI, runs design skills + design systems, streams artifacts into a sandboxed preview.*

### 정체성

**Claude Design(Anthropic, 유료·클라우드 전용)의 오픈소스 대체품.**
2026년 4월 Anthropic이 Claude Design을 냈는데 폐쇄형이었고, 그걸 오픈소스로 다시 만든 것이 OpenDesign.

### 동작 흐름

```
"쇼피파이 느낌 랜딩페이지 만들어줘" 입력
        ↓
PATH에 깔린 코딩 에이전트 CLI 자동 감지 (claude / codex / cursor-agent ...)
        ↓
skills(작업 방식) + design-templates(레이아웃) + DESIGN.md(브랜드 규칙) 조합
        ↓
에이전트가 실제 HTML/CSS 파일 작성
        ↓
샌드박스 iframe 실시간 미리보기 → HTML/PDF/PPTX/MP4 내보내기
```

### 🔑 핵심 포인트

**이 프로젝트는 AI 모델을 팔지 않는다.**
내 컴퓨터에 **이미 설치된** Claude Code 같은 CLI를 엔진으로 빌려 쓴다.
→ **추가 구독료 없음.**

### 요리 비유

AI를 요리사라고 하면, OpenDesign은 요리사에게 이걸 쥐어준다:

| 폴더 | 비유 | 내용 |
|---|---|---|
| `skills/` | 📖 레시피 | "PPT는 이렇게 만든다", "이력서는 이렇게" |
| `design-templates/` | 🍽️ 플레이팅 틀 | "대시보드는 이 배치", "랜딩페이지는 이 구조" |
| `design-systems/` | 🎨 맛 설정서 | "애플 느낌으로", "에어비앤비 느낌으로" |

---

## 2. 폴더 구조 (실제 확인한 개수)

| 폴더 | 정체 | 개수 |
|---|---|---|
| `skills/` | 에이전트의 **작업 능력** (SKILL.md 규약) | **165개** |
| `design-systems/` | 브랜드별 **디자인 계약서** (DESIGN.md) | **154개** |
| `design-templates/` | **렌더링 청사진** (레이아웃 틀) | **115개** |
| `plugins/` | 실행 가능한 워크플로 묶음 | `_official` + `community` + `registry` |
| `apps/daemon/` | ⭐ 심장. Express + SQLite 로컬 데몬. `/api/*`, 에이전트 spawn, MCP 서버, `od` CLI | |
| `apps/web/` | Next.js 16 + React 18 화면 (채팅 · 파일 · 미리보기) | |
| `apps/desktop/`, `apps/packaged/` | Electron 데스크탑 껍데기 (macOS/Windows) | |
| `packages/` | contracts(공용 타입) · sidecar(프로세스 통신) · components(UI) 등 | |
| `tools/dev|pack|serve|release` | 개발/패키징/릴리즈 컨트롤 플레인 | |
| `mocks/` | 실제 CLI 없이 테스트하는 **가짜 CLI 리플레이** (토큰 절약) | |
| `AGENTS.md` (56KB) | AI 에이전트용 개발 규칙서 | |

### 예시들

- **스킬:** `deck-swiss-international`, `brand-extract`, `pptx`, `web-clone`, `resume-modern`, `threejs`, `youtube-clipper`, `shadcn-ui`, `image-to-code-skill`
- **디자인 시스템:** apple, airbnb, linear, discord, binance, bmw, claude, cursor, notion ...
- **템플릿:** `saas-landing`, `dashboard`, `mobile-app`, `html-ppt-*` 시리즈, `finance-report`, `hyperframes`

> 참고: `design-systems/apple/`에는 `DESIGN.md`(17개 언어 번역) + `design-tokens.json` + `tokens.css` + `tailwind-v4.css` + `components.html`까지 들어있음. 애플 색상 `#0071e3`, `#f5f5f7`까지 문서화되어 있음.

---

## 3. 뭘 만들 수 있나 / 언제 쓰나

### 만들 수 있는 것

웹사이트 화면(랜딩페이지·대시보드), 앱 화면(디바이스 목업), **PPT/발표자료**, 보고서, 이력서, 이미지, 짧은 영상(HyperFrames)

전부 **진짜 파일**로 나옴 → HTML · PDF · PPTX · MP4 · ZIP · Markdown

### 언제 쓰면 좋은가

| 상황 | 적합도 |
|---|:---:|
| 발표자료 급하게 필요할 때 | ⭕ 최고 |
| 랜딩페이지 시안 뽑을 때 | ⭕ 최고 |
| 앱 화면 아이디어 볼 때 | ⭕ 좋음 |
| 브랜드 톤 유지해야 할 때 (DESIGN.md) | ⭕ 좋음 |
| 기존 레포 브랜드 리프레시 | ⭕ 좋음 |
| 서버/백엔드 코드 짜기 | ❌ 그냥 Claude Code |
| 픽셀 단위 수작업 | ❌ 그건 Figma |
| 프로덕션 코드 바로 뽑기 | ❌ 프로토타입/핸드오프용 |

---

## 4. 설치 방법

| 방법 | 난이도 | 추천 대상 | GUI |
|---|:---:|---|:---:|
| **A. 데스크탑 앱** | ⭐ | 대부분 (맥/윈도우) | ✅ |
| **B. Claude Code에 붙이기 (MCP)** | ⭐⭐ | 터미널파 | ❌ |
| **C. Docker** | ⭐⭐ | Node 설치 싫은 사람 | ✅ |
| **D. 소스 실행** | ⭐⭐⭐ | 개발 참여 / 리눅스 | ✅ |

> 💡 **A + B 조합이 베스트.**

### 🖥️ A. 데스크탑 앱 (추천)

1. https://open-design.ai 또는 [GitHub Releases](https://github.com/nexu-io/open-design/releases)에서 다운로드
   - **macOS** (Apple Silicon / Intel), **Windows** (x64)
   - **Linux** ❌ 정식 빌드 없음 → 방법 C 또는 D 사용 (이슈 #4368)
2. 설치 후 실행 → 앱이 자동으로 CLI/스킬/디자인시스템 스캔
3. **Settings → Models & providers → Local CLI** 에서 감지 확인

#### ⚠️ "no agents found on PATH" 가 뜨면

GUI 앱이 터미널의 PATH를 모르는 게 원인 (맥에서 흔함).

```bash
which claude
claude --version
claude auth status --text   # ← 로그인 확인, 많이 놓치는 부분!

# 실제 동작 스모크 테스트
printf 'hello' | claude -p --output-format stream-json --verbose --permission-mode bypassPermissions
```

- `401` / `apiKeySource: "none"` → `claude` 실행 → `/login` → 앱 재시도
- 다 되는데 앱만 못 찾으면 → 앱에서 **Rescan** 클릭

#### AI CLI가 없다면 (BYOK)

**Settings → Models & providers** 에서 API 키 직접 입력.
OpenAI · Anthropic · Google Gemini · Azure · Atlas Cloud · Ollama · LM Studio · vLLM (OpenAI 호환이면 모두 가능)

### 🤖 B. Claude Code에 붙이기 (MCP)

```bash
od mcp install claude

# 미리보기 / 제거
od mcp install claude --print
od mcp install claude --uninstall
```

지원: `claude` `codex` `cursor` `copilot` `openclaw` `antigravity` `hermes` `kimi` `kiro` `trae` `opencode` `cline` `pi` `vibe` `reasonix` `raven`

#### 🚨 macOS 주의

맥에는 `/usr/bin/od`(octal dump)가 이미 있어서 충돌한다.

```bash
which od   # /usr/bin/od 가 나오면 충돌
```

→ 해결: 데스크탑 앱의 **Settings → MCP server** 에 나오는 **복붙 스니펫** 사용 (절대경로라 안전).
WSL2 사용자는 `docs/wsl-setup.md` 먼저 참고.

#### 사용

Claude Code 안에서 자연어로:

```
open-design으로 Linear 디자인 시스템 써서 랜딩페이지 만들어줘
open-design 스킬 목록 보여줘
```

### 🐳 C. Docker

```bash
git clone https://github.com/nexu-io/open-design.git
cd open-design/deploy

cp .env.example .env
echo "OD_API_TOKEN=$(openssl rand -hex 32)" >> .env

docker compose up -d
# → http://127.0.0.1:7456
```

원클릭 설치 스크립트 (대화형 마법사, 리눅스는 systemd 등록까지):

```bash
git clone https://github.com/nexu-io/open-design.git
cd open-design
bash deploy/scripts/install.sh
```

관리:

```bash
docker compose logs -f
docker compose restart
docker compose down
docker compose pull && docker compose up -d   # 업데이트
```

> ⚠️ Docker 모드는 **MCP 연결 불가** (컨테이너 내부 실행). MCP가 필요하면 A 또는 D.

### 🧑‍💻 D. 소스에서 실행

```bash
# Node 24 필수 (22 불가)
node --version    # v24.x

corepack enable
corepack pnpm --version   # 10.33.2

pnpm install

pnpm tools-dev run web   # 데몬 + 웹, 포그라운드
pnpm tools-dev           # 데몬 + 웹 + 데스크탑, 백그라운드
```

#### ⚠️ `pnpm dev` 는 없음

이 레포는 **`pnpm tools-dev` 하나만** 진입점.
레거시 별칭(`pnpm dev`, `pnpm start`, `pnpm daemon`)은 전부 제거됨.

```bash
pnpm tools-dev status     # 실행 상태
pnpm tools-dev logs       # 로그
pnpm tools-dev check      # 상태 + 로그 + 진단
pnpm tools-dev restart
pnpm tools-dev stop

pnpm tools-dev run web --daemon-port 17456 --web-port 17573   # 포트 지정
```

---

## 5. 실전 사용법

### 1️⃣ Home — 무엇을 만들지 선택

| 선택 항목 | 내용 |
|---|---|
| **아티팩트 타입** | 프로토타입 · 덱(PPT) · 모바일앱 · 이미지 · 문서 · HyperFrame |
| **디자인 시스템** | apple, linear, airbnb, discord ... (154개) |
| **템플릿** | saas-landing, dashboard, mobile-app ... |
| **모델** | Claude Code / Codex / BYOK |

→ 브리프 입력 후 **Send**

### 2️⃣ 질문 폼

바로 만들지 않고 먼저 되물어봄 ("타겟이 누구?", "톤은?").
답하면 이후 결과가 훨씬 정확해짐.

### 3️⃣ Studio — 결과물

한 화면에 **대화 / 생성된 파일 / 실시간 미리보기(샌드박스 iframe)** 가 함께 표시됨.
계속 "헤더 더 크게", "색 차분하게" 요청하며 다듬으면 됨.

### 4️⃣ 내보내기 / 핸드오프

HTML(인라인 단일 파일) · PDF · PPTX · MP4 · ZIP · Markdown
또는 그 폴더를 그대로 Cursor/Claude Code에 넘겨 React로 이어서 개발.

### 🧠 내부 동작 (프롬프트 조립)

Send를 누르면 프롬프트가 이렇게 조립된다:

```
기본 시스템 프롬프트
      +
DESIGN.md 내용    ← 선택한 디자인 시스템 (색/폰트/레이아웃 규칙)
      +
SKILL.md 내용     ← 선택한 스킬/템플릿 (작업 방식 + 출력 규칙)
      +
사용자 브리프
```

→ 그래서 **상단바에서 디자인 시스템만 바꿔도** 다음 요청부터 완전히 다른 결과가 나온다.

---

## 6. `od` CLI 명령어

실제 소스(`apps/daemon/src/cli.ts` 의 `SUBCOMMAND_MAP`)에서 확인한 목록:

```bash
# 둘러보기
od skills list --json
od templates list --json
od design-systems list --json
od plugin list --json

# 프로젝트 & 파일
od project list --json
od files list <프로젝트id> --json
od files read <프로젝트id> <파일경로>

# 만들기
od chat ...
od media generate ...
od export ...

# 관리
od status
od doctor          # 🩺 문제 진단
od config
od version
od whats-new

# 기타
od mcp install <에이전트>
od brand / od research / od automation / od workspace / od figma ...
```

> 대부분의 명령에 `--json` 사용 가능. 긴 프롬프트는 `--prompt-file <경로>` 로 전달.

---

## 7. 트러블슈팅

| 증상 | 해결 |
|---|---|
| **no agents found on PATH** | `claude auth status --text` 확인 → 앱에서 Rescan |
| **Claude Code exits with code 1** | 앱은 CLI를 켰지만 실행 실패. 재로그인(`/login`). 프로필 여러 개면 Settings → Local CLI → Claude Code config directory 에 `~/.claude-2` 지정. **Windows는 PowerShell/WSL 인증정보가 별도 저장됨** |
| **better-sqlite3 / ABI mismatch** | `pnpm install` (보통 자동 해결) → 안 되면 `pnpm --filter @open-design/daemon rebuild better-sqlite3`. 빌드 도구 필요: `python3`, `make`, `g++` |
| **미리보기가 안 뜸** | 로컬 CLI 모드 → 파일이 실제로 생성됐는지 확인 / BYOK 모드 → `<artifact>` 블록 완성 여부 확인. `pnpm tools-dev logs` 로 첫 에러 지점 찾기 |
| **미디어 생성 실패 (`OD_BIN` 없음)** | `pnpm --filter @open-design/daemon build` → `pnpm tools-dev restart` → **앱에서 프로젝트 다시 열기** (예전 터미널 세션 재사용 금지) |
| **만능 진단** | `od doctor`, `pnpm tools-dev check` |

---

## 8. 보안 모델

- 데몬은 기본 **`127.0.0.1`(로컬)에만 바인딩** → 외부 접근 불가
- MCP는 **기본 읽기 전용**
- SSRF 방어: 내부망 IP(RFC1918, link-local, CGNAT, 클라우드 메타데이터) 차단
- LAN 노출은 `OD_BIND_HOST` + `OD_ALLOWED_ORIGINS` 명시 필요
- 사내 LiteLLM/Ollama 사용 시 → `OD_ALLOWED_INTERNAL_HOSTS=<호스트>` 로 명시적 허용 (exact-host, CIDR 미지원)

---

## 9. 수익화 아이디어

### 근거 (실제 확인)

| 확인 항목 | 의미 |
|---|---|
| **Apache-2.0** | ✅ 상업적 이용 가능 |
| 라이선스 §6 (Trademarks) | ⚠️ **"OpenDesign" 이름은 사용 불가** |
| `od plugin publish` / 마켓플레이스 | 플러그인 유통 구조 존재 |
| `od marketplace add <URL> --trust` | 🔥 **자체 레지스트리 호스팅 가능** → 유료 구독 구조 가능 |
| 공식 클라우드가 모델 크레딧 판매중 | ⚠️ 정면 경쟁 비추천 |

> **핵심 인사이트:** 이건 "파는 물건"이 아니라 **"생산 속도를 10배로 만드는 무기"**.
> 도구를 파는 것보다 **도구로 만든 결과물을 파는 것**이 현실적이다.

### Tier 1 — 당장 가능 ⭐⭐⭐

1. **발표자료/제안서 제작 대행** 🏆 최고 추천
   - 덱 템플릿만 40개 이상 (`html-ppt-*`)
   - 경쟁자가 하나 만들 시간에 **시안 3개**를 납품 → 압도적 차별점
   - 크몽 / 숨고에 "IR 피치덱 제작" 등록
2. **랜딩페이지 / 소상공인 웹사이트**
   - 결과물이 진짜 HTML/CSS → Vercel 즉시 배포
   - 디자인 시스템 154개 = "시안 154개 준비됨"
3. **기존 외주에 그냥 적용** — 같은 단가에 시간 절반 = 시급 2배

### Tier 2 — 자산화 ⭐⭐

4. **🇰🇷 한국 특화 디자인 시스템 팩** (빈틈!)
   - 지금 154개 중 한국 브랜드 톤이 거의 없음
   - `korean-startup`(토스/당근 톤), `korean-gov`, `korean-academy`, `korean-cafe`
   - ⚠️ 기존 `apple`, `airbnb` 등은 "inspired by"라 **그대로 재판매 시 브랜드 침해 위험**. 오리지널로 제작할 것
5. **프리미엄 플러그인 + 자체 레지스트리 구독**
   - 유료 구독자에게만 마켓플레이스 URL 제공 → 월정액 구조
   - 단, 현재 유저풀이 작아 초기 수익은 제한적
6. **교육 콘텐츠** (인프런 / 뉴스레터 / 유튜브)
   - 설치 진입장벽(Node 24, PATH, MCP) 자체가 콘텐츠 소재

### Tier 3 — 마진 최고 ⭐⭐⭐ (장기)

7. **🥇 기업 브랜드 시스템 구축 (B2B)**
   ```
   회사 브랜드 분석 → 전용 DESIGN.md 제작
   → 사내 온프레미스 설치 (Docker)
   → "전 직원이 브랜드에 맞는 자료를 AI로 생성"
   → 구축비 + 월 유지보수 계약
   ```
   - 대기업/공공기관은 **"데이터가 밖으로 안 나감"**을 중시 → 로컬 실행이 강점
   - Apache-2.0 이라 합법
8. **버티컬 SaaS** — 부동산 매물 페이지, 학원 브로슈어, 식당 메뉴판 등
   - OpenDesign을 엔진으로 뒤에 숨기고 앞단은 간단한 UI만

### ⚠️ 하지 말아야 할 것

| ❌ | 이유 |
|---|---|
| "OpenDesign" 이름 그대로 사용 | 라이선스 §6 상표권 미허용 |
| Apple/Airbnb 디자인시스템 재판매 | 브랜드 침해 위험 |
| 모델 크레딧 재판매 | 공식 클라우드와 정면 충돌 |
| 재포장만 해서 판매 | 오픈소스라 누구나 무료 사용. 차별점 없음 |

> 재배포 시 **NOTICE / 저작권 고지 유지** 필수.
> `skills/` 안에 개별 LICENSE가 다른 것도 있음 (예: `web-clone`은 MIT 기반).

### 추천 로드맵

```
1주차   → 앱 설치, IR덱 하나 제작 (포트폴리오용)
2~4주차 → 크몽/숨고에 "피치덱 제작" 등록. 시안 3개 승부
2개월   → 나만의 DESIGN.md 3~5개 축적 (외주 무기화)
3~6개월 → 실적 들고 B2B "사내 브랜드 시스템" 제안
병행    → 과정을 콘텐츠화 (뉴스레터/유튜브) → 리드 유입
```

---

## 10. React / PHP 로 만들 수 있나?

| 질문 | 답 |
|---|:---:|
| OpenDesign이 **React 코드** 뽑아줌? | ✅ 됨 |
| OpenDesign이 **PHP 코드** 뽑아줌? | ⚠️ 기본 스킬 없음 (직접 제작 가능) |
| OpenDesign 자체가 React? | ✅ **이미 React 18 + Next 16** |
| PHP로 OpenDesign 재구현? | 🤔 가능하지만 비추천 |
| **내 제품**을 React/PHP로? | ✅✅ **완전 가능 — 이게 정답** |

### React → ✅

레포에서 확인된 React 관련 스킬:

| 스킬 | 기능 |
|---|---|
| `shadcn-ui` | shadcn 컴포넌트로 UI 생성 |
| `frontend-design` | 프론트엔드 설계 |
| `image-to-code-skill` | 이미지 → 코드 변환 |
| `web-clone` | 웹사이트 클론 |
| `gsap-react` | React용 GSAP 애니메이션 |
| `figma-code-connect-components` | 피그마 → 코드 연결 |

README 원문: *"Dedicated plugins migrate Figma / Pencil workflows into **React / Next.js / Vue** code."*

**실전 흐름:** OpenDesign에서 HTML 시안 → Cursor/Claude Code에 전달 → "Next.js + shadcn으로 변환" → React 프로젝트 완성

> 처음부터 React로 안 뽑는 이유: HTML이 미리보기가 빠르고 반복 비용이 싸다. 디자인 확정 후 옮기는 게 효율적.

### PHP → ⚠️ 기본 없음, 직접 만들면 됨

레포 전체에 **PHP 언급 0건**. 하지만 스킬은 마크다운이라 직접 만들 수 있다:

```bash
od plugin scaffold --id php-laravel-blade --title "Laravel Blade 변환" --out ./plugins/community
```

```markdown
---
name: php-laravel-blade
description: HTML 아티팩트를 Laravel Blade 템플릿으로 변환
od:
  mode: prototype
---

HTML을 Laravel Blade로 변환할 때:
- `resources/views/` 구조로 분리
- 레이아웃은 `@extends('layouts.app')`
- 반복 영역은 `@foreach`
- Tailwind 클래스는 그대로 유지
```

> PHP 스킬을 만드는 사람이 아직 없으므로 **차별화 자산**이 될 수 있음.

### PHP로 재구현은 비추천

| 필요 기능 | PHP에서의 난점 |
|---|---|
| AI CLI 프로세스 spawn + 실시간 출력 | `proc_open` 복잡 |
| SSE 스트리밍 | PHP-FPM과 상성 나쁨 |
| 수 분간의 장시간 연결 | 타임아웃 문제 |
| Electron 데스크탑 앱 | 불가능 |

### 🏆 정답: OpenDesign을 엔진으로 두고 앞단만 자유롭게

```
┌─────────────────────────────────┐
│  내 제품 (React or PHP)          │  ← 자유롭게 개발
│  로그인 · 결제 · 주문서 · 대시보드 │
└──────────────┬──────────────────┘
               │ HTTP 호출
               ▼
┌─────────────────────────────────┐
│  OpenDesign 데몬 (그대로 사용)    │  ← 코드 수정 불필요
│  /api/chat  /api/projects  ...   │
└──────────────┬──────────────────┘
               ▼
        Claude Code / AI 작업 수행
```

#### PHP 연동 예시

```php
<?php
$ch = curl_init('http://127.0.0.1:7456/api/projects');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER => [
        'Content-Type: application/json',
        'Authorization: Bearer ' . getenv('OD_API_TOKEN'),
    ],
]);
$projects = json_decode(curl_exec($ch), true);
```

또는 CLI 직접 호출 (더 간단):

```php
$projects = json_decode(shell_exec('od project list --json'), true);
$out = shell_exec('od chat --prompt-file /tmp/brief.txt --json');
```

#### React 연동 예시

```jsx
const res = await fetch('/api/design-systems');
const systems = await res.json();

// SSE 스트리밍
const ev = new EventSource('/api/chat?...');
ev.onmessage = (e) => setOutput(prev => prev + JSON.parse(e.data).delta);
```

#### ⚠️ 연동 시 주의점

1. 데몬은 기본 `127.0.0.1`만 열림 → 다른 서버에서 호출하려면 `OD_BIND_HOST` + `OD_ALLOWED_ORIGINS` 설정. **가급적 같은 서버에 두는 것이 안전**
2. `OD_API_TOKEN` 반드시 설정 (Docker 모드는 필수)
3. AI 작업은 수 분 소요 → **큐(Queue) 필수**. 동기 대기하면 타임아웃

---

## 11. 아키텍처 요약

```
┌────────── browser (Next.js 16) / Electron shell ──────────┐
│  chat · file workspace · iframe preview · settings · MCP  │
└──────────────┬───────────────────────────┬────────────────┘
               │ /api/*                    │
               ▼                           ▼
   ┌─────────────────────────────┐   /api/proxy/{provider}/stream (SSE)
   │  local daemon               │   ─→ OpenAI 호환 BYOK, SSRF 차단
   │  (Express + SQLite)         │
   └─────────┬───────────────────┘
             │ spawn(cli, [...], { cwd: 프로젝트 디렉터리 })
             ▼
   ┌──────────────────────────────────────────────┐
   │  로컬 런타임 27개 정의 / 실제 CLI 26개        │
   │  skill/template + DESIGN.md 조합 → 파일 작성 │
   └──────────────────────────────────────────────┘
```

| 레이어 | 스택 |
|---|---|
| Frontend | Next.js 16 App Router + React 18 + TypeScript |
| Daemon | Node 24 · Express · SSE · better-sqlite3 |
| Preview | 파일시스템 런타임은 실제 파일 렌더 / BYOK는 `<artifact>` 블록을 샌드박스 iframe에 |
| Export | HTML · PDF · PPTX · ZIP · Markdown · MP4 |
| Desktop | Electron + 샌드박스 렌더러 + 사이드카 IPC |
| Lifecycle | 단일 진입점 `pnpm tools-dev` |

**두 가지 실행 모드**

| 모드 | 흐름 |
|---|---|
| **Local CLI** (기본) | 프론트 → 데몬 `/api/chat` → `spawn(<agent>)` → SSE 구조화 이벤트 → 프로젝트 파일 → 미리보기 |
| **API 모드** (CLI 없을 때) | 프론트 → `/api/proxy/{provider}/stream` → SSE 정규화 → `<artifact>` 파서 → 미리보기 |

---

## 12. 한 줄 결론

> **이건 곡괭이지 금이 아니다. 다만 남들보다 10배 빠른 곡괭이다.**
>
> OpenDesign을 "고치려" 하지 말고 "부려먹자".
> 이미 완성된 엔진이므로, 그 위에 React든 PHP든 편한 걸로 껍데기만 씌우면 된다.

---

## 📚 더 읽을 것 (레포 내부 문서)

| 파일 | 내용 |
|---|---|
| `README.md` | 전체 소개 (영문) |
| `docs/i18n/README.ko.md` | 전체 소개 (한국어) |
| `QUICKSTART.md` / `docs/i18n/QUICKSTART.ko.md` | 실행 가이드 |
| `AGENTS.md` | AI 에이전트용 개발 규칙 (56KB) |
| `docs/architecture.md` | 아키텍처 상세 |
| `docs/skills-protocol.md` | 스킬 규약 (SKILL.md 프론트매터) |
| `docs/agent-adapters.md` | 에이전트 어댑터 계약 |
| `docs/publishing-a-plugin.md` | 플러그인 배포 방법 |
| `docs/self-hosting-a-registry.md` | 자체 레지스트리 호스팅 |
| `docs/install-guide.md` | 원클릭 설치 가이드 |
| `docs/windows-troubleshooting.md`, `docs/wsl-setup.md` | 윈도우 / WSL2 |
| `CONTRIBUTING.md` / `docs/i18n/CONTRIBUTING.ko.md` | 기여 방법 |
