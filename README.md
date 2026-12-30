# 안녕하세요! 👋

### 웹·AI 서비스 개발자

AI와 데이터를 실제 웹 서비스에 연결하고, 사용자가 활용할 수 있는 기능으로 구현하는 개발자입니다.

Python 기반 데이터 수집·분석부터 머신러닝, AI API 연동, React·FastAPI 기반 웹 서비스 개발까지 경험했습니다.

기능 구현에 그치지 않고 사용자 경험, 예외 처리, 서비스 안정성, 기존 시스템과의 호환성을 함께 고려하며 개발합니다.

📚 **Portfolio:** [Notion 포트폴리오 바로가기](https://truthful-surf-35f.notion.site/AI-40c6d9f6c5f581a883ddcf73f791846d)

---

## 💡 Core Competencies

- **AI 서비스 개발:** 객체탐지 결과의 웹 서비스 연동, OpenAI API 기반 이미지 분석 및 진단 기능 구현
- **데이터 분석:** API 데이터 수집·전처리, Feature Engineering, K-Means 군집 분석
- **웹 개발:** Flask·FastAPI 기반 백엔드와 React·JavaScript 기반 프론트엔드 연동
- **서비스 안정성:** API 이용 한도 관리, 중복 요청 방지, 예외 처리, 요청 상태 및 결과 복구
- **협업 및 검증:** Git·GitHub 기반 팀 개발, 코드 통합, 자동화 테스트

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python, JavaScript |
| Data Analysis | Pandas, JSON, CSV |
| AI & ML | YOLO-World, Scikit-learn, K-Means, OpenAI API |
| Backend | FastAPI, Flask, SQLAlchemy |
| Frontend | React, HTML, CSS, Vite |
| Database | PostgreSQL, Supabase, SQLite |
| Tools | Git, GitHub, Docker, VS Code |

> 프로젝트에서 실제 사용한 기술을 기준으로 정리했습니다.

---

## 🚀 Projects

### 🎨 01. Mood Code — 공간 이미지 기반 상품 탐색 서비스

**2026.08 · 4인 팀 프로젝트**

사용자가 원하는 인테리어 분위기를 선택하고, 공간 이미지 속 가구와 소품을 실제 상품 정보로 연결하는 쇼핑 서비스입니다.

**Tech Stack**

Python · Flask · SQLAlchemy · YOLO-World · HTML · CSS · JavaScript

**My Contribution**

- 프론트엔드 UI·CSS 공동 개선 및 화면 기능 보완
- YOLO-World 객체탐지 결과와 상품 정보 연동
- Bounding Box 중심 좌표의 백분율 변환 및 상품 핫스팟 구현
- Git 병합 충돌 대응 및 서비스 통합 검수

**Problem Solving**

- 작은 소품의 객체탐지 누락 및 위치 오차 확인
- 탐지 좌표와 상품 매핑을 검수·보정하여 실제 상품 탐색 기능에 반영

**Project Links**

[개인 GitHub](https://github.com/rhrlfdnd/MBC_Mini_Project) · [팀 GitHub](https://github.com/mood-code-team/flask-team-project) · [배포 서비스](https://mood-code-latest.onrender.com) · [팀 프로젝트 기록](https://app.notion.com/p/3bc8246defc68096a0b6c21bedc4e7db) · [상세 포트폴리오](https://app.notion.com/p/40e6d9f6c5f5819283ded2a2763c34db)

---

### ⚽ 02. FC Online — 경기 데이터 기반 플레이 스타일 분석

**2026.09 · 4인 팀 프로젝트**

NEXON Open API에서 수집한 실제 경기 데이터를 분석하고, 머신러닝을 활용해 사용자의 플레이 행동을 유형별로 분류하는 서비스입니다.

**Tech Stack**

Python · Pandas · Scikit-learn · K-Means · NEXON Open API · Streamlit

**My Contribution**

- NEXON Open API 기반 경기 데이터 수집
- JSON 데이터 변환 및 CSV 기반 데이터셋 구성
- 데이터 전처리 및 분석 Feature 생성·정제
- K-Means 군집 분석 및 플레이 유형 모델 수정

**Problem Solving**

- API 호출 제한과 사용자별 경기 데이터 편차를 고려한 데이터 수집 및 전처리
- 패스·헤딩·슛 위치를 별도 분석 축으로 구성하여 플레이 패턴 군집화

**Verification**

- 저장된 137명 기준 데이터셋에서 실루엣 점수 및 반복 시드 안정성 확인

**Project Links**

[GitHub](https://github.com/kimkun95/project03) · [상세 포트폴리오](https://app.notion.com/p/40e6d9f6c5f5816686b8d23921f7936f)

---

### 🌱 03. 우리텃밭 — AI 기반 재배 관리 서비스

**2026.10–11 · 4인 최종 팀 프로젝트 · 우수 프로젝트 선정**

초보 재배자를 위한 작물 관리 서비스로, 재배 단계별 관리 안내, 날씨 정보, 재배일지 및 사진 기반 AI 상세 진단 기능을 제공합니다.

PWA를 지원하여 웹 브라우저뿐 아니라 설치형 앱으로도 이용할 수 있습니다.

**Tech Stack**

Python · React · FastAPI · SQLAlchemy · PostgreSQL · Supabase · OpenAI GPT-4.1-mini

**My Contribution**

- AI 상세 진단 프론트엔드·백엔드 개발
- 작물 선택, 사진 첨부, 증상 입력 및 결과 화면 구현
- OpenAI API 연동 및 진단 결과 처리
- 일일 무료 진단 3회 제한 구현
- 진단 요청 상태 조회 및 결과 복구 기능 구현
- 기본 작물 6종 선정 및 공식 재배 자료 조사

**Problem Solving**

- 연속 클릭과 네트워크 재전송으로 인한 중복 AI 호출 및 이용 횟수 차감 문제 대응
- Idempotency-Key, SHA-256 입력 지문, DB 예약 처리를 활용한 중복 요청 방지
- 요청 상태 조회 및 sessionStorage를 활용한 응답 유실·화면 이탈 후 복구
- 기존 팀 백엔드의 인증·농장·상점 기능과 호환성을 고려한 진단 기능 통합

**Verification & Results**

- 백엔드 자동화 테스트 82개 통과
- 프론트엔드 자동화 테스트 76개 통과
- **총 158개 로컬 모의 기반 자동화 테스트 통과**
- Windows 환경에서 로컬 서버 재구성 및 PWA 설치·실행 확인
- 최종 팀 프로젝트 우수 프로젝트 선정

**Team Deployment**

AWS EC2 · Docker Compose · Docker Hub · Caddy · HTTPS · PWA

**Project Links**

[팀 GitHub](https://github.com/3rdTeamProject/team-project4) · [상세 포트폴리오](https://app.notion.com/p/40e6d9f6c5f581839aa9fd0b4b2344b5)

> 기존 클라우드 배포 주소는 현재 접속이 제한되어 있으며, 로컬 PWA 실행 화면과 기술 구현 내용은 상세 포트폴리오에서 확인할 수 있습니다.

---

## 📖 Education

- 기업맞춤형 AI+X 융복합 인재 양성 과정 수료
- 국민대학교 건설시스템공학부 졸업

## 📫 Contact

- **GitHub:** [github.com/rhrlfdnd](https://github.com/rhrlfdnd)
- **Email:** [rhrlfdnd1995@gmail.com](mailto:rhrlfdnd1995@gmail.com)
- **Portfolio:** [Notion 포트폴리오](https://truthful-surf-35f.notion.site/AI-40c6d9f6c5f581a883ddcf73f791846d)

---

AI와 데이터 기술을 실제 사용자가 활용할 수 있는 서비스로 구현하는 개발자를 지향합니다.

각 프로젝트의 상세 구현 과정, 기술 구조 및 문제 해결 경험은 Notion 포트폴리오에서 확인할 수 있습니다.
