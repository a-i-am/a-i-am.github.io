---
title: "첫 포스트"
date: 2026-04-01 00:00:00 +0900
categories: [TIL, Blog]
tags: [github-pages, jekyll, chirpy]
---

## 오늘 한 것

- GitHub Pages + Jekyll Chirpy 테마로 블로그 세팅 완료
- 로컬 환경(Git + VS Code) 세팅

## 작동 원리

마크다운 파일을 작성하고 git push하면:

1. GitHub Actions가 자동으로 Jekyll 빌드 실행
2. `.md` 파일이 HTML로 변환됨
3. GitHub Pages가 변환된 파일을 서빙

내 PC가 꺼져 있어도 사이트는 24시간 살아있음.

## 참고

- [Chirpy 테마 공식 문서](https://chirpy.cotes.page)