# **Alive Check (살았냐?)**

하루에 한 번, 사용자의 생존을 확인하고 응답이 없을 시 비상 연락처로 알림을 보내는 웹 애플리케이션입니다.

## **📂 디렉토리 구조**

프로젝트 폴더 안에 아래 3개 파일이 있어야 합니다.

alive-check-app/  
├── index.html       (메인 앱 코드)  
├── manifest.json    (앱 설치 설정 파일)  
├── sw.js            (오프라인 지원 서비스 워커)  
└── README.md        (설명서)

## **🚀 배포 방법 (무료)**

이 앱은 정적(Static) 웹사이트이므로 서버가 필요 없습니다. 아래 3가지 방법 중 하나를 선택하세요.

### **방법 1: Vercel (추천 \- 가장 빠름)**

1. **GitHub**에 이 코드를 올립니다.  
2. [Vercel](https://vercel.com)에 로그인하고 \*\*"Add New Project"\*\*를 클릭합니다.  
3. GitHub 레포지토리를 선택하고 \*\*"Deploy"\*\*를 누릅니다.  
4. 설정은 아무것도 건드릴 필요가 없습니다. 1분 안에 배포됩니다.

### **방법 2: Netlify (GitHub 없이 가능)**

1. alive-check-app 폴더를 준비합니다 (위의 3개 파일 포함).  
2. [Netlify Drop](https://app.netlify.com/drop) 사이트로 이동합니다.  
3. 폴더 전체를 브라우저 창으로 **드래그 앤 드롭** 합니다.  
4. 즉시 배포되어 URL이 생성됩니다.

### **방법 3: GitHub Pages**

1. GitHub 레포지토리를 만들고 위 파일들을 업로드합니다.  
2. 레포지토리 상단 메뉴 **Settings** \-\> 좌측 **Pages** 클릭.  
3. **Source**를 Deploy from a branch로 선택하고, Branch를 main (또는 master), 폴더를 / (root)로 설정 후 Save.  
4. 약 5분 뒤에 https://\[아이디\].github.io/\[레포지토리명\] 주소로 배포됩니다.

## **📱 스마트폰에 설치하기 (PWA)**

배포된 주소를 모바일 브라우저(Chrome, Safari)로 엽니다.

* **iPhone (Safari):** 공유 버튼 \-\> '홈 화면에 추가'  
* **Android (Chrome):** 메뉴 \-\> '앱 설치' 또는 '홈 화면에 추가'

이렇게 하면 주소창 없이 네이티브 앱처럼 실행됩니다.