# 강종호

Software Engineer

React와 TypeScript로 사용자 화면부터 데이터 동기화와 장애 대응까지 구현합니다.
현재 금융사 ICT운영부에서 PC와 가상 데스크톱 약 850대를 운영하고 있습니다.

[포트폴리오](https://developer-portfolio-seven-blue.vercel.app/) · [포트폴리오 PDF](https://developer-portfolio-seven-blue.vercel.app/assets/kang-jongho-portfolio.pdf) · [이력서 PDF](https://developer-portfolio-seven-blue.vercel.app/assets/kang-jongho-resume.pdf)

## 개인 프로젝트

### [한국사 한컷](https://scroll-seven-lovat.vercel.app/)

이동 중에 이어서 공부하는 한국사능력검정시험 모바일 웹입니다.

- 두 기기에서 동시에 저장해도 기록이 사라지지 않도록 서버의 최신 기록과 비교해 합칩니다.
- 로그아웃한 뒤에도 계정의 저장 카드가 보이던 문제를 저장 영역을 나눠 해결했습니다.

React, TypeScript, Supabase(PostgreSQL) · [코드](https://github.com/imhypeboy/scroll) · [동기화 PR](https://github.com/imhypeboy/scroll/pull/17)

### [하반기 공채 보드](https://hiring-board-snowy.vercel.app/)

여러 채용 사이트의 신입 공고를 마감 순으로 보여 주는 웹입니다.

- 수집한 공고 변경 35건이 화면에 반영되지 않은 원인을 찾고 검사부터 배포까지 자동화했습니다.
- 공고가 없는 경우와 수집에 실패한 경우를 구분해 출처별 상태를 표시합니다.

Next.js, TypeScript, GitHub Actions · [코드](https://github.com/imhypeboy/hiring-board) · [설계 기록](https://github.com/imhypeboy/hiring-board/blob/main/docs/decisions/0004-daily-data-pipeline.md)

### [장애 진단 Lab](https://developer-portfolio-seven-blue.vercel.app/#lab)

IT 운영 업무에서 하던 장애 진단을 시나리오 5개로 옮긴 체험입니다.

- 선택한 점검 순서를 서버로 보내 소요 시간을 계산합니다.
- 통계 저장소가 응답하지 않아도 체험은 계속할 수 있습니다.

Vercel Functions, Redis · [만든 과정](https://developer-portfolio-seven-blue.vercel.app/build-notes.html)

### [막차각](https://sultwihaesseo.vercel.app/makchagak/)

막차를 타려면 일어나야 할 시각을 알려 주는 Android 앱입니다. Google Play 출시를 준비하고 있습니다.

- 자정을 넘긴 막차도 전날 영업일로 계산하도록 날짜와 요금 규칙을 별도 Dart 패키지로 분리했습니다.
- 휴대폰을 재부팅하거나 시간을 바꾼 뒤에도 알람을 다시 예약합니다.

Flutter, Dart, Kotlin · [코드](https://github.com/imhypeboy/makchagak)

### 그 밖의 서비스

- [AI INDEX](https://ai-news-board-azure.vercel.app/): AI 기업 5곳의 공식 발표를 모아 보는 웹 · [코드](https://github.com/imhypeboy/ai-news-board)
- [알고 마시자](https://diet-drink.vercel.app/): 카페 음료의 총당류를 각설탕 개수로 보여 주는 모바일 웹 · [코드](https://github.com/imhypeboy/diet-drink)

## 팀 프로젝트

| 프로젝트 | 담당 | 한 일 |
| :--- | :--- | :--- |
| [학사메이트](https://github.com/imhypeboy/HaksaMate_JH) | 3인 팀 팀장, 프론트엔드와 디자인 | 시험 일정과 체크리스트를 대시보드에 연결하고 모바일 화면을 재구성 |
| [DICOM 의료영상 웹뷰어](https://github.com/imhypeboy/DicomViewer_Team03_FE) | 3인 팀, 프론트엔드와 UI/UX | 일부 영상 요청이 실패해도 나머지를 볼 수 있도록 검사별로 요청 |
| [AI 매칭 서비스](https://github.com/imhypeboy/CapstoneDesign_AI_SNS) | 학부생 4명과 기업 멘토, 기획과 프론트엔드 | 자유 서술을 선택형 질문으로 바꾸고 자기소개 초안의 출력 형식을 정리 |

## 경력

**금융사 ICT운영부 주임** · 2026.01 ~ 재직 중

- 프로그램 삭제가 막히는 장애를 도메인 재가입 대신 정책 재동기화로 복구해 단말당 작업 시간을 30분에서 5분으로 줄였습니다.
- PC 세팅 순서와 IP 할당 절차를 하나로 정해 세팅 오류율을 약 20%에서 2% 미만으로 낮췄습니다.

## 기술

| 분야 | 사용한 기술 |
| :--- | :--- |
| 프론트엔드 | React, TypeScript, Next.js, Vite |
| 서버와 데이터 | PostgreSQL(Supabase), Vercel Functions, Redis |
| 모바일 | Flutter, Dart, Kotlin |
| 테스트와 배포 | Vitest, node:test, GitHub Actions, Vercel |

설계 대안 검토와 구현에는 Claude Code와 Codex를 함께 사용합니다. 요구사항과 화면 설계는 직접 정하고 결과는 실제 사용 흐름과 테스트로 확인합니다.

## 교육

- Java 풀스택 개발자 과정 수료(1,080시간) · 2024.12 ~ 2025.09
- 삼육대학교 컴퓨터공학부 소프트웨어전공 졸업 · 2022.03 ~ 2026.02
