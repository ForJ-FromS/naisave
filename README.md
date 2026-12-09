# NAI 설정값 백업

NovelAI PNG에 남아 있는 설정값을 읽어 한 페이지에 정리하는 도구입니다.

- `index.html` : 사이트 본체
- `config.js` : Firebase 설정. `null`이면 이 브라우저에만 저장하고, 값을 넣으면 링크로 여는 "내 페이지"가 켜집니다.
- `firestore.rules` : Firestore 보안 규칙

## Firebase 켜는 순서

1. https://console.firebase.google.com 에서 새 프로젝트를 만듭니다.
2. 빌드 > Firestore Database > 데이터베이스 만들기 (프로덕션 모드).
3. Firestore의 "규칙" 탭에 `firestore.rules` 내용을 전부 붙여 넣고 게시합니다.
4. 빌드 > Authentication > 시작하기 > 로그인 방법에서 "익명"을 사용 설정합니다.
5. 프로젝트 설정 > 내 앱 > 웹 앱(`</>`) 추가 후 나오는 `firebaseConfig` 값을 `config.js`에 넣습니다.
