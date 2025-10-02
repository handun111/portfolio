# 📱 모던 포트폴리오 웹사이트

HTML, CSS, 바닐라 JavaScript로 제작된 반응형 개인 포트폴리오 웹사이트입니다.

## ✨ 주요 기능

### 🎨 디자인
- 모던하고 깔끔한 UI/UX
- 그라디언트 색상과 부드러운 애니메이션
- 다크/라이트 테마에 어울리는 색상 팔레트
- Glassmorphism 효과를 활용한 네비게이션

### 📱 반응형 디자인
- PC, 태블릿, 모바일 모든 기기에서 최적화
- 768px 이하에서 햄버거 메뉴로 전환
- 유연한 그리드 레이아웃
- 터치 친화적인 인터페이스

### 🎯 주요 섹션

#### 1. 네비게이션
- 고정 상단 네비게이션 바
- 스크롤 시 그림자 효과
- 모바일 햄버거 메뉴
- 현재 섹션 하이라이트

#### 2. 히어로 섹션
- 눈에 띄는 히어로 이미지
- 애니메이션 효과
- CTA(Call-to-Action) 버튼
- 그라디언트 텍스트 효과

#### 3. 프로젝트 섹션
- 3개의 프로젝트 카드
- 호버 시 확대 효과
- 기술 스택 태그
- SVG 그라디언트 이미지

#### 4. Contact 폼
- 폼 유효성 검증
- 실시간 피드백
- 이메일 형식 체크
- 성공/에러 알림 시스템

### 🚀 JavaScript 기능
- **스무스 스크롤**: 부드러운 페이지 내 네비게이션
- **폼 검증**: 실시간 입력값 검증
- **Intersection Observer**: 스크롤 애니메이션
- **모바일 메뉴**: 반응형 네비게이션
- **알림 시스템**: 사용자 피드백
- **패럴랙스 효과**: 히어로 섹션 동적 효과
- **디바운싱**: 스크롤 이벤트 최적화

## 🛠 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 
  - CSS Variables
  - Flexbox & Grid
  - Animations & Transitions
  - Media Queries
- **JavaScript (ES6+)**:
  - DOM Manipulation
  - Event Listeners
  - Intersection Observer API
  - Form Validation

## 📦 파일 구조

```
portfolio/
│
├── index.html          # 메인 HTML 파일
├── styles.css          # 스타일시트
├── script.js           # JavaScript 파일
└── README.md           # 프로젝트 문서
```

## 🚀 사용 방법

1. **프로젝트 다운로드**
   ```bash
   git clone [repository-url]
   cd portfolio
   ```

2. **실행**
   - `index.html` 파일을 웹 브라우저로 열기
   - 또는 로컬 서버 사용:
   ```bash
   # Python 3 사용
   python -m http.server 8000
   
   # Node.js의 http-server 사용
   npx http-server
   ```

3. **브라우저에서 확인**
   - 브라우저에서 `http://localhost:8000` 접속

## 🎨 커스터마이징

### 색상 변경
`styles.css` 파일의 CSS Variables를 수정:

```css
:root {
    --primary-color: #667eea;      /* 주요 색상 */
    --secondary-color: #764ba2;    /* 보조 색상 */
    --accent-color: #f093fb;       /* 강조 색상 */
    /* ... */
}
```

### 콘텐츠 수정
`index.html` 파일에서 다음 내용을 수정:
- 히어로 섹션의 제목과 설명
- 프로젝트 카드 내용
- Contact 정보 (이메일, 전화번호, 위치)

### 프로젝트 추가
프로젝트 섹션에 새로운 카드 추가:

```html
<article class="project-card">
    <div class="project-image">
        <!-- 이미지 또는 SVG -->
    </div>
    <div class="project-content">
        <h3 class="project-title">프로젝트 제목</h3>
        <p class="project-description">프로젝트 설명</p>
        <div class="project-tags">
            <span class="tag">기술1</span>
            <span class="tag">기술2</span>
        </div>
        <a href="#" class="project-link">자세히 보기 →</a>
    </div>
</article>
```

## 📱 반응형 브레이크포인트

- **Desktop**: > 768px
- **Tablet**: 481px - 768px
- **Mobile**: < 480px

## 🌟 주요 특징

### 성능 최적화
- 디바운싱으로 스크롤 이벤트 최적화
- CSS 애니메이션 활용 (GPU 가속)
- 최소한의 JavaScript 사용

### 접근성
- 시맨틱 HTML 태그 사용
- ARIA 레이블 적용
- 키보드 네비게이션 지원
- 적절한 색상 대비

### SEO
- 메타 태그 최적화
- 의미있는 HTML 구조
- 빠른 로딩 속도

## 🔧 브라우저 지원

- Chrome (최신 버전)
- Firefox (최신 버전)
- Safari (최신 버전)
- Edge (최신 버전)
- 모바일 브라우저

## 📝 라이센스

이 프로젝트는 자유롭게 사용, 수정, 배포할 수 있습니다.

## 🤝 기여

개선 사항이나 버그를 발견하시면 이슈를 등록하거나 풀 리퀘스트를 보내주세요!

## 📞 문의

프로젝트에 대한 질문이나 제안사항이 있으시면 연락주세요.

---

Made with ❤️ by [Your Name]

