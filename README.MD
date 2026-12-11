
## 0주차 | 대표 내용 틀

### 실행 내용

### 학습 기록

### 연습문제 


## 2주차 | 스프링 부트 개발환경, 테스트 완료

### 실행 내용
1. VSCode에서 스프링 부트 개발 환경 구축
2. 기본 화면 실행 (index.html 실행 및 수정 완료)

### 학습 기록
스프링을 쉽게 사용할 수 있게 해주는 스프링 부트의 기반을 다졌고, 웹 구조화 및 요청 처리 방식을 코드 실습을 통해 익힐 수 있었다.

### 실제 동작 과정
1. 내장 톰캣이 웹페이지를 실행
2. Spring IoC 컨테이너가 자바 객체(빈)들을 관리
3. 서블릿이 프론트 컨트롤러 역할을 수행
4. Thymeleaf가 서버 측에서 HTML을 렌더링하여 응답

### 연습문제 
URL 매핑과 컨트롤러 추가하기 
1. 컨트롤러에 맵핑을 추가 (hello2 메서드)
<img src="/images/assignment/자바_2주차_1.png" width="400">
2. hello.html 링크를 수정하여 hello2.html로 이어지게 만듦 
<img src="/images/assignment/자바_2주차_2.png" width="400">
3. hello2.html을 작성하고, Thymeleaf(th:text) 문법을 이용해 컨트롤러에서 전달한 5개 속성 값을 서버 렌더링 시점에 동적으로 출력하도록 구현
<img src="/images/assignment/자바_2주차_3.png" width="400">

컨트롤러에서 뷰로 데이터를 전달하고 렌더링하는 요청 처리 흐름을 직접 실습을 통해 이해할 수 있었음.


## 3주차 | 웹 호스팅 알기, 포트폴리오 작성하기 

### 실행 내용
1. 개인 포트폴리오 화면 추가, 프로필 정보 업데이트 
    - 부트스트랩 5 기반 디자인 
2. 포트폴리오 화면 텍스트 & 아이콘 수정 
3. 포트폴리오 화면 하위 페이지 추가 

### 학습 기록
1. Thymeleaf 문법 익히기 
    - 상대경로 설정들을 절대 경로 또는 thymeleaf로 수정 
2. URL 접근 방식의 차이 알기 (일반 페이지 요청 / 컨트롤러)

### 연습문제 
1. 프로필 수정하기 (하위 페이지 추가)
    - detailed_ai.html과 detailed_game.html, detailed_security.html을 추가로 삽입하여 하위 페이지를 늘렸다. 
<img src="/images/assignment/자바_3주차_1.png" width="400">
<img src="/images/assignment/자바_3주차_2.png" width="400">
<img src="/images/assignment/자바_3주차_3.png" width="400">

2. 성능 확인(원인 분석)
    - Lighthouse 성능 분석을 통해 Pc/모바일에서의 결과를 비교해 보았다.
    - PC/모바일 모두 가장 성능을 감소시킨 항목은 Performance였고, 두 번째로 감소시킨 항목은 SEO였다. 
    - PC 
        <img src="/images/assignment/자바_3주차_5.png" width="400">
    - 모바일 
        <img src="/images/assignment/자바_3주차_4.png" width="400">
    - 둘의 성능에 차이가 나는 이유는 모바일 테스트는 느린 4G 및 CPU감속이 걸렸기 때문이고, 데스크탑은 그렇지 않았기 때문으로 비춰진다. 


## 4주차 | 프로필 수정하기(추가), 데이터베이스 연동 

### 실행 내용
1. 메인 화면에 개인 포트폴리오 화면을 추가하며 자신의 색을 부여했다. 
2. 데이터베이스를 연동하여 테스트 페이지로 정보를 관리해 보았다. 

### 학습 기록
1. 위 프로젝트에서 데이터베이스는 쿼리가 아닌 메서드(자바 코드)로 제어했다. 
2. 데이터베이스의 구조(테이블)을 작성하여 제어 기능과 로직을 익혔다.  

### 연습문제 
1. 오늘의 문법 사용하기 (test.db 수정), th:each로 tr 반복처리 
    - 사용자를 직접 추가하여 INSERT, RUN을 실행해 입력한 키와 이름을 확인했다. 
         <img src="/images/assignment/자바_4주차_1.png" width="400">
2. 사용자 추가 및 출력하기 
    - 나이, 성별, 칼럼을 추가하여 정보를 세부화했다.
    - 각 사용자의 정보를 DB에서 직접 추가하여 테스트를 적용해 보았다. 
        <img src="/images/assignment/자바_4주차_1.png" width="400">


## 5주차 | 로그인 / 로그아웃 구현, 비밀번호 암호화 

### 실행 내용
1. 로그인/로그아웃 기능을 추가한다. 
2. 로그인 전/ 로그인 후 페이지를 구현한다.  

### 학습 기록
1. SecurityConfig에서 폼 로그인, 로그아웃에 대하여 세션과 쿠키 삭제를 설정하는 방법을 익혔다. 
    - student 1로 로그인 했을 시의 쿠키값 
        <img src="/images/assignment/자바_5주차_1.png" width="400">
    - 로그아웃 이후의 쿠키값
        <img src="/images/assignment/자바_5주차_3.png" width="400">
    - 로그아웃 안내문 명시 
        <img src="/images/assignment/자바_5주차_2.png" width="400">
2. 로그인 여부에 따라 로그인 버튼 또는 ID님+로그아웃을 명시하기 위하여 'sec:authorize'를 활용했다. 

### 연습문제 
1. 로그인 상태 유지 
    - 세션 쿠키로 사용자를 기억시키고, 설정한 기간 동안 유지되게끔 했다.
         <img src="/images/assignment/자바_5주차_4.png" width="400">
2. 비밀번호 확인 검증 
    - 회원가입 시에 password와 passwordConfirm을 비교하여 같고 다름을 비교했다. 
        <img src="/images/assignment/자바_5주차_5.png" width="400">
    - DB에는 설정되지 않도록 했다. 
        <img src="/images/assignment/자바_5주차_6.png" width="400">


## 6주차 | 권한 관리 및 관리자 페이지 

### 실행 내용
1. 용도에 따른 권한을 나누고(User, Manager, Admin), 권한에 따라 접근할 수 있는 페이지를 구분했다. (접근 제어)
2. 관리자의 페이지를 별도로 분리하여 기능이 관리자에 한할 수 있도록 추가적인 설정을 더했다. 

### 학습 기록
1. SecurityConfig에서 hasRole("ADMIN")을 이용하여 일반 user가 회원관리 페이지에 들어가면 403으로 막히도록 설정했다. 
    - user의 회원관리 페이지 접근 권한 X 
        <img src="/images/assignment/자바_6주차_1.png" width="400">
2. /mypage는 Principal로 아이디를 받아 findByUsername으로 회원 정보를 조회해 보여준다. 메뉴는 sec:authorize로 로그인했을 때만 보이게 했다.  
    - 내 정보 페이지(USER)
        <img src="/images/assignment/자바_6주차_2.png" width="400">
    - ADMIN 배지 표시 
        <img src="/images/assignment/자바_6주차_3.png" width="400">
3. 회원관리 페이지를 구성했다. 권한 드롭다운과 삭제 버튼을 배치했다. @PreAuthorize("hasRole('ADMIN')")를 붙여 컨트롤러 밖에서도 한번 더 잠기도록 2차 방어를 적용했다. 
    - 회원관리 페이지 
        <img src="/images/assignment/자바_6주차_4.png" width="400">

### 연습문제 
1. 관리자 권한 보호 
    - 관리자가 자기 권한을 강등시키거나 자기 계정을 삭제했을 시 관리자가 0명이 되는 문제를 막기 위해 IllegalArgumentException을 이용했다. 
    - 관리자 권한 변경 불가 추가설정 
        <img src="/images/assignment/자바_6주차_7.png" width="400">
    - 관리자 권한 계정 삭제 불가 추가설정 
        <img src="/images/assignment/자바_6주차_8.png" width="400">
