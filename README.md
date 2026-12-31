# MP_TermProject_BE · 응원팀 경기 일정 조회

응원팀과 경기 일정을 조회하는 모바일 프로젝트의 Spring 백엔드입니다. 외부 축구 데이터에서 시즌, 팀, 선수, 경기 정보를 읽어 JPA로 저장하고, 사용자가 선택한 팀과 날짜를 기준으로 경기 정보를 돌려줍니다.

## 수동 적재와 조회 순서

처음 실행할 때는 아래의 [로컬 실행](#로컬-실행) 절차로 서버와 데이터베이스를 준비합니다. 1·2단계에서는 외부 API를 호출해 데이터를 저장하므로, 이미 데이터를 적재했다면 등록된 사용자와 팀으로 조회부터 확인할 수 있습니다.

| 순서 | 요청 | 하는 일 |
| --- | --- | --- |
| 1 | `POST /build/data/initial` | 종목, 카테고리, 대회 기초 데이터를 차례로 적재 |
| 2 | `POST /build/data/annual` | 시즌, 참가 팀, 선수, 날짜별 경기 정보를 차례로 적재 |
| 3 | `POST /user/selectteam` | 가입한 사용자의 `email`과 적재한 팀 이름 `team`으로 응원팀 지정 |
| 4 | `POST /myteam`, `POST /myteam/event` | 응원팀 또는 해당 날짜의 경기 조회 |

[초기·연간 적재 컨트롤러](src/main/java/com/gachon/springtermproject/controller/DataBuildController.java)는 외부 API를 호출하고 DB에 기록합니다. 먼저 기초 데이터를 구성한 뒤 연간 적재를 실행합니다. [사용자 API](src/main/java/com/gachon/springtermproject/controller/UserController.java)에는 가입(`POST /user/signin`)과 로그인(`POST /user/logIn`) 경로가 있습니다. [응원팀 지정](src/main/java/com/gachon/springtermproject/service/UserService.java)에서는 팀 이름으로 데이터를 찾습니다.

### 날짜별 경기 조회 예시

[날짜별 경기 조회](src/main/java/com/gachon/springtermproject/controller/MyTeamController.java)에 `POST /myteam/event` 요청을 보냅니다. 본문의 이메일과 날짜는 실제로 등록한 사용자와 적재된 경기 날짜로 바꿉니다.

```json
{
  "email": "fan@example.com",
  "date": "2023-06-01 00:00:00.000"
}
```

서버는 `date`를 `yyyy-MM-dd HH:mm:ss.SSS` 형식으로 읽고 시각을 자정으로 맞춘 뒤 [해당 시각에 저장된 경기](src/main/java/com/gachon/springtermproject/repository/EventRepository.java)를 찾습니다. [조회 서비스](src/main/java/com/gachon/springtermproject/service/MyTeamService.java)는 해당 사용자의 응원팀이 참가한 첫 번째 경기의 홈팀·원정팀·라운드를 슬래시로 연결해 반환합니다. 해당 경기를 찾지 못하면 `No Events Today`를 반환합니다.

## 로컬 실행

- [빌드 설정](build.gradle) 기준 Java 17과 Spring Boot 3.1.0을 사용합니다. 저장소에는 Wrapper JAR가 있고 `gradle-wrapper.properties`가 빠져 있으므로, 로컬에 호환되는 Gradle 8.x를 설치해 프로젝트 루트에서 `gradle bootRun`을 실행합니다.
- H2와 MySQL 드라이버가 포함돼 있습니다. MySQL로 데이터를 보관하려면 개발용 Spring 설정에 데이터베이스 URL, 계정, 스키마 생성 방식을 지정합니다.
- 스포츠 데이터 수집에 필요한 RapidAPI 키는 Spring [MessageSource를 사용하는 파서](src/main/java/com/gachon/springtermproject/common/DataParseBuilder.java)가 `API_Key`라는 메시지 이름으로 읽습니다. 예를 들어 로컬 클래스패스의 `messages.properties`에 이 이름으로 값을 제공합니다.

## 주기적 갱신 상태

[스케줄러](src/main/java/com/gachon/springtermproject/scheduler/BuildScheduler.java)에 토요일 오전 3시의 경기 갱신 일정이 선언돼 있습니다. 현재 코드에는 스케줄링 활성화와 `PeriodicBuildService`의 주입이 빠져 있습니다. 현재는 `POST /build/data/annual`을 호출해 경기 데이터를 수동으로 수집합니다.
