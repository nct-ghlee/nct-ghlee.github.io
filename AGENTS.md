# AGENTS.md

이 저장소는 [Hugo](https://gohugo.io)로 만든 개인 블로그입니다.
이 문서는 코딩 에이전트가 이 저장소에서 작업할 때 따라야 할 규칙을 정리한 것입니다.

## 프로젝트 개요

- **정적 사이트 생성기**: Hugo extended v0.172.2 (SCSS 처리에 extended 필요)
- **테마**: [PaperMod](https://github.com/adityatelange/hugo-PaperMod) — `themes/PaperMod` git submodule
- **주 용도**: 개인 블로그 (기술 글, 메모, 프로필)
- **기본 언어**: 한국어 (`ko`)
- **배포**: 정적 파일(`public/`)을 호스팅에 업로드 (아직 미설정)

## 디렉터리 구조

```
.
├── hugo.toml          # 사이트 설정 (baseURL, 테마, 메뉴, 파라미터)
├── archetypes/        # 새 콘텐츠의 front matter 템플릿
├── assets/            # 빌드 파이프라인을 거치는 CSS/JS/이미지
├── content/           # 마크다운 원문 (실제 글)
│   ├── posts/         # 블로그 글
│   └── about.md       # 단일 페이지
├── layouts/           # 템플릿 오버라이드 (테마보다 우선)
├── static/            # 가공 없이 그대로 복사되는 파일 (favicon, robots.txt 등)
├── themes/            # 테마 (git submodule 또는 Hugo Module)
└── public/            # 빌드 산출물 — 커밋하지 않음
```

## 자주 쓰는 명령

```bash
# 로컬 개발 서버 (초안 포함, 라이브 리로드)
# --disableFastRender 필수: 끄지 않으면 data/ 변경이 화면에 반영되지 않는다
hugo server -D --disableFastRender

# 특정 포트로 실행
hugo server -D -p 1314

# 프로덕션 빌드 (public/ 생성)
hugo --minify

# 새 글 생성
hugo new content/posts/my-post.md

# 설정 확인 / 문제 진단
hugo config
hugo --printPathWarnings
```

## 콘텐츠 작성 규칙

### 파일명

- 영문 소문자 + 하이픈만 사용: `hugo-blog-setup.md`
- 한글 파일명은 URL이 깨질 수 있으므로 쓰지 않음
- 제목은 front matter의 `title`에 한글로 작성

### Front matter (TOML)

```toml
+++
title = "글 제목"
date = 2026-01-01T10:00:00+09:00
draft = true
tags = ["hugo", "blog"]
categories = ["개발"]
description = "검색 결과와 SNS 미리보기에 쓰이는 1~2문장 요약"
+++
```

- 새 글은 **항상 `draft = true`로 시작**한다. 사용자가 발행을 명시적으로 요청하지 않으면 `false`로 바꾸지 않는다.
- `date`는 타임존(`+09:00`)을 포함한다.
- `tags`는 소문자 영문, `categories`는 한글로 통일한다.
- 기존 글의 `date`나 URL(`slug`)은 임의로 바꾸지 않는다 — 링크가 깨진다.

### 본문

- 최상위 제목(`#`)은 쓰지 않는다. front matter의 `title`이 H1 역할을 한다. 본문 소제목은 `##`부터 시작.
- 이미지는 글과 같은 디렉터리에 두는 page bundle 방식을 선호한다:
  ```
  content/posts/my-post/
  ├── index.md
  └── diagram.png
  ```
  참조는 `![설명](diagram.png)`처럼 상대 경로로 한다.
- 코드 블록에는 언어를 반드시 명시한다 (` ```bash `, ` ```go `).
- 목록 중간 요약(`<!--more-->`)으로 요약 끊김 위치를 지정할 수 있다.

## Golden Kubestronaut 연재

이 블로그의 주 연재는 CNCF 전체 자격증 취득기다.

- **자격증 목록·진행 상태는 `data/certs.yaml`이 유일한 출처다.** 글 본문이나 템플릿에
  자격증 목록을 하드코딩하지 않는다. CNCF가 자격증을 추가하면 이 파일에 항목만 넣는다.
- 진행 현황 표는 `layouts/shortcodes/cert-progress.html`이 렌더링한다.
  ```
  cert-progress                      → 전체 표
  cert-progress group="kubestronaut" → 특정 그룹만
  cert-progress compact="true"       → 진행률 바만
  ```
- 자격증 후기 글은 `cert` archetype을 쓴다. 공통 형식이 유지돼야 연재의 가치가 생긴다.
  ```bash
  hugo new content/posts/golden-kubestronaut/01-kcna/index.md --kind cert
  ```
- 후기 글에는 **응시 시점의 시험 버전**(쿠버네티스 버전, 출제 범위 개정일)을 반드시 적는다.
  버전이 빠르게 바뀌어 이 정보가 없으면 글이 금방 쓸모없어진다.
- 시험 요건·자격증 목록은 추측하지 말고
  [CNCF 공식 자격증 페이지](https://www.cncf.io/training/certification/)에서 확인한다.
  서드파티 요약 사이트는 숫자가 틀린 경우가 있다.

## 에이전트 작업 규칙

### 해도 되는 것

- `content/` 아래 글 작성·수정
- `layouts/`, `assets/` 템플릿·스타일 수정
- `hugo.toml` 설정 변경 (변경 내용을 사용자에게 설명할 것)
- `hugo --minify`로 빌드가 깨지지 않는지 검증

### 하기 전에 확인할 것

- **글 발행** (`draft = true` → `false`)
- **기존 글 삭제 또는 URL 변경**
- **테마 교체·업그레이드** — 커스터마이징이 깨질 수 있음
- **배포 명령 실행** (외부에 공개되는 작업)
- `baseURL` 변경

### 하지 말 것

- `public/`, `resources/_gen/` 디렉터리를 직접 수정하거나 커밋 — 빌드 산출물이다.
- `themes/` 내부 파일 직접 수정 — 같은 경로의 파일을 `layouts/`에 만들어 오버라이드한다.
- 사용자의 글 내용을 요청 없이 "개선"하거나 문체를 바꾸는 것.
- 개인정보(이메일, 실명, 비공개 메모)를 커밋이나 외부 요청에 포함하는 것.

## 검증

변경 후에는 아래를 확인한다.

```bash
hugo --minify          # 빌드 성공 여부
hugo server -D         # 로컬에서 렌더링 확인
```

빌드 경고(누락된 레이아웃, 깨진 shortcode, 참조 실패)는 무시하지 말고 사용자에게 보고한다.

페이지가 보이지 않을 때는 아래를 순서대로 확인한다.

```bash
# 글이 실제로 생성됐는지 (draft 포함)
hugo --minify -D && ls public/posts/<경로>/

# 사이트가 인식한 전체 페이지 목록
hugo list all        # draft·future 포함
hugo list drafts
hugo list future     # 미래 날짜로 제외된 글
```

## 겪은 함정 (재발 방지)

### 미래 날짜로 글이 조용히 사라진다

`buildFuture = false`라서 `date`가 **현재 시각보다 조금이라도 미래면** 해당 글이 빌드에서
제외된다. 에러도 경고도 나오지 않아 원인을 찾기 어렵다. 같은 날짜라도 시:분까지 비교한다.

글을 새로 만들 때는 시각을 임의로 적지 말고 현재 시각을 넣는다.

```bash
# archetype이 자동으로 처리해 주지만, 직접 쓸 때는 이렇게 확인
date '+%Y-%m-%dT%H:%M:%S%:z'

# 미래 날짜로 빠진 글이 있는지
hugo list future
```

### `hugo server` 실행 중 프로젝트 안에 임시 파일을 만들지 않는다

워처가 돌고 있을 때 파일을 만들고 바로 지우면 Hugo 증분 재빌드가
`panic: nil walk context`로 죽는다 (v0.172.2에서 확인). 서버만 죽고 정적 빌드는 멀쩡해서
증상이 "모든 페이지가 응답 없음(curl 000)"으로 나타난다.

템플릿·경로를 실험할 일이 있으면 **스크래치 디렉터리에서 별도 사이트를 만들어** 테스트한다.
프로젝트 안에서 해야 한다면 서버를 먼저 멈춘다.

### `pkill -f 'hugo server'`는 자기 자신을 죽인다

`-f`는 전체 명령줄을 매칭하므로, 서버를 재시작하는 셸 명령줄에 `hugo server` 문자열이
들어 있으면 그 셸까지 같이 종료된다 (SIGTERM, exit 143). 프로세스 이름으로 정확히 매칭한다.

```bash
pkill -x hugo        # O
pkill -f 'hugo server'   # X — 재시작 명령 자신도 매칭됨
```

### 렌더링 검증 시 `grep -c`를 쓰지 않는다

`hugo --minify`의 출력은 전체가 한 줄이라 `grep -c`는 항상 0 또는 1만 반환한다.
개수를 세려면 `grep -o ... | wc -l`을 쓴다. 또 minify가 속성 따옴표를 제거하므로
(`class="x"` → `class=x`) 따옴표를 포함한 패턴은 매칭되지 않는다.

### `data/` 수정이 개발 서버에 반영되지 않는다

`hugo server`의 기본 Fast Render Mode는 변경된 콘텐츠 파일에 해당하는 페이지만
다시 그린다. `data/certs.yaml`을 고쳐도 그 데이터를 쓰는 페이지가 갱신되지 않아
"변경이 안 먹는다"고 오판하기 쉽다. 이 블로그는 데이터 주도 구조이므로 **항상 끄고 띄운다.**

```bash
hugo server -D --disableFastRender
```

판단이 애매하면 개발 서버 대신 `hugo --minify -D` 후 `public/`을 직접 확인한다.
정적 빌드는 Fast Render의 영향을 받지 않는다.

### 개발 서버와 프로덕션 빌드의 HTML이 다르다

`hugo server`는 minify하지 않는다. 따라서 `curl localhost:1313`으로 검증한 패턴이
`public/`의 결과와 다를 수 있다. 출력 형태에 의존하는 검증은 양쪽 모두 확인한다.

## 배포

GitHub Pages 사용자 사이트(`<username>.github.io`)로 배포한다.
워크플로는 `.github/workflows/hugo.yml`이고 `main` 브랜치 push 시 자동 실행된다.

핵심 사항:

- 배포 빌드는 `hugo --minify --gc`로 **초안을 포함하지 않는다.** 글을 발행하려면
  `draft = false`로 바꿔야 한다. 이 변경은 **사용자 확인을 받고** 한다.
- 워크플로가 `--baseURL "${{ steps.pages.outputs.base_url }}/"`로 baseURL을 덮어쓴다.
  따라서 `hugo.toml`의 `baseURL`은 로컬 프로덕션 빌드에만 영향을 준다.
- 테마가 submodule이므로 checkout에 `submodules: recursive`가 **반드시** 있어야 한다.
  빠지면 `themes/PaperMod`가 비어서 레이아웃을 찾지 못하고 빌드가 실패한다.
- `HUGO_VERSION`은 워크플로에 고정되어 있다. 올릴 때는 로컬에서 같은 버전으로
  먼저 빌드를 확인한 뒤 바꾼다.
- `public/`은 커밋하지 않는다. Actions가 아티팩트로 직접 업로드한다.

저장소 최초 설정 (1회):

1. 저장소 이름을 `<username>.github.io`로 생성
2. Settings → Pages → Build and deployment → Source를 **GitHub Actions**로 변경
3. `main`에 push

배포 상태는 Actions 탭에서 확인한다. 배포 명령을 에이전트가 직접 실행하지 않는다.

## 커밋 메시지

```
post: Hugo 블로그 초기 설정 글 추가
layout: 글 목록에 태그 표시
config: baseURL을 커스텀 도메인으로 변경
fix: 코드 블록 가로 스크롤 깨짐 수정
chore: 테마 서브모듈 업데이트
```

접두사: `post`(콘텐츠), `layout`(템플릿), `style`(CSS), `config`(설정), `fix`, `chore`

## 환경 메모

- Hugo 바이너리는 `~/.local/bin/hugo`에 설치되어 있다 (GitHub 릴리스의 extended 빌드).
  시스템 패키지(apt)로 설치된 것이 아니므로 업그레이드도 같은 방식으로 한다.
- 테마는 git submodule이다. 클론 직후에는 초기화가 필요하다:
  ```bash
  git submodule update --init --recursive
  ```
- `hugo.toml` 주의사항:
  - 언어 설정 키는 `locale`이다. `languageCode`는 Hugo 0.158에서 deprecated 되었다.
  - `hasCJKLanguage = true`가 있어야 한국어 글자 수/요약 길이가 올바르게 계산된다.
  - 페이지네이션은 `[pagination] pagerSize`다. 구 `paginate` 키는 쓰지 않는다.
  - 검색 기능은 `[outputs] home`의 `JSON`과 `content/search.md`(`layout = "search"`)가
    함께 있어야 동작한다. 둘 중 하나라도 빠지면 검색 페이지가 비어 보인다.
  - `[taxonomies]`를 선언할 때는 `tag`·`category`도 같이 적어야 한다. 하나만 적으면
    나머지 기본 분류가 사라진다.
- 템플릿 작성 시 주의사항 (Hugo 최신 버전에서 실제로 걸린 것들):
  - 데이터 파일 접근은 `hugo.Data`다. `site.Data`는 0.156에서 **제거**되었다.
  - Go 템플릿 주석 `{{/* ... */}}` 안에 `*/`가 들어가면 주석이 조기 종료되어
    빌드가 깨진다. shortcode 사용법을 주석으로 쓸 때는 HTML 주석(`<!-- -->`)을 쓴다.
  - `return`은 partial에서만 동작한다. shortcode에서는 `if/else`로 분기한다.
- 본문 내 내부 링크는 `relref`를 쓴다. `ref`는 절대 URL을 만들어 현재 플레이스홀더인
  `baseURL`(`https://example.com`)이 그대로 노출된다.
- PaperMod 스타일 확장은 `assets/css/extended/` 에 CSS를 넣는다 (테마가 자동 병합).
  `themes/PaperMod` 내부는 수정하지 않는다.
- `baseURL`이 아직 `https://example.com/` 플레이스홀더다. 실제 도메인이 정해지면 교체해야
  RSS·sitemap·OpenGraph 링크가 올바르게 생성된다.