2. 매니저 권한 추가 
    - 매니저 역할을 추가하고 회원관리 페이지의 드롭다운에도 옵션을 넣어 부여했다. 매니저는 회원 목록은 볼 수 있으나 회원관리 페이지에는 접근할 수 없다. 
    - 매니저 배지 표시 
        <img src="/images/assignment/자바_6주차_5.png" width="400">
    - 매니저 회원관리 페이지 접근 권한 x 
        <img src="/images/assignment/자바_6주차_6.png" width="400">
3. 회원목록 메뉴도 USER에게 숨기기 
    - sec:authorize를 index.html의 회원목록에 설정해 변경했다. 


## 8주차 | 회원 관리 REST API(JSON)

### 실행 내용
1. 회원 관리 REST API 만들기
    - 1단계 : 첫 API 를 만들어 JSON 응답 확인
        - 첫 API(/api/hello)를 호출한 결과, {"message": "안녕하세요, REST API!", ...} 를 확인함 
        <img src="/images/assignment/자바_8주차_3.png">
    - 2단계 : 내 정보 API 만들기 (문제 1 : 비밀번호 노출)
        - 문제 1: /api/me의 응답에 패스워드가 그대로 노출됨 
        <img src="/images/assignment/자바_8주차_1.png">
    - 3단계 : DTO반환으로 해결 (문제 1 : 비밀번호 노출)
        - DTO로 바꾼 뒤 id, username, name, role만 나오도록 변경 
        <img src="/images/assignment/자바_8주차_2.png">

2. Postman 으로 테스트하기
    - 4단계 : Postman 으로 호출하기 (문제 ② 로그인 화면 응답)
        - 포스트맨으로 /api/me를 호출하여 200 OK 를 확인 
        <img src="/images/assignment/자바_8주차_4.png">
    - 5~7단계 : 관리자 API 만들기 (조회 -> 등록 -> 변경, 삭제)
        - 5단계 : 관리자 API 조회 | GET
            - 관리자 API 조회 - GET /api/admin/members (admin, 200 OK, 회원 목록)
            <img src="/images/assignment/자바_8주차_6.png">
            - 관리자 계정으로 다른 회원 단일 조회 (200 ok)
            <img src="/images/assignment/자바_8주차_7.png">
            - student1(일반 사용자)로 관리자 API 호출 (403 Forbidden, 권한 없음)
            <img src="/images/assignment/자바_8주차_5.png">
        - 6단계 : 회원 등록하기 | POST | 201, 400
            - 관리자 계정으로 접속해 등록 테스트
            - '포스트맨'이라는 유저 계정 등록 (201 created)
            <img src="/images/assignment/자바_8주차_8.png">
            - '포스트맨'이라는 유저 중복 등록 불가능 메시지 (400 bad request)
            <img src="/images/assignment/자바_8주차_8(2).png">
            - 유저 이름만 등록, 필수값 누락 메시지 (400 bad request)
            <img src="/images/assignment/자바_8주차_8(3).png">
         - 7단계 : 권한 변경 및 삭제 | PATCH, DELETE | 200, 400, 403, 204
            - 권한 변경, 3번 계정 student1이 관리자 권한으로 변경됨 (200 ok)
            <img src="/images/assignment/자바_8주차_9.png">
            - 권한 변경 불가능 메세지 (400 bad request)
            <img src="/images/assignment/자바_8주차_9(2).png">
            - 관리자 권한으로 계정 삭제 (204 No content)
            <img src="/images/assignment/자바_8주차_9(3).png">
            - 유저 계정으로 다른 계정 삭제 불가능 (403 Forbidden)
            <img src="/images/assignment/자바_8주차_9(4).png">

        - 8단계 : 제공 화면에 우리 API 연결하기
             - 제공 화면(/admin/members-api)에서 목록, 조회(9999 -> 404), HTTP 요청 및 응답 확인
             <img src="/images/assignment/자바_8주차_10.png">

### 학습 기록
1. REST API는 화면(HTML) 대신 JSON 데이터를 주고받으며, 상태 코드(200, 201, 400, 403, 404, 405)로 결과를 표현한다는 것을 배웠다.
2. 엔티티를 그대로 반환하면 password 같은 민감 정보가 노출되므로, DTO(MemberResponse)로 필요한 필드만 내려줘야 한다.
3. ResponseEntity로 201 Created, 204 No Content, 400 Bad Request 등 상태 코드를 직접 지정할 수 있다.
4. 메서드에 @PatchMapping을 빠뜨리면 404가 나고, 메서드(GET/POST)가 안 맞으면 405가 나는 것을 직접 겪었다.
5. Postman에서 Basic Auth를 설정해 일반 사용자(403)와 관리자(200)의 권한 차이를 확인했다.

### 연습문제 
1. 회원 검색 API
    - GET /api/admin/members?keyword=student 호출 시 아이디/이름에 student가 포함된 회원만 조회됨 (200 OK)
    - @RequestParam(required = false) 와 findByUsernameContainingOrNameContaining 사용
    <img src="/images/assignment/자바_8주차_11.png">
2. 오류 처리 한 곳에 모으기 
    - 컨트롤러의 반복되던 try-catch를 제거하고, @RestControllerAdvice(ApiExceptionHandler)에서 IllegalArgumentException을 400 + {"error": "..."}로 한 번에 처리
    - 제거 전과 동일한 결과가 나오는 것을 확인
        - 관리자 계정으로 자기 자신의 권한 변경 불가능 
        <img src="/images/assignment/자바_8주차_12.png">
        - 아이디, 비밀번호 누락 시 등록 불가능 
        <img src="/images/assignment/자바_8주차_12(2).png">
        - 이미 사용중인 아이디는 등록 불가능 
        <img src="/images/assignment/자바_8주차_12(3).png">
        - 일반 계정으로 허용되지 않는 권한 
        <img src="/images/assignment/자바_8주차_12(4).png">


## 중간고사 시험 정리

구글 문서에 따로 정리하던 내용을 정리해 옮겼습니다. 

### 2주차 ppt 공부
1. 트렌드
   - 스프링 부트의 등장
     - 스프링 프레임워크 1.0 (2004년, XML 기반 설정으로 진입 장벽이 높음)
     - 스프링 부트 (2014년 등장, 작은 규모와 단순한 서블릿 관리가 핵심, 자바/JVM 위에서 실행)
     - 자동 환경설정, 자동 빌드·리로드 같은 편의 기능 강화
   - 전자정부 표준프레임워크 (eGov)
     - 2010년 이후 스프링 기반 공개 (최신 5.x 버전이 존재하나 기존 4.3.x가 대부분)
     - 국내 공공기관 웹 프로젝트 요구 기술 (자바, JSP, jQuery, eGov, 최근 스프링 부트 지원 시작)
     - 본 수업 환경: IntelliJ/Eclipse 대신 VS Code 사용
2. 개발 환경 설정 (실습)
   - 새 프로젝트 만들기
     - VS Code에서 Ctrl+Shift+P를 누르고 "spring maven" 입력
     - 버전 4.x, 패키징 Jar, 언어 Java, 자바 버전 25 설정
     - 필수 의존성 7가지 선택 (Spring Boot DevTools, Lombok, Spring Web, Spring Web services, Thymeleaf, Spring Data JPA, MYSQL Driver)
     - 폴더 경로에 한글 사용 금지
   - Maven 폴더 구조
     - src/main/java: 루트 패키지 경로
     - resources/static: CSS, 이미지, JS 파일을 두는 곳
     - resources/templates: HTML 템플릿 파일을 두는 곳
     - test: 테스트 코드 폴더
     - pom.xml: 빌드 및 의존성 설정 파일
