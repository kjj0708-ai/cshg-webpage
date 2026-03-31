# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

초실행관 퍼스널브랜드 허브 페이지. 인천 서구청 도시주택국장 34년 공직 경험 + AI 활용 콘텐츠 채널.

단일 `index.html` 파일로 구성된 정적 사이트. 빌드 도구 없음.

## 로컬 실행

```bash
node -e "
const http = require('http'), fs = require('fs'), path = require('path');
const dir = 'C:/Users/김종진/Desktop/vibecoding/cshg-webpage';
http.createServer((req,res)=>{
  const file = path.join(dir, req.url==='/'?'index.html':req.url);
  fs.readFile(file,(err,data)=>{err?res.writeHead(404)&&res.end():res.writeHead(200)&&res.end(data)});
}).listen(8787, ()=>console.log('http://localhost:8787'));
"
```

또는 `index.html`을 브라우저에서 직접 열기.

## 파일 구조

```
index.html        — HTML + CSS + JS 전체 (단일 파일)
logo.png.png      — 초실행관 로고 (Base64로 index.html 내장됨)
.claude/
  launch.json     — npx serve 서버 설정 (port 3000, 다른 프로젝트와 충돌 주의)
```

## 아키텍처

`index.html` 한 파일 안에 모두 포함:

- **CSS 변수** (`--navy`, `--gold`, `--font-head` 등) — 색상·폰트를 변경할 때 `:root` 블록만 수정
- **섹션 순서**: NAV → HERO → CREDIBILITY BAR → VALUE CARDS → CONTENT SHOWCASE → ABOUT/TIMELINE → SOCIAL PROOF → FINAL CTA → FOOTER
- **폰트**: `Pretendard` (헤딩, font-weight 800) + `Noto Sans KR` (본문) — 두 폰트 모두 CDN 의존
- **로고**: `logo.png.png` 파일을 Base64 data URI로 HTML에 직접 내장 — 외부 파일 참조 없음
- **애니메이션**: `IntersectionObserver`로 `.fade-up` 요소 진입 시 표시, 숫자 카운터, Hero 타이핑 효과

## 주요 수정 포인트

| 항목 | 위치 |
|---|---|
| 색상 테마 | `:root` CSS 변수 블록 |
| Hero 헤드라인 | `<h1 class="hero-title">` |
| Credibility Bar 숫자 | `data-target="34"` 등 counter 속성 |
| YouTube URL | `href="https://www.youtube.com/@cshg"` (전체 replace 권장) |
| 카카오채널 URL | `href="https://pf.kakao.com/_cshg"` |
| 영상 카드 | `#videoRow` 내 `.video-card` 요소들 |
| 로고 교체 | node로 Base64 재인코딩 후 `src="data:image/png;base64,..."` 일괄 치환 |

## 로고 교체 방법

새 로고 파일로 교체할 때:
```bash
node -e "
const fs = require('fs');
const b64 = fs.readFileSync('새로고.png').toString('base64');
let html = fs.readFileSync('index.html', 'utf8');
html = html.replace(/src=\"data:image\/png;base64,[^\"]+\"/g, 'src=\"data:image/png;base64,' + b64 + '\"');
fs.writeFileSync('index.html', html);
"
```

## 배포

Netlify 드래그앤드롭: `index.html` 파일 하나만 업로드하면 됨.
