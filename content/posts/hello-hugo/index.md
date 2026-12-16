+++
title = "Hugo로 블로그 시작하기"
date = 2026-12-13T16:00:00+09:00
draft = false
tags = ["hugo", "blog"]
categories = ["개발"]
description = "Hugo와 PaperMod 테마로 개인 블로그를 구성한 과정을 정리했습니다."
+++

이 블로그는 [Hugo](https://gohugo.io)와 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 테마로 만들었습니다. 정적 사이트라 서버가 필요 없고, 마크다운으로 쓴 글이 그대로 HTML이 됩니다. 글을 쓰면서 반복해 쓰게 되는 명령을 정리해 둡니다.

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
