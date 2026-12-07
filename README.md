# 심소영작

## 실행 방법
터미널에서 이 폴더로 이동한 뒤:

    python3 -m http.server 8000

Chrome(또는 Edge)에서 http://localhost:8000 을 여세요.
마이크(음성 인식)는 localhost 또는 https 에서만 안정적으로 동작합니다. file:// 로 직접 열지 마세요.

## 기능
- 따라말하기: 원어민 음성 듣기 → 연속 재생으로 동시에 따라 말하기 → 영어 가리고 말해서 점수 확인
- 리스닝: 글자 없이 듣고 받아쓰기, 정답 비교
- 영작: 한국어 → 영어 작성, 모범 답안 비교 (API 키가 있으면 AI 첨삭)
- 표현집: 상황별 핵심 표현 목록 + 간격 반복 복습 카드
- AI 생성: 원하는 상황을 적으면 새 시나리오 추가 (설정에서 Anthropic API 키 필요)

## 파일
- data.js: 내장 시나리오 (직접 문장을 추가하려면 여기 수정)
- app.js / style.css / index.html

## 폰(안드로이드)에서 사용하기
1. 앱 폴더 전체(index.html, app.js, data.js, style.css, sw.js, manifest.webmanifest, icons/)를 https 주소로 접근 가능한 곳에 올립니다 (Netlify, Vercel, GitHub Pages 등).
2. 폰 Chrome에서 그 주소를 열고, 메뉴(⋮) → "홈 화면에 추가" 또는 "앱 설치"를 선택합니다.
3. 마이크는 https 에서만 동작합니다. 처음 🎤를 누를 때 권한을 허용하세요.
- 연습 기록은 기기별로 저장됩니다 (PC와 폰은 서로 다름). 동기화는 추후 로그인 기능으로 추가 예정.

## 카카오 로그인 설정 (허용한 사람만 사용)
1. Supabase(supabase.com)에서 프로젝트를 만들고, SQL Editor 에 `supabase-setup.sql` 전체를 붙여 넣어 실행합니다. (이 파일은 사이트에 올리지 않습니다)
2. 카카오 개발자(developers.kakao.com)에서 앱을 만들고 카카오 로그인을 켭니다.
   - 동의 항목: 닉네임, 프로필 사진, 이메일(선택 동의)
   - 플랫폼 키 > REST API 키: Redirect URI 에 `https://<프로젝트>.supabase.co/auth/v1/callback` 추가, Client Secret 발급 후 활성화
3. Supabase > Authentication > Providers > Kakao 를 켜고 REST API 키(Client ID)와 Client Secret 을 붙여 넣습니다.
4. Supabase > Authentication > URL Configuration 의 Site URL 과 Redirect URLs 에 사이트 주소(예: `https://내사이트.netlify.app/`)를 추가합니다.
5. `config.js` 에 Project URL 과 publishable key 를 채우고 다시 올립니다. (비워 두면 로그인 없이 이 기기에만 저장)
6. 사용자 승인: 상대가 카카오로 로그인하면 "승인 대기" 화면이 뜹니다. Supabase Table Editor 의 `profiles` 표에서 그 사람의 `approved` 를 true 로 바꾸면 사용할 수 있습니다. (본인 계정도 첫 로그인 후 같은 방법으로 승인)
