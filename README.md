# 강종호 · Software Engineer

**화면에서 시작해 서버와 운영까지 끝까지 맡습니다.**

React·TypeScript 프론트엔드에서 시작해 API·데이터 수집·배포까지 직접 만들고, 매일 운영하며 고칩니다.  
지금은 금융사 IT 운영에서 PC·VDI 약 850대의 장애를 원인부터 찾아 복구하고 있습니다.

[포트폴리오](https://developer-portfolio-seven-blue.vercel.app/) · [이력서 PDF](https://developer-portfolio-seven-blue.vercel.app/assets/kang-jongho-resume.pdf) · [포트폴리오 PDF](https://developer-portfolio-seven-blue.vercel.app/assets/kang-jongho-portfolio.pdf)

## 운영 중인 서비스

직접 기획·설계·개발하고, 매일 쓰면서 고치는 개인 프로젝트입니다.

| 프로젝트 | 무엇을 · 어떻게 | 링크 |
| :--- | :--- | :--- |
| **하반기 공채 보드** | 흩어진 채용공고를 마감순으로 한 화면에. 정적 HTML → Vite → Next.js 16으로 단계별 이전하고 이유를 ADR로 기록, KST 날짜 계산을 순수 함수로 분리해 테스트 77개 | [서비스](https://hiring-board-snowy.vercel.app/) · [코드](https://github.com/imhypeboy/hiring-board) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-hiring) |
| **AI INDEX** | AI 5개 회사의 공식 발표만 매일 자동 수집. robots.txt가 허용한 경로만 읽고, 출처 하나가 실패해도 나머지는 그대로 표시 | [서비스](https://ai-news-board-azure.vercel.app/) · [코드](https://github.com/imhypeboy/ai-news-board) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-ainews) |
| **막차각** | 막차 시각과 놓쳤을 때의 택시비를 미리 보여주는 Android 앱. 계산 엔진을 순수 Dart 패키지로 분리해 앱과 API가 함께 사용, Android 14 정확한 알람 권한 문제 해결 | [웹](https://sultwihaesseo.vercel.app/makchagak/) · [코드](https://github.com/imhypeboy/makchagak) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-makchagak) |
| **한국사 한컷** | 개념 카드 143장·기출 650문항 학습 웹. React 19 이전 전후를 시나리오 37개로 비교해 기존 학습 기록 유지, Supabase(RLS)로 학습 퍼널 측정 | [서비스](https://scroll-seven-lovat.vercel.app/) · [코드](https://github.com/imhypeboy/scroll) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-hanguksa) |
| **알고 마시자** | 카페 13곳 메뉴 1,380개의 총당류를 각설탕 개수로. 공개 자료가 없는 값은 추정하지 않고 '공개 자료 없음'으로 표시 | [서비스](https://diet-drink.vercel.app/) · [코드](https://github.com/imhypeboy/diet-drink) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-algo) |
| **Troubleshooting Lab** | 현업 장애 대응을 서버가 채점하는 체험. 시간은 서버가 계산하고, Redis 통계가 고장 나도 체험은 계속 동작 | [체험](https://developer-portfolio-seven-blue.vercel.app/#lab) |

## 팀 프로젝트

| 프로젝트 | 역할 · 결과 | 링크 |
| :--- | :--- | :--- |
| **학사메이트** | 팀장 · 프론트엔드·디자인 총괄 (3인). 온보딩 퍼널에서 멈추는 구간부터 고쳐 이탈률 40% 감소(사용자 35명) | [코드](https://github.com/imhypeboy/HaksaMate_JH) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-haksa) |
| **DICOM 의료영상 웹뷰어** | 프론트엔드·UI/UX (3인). 검사 단위로 불러와 일부가 실패해도 나머지 표시, CornerstoneJS로 병변 좌표 표시 | [사례](https://developer-portfolio-seven-blue.vercel.app/#project-dicom) |
| **AI 매칭·자기소개글 생성** | 기획·프론트엔드 (4인 + 기업 멘토). OpenAI 초안에 다른 언어가 섞이던 문제를 출력 조건 명시로 해결, 과목 평가 A+ | [코드](https://github.com/imhypeboy/CapstoneDesign_AI_SNS) · [사례](https://developer-portfolio-seven-blue.vercel.app/#project-matching) |

## 경력

**신한펀드파트너스 ICT 운영부** · 주임 · 2026.01 ~ 재직 중  
망분리 금융 환경의 PC·VDI 약 850대와 AD 계정을 운영합니다.

- PC 세팅·고정 IP 할당 절차를 표준화해 세팅 오류율 약 20% → 2% 미만
- Netlogon 보안 채널 불일치를 찾아 도메인 재가입 대신 정책 재동기화로 복구, 단말당 30분 → 5분
- VDI 사내망 차단 장애를 IP → DNS → Subnet 순으로 좁혀 Subnet Mask 오설정을 찾고 복구

## 일하는 방식

- **근거를 남깁니다.** 구조를 바꿀 때는 대안과 이유를 ADR로 기록합니다.
- **계산은 테스트합니다.** 현재 시각을 인자로 받는 순수 함수로 나눠, 시간대가 달라도 같은 결과가 나오는지 확인합니다.
- **멈추면 원인부터 찾습니다.** 운영에서 만난 문제는 재현한 뒤 고치고, 다시 생기지 않게 검사를 추가합니다.

## 기술

**Frontend** · React · TypeScript · Next.js · Vite · Tailwind CSS · Flutter(Dart)  
**Backend · Data** · Vercel Functions · Supabase(Postgres) · Redis(Upstash) · Spring Boot · GitHub Actions  
**Quality** · Vitest · node:test · CI/CD · Vercel  
**Ops** · Windows · Linux · Active Directory · VDI · TCP/IP

KDT Java 풀스택 과정 1,080시간 수료 · 삼육대학교 컴퓨터공학부(소프트웨어전공) 졸업
