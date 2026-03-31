# AI 개인 브랜딩 모바일 랜딩 페이지

실무 AI 협업·생산성을 소개하는 **단일 HTML** 모바일 중심 랜딩 페이지입니다. HTML, CSS, JavaScript가 `index.html` 한 파일에 포함되어 있습니다.

## 구성

- **히어로**: 프로필 영역, 핵심 메시지, 커피챗 CTA
- **주요 협업 분야**: AI 워크 스마트 / AI 동료 만들기 / AI 데이터 인사이트 (카드 3개, 스크롤 시 등장 애니메이션)
- **About**: 타겟 소개 및 해시태그
- **하단 CTA**: 커피챗 재강조
- **Footer**: 저작권 문구

커피챗 버튼은 Google Forms로 연결되며 새 탭에서 열립니다.

## 수정 시 참고

| 항목 | 위치 |
|------|------|
| 이름·직함·본문 | `index.html` 내 해당 텍스트 |
| 프로필 아바타 | `.avatar` 블록 (현재 이니셜 "AI") |
| 커피챗 URL | `hero-cta`, `cta-button` 링크의 `href` |
| 색상 | `<style>` 안 (`#FF7043`, `#FFF3E0` 등) |

## 기술 스택

- HTML5, CSS3, JavaScript (Vanilla)
- 폰트: [Google Fonts — Noto Sans KR](https://fonts.google.com/noto/specimen/Noto+Sans+KR)

## 라이선스

개인 브랜딩 용도에 맞게 자유롭게 수정·배포하세요.
