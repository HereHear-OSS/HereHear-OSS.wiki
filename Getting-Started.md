# Getting Started

HereHear는 여행지의 추억을 음악으로 남기는 위치 기반 음악 공유 서비스입니다.
현재 위치에 음악과 메시지를 남기면, 다른 여행자가 그 장소 반경 2km 안에서 발견하고 들을 수 있습니다.

## 핵심 기능

| 기능 | 설명 |
|---|---|
| 음악 등록 | 현재 GPS 위치에 곡과 메시지를 남깁니다. 반경 안에서 같은 곡의 중복 등록은 제한됩니다. |
| 발견 · 재생 | 지도 위 발자국 마커로 음악을 발견하고, 반경 안에서 메시지를 확인하고 음악을 듣습니다. |
| 추억 저장 | 좋아요로 공감하고, 즐겨찾기로 다시 확인할 음악을 저장합니다. |

## 기술 구성

| 영역 | 사용 기술 |
|---|---|
| 프론트엔드 | React, Vite |
| 지도 | Leaflet (react-leaflet) |
| 백엔드 | Supabase |
| 테스트 | Vitest, Playwright |

## 준비물

- Git
- Node.js LTS 버전 (22 이상 권장)
- Supabase 프로젝트의 URL과 anon key
- 위치 권한을 허용할 수 있는 브라우저 (Chrome 권장)

## 설치와 실행

```bash
# 1. 저장소 복제
git clone https://github.com/HereHear-OSS/HereHear-OSS.git
cd HereHear-OSS

# 2. 의존성 설치
npm install

# 3. 환경 변수 파일 생성
cp .env.example .env

# 4. 개발 서버 실행
npm run dev
```

`.env` 파일에는 Supabase 값을 넣습니다. 이 파일은 저장소에 올리지 않습니다.

```
VITE_SUPABASE_URL=Supabase 프로젝트 URL
VITE_SUPABASE_ANON_KEY=Supabase anon key
```

## 실행 확인

1. 브라우저에서 `http://localhost:5173`에 접속합니다.
2. 위치 권한 요청이 뜨면 **허용**을 누릅니다.
3. 지도가 현재 위치를 중심으로 표시되는지 확인합니다.
4. 음악을 하나 등록하고, 지도에 발자국 마커가 생기는지 확인합니다.

모바일 화면은 Chrome 개발자 도구의 기기 모드(F12 → 기기 아이콘)로 확인할 수 있습니다.

## 자주 쓰는 명령어

| 명령어 | 용도 |
|---|---|
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 배포용 빌드 |
| `npm run lint` | 코드 규칙 검사 |
| `npm test` | 단위 테스트 |
| `npm run test:e2e` | E2E 테스트 |

## 다음 단계

- 실행이 안 되거나 위치가 잡히지 않으면 → [[Troubleshooting]]
- 브랜치, 커밋, PR 규칙은 → [[Development Guide]]

## 관련 문서
- [[Getting Started]]
- [[Development Guide]]
- [[Troubleshooting]]