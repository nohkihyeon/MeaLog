# 🍎 MeaLog

식단을 빠르게 기록하고 **칼로리·탄단지(탄수/단백질/지방)** 를 트래킹하는 개인용 PWA입니다.
노션처럼 생긴 다크 테마 피드에서 날짜별로 음식을 입력하고, 음식 **사진 한 장으로 AI가 영양 정보를 자동 추정**해 줍니다.

![MeaLog 화면](docs/screenshot.png)

## 화면 설명

위 화면은 데스크톱에서의 메인 피드입니다.

- **왼쪽 사이드바** — 연도(2026 MeaLog) 아래로 1~12월을 펼쳐 원하는 달로 바로 이동합니다. 하단에는 동기화 상태와 데이터 백업/가져오기(JSON) 메뉴가 있습니다.
- **가운데 피드** — 선택한 달이 큰 제목으로 뜨고, 그 아래로 날짜별 블록이 이어집니다. 앱을 열면 오늘 날짜로 자동 스크롤됩니다.
- **날짜별 표** — 한 줄에 `음식 / 칼로리 / 단백질 / 탄수 / 지방 / 섭취량 / 식사 종류`를 인라인으로 입력합니다. 맨 아래 빈 줄(`음식 추가…`)에 입력하면 새 행이 바로 추가됩니다. 식사 종류는 아침·점심·저녁·간식·건강식·치팅데이로 색상 태그가 붙습니다.
- **합계 줄** — 그날의 칼로리/단백질/탄수/지방 합계를 자동 계산해 보여 줍니다. 칼로리를 비워 두고 탄단지만 넣으면 4·4·9 기준으로 환산값이 자동 반영됩니다.
- **사진으로 추가** — 음식 사진을 올리면 Gemini 비전 모델이 항목별 중량과 영양을 추정해 표에 채워 줍니다. 앨범에서 여러 장을 한 번에 고르면 사진마다 차례로 확인할 수 있고, 영양성분표 사진은 표의 숫자를 그대로 읽습니다. 촬영 시각(EXIF)이 있으면 그 날짜·끼니로 기록하고, 인식이 틀리면 메모(예: "밥 반 공기")를 남겨 다시 분석할 수 있습니다.
- **오늘 버튼** — 오른쪽 아래 버튼으로 언제든 오늘 날짜로 돌아옵니다.

## 주요 기능

- 날짜별 식단 인라인 입력과 일일 영양 합계 자동 계산
- 음식 사진 → AI 영양 분석(중량·칼로리·탄단지 추정)
- 오프라인 우선(IndexedDB, Dexie) + Supabase 클라우드 동기화
- JSON 백업/가져오기
- 설치형 PWA(모바일에서는 사이드바가 드로어로 전환)

## 기술 스택

React 19 · Vite 7 · Dexie(IndexedDB) · Supabase · vite-plugin-pwa · Google Gemini API · lucide-react

## AI 모델 (Gemini)

음식 사진 분석과 음식 이름(텍스트) 분석 모두 Google Gemini API를 Supabase Edge Function(`supabase/functions/gemini`)을 거쳐 호출합니다.
API 키는 Supabase secret에만 있고 브라우저 번들에는 들어가지 않으며, 로그인한 사용자만 호출할 수 있습니다.
두 호출은 같은 폴백 루프(`requestGeminiJson`)를 공유하되, **무료 한도와 정확도 효율을 위해 용도별 모델 체인을 분리**했습니다.
무료 한도 초과(`429`), 일시적 과부하(`503`), 모델 미지원(`404`/`400`)이 나면 다음 모델로 자동 폴백됩니다.

### Edge Function 배포 (1회)

```bash
npx supabase login
npx supabase secrets set GEMINI_API_KEY=<Gemini 키> --project-ref <프로젝트 ref>
# (선택) 특정 계정만 허용
npx supabase secrets set ALLOWED_EMAILS=me@example.com --project-ref <프로젝트 ref>
npx supabase functions deploy gemini --project-ref <프로젝트 ref>
```

로컬 개발에서 프록시 없이 바로 호출하려면 `.env`에 `VITE_GEMINI_API_KEY`를 넣으면 됩니다. (배포 빌드에는 넣지 말 것)

**용도별 모델 체인 (2026-12 기준)**

- **음식 사진·영양성분표 분석 (`analyzeFoodImage`, 모델별 타임아웃 20초)** — 일일 무료 한도가 작은 `gemini-helium`을 정확도 차이가 큰 사진 분석에 집중 배치합니다.
  ```
  gemini-helium (thinkingLevel: low)  →  gemini-3.5-flash-lite  →  gemini-2.5-flash  →  gemini-3.1-flash-lite  →  gemini-2.5-flash-lite  →  gemini-3.8-flash
  ```
- **음식 이름 텍스트 분석 (`analyzeFoodName`, 모델별 타임아웃 10초)** — 실측 응답이 가장 빠르고(`~0.8초`) 무료 한도가 넉넉한 `gemini-3.5-flash-lite`를 1순위로 두고, `gemini-2.5-flash` 등 안정적인 모델로 폴백합니다. (`gemini-3.8-flash`는 무료 티어 혼잡 시 지연/503이 빈발해 후순위 배치)
  ```
  gemini-3.5-flash-lite  →  gemini-2.5-flash  →  gemini-3.1-flash-lite  →  gemini-2.5-flash-lite  →  gemini-3.8-flash
  ```