3. 동작 과정과 개념
   - Tomcat (톰캣)
     - 스프링 부트에 내장된 WAS (Web Application Server, 동적 웹 페이지를 만들어 주는 서버)
     - 자바 기반 동적 웹 페이지를 실행하는 오픈소스
   - Spring 컨테이너 및 MVC 패턴
     - 자바 객체 생성·초기화·호출·종료 관리 및 의존성 주입(DI) 제공
     - DispatcherServlet: 프론트 컨트롤러 역할 수행 (URI 요청 전달 및 Thymeleaf 렌더링)
     - MVC 패턴: Model(데이터 저장), View(화면 구성), Controller(흐름 제어)
   - Thymeleaf 템플릿 엔진
     - HTML 기반 템플릿 엔진 (레거시 JSP 대비 장점)
     - 주요 문법: 선언 (<html xmlns:th="http://www.thymeleaf.org">), 텍스트 출력 (<span th:text="${data}"></span>), 주석 등
4. GitHub 연동
   - README.md 작성 후 스테이징(+, Commit, Push)을 통한 형상 관리

### 3주차 ppt 공부
1. 웹 호스팅 및 기술 스택
   - 일반 웹 호스팅(카페24 등) vs 맞춤형(VPS, 클라우드) 환경 비교
   - 배포 환경 구성 및 최종 견적서 작성의 중요성
2. 개인 포트폴리오 템플릿 (실습)
   - TemplateMo 578 (First Portfolio) 템플릿 활용 및 static/templates 폴더 구조화
   - Thymeleaf 자원 경로 수정 (th:href, th:src, @{...} 문법 적용)
3. 프로필 및 기술 수정
   - Hero 섹션 내 개인 소개 및 프로필 이미지(profile.png) 연동
   - Bootstrap Icons를 활용한 기술 스택 아이콘 교체 및 상세 페이지 연결 (target="_blank", rel="noopener noreferrer" 적용)

### 4주차 ppt 공부
1. 데이터베이스 및 MySQL 연동
   - RDB (MySQL) 및 ORM(JPA) 개념 도입
   - application.properties 설정 (spring.datasource.*, spring.jpa.*)
   - VS Code MySQL 확장을 통한 DB 관리 및 SQL 템플릿 활용
2. 계층별 패키지 구조 (MVC)
   - controller, model/domain, model/service, model/repository 계층 분리
   - JpaRepository를 상속받은 Repository를 통한 기본 CRUD 및 메서드 쿼리 구현

### 5주차 ppt 공부
1. 웹 보안 및 인증
   - OWASP Top 10 주요 항목 (접근 제어 실패, 인증 실패)
   - 비밀번호 저장: 일방향 해시 알고리즘 및 BCrypt 적용 (자동 솔트 및 느린 해시 기반 무차별 대입 방어)
   - 세션 기반 로그인 및 Spring Security 필터 체인 구조 이해
2. Spring Security 실습 및 구현
   - SecurityConfig 설정: PasswordEncoder, SecurityFilterChain 정의 (permitAll(), anyRequest().authenticated(), formLogin())
   - 회원가입(DTO, Service 암호화 처리) 및 로그인 연동 (UserDetailsService 구현)
   - 로그아웃 설정 및 Thymeleaf 시큐리티 익스텐션 활용 (sec:authorize, sec:authentication)

### 6주차 ppt 공부
1. 권한 관리 및 인가 (Authorization)
   - RBAC (Role-Based Access Control) 및 최소 권한 원칙
   - URL 기반 권한 제어 (.requestMatchers("/admin/**").hasRole("ADMIN"))와 메서드 기반 보안 (@EnableMethodSecurity, @PreAuthorize)
2. 관리자 페이지 및 예외 처리
   - 관리자 전용 AdminController 구현 및 권한 변경·삭제 기능 (화이트리스트 기반 역할 검증)
   - PRG 패턴 (Post-Redirect-Get) 적용 및 403 접근 거부 페이지 처리

### 7주차 ppt 공부
1. REST API 및 JSON
   - SSR vs CSR (React/Vue) 비교 및 REST 설계 원칙 (GET, POST, PATCH, DELETE)
   - @RestController와 객체-JSON 자동 변환
