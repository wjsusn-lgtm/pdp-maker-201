# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소에서 작업할 때 참고하는 안내서입니다.

## 프로젝트 개요

한이룸 **PDP Maker** — 상품 사진 한 장을 올리면 Gemini가 상세페이지 설계도(카피 + 섹션별
이미지 프롬프트)를 만들고, 웹 에디터에서 이미지를 생성·편집해 내보내는 도구입니다.

- 주 진입점은 `/pdp-maker` 하나입니다. `/tennis`, `/hanirum`, `/editorial-home` 등은 예전 실험
  라우트라 남아 있을 뿐이니, 명시적 요청이 없으면 건드리지 않습니다.
- 소싱 워크스페이스와 트렌드 수집 콘솔은 이 저장소가 아니라 별도 저장소(`sourcing-maker-10`)입니다.

## 구조

pnpm 워크스페이스 모노레포 (`pnpm-workspace.yaml`: `apps/*`, `packages/*`).

| 경로 | 패키지명 | 내용 |
| --- | --- | --- |
| `apps/web` | `@runacademy/web` | Next.js 14 App Router, React 18, Tailwind. PDP 마법사 UI |
| `apps/api` | `@runacademy/api` | Gemini 호출 백엔드. 포트 4000 |
| `packages/shared` | `@runacademy/shared` | PDP 공용 타입 (`AspectRatio`, `SectionBlueprint`, 요청/응답 타입) |

### PDP 핵심 파일

- `apps/api/src/modules/pdp/pdp.service.ts` — Gemini 호출부 전체. 분석·이미지 생성·레퍼런스
  모델 프로필 추출·재시도 검증 로직이 여기 다 있습니다 (1,200줄 이상).
- `apps/api/src/modules/pdp/pdp.controller.ts` — 얇은 래퍼. 성공은 `{ ok: true, ... }`,
  실패는 `toPdpErrorResponse()`로 `{ ok: false, code, message, detail? }`.
- `apps/web/app/pdp-maker/PdpMakerClient.tsx` — 업로드 → 분석 → 에디터 상태 전환.
- `apps/web/app/pdp-maker/PdpEditor.tsx` — 캔버스 에디터. 이 저장소에서 제일 큰 파일(2,800줄 이상)이라
  수정 전에 해당 구간을 먼저 읽는 편이 안전합니다.
- `apps/web/app/pdp-maker/pdp-drafts.ts` — IndexedDB 드래프트 저장 (`hanirum-pdp-maker` DB,
  `PDP_DRAFT_VERSION` 상수로 스키마 버전 관리). 저장 구조를 바꾸면 이 버전을 올려야 합니다.
- `apps/web/app/pdp-maker/pdp-utils.ts` — `apiJson()` 공용 fetch 래퍼. API 호출은 전부 이걸 씁니다.

## 명령어

```bash
pnpm install

# 개발 (별도 터미널 두 개)
pnpm --filter @runacademy/web dev    # http://localhost:3000
pnpm --filter @runacademy/api dev    # http://127.0.0.1:4000

# 검증 — 커밋 전에 최소 typecheck는 돌립니다
pnpm typecheck                        # 루트에서 전체
pnpm --filter @runacademy/web typecheck
pnpm build
pnpm lint                             # web은 next lint, api/shared는 placeholder(실제 검사 없음)

# API 테스트 (node:test)
pnpm --filter @runacademy/api test
```

`packages/shared`를 고쳤으면 `pnpm --filter @runacademy/shared build`를 돌리거나,
소비 측이 `paths` 매핑으로 소스를 직접 참조한다는 점을 기억하세요.

## 이 저장소에서 주의할 것

**Gemini API 키는 서버에 없습니다.** 사용자가 브라우저에서 입력한 키를 localStorage
(`hanirum-pdp-maker-settings-v1`)에 저장하고, 요청마다 `X-Gemini-Api-Key` 헤더로 넘깁니다
(`pdp-settings.ts` → `pdp-utils.ts` → `main.ts`의 `readGeminiApiKeyOverride`). 키가 없으면
`GEMINI_API_KEY_MISSING`으로 떨어집니다. 서버 환경변수 폴백을 임의로 추가하지 마세요.

**API는 NestJS가 아닙니다.** `@nestjs/*` 의존성과 `app.module.ts`가 남아 있지만 실제 서버는
`apps/api/src/main.ts`의 순수 `node:http` 라우터입니다. 라우트를 추가하려면 `main.ts`의
if-체인에 직접 넣어야 하고, 컨트롤러는 `main.ts` 상단에서 `new`로 직접 인스턴스화합니다.

**공용 타입이 두 벌 있습니다.** `packages/shared/src/pdp.ts`와 `apps/web/lib/shared/pdp.ts`가
현재 내용이 같습니다. 타입을 고칠 때 한쪽만 고치면 조용히 어긋납니다.

**`packages/shared/src/*.js`는 빌드 산출물이 아닙니다.** `index.ts`가 NodeNext 해석 때문에
`./pdp.js`를 import하는데, 그 `.js` 파일들이 다시 `.ts`를 re-export하는 구조입니다. 지우지 마세요.

**모델 ID는 임의로 바꾸지 않습니다.** `pdp.service.ts` 상단의 `ANALYZE_MODEL`,
`IMAGE_MODEL` 상수가 유일한 출처입니다.

**`PDP-Maker-1.51`은 `.gitmodules` 없는 서브모듈 포인터**(gitlink)로 남아 있습니다. 비어 있는
게 정상이고, 별도 요청 없이 정리하지 않습니다.

## 코드 컨벤션

- TypeScript strict, 세미콜론 사용, 문자열은 큰따옴표, 들여쓰기 2칸.
- 클라이언트 컴포넌트·클라이언트 전용 모듈 최상단에 `"use client"`.
- **사용자에게 보이는 문자열과 에러 메시지는 한국어**입니다. 새 메시지도 한국어로 씁니다.
- API 응답은 성공/실패 모두 HTTP 200이고, 판별은 `ok` 필드로 합니다. 새 에러를 만들 때는
  `packages/shared/src/pdp.ts`의 `PdpErrorCode` 유니온에 코드를 먼저 추가합니다.
- 프론트 상태는 서버 DB가 아니라 브라우저(localStorage / IndexedDB)에 저장됩니다.

## 환경변수

- `NEXT_PUBLIC_API_BASE_URL` — 기본값 `http://127.0.0.1:4000/v1`
- `PORT` — API 포트, 기본값 `4000`
- `GOOGLE_SHEETS_*` — `/hanirum` 실험 라우트 전용
