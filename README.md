# polpol (폴폴)

> 폴리텍 학생을 위한 취업·커리어 관리 커뮤니티 플랫폼
> **Career Management & Community Platform for Korea Polytechnic Students** (Spring Boot 3 · React 19 · MySQL)

polpol은 인천 폴리텍 II 대학 AI융합소프트웨어과 학생들이 이력서와 프로젝트를 관리하고, 기업 지원 현황을 추적해 학우들과 나누는 웹 서비스입니다.
학교 이메일(`@office.kopo.ac.kr`)로 인증한 학생만 가입할 수 있습니다.

---

## 목차

- [스크린샷](#스크린샷)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [아키텍처](#아키텍처)
- [프로젝트 구조](#프로젝트-구조)
- [시작하기](#시작하기)
- [사용 방법](#사용-방법)
- [API 개요](#api-개요)
- [관련 문서](#관련-문서)
- [라이선스](#라이선스)

---

## 스크린샷

> 화면의 이력서, 프로젝트, 지원 내역은 모두 시연용 가상 데이터입니다.

| 소개 | 메인 |
| --- | --- |
| ![소개](docs/screenshots/01-intro.png) | ![메인](docs/screenshots/02-main.png) |
| **대시보드** | **대시보드 (다크 모드)** |
| ![대시보드](docs/screenshots/03-dashboard.png) | ![다크 모드](docs/screenshots/09-dashboard-dark.png) |
| **포트폴리오(이력서)** | **프로젝트** |
| ![포트폴리오](docs/screenshots/04-portfolio.png) | ![프로젝트](docs/screenshots/05-projects.png) |
| **지원 현황** | **커뮤니티** |
| ![지원 현황](docs/screenshots/06-applications.png) | ![커뮤니티](docs/screenshots/07-community.png) |
| **FAQ** | |
| ![FAQ](docs/screenshots/08-faq.png) | |

---

## 주요 기능

### 구현 완료
- **학교 이메일 인증 가입**: `@office.kopo.ac.kr` 주소로 인증 코드를 받아 가입하고, 학번과 비밀번호로 로그인합니다. 인증은 JWT로 처리합니다.
- **이력서 관리**: 자기소개, 기술 스택, 경력을 담은 이력서를 여러 개 만들고 기본 이력서를 정할 수 있습니다.
- **프로젝트 관리**: 개인·팀 프로젝트를 등록하고 수정, 삭제합니다.
- **지원 현황 트래커**: 기업 지원 내역을 진행 상태(`APPLIED`, `INTERVIEWING`, `OFFERED`, `HIRED`, `REJECTED`)와 함께 기록하고, 전체 학우의 지원 현황을 피드로 공유합니다.
- **대시보드**: 내 지원 현황과 포트폴리오를 한눈에 봅니다.
- **FAQ와 1:1 문의**: FAQ를 검색하고 페이지 단위로 볼 수 있습니다. 문의를 남기면 관리자(`ADMIN`)가 처리 상태를 바꿉니다.
- **계정 설정**: 프로필 이미지, 개인정보, 비밀번호를 바꿉니다.
- **UI**: 라이트/다크 테마, 한국어/영어 전환, 접이식 사이드바

### 개발 중 (화면 자리만 있음)
- **polbook**: 교내 중고 서적·기자재 거래 (`Trade` 엔티티만 있음)
- **채용 공고 / 프로젝트 팀원 모집**: 조회 API만 있음
- **학생회 소통 페이지**
- **커뮤니티 게시판**: 백엔드 조회 API(전체, 학과별)는 있고, 화면은 아직 더미 데이터를 씁니다.
- **AI 챗봇**: 현재는 UI 데모이며, Ollama 연동을 계획하고 있습니다.

---

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 3.5.0, Spring Web, Spring Data JPA (Hibernate), Spring Validation |
| Security | Spring Security, JWT (jjwt 0.12) |
| Mail | Spring Boot Mail (SMTP, 기본값 Gmail) |
| Database | MySQL 8.0 |
| Frontend | React 19, TypeScript 5.9, Vite 7, React Router 7 |
| State / HTTP | Zustand, Axios |
| Styling | Tailwind CSS 4, Lucide React |
| Build | Gradle (backend), npm (frontend) |
| Infra | Docker Compose (로컬 DB), AWS EC2 · RDS · S3 (배포 설계안) |

---

## 아키텍처

프론트엔드(SPA)와 백엔드(REST API)를 나눈 구조입니다.
백엔드는 **Controller → Service → Repository(JPA) → MySQL** 계층을 따릅니다.

![polpol Architecture](docs/images/architecture.png)

- **인증 흐름**: 이메일 인증 → 회원가입 → 로그인 시 JWT 발급 → 프론트가 토큰을 저장하고 `Authorization: Bearer` 헤더로 보냅니다. `/api/auth/**`, `/api/faqs/**` 말고는 인증이 필요합니다.
- **CORS**: `http://localhost:5173`에서 오는 요청을 허용합니다.
- **프로필**: `dev` 프로필은 테이블을 다시 만들고(`ddl-auto: create`) `DataInitializer`가 더미 데이터를 넣습니다.

### 도메인 모델

| 도메인 | 엔티티 |
| --- | --- |
| user | `User`, `EmailVerification`, `Role` (`STUDENT`, `COUNCIL`, `ADMIN`) |
| portfolio | `Portfolio`, `Resume`, `Project` |
| job | `JobApplication`, `JobPosting`, `JobStatus` |
| post | `Post` |
| faq | `FAQ` |
| inquiry | `Inquiry`, `InquiryStatus` |
| trade | `Trade` (polbook, 개발 중) |

자세한 ERD는 [architecture_erd.md](./architecture_erd.md)에 있습니다.

---

## 프로젝트 구조

```text
polpol/
├── backend/                              # Spring Boot REST API
│   ├── build.gradle
│   └── src/main/
│       ├── java/com/pol/gg/backend/
│       │   ├── controller/               # REST 컨트롤러 (/api/**)
│       │   ├── service/                  # 비즈니스 로직
│       │   ├── domain/                   # JPA 엔티티 + Repository (user, portfolio, job, post, faq, inquiry, trade)
│       │   ├── repository/               # 기타 Repository
│       │   ├── dto/                      # 요청·응답 DTO
│       │   ├── security/                 # SecurityConfig, JWT 필터와 토큰 발급
│       │   └── global/initializer/       # dev 프로필 더미 데이터 시딩
│       └── resources/
│           ├── application.yml           # 공통 설정 (DB, 메일, JWT)
│           └── application-dev.yml       # 로컬 개발 프로필
├── frontend/                             # React SPA
│   ├── src/
│   │   ├── pages/                        # 라우트별 페이지
│   │   ├── components/                   # Header, Sidebar, 모달, 챗봇 등
│   │   ├── store/                        # Zustand (authStore, uiStore)
│   │   └── App.tsx                       # 라우팅, 보호된 경로
│   ├── public/
│   └── package.json
├── docs/                                 # README용 스크린샷, 아키텍처 이미지
├── docker-compose.yml                    # 로컬 MySQL 8.0
├── architecture_erd.md                   # 아키텍처와 ERD
├── development_guide.md                  # 개발 가이드
├── aws_deployment_cost_guide.md          # AWS 배포와 비용 가이드
├── polpol_project_description.md         # 기획서
├── polpol_pages.md                       # 페이지 구성
└── task_list.md                          # 작업 목록
```

---

## 시작하기

### 사전 요구 사항
- JDK 17
- Node.js 20.19 이상 (Vite 7 요구 사항)
- Docker / Docker Compose

### 1. 데이터베이스 실행

```bash
docker compose up -d
```

`polpol_db` 데이터베이스가 있는 MySQL 8.0이 `localhost:3306`에서 실행됩니다. (root 비밀번호는 `docker-compose.yml`에 있습니다.)

### 2. 백엔드 실행

메일 인증을 쓰려면 SMTP 계정을 환경 변수로 넘깁니다. Gmail은 앱 비밀번호를 씁니다.

```bash
cd backend
export MAIL_USERNAME=<smtp-user>
export MAIL_PASSWORD=<smtp-app-password>
./gradlew bootRun          # Windows: gradlew.bat bootRun
```

- 기본 활성 프로필은 `dev`입니다. **실행할 때마다 테이블이 다시 만들어지고** 더미 데이터가 들어갑니다.
- 운영 환경에서는 `application.yml`의 DB 비밀번호와 `jwt.secret`을 환경 변수나 비밀 저장소로 옮기세요.

### 3. 프론트엔드 실행

```bash
cd frontend
npm install
npm run dev                # http://localhost:5173
```

프로덕션 빌드는 `npm run build`이며, 결과물은 `frontend/dist`에 생깁니다.

---

## 사용 방법

1. `http://localhost:5173`에 접속하면 소개 페이지가 나옵니다.
2. **회원가입**: 학교 이메일로 인증 코드를 받아 학번, 이름, 학과, 비밀번호를 등록합니다.
   - `dev` 프로필에서는 테스트 계정을 바로 쓸 수 있습니다. 예: 학번 `20240001`, 비밀번호 `1234`
3. **메인 페이지**: 서비스 메뉴로 들어가는 시작 화면입니다.
4. **포트폴리오** (`/portfolio`, `/projects`): 이력서와 프로젝트를 등록합니다.
5. **지원 현황** (`/applications`): 지원한 기업과 진행 상태를 기록하고, 학우들의 지원 현황을 봅니다.
6. **도움말** (`/faq`, `/help`): FAQ를 검색하거나 1:1 문의를 남깁니다.
7. **설정** (`/account`, `/settings`): 프로필, 비밀번호, 테마, 언어를 바꿉니다.

---

## API 개요

| Base Path | 설명 |
| --- | --- |
| `POST /api/auth/send-verification` · `verify-code` · `signup` · `login` | 이메일 인증, 회원가입, 로그인 (공개) |
| `/api/users` | 내 정보 조회와 수정, 비밀번호 변경 |
| `/api/resumes` | 이력서 CRUD, 기본 이력서 조회 |
| `/api/projects` | 프로젝트 CRUD |
| `/api/portfolios` | 내 포트폴리오 조회와 수정, 학번으로 조회 |
| `/api/job-applications` | 지원 현황 등록, 조회(전체·내 것), 삭제 |
| `/api/job-postings` | 채용·팀원 모집 공고 조회 |
| `/api/posts` | 게시글 조회 (전체, 학과별) |
| `/api/faqs` | FAQ 조회 (공개) |
| `/api/inquiries` | 1:1 문의 등록, 관리자 상태 변경 |

---

## 관련 문서
- [Architecture & ERD](./architecture_erd.md)
- [Development Guide](./development_guide.md)
- [AWS Deployment & Cost Guide](./aws_deployment_cost_guide.md)
- [Project Description](./polpol_project_description.md)
- [Task List](./task_list.md)

---

## 라이선스

이 프로젝트에는 아직 별도의 라이선스 파일이 없습니다. 라이선스가 정해지기 전까지 모든 권리는 저작자에게 있습니다.