2. API 보안 및 응답 최적화
   - DTO(MemberResponse, RoleRequest)를 통한 민감 정보(비밀번호 해시) 노출 방지
   - Spring Security HTTP Basic 인증 적용 및 CSRF 예외 처리 (/api/**)
   - HTTP 상태 코드 (200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found) 활용

## 스프링 부트 및 백엔드 이론

1. 자바 및 JVM 환경
   - Java Virtual Machine: 바이트코드 실행, JIT 컴파일, 플랫폼 독립성 및 자동 메모리 관리(GC) 제공
   - 빌드 및 패키징: Maven 및 Gradle 기반 의존성 관리와 Jar 패키징
2. 웹 아키텍처 및 통신
   - 클라이언트-서버 구조: Browser -> Tomcat(WAS) -> Spring Boot -> Database 흐름
   - 시큐리티 필터 체인: 요청이 컨트롤러에 도달하기 전 보안 필터 통과 (CSRF, 인증, 인가 검사)
3. 데이터베이스와 ORM
   - JPA / Hibernate: 객체와 관계형 DB 테이블 간의 매핑을 자동화하고 영속성 컨텍스트를 통해 트랜잭션 관리
   - 커넥션 풀(HikariCP): 효율적인 데이터베이스 커넥션 관리

## 스프링 부트 및 시큐리티 문법 / 용어

1. 주요 어노테이션
   - @SpringBootApplication: 스프링 부트 자동 설정 및 컴포넌트 스캔 활성화
   - @Controller / @RestController: HTML 뷰 반환 컨트롤러와 JSON API 컨트롤러 구분
   - @GetMapping / @PostMapping / @PatchMapping / @DeleteMapping: HTTP 요청 메서드 매핑
   - @Entity, @Table, @Id, @GeneratedValue: JPA 엔티티 및 기본키 매핑
   - @Autowired: 스프링 빈 의존성 주입 (DI)
   - @PreAuthorize: 메서드 실행 전 보안 권한 검사
2. Thymeleaf 문법
   - th:text: 텍스트 데이터 바인딩
   - th:href / th:src: 동적 URL 및 자원 경로 매핑 (@{...})
   - th:each: 반복문 처리
   - sec:authorize / sec:authentication: 시큐리티 권한별 화면 제어 및 사용자 정보 출력
3. 예외 및 에러 처리
   - ResponseEntity: HTTP 상태 코드와 응답 본문을 함께 제어하는 객체
   - IllegalArgumentException: 잘못된 인자 전달 시 발생하는 예외 처리 및 400 Bad Request 반환


## 9주차 | 게시판 CRUD와 본인 확인 

### 실행 내용
1. 게시판 만들기(CRUD)
    - 1단계 : 제공 화면 복사 
    <img src="/images/assignment/자바_9주차_1.png">
    게시판 탭 추가 
    <img src="/images/assignment/자바_9주차_2.png">
    게시판+글 목록 화면
    - 2단계 : 글 엔티티 만들기 (작성자 연결)
        - Post.java, PostForm.java, PostRepository.java, PostService.java, BoardController.java를 생성한다.
        - Postform : 화면->컨트롤러로 넘어오는 입력값(제목+내용)을 담는다. (IN DTO폴더)
        - Post : DB에 저장되는 데이터 (제목, 내용, 작성자, 작성일)를 담아 둘을 구분한다. 작성자는 '화면'에서 받지 않고, 서버가 로그인한 회원으로 정해 Post에 연결한다. (IN domain 폴더)
        - PostRepository : Post를 저장 및 조회하는 DB접근 인터페이스이다. (IN repository폴더)
        - PostService : PostForm내부의 요소가 모두 갖춰져 있는지 검증 및 검사하고, username을 통해 작성자를 DB에서 찾아 연결, 전부 맞아떨어지면 작성 시간 등을 채워 포스트를 저장한다. (IN service 폴더)
        - BoardController : GET, POST 등 게시판의 요청을 받아 서비스에 넘기고, 템플릿을 렌더링하거나 URL로 보내는 등 화면 연결을 담당한다. (IN controller 폴더)
        <img src="/images/assignment/자바_9주차_2(2).png">
        글쓰기 화면(제목+내용)
        <img src="/images/assignment/자바_9주차_2(3).png">
        글 목록 
    - 3, 4단계 : 글쓰기, 목록, 상세 보기
        - 글쓰기 후 상세 화면으로 이동하고, 작성자가 로그인한 회원으로 저장되는가
        - 목록에 작성자(이름)가 잘 표시되는가
         <img src="/images/assignment/자바_9주차_2(4).png">
         게시글 글 세부 화면
        - 로그인 여부에 따라 결과가 다른가 (비로그인: 목록·상세는 열람 가능, 글쓰기 버튼 숨김, /board/write 접근 시 로그인 화면 / 로그인: 글쓰기 가능)
         <img src="/images/assignment/자바_9주차_2(5).png">
        게시글 세부 화면 (수정+삭제 버튼 추가)
        - 제목을 클릭했을 때 존재하는 글은 상세 정보가 표시되고, 존재하지 않는 글(예: /board/999)은 404 화면이 나오는가
    - 5단계 : 수정, 삭제 (문제:남의 글도 고쳐진다.)
        - PostService에 코드를 추가한다. 
            - 1) 수정 화면에 보여줄 글 조회 (본인 글만)
            - 2) 글 수정(본인 확인, 검증, 수정 시간 기록, UPDATE)
            - 3) 글 삭제 (본인 또는 관리자만, DELETE)
        - BoardController에 코드를 추가한다.
            - 1) 수정 화면 GET (기존 내용을 채운 수정 모드 form 리턴)
            - 2) 수정 처리 POST (성공하면 상세 화면으로 redirect, 검증 실패하면 form 다시 표시)
            - 3) 삭제 처리 POST (삭제 후 목록으로 redirect, 삭제 메시지 표시)
2. 본인확인을 통한 본인 글만 수정 및 삭제 
    - 6단계 : 본인 확인 (서버가 글의 주인을 확인)
        - 로그인한 사람=글쓴이가 일치하는지의 여부를 서버가 확인하도록 해야 한다. -> 수정은 본인만, 삭제는 본인or관리자만. 
        - PostService를 수정한다. 
            - 1) findForEdit() -> 수정화면에 본인글만 보이도록
            - 2) delete() -> 글 삭제는 본인 or 관리자만. 
            - 3) 메서드 추가 (글쓴이 본인 확인, 관리자 여부 확인)
        <img src="/images/assignment/자바_9주차_3.png">
        403 접근 권한 제한 

### 학습 기록
1. 게시판(CRUD)는 4가지 기능(쓰기CREATE, 읽기READ, 수정UPDATE, 삭제DELETE)를 지니고 각각의 화면 주소 접근 방식/메서드로 구성된다.
2. 역할을 계층으로 나누어 관리한다. 컨트롤러는 요청을 받아 화면을 연결하고, 서비스는 검증, 본인확인 등과 같은 실제 규칙을 처리하며, 리포지토리는 DB접근만 맡는다. 
3. PostForm은 입력값, Post는 저장 데이터로 분리된다. 
4. 작성자와 작성 시간은 사용자가 정하면 x, 서버가 정하도록 한다.
5. 남의 글도 수정 및 삭제되지 않기 위해선 버튼을 숨기는 것 뿐만이 아닌, 서버에서 글쓴이를 비교하도록 한다. (checkWriter를 이용.)

### 연습문제 
1. 조회수 : 상세 화면을 열 때마다 viewCount 1 증가 
    - PostService에서 read(id)를 추가, 글을 조회하여 viewCount를 1 올려 반환하도록 했다. 
    - BoardController의 detail()에서 findById(id)가 아닌 read(id)를 호출하면 찾기만 하는 것이 아닌, 조회를 올리고 반환하는 것이 가능하다. 
    <img src="/images/assignment/자바_9주차_4.png">
    게시글 내에서 조회가 표시됨 
    <img src="/images/assignment/자바_9주차_5.png">
    글 목록에서 조회가 표시됨
2. 내가 쓴 글 모아 보기 
    - PostRepository에 메서드 이름을 추가한다. (작성자의 유저네임을 찾아서, 번호를 큰 순서로 올리도록 할 것.)
    - PostService에 findMine(), BoardController에 /board/my를 추가. 로그인한 사람의 글만 조회하고, 목록 화면을 재사용하고 listTitle을 '내가 쓴 글'로 넘긴다.
    - 비로그인 접근은 SecurityConfig의 authenticated 규칙에 따라 로그인 화면으로 이동한다.
    <img src="/images/assignment/자바_9주차_5(2).png">
    내가 쓴 글 모음 


## 10주차 | 페이징 검색과 댓글 

### 실행 내용
1. 제공 화면 복사, 테스트 글 105개
<img src="/images/assignment/자바_10주차_1.png">

2. 페이징 
    - 1) 서비스    
        - PostService에 Pageable, Page를 추가한다.
            - Pageable : 몇 번째 페이지, 몇 개씩, 어떤 순서로(요청)
            - Page : 이번 페이지의 글 + 페이지 정보 (결과)
        - 한 페이지에 보여줄 글 수를 지정(PAGE_SIZE), 몇 페이지부터 시작할지를 결정(Math.max(page, 0)), 정렬 순서를 정함(Sort.by(DESC, "id)). 
        <img src="/images/assignment/자바_10주차_2.png">
    - 2) 컨트롤러
        - BoardController의 list()를 변경한다. 
        - 목록을 GET으로 얻고, 페이지 단위로 개수마다 나눔, 이번 페이지의 글 목록 지정(getContent()), 페이지 정보를 부여 
3. 검색
    - JPQL : 쿼리를 직접 쓴다 (@Query), SQL과 거의 같으나 엔티티와 필드 이름으로 쓰게끔 한다.
    - 1) 리포지토리 
        - PostRepository에 추가한다. 
        - LIKE %:keyword%를 통해 검색어가 들어간 게시글을 찾을 수 있도록 한다. 
        - Pageable pageable을 이용해 맨 뒤에 두면 ORDER BY · LIMIT · count 를 스프링이 붙일 수 있게끔 한다. 
    - 2) 서비스 
        - PostService의 findPage()를 바꾼다. 
        - 페이지 목록+검색을 실질적으로 진행시킨다. 
    - 3) 컨트롤러
        -BoardController의 list()를 바꾼다.
        - 검색창에 검색어를 유지하고, 페이지 링크에도 붙이게끔 한다. @RequestParam을 활용한다. 
    <img src="/images/assignment/자바_10주차_3.png">
    <img src="/images/assignment/자바_10주차_3(2).png"> 
4. 댓글 쓰기 및 삭제 
    - 댓글은 글 1개에 여러 개 달리는 1:N 관계이다. Comment가 post_id(글)와 member_id(작성자)를 외래 키로 가진다. (@ManyToOne)
    - 1) 댓글 엔티티 (Comment, comments 테이블)
        - 내용(필수, 500자까지)과 작성 시간(필수)을 정의한다.
        - Post 쪽에는 @OneToMany(mappedBy = "post")로 댓글 목록을 두어 글에서 댓글을 꺼낼 수 있고, 글을 지우면 댓글도 함께 지운다.
    <img src="/images/assignment/자바_10주차_4.png"> (댓글in게시글)
    <img src="/images/assignment/자바_10주차_4(2).png"> (댓글)
    <img src="/images/assignment/자바_10주차_4(3).png"> (댓글글자제한)
    - 2) 댓글 리포지토리 : findByPostOrderByIdAsc로 글별 댓글을 오래된 순으로 조회한다. (Asc 오래된 순/Desc 최신 순)
    - 3) 댓글 서비스 (CommentService)
        - 쓰기 : 내용 검증(빈 값, 500자 초과) -> 없는 글이면 404 -> 로그인한 회원을 찾아 작성자로 연결 -> 작성 시간 기록 -> 저장 순
        - 삭제 : 없는 댓글은 404, 관리자는 본인 확인을 건너뛰고, 그 외에는 본인 댓글만 삭제하며 남의 댓글은 403
    <img src="/images/assignment/자바_10주차_5.png"> (댓글삭제)
    <img src="/images/assignment/자바_10주차_5(2).png">(댓삭2.개인)
    - 4) 댓글 컨트롤러 (CommentController, /board/{postId}/comments)
        - 댓글 쓰기 POST : 로그인한 사람(Principal)의 username과 내용을 서비스에 넘기고, 상세 화면의 댓글 위치(#comments)로 redirect한다. 검증 실패 시 ?commentError를 붙여 안내 메시지를 띄운다.
        - 댓글 삭제 POST /{id}/delete : 서비스에 삭제를 맡기고, 상세 화면으로 돌아가 ?commentDeleted로 삭제 메시지를 띄운다.
        - 비로그인은 SecurityConfig의 authenticated 규칙에 따라 컨트롤러에 오기 전에 로그인 화면으로 이동한다.
    - 화면(1차 안내)과 서버(진짜 검사)의 구분 : 댓글 쓴 사람에게는 삭제 버튼, 관리자에게는 관리자 삭제 버튼만 보이지만, 실제로 막는 건 서비스의 검사이다.

5. 삭제 정리 
    - 글 삭제 정리
        - Post의 댓글 목록에 cascade=REMOVE를 두어, 글을 지우면 그 글의 댓글도 함께 지운다. 댓글은 post_id 외래 키(필수)를 가지므로, 이 설정이 없으면 댓글이 남은 글은 삭제 시 DB 오류가 난다.
        - 삭제 버튼에 confirm 팝업을 달아 실수로 지우는 것을 막고, 삭제 후 목록에 삭제 메시지를 표시한다.
        - 목록에는 post.comments.size()로 글마다 댓글 수를 표시한다.
        <img src="/images/assignment/자바_10주차_6.png"> (게시판댓글갯수)
        <img src="/images/assignment/자바_10주차_6(2).png"> (게시글삭제)
        <img src="/images/assignment/자바_10주차_6(3).png">(글삭제팝업)
    - 회원 삭제 정리 (리포지토리)
        - PostRepository와 CommentRepository에 existsByAuthor(Member author)를 추가해, 이 회원이 쓴 글·댓글이 있는지 확인한다. (메서드 이름만으로 SELECT가 만들어진다.)
    - 회원 삭제 정리 (서비스)
        - MemberService의 deleteMember()에서 관리자만 실행하고(@PreAuthorize), 없는 회원이면 예외, 자기 자신이면 거부(checkNotMe)한다.
        - 글이나 댓글이 있는 회원은 삭제할 수 없다는 메시지와 함께 거부하고, 모두 통과하면 삭제(DELETE)한다.
        - 글과 댓글은 회원을 가리키는 외래 키(member_id, 필수)를 가지므로, 미리 확인하지 않으면 DB 오류가 난다.

### 학습 기록
1. 페이징 : 필요한 만큼 글을 "나눠서" 보여 주는 것. (페이지 번호, 더보기 버튼, 무한 스크롤 등의 방법이 있다. > 프로젝트에선 '페이지 번호' 방식을 사용한다.)
2. 검색 : 글이 많아질수록 목록보다 검색으로. (프로젝트에서는 작은 게시판, DB의 LIKE를 이용하여 검색한다.)
3. 댓글 : 글에 대한 대화가 일어나는 곳. (댓글 모습, 삭제 규칙이 필요된다.)

### 연습문제 
1. 내가 쓴 글 + 페이징 : GET /board/my?page=0
    - PostRepository에 findByAuthor_Username(username, Pageable)을 추가한다. (메서드 이름 조회도 마지막에 Pageable만 더하면 Page가 된다.)
    - PostService에 findMyPage()를 추가해 10개씩, 최신 글이 위로 오도록 조회한다.
    - BoardController의 /board/my에서 page와 pageUrl("/board/my")을 넘겨, 페이지 링크가 /board/my?page=1로 바뀌게 한다.
    <img src="/images/assignment/자바_10주차_연습1.png">
2. 작성자로 검색
    - PostRepository에 searchByWriter()를 추가한다. (JPQL : p.author.name LIKE %:name%, posts와 member가 자동으로 JOIN된다.)
    - PostService의 findPage()에서 type이 "writer"면 작성자 검색, 아니면 제목+내용 검색으로 나눈다.
    - BoardController에서 type을 넘기면 검색 범위 선택 상자가 나타나고, 2페이지에서도 type=writer가 유지된다.
    <img src="/images/assignment/자바_10주차_연습2.png">


## 11주차 | 신청 바구니와 트랜잭션 
### 실행 내용
1. 모집글 및 포스터 업로드 
    - 1단계: 모집글(정원, 남은 자리)
        - 1) 엔티티
            - Post.java를 수정한다. 
            - 정원이 있으면 모집글, null이면 일반 글 형태.
            - 신청한 인원은 처음에 0이고, 신청 확정마다 1이 증가한다. 
            - 모집글인지, 마감인지, 남은 자리가 있는지의 틀을 잡는다. 
        - 2) 폼 및 서비스 
            - PostForm.java에 추가 -> 앞서 정의한 것을 형태로 표현한다.
            - PostService.java에 추가 -> 모집 인원 안내를 표시한다.
        <img src="/images/assignment/자바_11주차_1.png"> 
    - 2단계 : 포스터 업로드 
        - 1) 폼 및 서비스 
            - PostForm.java에 추가 -> 포스터 이미지 형식을 정의한다.
            - PostService.java에 추가 ->업로드 파일의 저장소를 정의하고, 파일의 이름도 정의한다. 
        - 2) 이미지 보여 주기
            - WebConfig.java를 생성해 /uploads/주소를 프로젝트 폴더의 uploads/와 연결한다.
            - SecurityConfig.java에서 /uploads/를 로그인 없이도 볼 수 있게 허용한다. 
        <img src="/images/assignment/자바_11주차_2.png">
2. 신청 바구니 및 신청 확정 
   2. 신청 바구니 및 신청 확정
    - 3단계 : 신청 바구니(세션)
        - PostService에 findAllById()를 추가해 바구니의 글 번호들을 한 번에 조회한다.
        - CartController.java를 생성한다. 담기·빼기는 상태를 바꾸는 요청이라 POST로 처리한다.
        - 없는 글이면 404, 일반 글은 담지 않고, 같은 글을 두 번 담아도 1개이다. (Set)
        - 바구니는 세션에 글 번호만 담고, 처음이면 빈 바구니를 만들어 넣는다.
    <img src="/images/assignment/자바_11주차_3.png">
    <img src="/images/assignment/자바_11주차_4.png">
    - 4단계 : 신청 확정
        - Enrollment.java : 신청 내역. 회원과 모집글을 각각 다대일로 연결한다.
        - EnrollmentRepository.java : 이미 신청했는지 확인하고, 내 신청 내역을 최근 순으로 찾는다.
        - EnrollmentService.confirm() : 글마다 (1)검사(이미 신청, 마감) -> (2)저장(신청 내역 INSERT) -> (3)차감(신청 인원 +1 UPDATE) 순서로 처리한다.
        - CartController : 성공하면 바구니를 비우고, 실패하면 이유를 보여 준다.
    <img src="/images/assignment/자바_11주차_5.png">
    <img src="/images/assignment/자바_11주차_6.png">
    - 5단계 : 트랜잭션
        - 문제 : 글을 하나씩 처리하다 중간에 실패하면, 앞의 글만 신청된 채 남는다.
        - 해결 : confirm()에 @Transactional을 붙여 하나로 묶는다. 중간에 예외가 나면 롤백되어 앞의 INSERT·UPDATE까지 전부 취소된다.
        - 프록시 : 스프링이 메서드를 감싸는 대리 객체로 트랜잭션을 열고, 끝나면 커밋하거나 예외 시 롤백한다.
        - 변경 감지 : 트랜잭션 안에서 바꾼 엔티티 값(신청 인원)은 커밋 때 자동으로 UPDATE된다.
        - 확인 : 글 A, 이미 신청한 글 B 순서로 담고 확정하면 B에서 실패하고, A도 신청되지 않는다. 

### 학습 기록
1. 파일 : 파일은 글자보다 크고, 위험하다. 저장 비용을 잡아먹고 다양한 악성 파일에 악용될 가능성이 크다. 따라서 추가 설정을 통해 크기 제한, 형식 검사, 이름 바꾸기 등을 활용하는 것이 전형적이다. (프로젝트에서는 서버 폴더를 활용하여 바로 구현한다.)
2. 장바구니 : 장바구니가 보관되는 것은 로그인 전-브라우저 및 세션, 로그인 후-DB ->휴대폰, PC어디서나 같은 장바구니다. (프로젝트에서는 세션에 보관하여 '잠깐 담아 두는 바구니'로 활용, 로그아웃 시나 장시간 요청이 없을 때 사라진다.)
3. 트랜잭션 : 대표적인 예시가 계좌 이체(출급+입금 프로세서)이다. 결제 자체의 묶음을 트랜잭션이라 칭한다. (프로젝트에서는 모집글 신청 방식을 통해 구현하기로 한다.)

### 연습문제 
1. 신청 취소 : POST /cart/enrollments/{id}/cancel
    - EnrollmentService에 cancel()을 추가한다. 신청 내역을 찾아(없으면 404) 본인 신청인지 확인하고(남의 것은 403), 신청 내역을 삭제하면서 모집글의 신청 인원을 1 줄인다.
    - 두 작업(신청 내역 삭제 + 인원 -1)은 @Transactional로 한 트랜잭션에 묶고, 인원은 save() 없이 변경 감지로 UPDATE한다.
    - CartController에 취소 요청을 추가하고, 성공하면 "신청이 취소되었습니다."를 보여 준다. cart.html의 연습 1 주석을 풀어 신청 내역에 취소 버튼이 보이게 한다.
    - 마감된 글도 취소하면 인원이 줄어 다시 "모집 중"이 된다. (남은 자리는 저장하지 않고 정원 - 신청 인원으로 계산하기 때문이다.)
    <img src="/images/assignment/자바_11주차_연습1.png">
    신청 취소 후 메시지와 신청 인원 변화
2. 삭제 정리
    - 신청자가 있는 모집글 : PostService.delete()에서 신청 내역이 있으면(existsByPost) 예외를 던지고, BoardController가 ?deleteError를 붙여 상세 화면으로 돌려보내 안내 메시지를 보여 준다. (삭제 권한 검사를 먼저 해서 남의 글은 403을 받는다.)
    - 신청 내역이 있는 회원 : MemberService.deleteMember()에서 삭제 전에 신청 내역을 확인(existsByMember)해 있으면 삭제를 막는다.
    - 글을 지우면 포스터 파일도 함께 삭제한다. (fileStore.delete, 포스터가 없으면 null이라 아무 일도 하지 않는다.)
    - 글의 댓글은 함께 지우지만(cascade), 신청 내역은 막는다. 신청한 사람이 있는데 글이 사라지면 안 되고, 회원을 지우면 신청 인원 계산이 어긋나기 때문이다.
    <img src="/images/assignment/자바_11주차_연습2.png">


## 12주차 | Websocket 실시간 알림 

### 실행 내용
1. 남은 자리 실시간
    - 1단계 : websocket 켜기
        - 1) 의존성 : pom.xml을 수정하여 WebSocket+STOMP의 실시간 알림을 위한 의존성을 추가한다. 
        - 2) 시큐리티 : SecurityConfig.java를 수정하여 "/ws"를 추가, 남은 자리는 비로그인도 볼 수 있도록 설정한다. (개인 알림은 로그인한 사람만 받는다.)
        <img src="/images/assignment/자바_12주차_1.png">
    - 2단계 : 남은 자리 메세지 보내기 
        - 1) 메세지 모양 : dto 폴더에 SeatMessage.java를 생성하여, 서버->모든 브라우저로 보내는 메시지를 JSON으로 변환해 전달한다. record는 getter 대신 postId()처럼 필드명으로 값을 꺼내며, '보내고 끝나는 메시지'에 활용이 어울린다.
        - 2) 보내기 : EnrollmentService.java를 수정한다. '남은 자리'를 바로 보낼 수 있도록 스프링이 만들어 준 메시지 보내기 도구(SimpMessagingTemplate)를 세팅한다. 
    - 3단계 : 커밋 뒤에 보내기 (이벤트)
        - 신청 처리 중 메시지를 바로 보내면, 롤백되었는데도 "신청됨"이 화면에 나가 DB와 어긋날 수 있다. 그래서 서비스에서는 이벤트만 발행하고, 전송은 커밋이 끝난 뒤에 하도록 분리한다.
        - 1) 리스너 : RealtimeNotifier.java를 생성하고 @TransactionalEventListener를 붙여, 커밋이 성공했을 때만 전송한다. (롤백되면 보내지 않는다.)
        - 2) 이벤트 발행 : EnrollmentService.confirm() 안에서 직접 전송하던 두 줄을 publishEvent로 바꾼다.
    - 4단계 : 모집글 쓴 사람에게 개인 알림 
        - 남은 자리는 모두에게, '신청 알림'은 모집글을 쓴 사람(작성자) 에게만 보낼 수 있도록 설정한다. 
        - 1) 메시지 및 리스너 : Notification.java를 생성한다. 서버에서 한 사람으로 보낼 수 있도록 받을 사람의 아이디를 지정한다.
        - 2) 이벤트 발행 : EnrollmentService.java에 관련 내용을 추가한다. 모집글을 쓴 사람에게 알릴 수 있도록 convertAndSendToUser로 모집글 작성자에게만 /user/queue/notifications로 전송한다.
        <img src="/images/assignment/자바_12주차_2.png">
2. 신청, 댓글 알림 
    - 연습문제 및 13주차에서 계속 

### 학습 기록
1. WebSocket : 하나의 연결을 계속 열어 두고 서버와 클라이언트가 양방향으로 데이터를 주고받는 프로토콜이다. 실시간을 만드는 방법에 쓰이는, 자주 바뀌고 많은 사람이 봐야하는 경우에 이용된다.
2. STOMP : websocket에서 쓰이는 약속이다. '구독-이 주소의 소식을 받는다', '발행-이 주소로 보낸다', '브로커-구독한 사람들에게 나눠 준다' 의 구조를 따른다. WebSocket 자체는 메시지 형식을 정하지 않아서, 그 위에 STOMP 같은 약속을 얹어 쓰는 것이다.

### 연습문제 
1. 신청기 개선 - 실시간 취소 
    - 1) 이벤트 발행 : EnrollmentService.cancel()은 이미 @Transactional이므로, confirm()과 같은 방식으로 이벤트 두 줄만 추가한다.
        - 남은 자리 : eventPublisher.publishEvent(SeatMessage.from(post)) -> /topic/seats를 구독한 모든 브라우저에 전달되어 '마감 -> 모집 중'으로 바뀐다.
        - 취소 알림 : new Notification(작성자 아이디, "OO님이 '...' 신청을 취소했습니다.", postId) -> 모집글 작성자 한 명에게만 전달된다. (내 글에 내가 취소하면 생략)
    - 2) 순서 : appliedCount를 줄인 뒤에 이벤트를 만들어야 메시지에 감소된 숫자가 담긴다.
    - 3) RealtimeNotifier는 SeatMessage, Notification 두 타입의 리스너가 이미 있어 수정하지 않았다.
    - 확인 : 마감된 글을 취소하면 열어 둔 상세 화면이 새로고침 없이 '마감 -> 모집 중', 남은 자리 1로 바뀌고, admin 화면에 취소 알림 팝업이 뜬다.
    <img src="/images/assignment/자바_12주차_연습1.png">

2. 신청기 개선 - 댓글 알림 
    - 1) 이벤트 발행 : CommentService.write()에서 댓글을 저장한 뒤 Notification 이벤트를 발행한다. 받는 사람(to)은 이름이 아니라 로그인 아이디(post.getAuthor().getUsername())를 사용한다.
    - 2) @Transactional 추가 : 10주차의 write()에는 @Transactional이 없었다. 트랜잭션이 없으면 @TransactionalEventListener는 실행되지 않으므로, 이벤트를 던져도 알림이 오지 않는다. 그래서 write()에 @Transactional을 붙였다.
    - 3) 확인 : student1이 admin의 글에 댓글을 달면 admin 화면에 팝업과 종 뱃지가 뜬다. admin이 자기 글에 댓글을 달면 알림이 없다. @Transactional을 잠시 빼고 실행하면 알림이 오지 않는 것도 확인했다.
<img src="/images/assignment/자바_12주차_연습2.png">

## 13주차 | 동시성 제어와 선착순 신청 

### 실행 내용
0. 문제 
    - 1) 선착순 서비스
        - 정해진 시각에 사용자가 한꺼번에 몰린다. 모집 정원은 한정되어 있으므로 (1) 정원 초과 금지, (2) 중복 신청 금지를 지켜야 한다.
        - 서버는 같은 순간에 들어온 요청을 스레드로 동시에 처리한다.
    - 2)  동시성 문제 
        - 혼자 누르면 정상이지만, 여럿이 동시에 누르면 검사를 여럿이 함께 통과해 정원 초과, 신청 인원 숫자와 실제 신청 수의 불일치(갱신 분실), 중복 신청, 500 오류(교착 상태)가 생긴다.
        - 해결 방법 : DB 잠금(FOR UPDATE) + DB 제약(UNIQUE)
1. 선착순 신청(잠금)
    - 1단계 : 신청 API
        - 1) 컨트롤러 : 컨트롤러에 EnrollmentApiController.java 를 생성하여 동시 신청 실험용 신청 API를 세팅한다. 
        - 2) 서버 검사(409) :  EnrollmentService.java 를 수정한다. API는 화면 담기 버튼을 거치지 않고, 서버에서 다시 검사할 수 있도록 한다. 정원이 마감되었다면 이미 신청되었다는 409 에러를 띄운다.
        - 3) 409 응답 : 7주차에 만든 @RestControllerAdvice 클래스에 IllegalStateException 핸들러를 추가했다. 정원 마감, 이미 신청, 모집글이 아닌 글은 모두 409 Conflict + {"error": "..."}로 응답한다.
        <img src="/images/assignment/자바_13주차_1.png">
    - 2단계 : 30명 동시 신청(잠금 없음)
        - 제공된 /rush.html에서 모집글 번호, 서로 다른 회원(user01~), 요청 수 30으로 동시에 보냈다.
        - 결과 : 정원보다 많이 성공했고, 아무 잘못이 없는데 500도 발생했다.
        <img src="/images/assignment/자바_13주차_2(정원보다 많이 성공).png">
        <img src="/images/assignment/자바_13주차_2(2)(모집글 마감 뷰).png">
        - SQL 3 확인 쿼리로 DB를 확인하니 신청인원(applied_count)과 실제신청(enrollments)이 어긋났다.
        <img src="/images/assignment/자바_13주차_2(3)(sql을 통한 실제 신청현황 확인).png">
    - 3단계 : 비관적 잠금 (FOR UPDATE)
        - 1) PostRepository에 findByIdForUpdate()를 추가했다. @Lock(PESSIMISTIC_WRITE)가 SELECT... FOR UPDATE로 바뀌어 먼저 잡은 트랜잭션이 끝날 때까지 다른 요청은 기다린다.
        - 2) EnrollmentService.confirm()에서 모집글을 읽는 findById를 findByIdForUpdate로 한 줄만 바꿨다.
        - 결과 : 정원만큼만 성공하고 나머지는 409 "정원이 마감되었습니다", 500은 사라졌다. DB의 신청인원과 실제신청도 일치한다.
        <img src="/images/assignment/자바_13주차_3(비관적 잠금 성공 뷰).png">
        <img src="/images/assignment/자바_13주차_3(2)(비관적 잠금 성공 sql확인 뷰).png">

2. 중복 신청 막기 
    - 문제 확인 : 잠금을 넣었어도 user01 한 명이 같은 모집글(140, 141)에 여러 번 동시에 보내면 중복 신청이 들어간다. 모집글 행만 최신 값을 읽고(FOR UPDATE), "이미 신청" 검사는 트랜잭션 첫 조회 시점의 스냅숏을 보기 때문이다.
    - 4단계 : UNIQUE 제약으로 중복 막기
        - 1) Enrollment.java의 @Table에 @UniqueConstraint(columnNames = {"member_id", "post_id"})를 추가했다. 같은 회원과 같은 모집글은 DB가 한 줄만 허용한다.
        - 2) EnrollmentService.confirm()의 save()를 try-catch로 감싸 DataIntegrityViolationException을 IllegalStateException("이미 신청한 모집글입니다")로 바꿔 던진다. 500 대신 409로 응답하고 트랜잭션은 롤백된다.
        - 3) 중복 줄이 남은 채 재시작하면 제약이 조용히 생기지 않으므로, SQL 4 초기화 -> 재시작 후 SQL 5로 member_id, post_id 두 줄이 나오는지 확인했다.
        <img src="/images/assignment/자바_13주차_6(4단계 sql 확인).png">
    - 테스트 1 : user01 혼자 30번 동시 신청
        - 모집글 D(140) : 성공 1, 거절 29(정원 마감), 서버 오류 0
        <img src="/images/assignment/자바_13주차_4(140 유저1_30번).png">
        - 모집글 E(141) : 성공 1, 거절 29("이미 신청한 모집글입니다"), 서버 오류 0
        <img src="/images/assignment/자바_13주차_4(2)(141 유저1_30번).png">
        - SQL ③ 결과 D, E 모두 신청인원 1 = 실제신청 1, 중복 0이었다.
        <img src="/images/assignment/자바_13주차_4(3)(140 , 141번 sql뷰 ).png">
    - 테스트 2 : 서로 다른 회원 30명 동시 신청 (잠금 + UNIQUE)
        - D(140) : 성공 1, 거절 29, 서버 오류 0
        <img src="/images/assignment/자바_13주차_5(140 서로다른유저_30번).png">
        - E(141) : 성공 5, 거절 25, 서버 오류 0
        <img src="/images/assignment/자바_13주차_5(2)(141 서로다른유저_30번).png">

### 학습 기록
1. 경쟁 상태(Race Condition) : "읽기 > 검사 > 저장" 사이의 틈에 다른 요청이 끼어들어, 결과가 누가 먼저 끝나느냐에 달린 상태이다. 
2. 갱신 분실 : 둘 다 옛날 값으로 고쳐 저장해서 한 번의 변경이 사라지는 현상이다. 두 명이 신청했는데 신청인원은 1이 된다.
3. 교착 상태(Deadlock) : 두 트랜잭션이 서로의 잠금을 기다리다 멈추는 상태이다. MySQL이 하나를 롤백해서 500이 된다. (Deadlock found when trying to get lock)
4. DB 잠금(비관적 잠금) : 읽을 때 잠가서 같은 줄을 한 명씩 차례로 고치게 한다. 늦은 요청은 기다렸다가 최신 값으로 처리한다. 충돌이 잦은 선착순에 어울린다.
5. 낙관적 잠금 : 저장할 때 버전을 비교하고 늦은 요청은 실패시킨다. 충돌이 드문 글 수정, 내 정보 수정 등에 어울린다.
6. 스냅숏 읽기 : MySQL 기본 격리 수준(REPEATABLE READ)에서 보통 SELECT는 첫 조회 시점의 값을 본다. FOR UPDATE만 최신 값을 읽는다.
7. DB 제약(UNIQUE) : 같은 줄이 두 번 들어가지 못하게 DB가 마지막으로 막는다. 코드 검사(existsBy...)는 친절한 안내이고, UNIQUE는 마지막 방어선이다. 둘 다 쓴다.
8. 서버가 여러 대일 때 : 자바 synchronized는 서버 한 대의 메모리 안에서만 줄을 세우므로 소용이 없고, DB 잠금과 UNIQUE는 DB 하나를 함께 쓰면 동작한다.
9. 정리 : 정원은 FOR UPDATE가, 중복은 UNIQUE가 지킨다. 동시성 버그는 동시에 보내 봐야 보인다.

### 연습문제 
1. 신청기 개선하기 - 잠그는 순서
    - 문제 : 모집글 F(142), G(143)를 함께 신청하는데 짝수 번째 회원은 순서를 거꾸로(G,F) 보낸다. 정원이 30으로 넉넉한데도 일부가 500(교착 상태)이 된다. 한 요청은 F를 잠그고 G를 기다리고, 다른 요청은 G를 잠그고 F를 기다려 서로의 잠금을 기다리기 때문이다.
    - 1) 고치기 전 : 142,143, 서로 다른 회원 30명, "짝수 번째는 거꾸로" 체크로 실험했다. 성공 23, 서버 오류(500) 7이 나왔다. 짝수 번째 회원(143,142 순서)이 500을 받았다.
        <img src="/images/assignment/자바_13주차_연습1(고치기 전).png">
        - SQL 3 : F, G 모두 신청인원 23 = 실제신청 23이다. 500이 된 7건은 롤백되어 DB에 남지 않았다.
        <img src="/images/assignment/자바_13주차_연습1(2)(고치기 전 sql뷰).png">
    - 2) 고친 후 : confirm()에서 postIds를 TreeSet에 담아 번호 순으로 정렬한 뒤 잠그도록 했다. 모든 요청이 같은 순서(F -> G)로 잠그니 서로 기다리는 일이 없다.
        - 결과 : 30명 모두 성공, 서버 오류 0.
        <img src="/images/assignment/자바_13주차_연습2(고친 후).png">
        - SQL 3 : F, G 모두 신청인원 30 = 실제신청 30으로 일치했다.
        <img src="/images/assignment/자바_13주차_연습2(2)(고친 후 sql 뷰).png">
    - 3) 정리 : 여러 행을 잠글 때는 모든 요청이 같은 순서로 잠가야 교착 상태가 생기지 않는다.


## 기말고사 시험 정리 

### 9주차 ppt 공부 
1. 함수·파라미터
    - findForEdit(): 본인 글만 조회 -> 남의 글은 수정 화면 불가
    - delete(): 본인 또는 관리자만 삭제 -> 그 외 403
    - checkWriter(): 로그인 username과 글쓴이 비교 -> 다르면 예외
    - read(id): 조회 + viewCount 1 증가 (findById는 조회만)
    - findMine(), /board/my: 내 글만 최신순 조회 -> 목록 화면 재사용

2. 용어 및 동작과정
    - CRUD: 쓰기·읽기·수정·삭제, 상태를 바꾸면 POST
    - 계층 분리: 컨트롤러(화면 연결) / 서비스(규칙) / 리포지토리(DB 접근)
    - PostForm(입력값) / Post(저장 데이터) 분리 -> 작성자 조작 방지
    - 작성자·시간은 서버가 지정 -> 남의 이름으로 작성 불가
    - 버튼 숨김은 1차 안내, 서버의 본인 확인이 진짜 방어
    - 403: 권한 없음 / 404: 글 없음

### 10주차 ppt 공부 
1. 함수·파라미터
    - Pageable: 요청(페이지, 개수, 정렬) -> Page: 결과(글 목록 + 페이지 정보)
    - PAGE_SIZE: 한 페이지 글 수
    - Math.max(page, 0): 음수 페이지를 0으로 보정
    - Sort.by(DESC, "id"): 최신 글이 위로
    - getContent(): Page에서 글 목록만 꺼냄
    - @Query + LIKE %:keyword%: JPQL로 검색어 포함 글 조회
    - @RequestParam: page, keyword, type 값을 URL에서 받음
    - findByPostOrderByIdAsc: 글별 댓글 오래된 순 (Desc는 최신 순)
    - existsByAuthor(): 쓴 글·댓글 유무 확인 -> 있으면 회원 삭제 거부
    - findByAuthor_Username(username, Pageable): 내 글 페이징

2. 용어 및 동작과정
    - JPQL: 엔티티·필드명으로 쓰는 쿼리, JOIN 자동
    - 1:N: @ManyToOne(댓글->글) / @OneToMany(mappedBy)(글->댓글)
    - cascade=REMOVE: 글 삭제 시 댓글도 삭제 (없으면 FK 오류)
    - 회원 삭제 전 글·댓글 확인: FK 오류 방지
    - 댓글 쓰기: 검증 -> 글 확인(404) -> 작성자 연결 -> 시간 기록 -> 저장
    - 댓글 삭제: 본인 또는 관리자, 남의 댓글은 403

### 11주차 ppt 공부 
1. 함수·파라미터
    - findAllById(): 바구니 글들을 한 번에 조회
    - confirm(): 검사 -> INSERT -> 신청 인원 +1
    - cancel(): 본인 확인 -> 내역 삭제 + 인원 -1 -> 마감이면 다시 모집 중
    - existsByPost / existsByMember: 신청 내역 있으면 글·회원 삭제 막음
    - fileStore.delete: 글 삭제 시 포스터 파일도 삭제
    - 남은 자리 = 정원 − 신청 인원 (저장 안 하고 계산)

2. 용어 및 동작과정
    - 세션 바구니: 글 번호만 저장, Set으로 중복 방지, 로그아웃·장시간 미요청 시 소멸
    - 담기·빼기는 POST (상태 변경)
    - 트랜잭션: 여러 작업을 하나로 묶음 -> 실패 시 전부 롤백, 성공 시 커밋
    - 프록시: 메서드를 감싸 트랜잭션 열기 -> 커밋/롤백
    - 변경 감지: 값을 바꾸면 save() 없이 커밋 때 자동 UPDATE
    - 파일 업로드: 크기 제한·형식 검사·이름 변경 필요
    - WebConfig: /uploads/ 주소를 uploads 폴더에 연결

### 12주차 ppt 공부 
1. 함수·파라미터
    - SimpMessagingTemplate: 서버 -> 브라우저 메시지 전송 도구
    - convertAndSendToUser(받는 사람, 주소, 메시지): 한 사람에게만 전송
    - publishEvent(): 직접 전송 대신 이벤트만 발행
    - @TransactionalEventListener: 커밋 성공 시에만 전송 -> 롤백 시 미전송
    - SeatMessage(record): 남은 자리 메시지 / Notification: 개인 알림 메시지
    - /topic/seats: 전체 / /user/queue/notifications: 개인

2. 용어 및 동작과정
    - WebSocket: 연결 유지, 양방향 통신
    - STOMP: 구독 · 발행 · 브로커 구조
    - 커밋 뒤 전송: 롤백됐는데 "신청됨"이 뜨는 불일치 방지
    - @Transactional이 없으면 이벤트 리스너가 실행되지 않음
    - cancel(): 인원을 줄인 뒤 이벤트 생성 -> 감소된 숫자가 전달됨
    - 내 글에 내가 한 행동은 알림 생략

### 13주차 ppt 공부
1. 함수·파라미터
    - findByIdForUpdate() + @Lock(PESSIMISTIC_WRITE): FOR UPDATE로 행 잠금 -> 정원만큼만 성공
    - @UniqueConstraint(member_id, post_id): 중복 신청을 DB가 차단
    - DataIntegrityViolationException -> IllegalStateException: 500 대신 409
    - TreeSet 정렬 후 잠금: 모두 같은 순서로 잠가 교착 방지
    - @RestControllerAdvice 409 핸들러: 정원 마감·중복·모집글 아님 -> 409 + {"error"}

2. 용어 및 동작과정
    - 경쟁 상태: 읽기 -> 검사 -> 저장 사이에 끼어들어 정원 초과·중복 발생
    - 갱신 분실: 옛날 값으로 덮어써 변경 하나가 사라짐
    - 교착 상태: 서로의 잠금을 기다리다 멈춤 -> 하나 롤백 -> 500
    - 비관적 잠금: 읽을 때 잠금, 충돌 잦은 선착순에 적합
    - 낙관적 잠금: 저장 때 버전 비교, 충돌 드문 수정에 적합
    - 스냅숏 읽기(REPEATABLE READ): FOR UPDATE만 최신 값, 그래서 UNIQUE 필요
    - existsBy는 안내, UNIQUE는 마지막 방어선
    - synchronized: 서버 한 대 안에서만 유효, 여러 대면 DB 잠금·UNIQUE
    - 정리: 정원은 FOR UPDATE, 중복은 UNIQUE
