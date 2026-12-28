# my_website

IT 컨설턴트의 자기소개와 IT·Biz 기록을 담는 블로그입니다.

블로그 주소: https://autumn-y.github.io/my_website/

## 글 쓰는 법

`_posts` 폴더에 `YYYY-MM-DD-글제목.md` 파일을 만들고 `main` 브랜치에 올립니다.

```markdown
---
title: "글 제목"
date: 2026-12-28 10:00:00 +0900
categories: [IT]   # 또는 [Biz]
tags: [컨설팅]
---

본문
```

## 고치는 곳

| 내용 | 파일 |
|---|---|
| 블로그 이름, 한 줄 소개 | `_config.yml` |
| 자기소개·이력 | `_tabs/about.md` |
| 색, 글꼴, 움직임 | `assets/css/jekyll-theme-chirpy.scss` |

---

[Jekyll](https://jekyllrb.com/)과 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마(MIT License)로 만들었습니다.
