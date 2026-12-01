# 우리집 냉장고

집에 있는 식재료와 생활용품의 재고·유통기한을 둘이 함께 관리하는 웹앱입니다.

- 주소: https://jerome-s2.github.io/our-fridge/
- 휴대폰 브라우저에서 주소를 열고 "홈 화면에 추가"를 하면 앱처럼 쓸 수 있습니다.
- 데이터와 로그인은 Firebase(Firestore, Google 로그인)를 쓰고, 등록된 구글 계정만 읽고 쓸 수 있습니다.
- `main` 브랜치에 올리면 GitHub Pages로 자동 배포됩니다.

## 파일

- `index.html`: 앱 전체 (화면, 동작)
- `sw.js`: 오프라인 대비와 새 버전 반영
- `manifest.webmanifest`, `icons/`: 홈 화면 설치용 정보와 아이콘
