# 📝 PDF CBT OMR — 기출문제 자동 채점기

**PDF 기출문제(컴활 1·2급, 정보처리기사 등)를 올리면 답지 페이지를 자동으로 숨기고, 왼쪽 시험지 + 오른쪽 OMR 카드로 풀어 자동 채점·과락 판정·오답 다시 풀기까지 해 주는 단일 HTML 웹앱입니다.**

A single-file web app that turns any exam PDF into a CBT practice test: it hides the answer-key page automatically, shows the exam paper on the left and an OMR card on the right, and grades your answers with per-subject scores and a fail check. Everything runs inside your browser — no server, no upload, no data leaves your device.

## 🔗 저장소 / Repository

- GitHub: **https://github.com/Doooodo/pdf-cbt-auto** (공개 저장소 / public)
- 라이브 데모: **https://doooodo.github.io/pdf-cbt-auto/** — GitHub Pages(`main` 브랜치)로 배포되어 바로 열 수 있습니다.
  - Live demo: **https://doooodo.github.io/pdf-cbt-auto/** (served via GitHub Pages from `main`)
- 로컬에서 쓰고 싶다면 `index.html`을 내려받아 브라우저에서 열어도 됩니다. (Tailwind CSS·PDF.js는 CDN에서 불러오므로 인터넷 연결은 필요합니다.)

## ✨ 주요 기능 / Features

- **답지 자동 숨김 (Automatic answer-key hiding)** — 마지막 페이지의 정답표를 자동으로 인식해 정답을 저장하고, 시험 중에는 해당 페이지를 화면에서 숨깁니다.
- **답지 수동 설정 (Manual answer-key setup)** — 자동 인식이 안 될 때를 위해 세 가지 방법을 제공합니다.
  1. 별도 답지 PDF 업로드
  2. 현재 PDF에서 답지 페이지 직접 지정 (예: `7` 또는 `7,8`)
  3. 정답 번호 직접 붙여넣기 (예: `132324…` 또는 `1.1 2.3 3.2`)
- **실전 CBT 환경 (CBT-style workspace)** — 왼쪽 시험지 + 오른쪽 OMR 카드, 타이머, 헷갈리는 문제 ★ 북마크, 패널 경계 드래그로 너비 조절, 모바일에서는 탭 전환.
- **과목별 자동 채점 (Per-subject grading)** — 과목 구성 프리셋(컴활 1급 1·2·3과목 각 20문항, 컴활 2급 1·2과목 각 20문항, 단일 과목, 사용자 지정)으로 채점하고 **과락(40점) / 평균 60점 합격 판정**을 합니다.
- **합격·과락 기준 개인 설정 (Custom pass / fail rules)** — `설정` 모달에서 합격 기준(기본 60점)·과락 기준(기본 40점)을 1~100점 사이로 바꾸거나 각각 끌 수 있습니다(둘 다 끄면 합격·불합격·과락 없이 `채점 완료`만 표시).
- **오답 다시 풀기 (Retry wrong answers)** — 틀린 문제만 보고 다시 풀 수 있습니다. (`오답만 보기`, `답지 페이지 열기`)
- **오답 정리 복사 · .txt 저장 (Copy / export wrong answers)** — 채점 결과 리포트의 `📋 오답 복사` / `💾 오답 .txt 저장` 버튼으로 틀린 문제(미선택 포함)의 번호 · 내 답 · 정답을 번호순으로 복사하거나 `오답정리_{파일명}.txt`(UTF-8)로 내려받습니다. `오답만 보기` 화면 상단의 `📋 복사` / `💾 .txt` 스트립에서도 바로 내보낼 수 있으며, 만점(오답 0문항)이면 축하 안내만 표시합니다.
- **다크 모드 (Dark mode)** — 라이트/다크 테마 전환, 선택한 테마는 브라우저에 저장됩니다.
- **원클릭 샘플 체험 (One-click sample)** — 업로드할 PDF가 없어도 랜딩 페이지의 `🎯 샘플 기출로 바로 체험하기 (6문항)` 버튼으로 `sample-exam.pdf`(직접 만든 창작 샘플 6문항 · 정답표 포함)를 불러와 답지 자동 인식·숨김·채점을 바로 체험할 수 있습니다.
- **100% 클라이언트 사이드 (100% client-side)** — PDF 파싱·채점 모두 브라우저 안에서 수행하며 어떤 파일도 서버로 전송하지 않습니다.

## 🛠 기술 스택 / Tech Stack

- Single HTML (`index.html`)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 (CDN)
- Pure JavaScript — 빌드 도구·프레임워크 없음

## 🚀 사용법 / Usage

1. 라이브 데모(**https://doooodo.github.io/pdf-cbt-auto/**)를 열거나, `index.html`을 내려받아 브라우저에서 연다.
2. 시험지 PDF를 끌어다 놓거나 선택한다. (정답표가 마지막 페이지에 있으면 자동으로 인식·숨김 처리)
3. 오른쪽 OMR 카드에 답을 누르고, 채점 버튼으로 과목별 점수와 합격 여부를 확인한다.
4. 틀린 문제만 다시 풀고 싶으면 `오답만 보기`를 누른다. 답지가 궁금하면 `답지 페이지 열기`로 확인한다.

## 🐛 최근 수정 / Recent Fix

- **오답 복사·TXT 저장 추가** — 채점 리포트 모달에 `📋 오답 복사`(클립보드 API, 실패 시 textarea fallback) / `💾 오답 .txt 저장`(UTF-8 Blob + `<a download>`) 버튼을 추가하고, `오답만 보기` 중에는 OMR 상단 스트립에서도 같은 기능을 제공합니다. 재도전 중 재채점 전에는 보관 중인 원본 결과를 기준으로 내보냅니다.
- **합격/과락 기준 개인 설정 추가** — `설정` 모달의 `과락 40점 / 평균 60점 적용` 체크박스를 **합격 기준 / 과락 기준** 2칸(사용 토글 + 점수 입력, 끄면 `판정 안 함`)으로 교체했습니다. 채점 후 설정을 바꾸면 성적표·상단 배너가 즉시 다시 계산됩니다.

- **데스크톱 반응형 패널 버그 수정** — `오답만 보기` / `답지 페이지 열기`를 클릭할 때 데스크톱에서 반대편 패널이 숨겨지던 문제를 고쳤습니다.
  - `switchMobileTab()`에 데스크톱 가드(`if (window.innerWidth >= 1024) return;`) 추가
  - `#pdfPanel`에 `lg:flex` 클래스 추가

## 📄 라이선스 / License

개인 학습용 자유 사용. / Free to use for personal study.
