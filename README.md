# 🐾 블루 몸무게 기록 앱

블루(2023.6.23생, 엄마 우동이)의 몸무게를 기록하는 PWA 앱입니다.

## 📱 아이폰에 설치하는 방법

### 1단계: GitHub에 업로드 (무료, 5분)

1. **GitHub 계정** 만들기: https://github.com/signup
2. 새 저장소(Repository) 만들기
   - 오른쪽 상단 **+** → **New repository** 클릭
   - Repository name: `blue-weight` (원하는 이름)
   - **Public** 선택
   - **Create repository** 클릭
3. **Upload files** 클릭 → 이 폴더의 파일 6개를 모두 드래그하여 업로드
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-512.png`
   - `apple-touch-icon.png`
4. **Commit changes** 클릭

### 2단계: GitHub Pages 활성화

1. 저장소 **Settings** 탭 클릭
2. 왼쪽 메뉴 **Pages** 클릭
3. Source에서 **Deploy from a branch** 선택
4. Branch: **main** / **/ (root)** 선택 → **Save**
5. 1~2분 후 `https://본인아이디.github.io/blue-weight/` 에 배포됩니다

### 3단계: 아이폰에 설치

1. 아이폰 **Safari**로 위 URL 접속
2. 하단의 **공유 버튼(⎙)** 탭
3. **홈 화면에 추가** 탭
4. **추가** 탭
5. 홈 화면에 🐾 아이콘이 생깁니다!

## ✨ 기능

- 🐾 블루 프로필 (생일, 엄마 정보, 함께한 기간 자동 계산)
- ⚖️ 체중 기록 → 전회 대비 증감량(kg) + 증감률(%) 표시
- 🎯 목표 체중 설정 → 프로그레스 바 달성률
- 📊 추이 그래프 (최근 12회)
- 📈 최고/최저/평균 통계
- 📲 오프라인 사용 가능
- 💾 데이터는 기기에 안전하게 저장

## ⚠️ 참고

- **반드시 Safari**로 접속해야 홈 화면에 추가할 수 있습니다 (Chrome/카카오톡 브라우저 X)
- 데이터는 해당 기기의 브라우저에 저장됩니다
