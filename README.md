# 세입자 문서 키트 (Tenant Document Kit)

주택임대차 관련 서류를 스스로 준비할 수 있도록 만든 정적 웹 도구입니다.
모든 계산과 문서 초안 생성이 브라우저 안에서만 이루어지며, 입력한 내용은 어디에도 전송·저장되지 않습니다.
페이지 방문 통계만 Google Analytics(GA4)로 수집되며, 푸터에 이 사실을 밝혀 두었습니다.

## 제공 기능

- **통지기한 계산**: 계약갱신요구(만료 6개월~2개월 전), 갱신거절(만료 6개월 전까지), 임대차 종료 통지, 보증금 반환 기한 등 주택임대차보호법상 기한을 날짜로 계산
- **문서 초안 생성**: 계약갱신요구서, 갱신거절 통지서, 보증금 반환 내용증명, 임차권등기명령 신청 안내서
- **복사·인쇄**: 초안을 복사하거나 인쇄/PDF로 저장

## 사용 방법

`index.html`을 브라우저로 열면 바로 사용할 수 있습니다. 별도 서버나 설치가 필요 없습니다.

- 배포 주소: https://gidon0616.github.io/tenant-doc-kit/

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 도구 전체(HTML·CSS·JS 한 파일, 외부 의존성은 GA4 스크립트뿐) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리를 건너뛰기 위한 빈 파일 |

## 주의

이 도구가 만들어 주는 문서는 참고용 초안입니다. 법적 효력이 다투어질 수 있는 사안은 변호사나 대한법률구조공단(국번없이 132) 등 전문가의 확인을 받으세요.

## 라이선스

개인용으로 공개합니다.

## 사이트 구성 (2026-12-15 추가)

| 파일 | 설명 |
| --- | --- |
| `index.html` | 도구 본체 + 메인 페이지 가이드 섹션(5개 아코디언) |
| `guides/` | 유입용 가이드 글 5편 + 목록 페이지 |
| `assets/guide.css` | 가이드 페이지 공용 스타일 |
| `robots.txt`, `sitemap.xml` | 검색엔진 수집용 |

### 분석·검색 등록

- Google Analytics 4: 계정 `이기돈` / 속성 `세입자 문서 키트` / 측정 ID **G-GWTRDWBTHV** (gtag.js를 각 페이지 `<head>`에 삽입)
- Google Search Console: URL 접두어 `https://gidon0616.github.io/tenant-doc-kit/`, HTML 태그 확인
- 네이버 서치어드바이저: 사이트 등록 후 확인 태그 반영

### 가이드 글

- `guides/gaengsin-yogu.html` — 계약갱신요구권 통보 기간(6개월~2개월 전)과 방법
- `guides/muksijeok-gaengsin.html` — 묵시적 갱신 계약의 3개월 해지
- `guides/naeyong-jeungmyeong.html` — 인터넷우체국 내용증명 규격(A4 여백 20/40/15mm)과 발송
- `guides/5-percent-sanghan.html` — 전월세 5% 상한 계산과 적용 범위
- `guides/imchagwon-deunggi.html` — 보증금 반환과 임차권등기명령 순서
