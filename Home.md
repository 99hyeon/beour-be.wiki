## BE:OUR wiki HOME
안녕하세요 BE:OUR의 wiki입니다🤗

<br>

## 목차
1. 기술 스택
2. 폴더 구조
3. 기능 명세
4. API 명세
5. JWT 인증 흐름
6. 에러 처리 정책
7. 배포 전략
8. 기타 문서

🛠 기술 스택

| 분류      | 기술                                                       |
|-----------|------------------------------------------------------------|
| Language  | Java 17                                                    |
| Framework | Spring Boot, Spring Security, Spring Data JPA             |
| DB        | MySQL                                                      |
| Infra     | AWS EC2, RDS, S3, Route53, Nginx                           |
| Auth      | JWT (Access/Refresh), Cookie 기반 인증                    |
| CI/CD     | GitHub Actions, Docker, (추가 예정)                       |

🗂 폴더 구조

```text
📦src
 ┣ 📂main
 ┃ ┣ 📂java
 ┃ ┃ ┗ 📂com.beour
 ┃ ┃   ┣ 📂banner          # 배너 도메인
 ┃ ┃   ┣ 📂global          # 전역 설정 및 공통 유틸
 ┃ ┃   ┃ ┣ 📂config        # CORS, Swagger 설정 등 환경 설정
 ┃ ┃   ┃ ┣ 📂entity        # 공통 엔티티
 ┃ ┃   ┃ ┣ 📂exception     # 전역 예외 처리 및 커스텀 예외
 ┃ ┃   ┃ ┣ 📂file          # 파일 업로드
 ┃ ┃   ┃ ┣ 📂jwt           # JWT 인증 관련 필터, 유틸, 쿠키 관리
 ┃ ┃   ┃ ┣ 📂response      # 공통 API 응답 포맷
 ┃ ┃   ┃ ┣ 📂security      # Spring Security 설정
 ┃ ┃   ┃ ┗ 📂validator     # 커스텀 유효성 검증
 ┃ ┃   ┃
 ┃ ┃   ┣ 📂reservation     # 예약 도메인
 ┃ ┃   ┣ 📂review          # 리뷰 도메인
 ┃ ┃   ┣ 📂space           # 공간 도메인
 ┃ ┃   ┣ 📂token           # 토큰 도메인
 ┃ ┃   ┣ 📂user            # 사용자 도메인
 ┃ ┃   ┗ 📂wishlist        # 전역 에러 처리, JWT 설정 등
 ┃ ┃   
 ┃ ┣ 📂resources
 ┃ ┃ ┗ 📜application.yml   # 환경 설정
 ┣ 📂test
 ┃ ┣ 📂...                 # 각 도메인 테스트 코드

```