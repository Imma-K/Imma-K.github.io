# Imma-K.github.io

개인 학술 홈페이지. <https://imma-k.github.io> 로 공개됨.

## 구조

| 파일 | 용도 |
|---|---|
| `index.html` | 사이트 전체. 내용과 디자인이 이 한 파일에 들어 있음 |
| `cv.html` | 웹 CV. 브라우저에서 ⌘P → PDF로 저장하면 A4 CV가 된다 |
| `photo.jpg` | 프로필 사진 (정사각형) |
| `ostrom.jpg` | Education 섹션 하단 기념 사진 |
| `.nojekyll` | GitHub이 Jekyll 빌드를 시도하지 않게 막는 빈 파일 (지우지 말 것) |

빌드 과정이 없다. `main`에 올라간 파일이 그대로 서비스된다.
의존성이 없으므로 몇 년을 방치해도 빌드가 깨질 일이 없다.

## 업데이트 방법

GitHub 웹에서 `index.html` → 연필 아이콘 → 수정 → **Commit changes**.
1~2분 뒤 사이트에 반영된다.

### 논문 추가

`<h3 class="sub">Journal Articles</h3>` 바로 아래에 블록 하나를 붙여넣고 내용만 바꾼다.

```html
<div class="pub">
  <div class="pub-title">논문 제목</div>
  <div class="pub-authors"><span class="me">Joongyong Koh</span></div>
  <div class="pub-venue"><cite>저널명</cite> 00(0): 00–00, 2027.</div>
  <div class="pub-links"><a href="https://doi.org/...">DOI</a></div>
</div>
```

### 소식 추가

`<ul class="news">` 맨 위에 한 줄.

```html
<li><span class="d">2027.03</span> 내용</li>
```

### 발표 추가

`<h2 class="section-title">Selected Presentations</h2>` 아래 목록 맨 위에 한 줄. 토론(discussant)은 여기 말고 News에 넣는다.

```html
<li><div class="what"><span class="t">발표 제목</span><span class="s">학회명</span></div><span class="when">2027</span></li>
```

### 소속 변경

머리 부분의 `<p class="role">` 줄을 고친다. 한 줄이 직함 하나다.

### 날짜

맨 아래 `Last updated ...` 한 줄을 같이 고쳐 둔다.

## 주의

- 이 저장소는 **공개(public)** 여야 한다. 무료 플랜에서 GitHub Pages는 공개 저장소에서만 동작한다.
- 저널에 따라 출판사 최종본(publisher PDF) 업로드를 금지한다. PDF를 올릴 때는 저널별 정책을 확인하고, 보통 accepted version만 올린다.
