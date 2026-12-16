+++
title = "Hugo로 블로그 시작하기"
date = 2026-12-13T16:00:00+09:00
draft = true
tags = ["hugo", "blog"]
categories = ["개발"]
description = "Hugo와 PaperMod 테마로 개인 블로그를 구성한 과정을 정리했습니다."
+++

첫 글입니다. 이 파일은 글 작성 형식을 보여주기 위한 예시이며, 현재 `draft = true` 상태라 발행되지 않습니다.

<!--more-->

## 로컬에서 미리보기

초안을 포함해서 개발 서버를 띄웁니다.

```bash
hugo server -D
```

브라우저에서 <http://localhost:1313> 으로 접속하면 됩니다.

## 새 글 만들기

```bash
hugo new content/posts/my-post/index.md
```

`archetypes/default.md`의 템플릿이 적용되어 front matter가 자동으로 채워집니다.

## 이미지 넣기

글과 이미지를 같은 디렉터리에 두는 page bundle 방식을 씁니다.

```text
content/posts/my-post/
├── index.md
└── screenshot.png
```

본문에서는 상대 경로로 참조합니다.

```markdown
![스크린샷 설명](screenshot.png)
```

## 발행하기

front matter의 `draft`를 `false`로 바꾸면 발행됩니다.

```toml
draft = false
```

이후 프로덕션 빌드로 `public/` 디렉터리를 생성합니다.

```bash
hugo --minify
```
