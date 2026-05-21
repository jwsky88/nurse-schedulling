# 간호사 월간 근무표 생성기

브라우저에서 바로 열 수 있는 단일 HTML 프로그램입니다.
Cloudflare Pages 같은 정적 호스팅에도 바로 올릴 수 있습니다.

## 사용 방법

1. [index.html](/Users/jungwoopark/Documents/Codex/2026-05-13/nurse-schedulling/index.html)를 브라우저에서 엽니다.
2. 연도, 월, 간호사 목록을 입력합니다.
3. 각 간호사의 등급을 `신임 / 보통 / 선임` 중 하나로 설정합니다.
4. 평일 필요 인원과 주말 필요 인원 `D / E / N` 값을 각각 입력합니다.
5. `근무표 생성`을 누르면 한달치 표가 생성됩니다.
6. 필요하면 `CSV 다운로드`로 저장합니다.

## 현재 포함된 규칙

- 모든 간호사는 매일 정확히 하나의 근무만 배정됩니다.
- 평일과 주말은 서로 다른 필요 인원 조건으로 배정할 수 있습니다.
- `D`, `E`, `N`은 날짜 유형에 맞는 필요 인원만큼 우선 배정됩니다.
- 남는 인원은 자동으로 `O`로 배정됩니다.
- 같은 근무가 특정 사람에게 과도하게 몰리지 않도록 기본적인 균형 배정을 시도합니다.
- 각 근무 `D / E / N`에는 선임 간호사가 최소 1명씩 포함되어야 합니다.
- 신임 간호사는 같은 날짜의 같은 근무에 최대 1명까지만 배정됩니다.
- `N -> D`, `N -> E`, `E -> D` 순서는 금지됩니다.
- `N -> O -> D` 패턴은 금지됩니다.
- 나이트는 단독으로 끝날 수 없고 반드시 2연속 또는 3연속이어야 하며, `N N N` 뒤에는 `O O`가 강제됩니다.
- `O`를 제외한 모든 근무는 최대 5연속까지만 가능하고, 그 다음에는 반드시 `O`가 와야 합니다.

## 다음 단계로 확장 가능한 항목

- 연속 나이트 제한
- 주말/공휴일 별도 규칙
- 개인별 휴무 요청 반영
- 선호 근무 반영
- 팀별 최소 인력 조건 추가

## Cloudflare Pages 배포

현재 폴더는 Cloudflare Pages에 바로 올릴 수 있는 정적 사이트 구조입니다.

### 가장 쉬운 방법

1. Cloudflare에 로그인합니다.
2. `Workers & Pages` 로 이동합니다.
3. `Create application` -> `Pages` -> `Upload assets`를 선택합니다.
4. 이 폴더의 파일들([index.html](/Users/jungwoopark/Documents/Codex/2026-05-13/nurse-schedulling/index.html), [_headers](/Users/jungwoopark/Documents/Codex/2026-05-13/nurse-schedulling/_headers))을 업로드합니다.
5. 배포가 끝나면 `*.pages.dev` 주소로 외부 접속이 가능합니다.

### Git 연동 방법

1. 이 폴더를 GitHub 저장소에 올립니다.
2. Cloudflare Pages에서 `Connect to Git`을 선택합니다.
3. 해당 저장소를 연결합니다.
4. Build command는 비워두고, Output directory는 `/` 또는 루트 폴더 기준으로 설정합니다.
5. 배포 후 자동으로 공개 URL이 생성됩니다.

### 추천 운영 방식

한 번만 GitHub 저장소와 Cloudflare Pages를 연결해두면, 이후에는 아래 흐름으로 자동 재배포됩니다.

1. 로컬에서 [index.html](/Users/jungwoopark/Documents/Codex/2026-05-13/nurse-schedulling/index.html) 등을 수정합니다.
2. GitHub 저장소에 커밋하고 푸시합니다.
3. Cloudflare Pages가 변경 사항을 감지해서 자동으로 다시 배포합니다.

### 처음 연결할 때 넣으면 좋은 값

- Framework preset: `None`
- Build command: 비워두기
- Build output directory: `/`
- Root directory: 저장소 루트

### 로컬 Git 예시

아직 Git 저장소가 없다면 아래 순서로 시작하면 됩니다.

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

수정 후에는 보통 이렇게 반복합니다.

```bash
git add .
git commit -m "Update nurse scheduler"
git push
```

### 참고

- 현재 앱은 서버가 없는 정적 사이트라 무료 플랜으로도 충분한 편입니다.
- 사용자가 입력한 데이터는 브라우저 안에서만 처리되고 별도 서버 DB에는 저장되지 않습니다.