지원 모델(`gemini-helium`, `gemini-3.8-flash`)에만 조건부로 `thinkingConfig: { thinkingLevel: 'low' }`를 붙여 기본 추론(`high`/`medium`)의 대기 시간을 줄입니다. (구형 `2.5` 계열에는 붙이지 않아 `400` 에러를 방지하며, `gemini-3.8-flash`는 `minimal`을 지원하지 않으므로 `low`를 사용합니다.) 또한 모델별 타임아웃(`AbortController`)을 걸어 한 모델이 응답 없이 멈추면 자동으로 다음 모델로 넘어갑니다.

`.env` 의 `VITE_GEMINI_MODEL` 로 두 체인 모두의 1순위 모델을 덮어쓸 수 있습니다.

### 모델 비교

| 모델 | 상태 | 멀티모달 입력 | 컨텍스트(입력/출력) | 유료 입력 / 출력 (1M 토큰) | 무료 티어 |
| --- | --- | --- | --- | --- | --- |
| **`gemini-helium`** ⭐ 사진 기본값 | Stable (2026-12) | 텍스트·이미지·동영상·오디오·PDF | 1,048,576 / 65,536 | $1.50 / $7.50 | 무료 제공 · 한도 작음(정확도 최상) |
| **`gemini-3.5-flash-lite`** ⭐ 이름 기본값 / 사진 1차 폴백 | Stable (2026-07 GA) | 텍스트·이미지·동영상·오디오·PDF | 1,048,576 / 65,536 | $0.30 / $2.50 | 무료 제공 · 한도 넉넉(가장 빠름) |
| `gemini-2.5-flash` | Stable | 텍스트·이미지·동영상·오디오 | 1,048,576 / 65,536 | $0.30 / $2.50 | 무료 제공 · 한도 작음 |
| `gemini-3.1-flash-lite` | Stable | 텍스트·이미지·동영상·오디오·PDF | 1,048,576 / 65,536 | $0.25 / $1.50 | 무료 제공 · 한도 넉넉 |
| `gemini-2.5-flash-lite` | Stable | 텍스트·이미지·동영상·오디오 | 1,048,576 / 65,536 | $0.10 / $0.40 | 무료 제공 · 한도 넉넉 |
| `gemini-3.8-flash` (최후 폴백) | Stable (2026) | 텍스트·이미지·동영상·오디오·PDF | 1,048,576 / 65,536 | $0.75 / $3.75 (2026-12-31 프로모션, 2027-01-01부터 $1.50 / $7.50) | 무료 제공 · 혼잡 시 지연/503 잦음 |
| ~~`gemini-2.0-flash`~~ | 종료됨 | — | — | — | 사용 불가 |
| ~~`gemini-1.5-flash`~~ | 종료됨 | — | — | — | 사용 불가 |

> 유료 단가는 Standard 등급, 텍스트/이미지/동영상 입력 기준입니다(오디오는 더 비쌈).
> 무료 티어의 정확한 일일 요청 수(RPD)는 Google이 계정·프로젝트별로 [AI Studio](https://aistudio.google.com/rate-limit)에서 표시하며 수시로 바뀝니다. 일반적으로 **Flash-Lite 등급 > Flash 등급 > Helium** 순으로 무료 한도가 큽니다.
> 출처: [Gemini API 모델](https://ai.google.dev/gemini-api/docs/models) · [최신 모델](https://ai.google.dev/gemini-api/docs/latest-model) · [요금](https://ai.google.dev/gemini-api/docs/pricing) (2026-12 기준)

## 시작하기

```bash
npm install

# 환경 변수 설정: .env.example 를 .env 로 복사한 뒤 값 채우기
cp .env.example .env

npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
npm run preview  # 빌드 결과 미리보기
```

### 환경 변수

| 변수 | 필수 | 설명 |
| --- | --- | --- |
| `VITE_GEMINI_API_KEY` | 사진 분석 사용 시 | [Google AI Studio](https://aistudio.google.com/apikey)에서 무료 발급. 미설정 시 '사진으로 추가'만 비활성화됩니다. |
| `VITE_GEMINI_MODEL` | 선택 | 기본 1순위 모델 강제 덮어쓰기. 미설정 시 사진=`gemini-helium`, 이름=`gemini-3.5-flash-lite`. |
| `VITE_SUPABASE_URL` | 동기화 사용 시 | 미설정 시 동기화 없이 로컬 전용으로 동작합니다. |
| `VITE_SUPABASE_ANON_KEY` | 동기화 사용 시 | Supabase 프로젝트의 anon 키. |

> API 키는 클라이언트에 노출됩니다(개인용 앱 기준). 공개 배포 시에는 서버 프록시로 옮기는 것을 권장합니다.

## 배포

`main` 브랜치에 push하면 GitHub Actions가 GitHub Pages로 자동 배포합니다.
저장소 **Settings → Secrets and variables → Actions** 에 `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`(필요 시 `VITE_GEMINI_API_KEY`)를 등록하세요.

## 스크린샷 다시 만들기

README 이미지는 실제 UI 코드/테마를 그대로 옮겨 렌더한 것으로, 아래로 다시 생성할 수 있습니다.

```bash
pip install cairosvg
python scripts/gen_screenshot.py   # docs/screenshot.png 생성
```
