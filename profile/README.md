## 🌊 정보바다

> **인천대학교 정보통신공학과 학생들을 위한 강의·학과 정보 플랫폼**
> 흩어진 학과 정보를 한곳에 모으고, 선배들의 수강 경험을 후배에게 이어줍니다.

🔗 **서비스**: [jeongbo-bada-frontend.vercel.app](https://jeongbo-bada-frontend.vercel.app) <!-- TODO: 공개 전이면 이 줄을 지우거나 "준비 중"으로 -->

<!-- TODO: 서비스 대표 화면 캡처 1장 (메인 또는 강의 상세). 이미지를 이 레포의 profile/images/에 넣고 아래 주석을 푼다 -->
<!-- <img src="./images/main.png" width="800"/> -->

---

### 📌 왜 만들었나요?

- 학과 정보가 여러 곳에 흩어져 있어 필요한 정보를 찾기 어렵습니다
- 익명 커뮤니티의 후기는 정확성과 신뢰도를 확인하기 어렵습니다
- 강의·연구실·진로 같은 선배들의 경험이 체계적으로 쌓이지 않습니다

정보바다는 **재학생 인증을 거친 학과 구성원만** 이용하게 해서, 믿을 수 있는 수업 정보를 모읍니다.

---

### 📋 주요 기능

| 기능 | 설명 |
|---|---|
| 🎓 **재학생 인증** | 가입할 때 재학 증빙 서류를 첨부하면, 관리자가 승인한 뒤 이용할 수 있어요 |
| 🔍 **강의 검색** | 강의명·교수명으로 검색해요. 초성(ㅈㄹㄱㅈ)으로도 찾을 수 있어요 |
| ✍️ **강의평** | 수강 학기, 학점 성향, 과제·시험·조모임, 출결 방식을 남겨요 |
| 📊 **강의 리뷰 요약** | 교수별 강의평을 모아 평균과 가장 많은 응답으로 보여줘요 (후기 3개 이상) |
| 👩‍🏫 **교수님 정보** | 교수님과 연구실 정보, 교수님 평가를 확인해요 |
| 📚 **학습자료** | 강의별 필기·요약·문제풀이 자료를 공유해요 |

<!-- TODO: 기능별 화면 캡처를 넣으면 더 좋다. 예: 강의 검색 / 강의평 작성 / 리뷰 요약 -->

---

### 🏗️ 서비스 구조

```mermaid
flowchart LR
    U[사용자] --> F[Frontend<br/>React · Vercel]
    F -->|REST API · JWT| B[Backend<br/>Spring Boot · Render]
    B --> D[(PostgreSQL<br/>Supabase)]
    B --> S[(파일 저장소<br/>S3 호환 · 비공개)]
    A[관리자] -->|서류 검토·승인| F
```

- 재학 증빙 서류와 학습자료는 **비공개 저장소**에 두고, 권한을 확인한 뒤 몇 분 뒤 만료되는 링크로만 열어요
- API 문서는 Swagger로 자동 생성해요

---

### 🛠️ 기술 스택

| 분류 | 기술 |
|---|---|
| **Frontend** | React, Vite, React Router, axios |
| **Backend** | Java 21, Spring Boot 4, Spring Security + JWT, Spring Data JPA |
| **Database** | PostgreSQL 17 |
| **Storage** | S3 호환 저장소 (AWS SDK v2) |
| **Infra** | Docker, GitHub Actions, Vercel, Render, Supabase |
| **Collaboration** | GitHub, Notion, Figma, Discord |

---

### 👥 팀원

<!-- TODO: 이름·역할 채우기. 실명 공개는 팀원 동의를 받은 뒤에. 사진은 GitHub 프로필 사진을 자동으로 불러온다 -->

#### 🎯 기획 · 디자인
| | |
|:-:|:-:|
| <img src="https://cdn-icons-png.flaticon.com/512/149/149071.png" width="100"/><br/>**[이름]**<br/>[역할] | <img src="https://cdn-icons-png.flaticon.com/512/149/149071.png" width="100"/><br/>**[이름]**<br/>[역할] |

#### 💻 Frontend
| | |
|:-:|:-:|
| <img src="https://github.com/seoyoon-36.png" width="100"/><br/>**[조서윤]**<br/>[@seoyoon-36](https://github.com/seoyoon-36) | <img src="https://github.com/chaeheesu.png" width="100"/><br/>**[채희수]**<br/>[@chaeheesu](https://github.com/chaeheesu) |

#### ⚙️ Backend
| | | |
|:-:|:-:|:-:|
| <img src="https://github.com/gihyeon23.png" width="100"/><br/>**[유기현]**<br/>[@gihyeon23](https://github.com/gihyeon23) | <img src="https://github.com/gangh0824.png" width="100"/><br/>**[박강혁]**<br/>[@gangh0824](https://github.com/gangh0824) | <img src="https://github.com/gusxor0901.png" width="100"/><br/>**[홍현택]**<br/>[@gusxor0901](https://github.com/gusxor0901) |

---

### 📦 레포지토리

| 레포 | 설명 |
|---|---|
| [jeongboBada-frontend](https://github.com/inu-ComWith/jeongboBada-frontend) | 웹 프론트엔드 |
| [jeongboBada-backend](https://github.com/inu-ComWith/jeongboBada-backend) | REST API 서버 |

---

📅 **개발 기간**: 2026.08 ~ 진행 중
📧 **문의**: [jeongbobada.team@gmail.com] <!-- TODO -->
