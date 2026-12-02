# worklog — 작업시간 기록

아이디·비밀번호로 로그인하면 어느 기기에서든 같은 작업시간 기록을 볼 수 있는 간단한 웹앱입니다.

## 처음 쓰기 전에: Firebase 연결하기

지금은 `firebase-config.js`가 비어 있어서 "이 기기에만 저장됨" 상태로 동작합니다 (기기 간 동기화·로그인 안 됨). 아래 순서로 연결하세요.

1. https://console.firebase.google.com 에서 새 프로젝트를 만듭니다.
2. **Authentication → Sign-in method**에서 **이메일/비밀번호**를 켭니다.
3. **Firestore Database**를 만듭니다 (프로덕션 모드로 시작해도 됩니다. 아래 규칙을 붙여넣을 거라 안전합니다).
4. **Firestore Database → 규칙** 탭에 이 저장소의 [firestore.rules](firestore.rules) 내용을 붙여넣고 게시합니다.
5. **프로젝트 설정(⚙️) → 일반 → 내 앱**에서 "웹 앱 추가"를 누르고, 나오는 `firebaseConfig` 값을 [firebase-config.js](firebase-config.js)에 그대로 붙여넣습니다.
6. 커밋하고 푸시하면 GitHub Pages에 반영됩니다.

연결되면 누구든 아이디(영문 소문자·숫자·밑줄, 4~20자)와 비밀번호(6자 이상)로 회원가입해서 자기만의 기록을 쓸 수 있습니다. 각자의 기록은 본인만 볼 수 있어요 (firestore.rules로 강제).

## 로컬에서 확인하기

Firebase 연결 전에도 그냥 `index.html`을 열어서 UI는 바로 확인할 수 있어요 (로컬 저장 모드).
