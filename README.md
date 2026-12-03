# Java Gradle · JDBC와 Lombok 실습

Gradle로 Java 프로젝트를 빌드하고, MySQL의 부서 데이터를 JDBC로 조회해 Lombok 모델에 담는 콘솔 예제입니다. `src/main/java/org/example`에서 애노테이션으로 생성된 메서드와 실제 JDBC 호출 순서를 함께 확인할 수 있습니다.

## 실행 흐름

1. [Main.java](src/main/java/org/example/Main.java)는 `HelloLombok` 객체를 생성하고 getter, setter, `toString`, `equals`의 결과를 출력합니다.
2. [DBUtil.java](src/main/java/org/example/dbConn/DBUtil.java)에서 MySQL 연결을 얻어 `dept`를 조회합니다. `ResultSet.next()`로 행을 순회하며 `deptno`, `dname`, `loc`을 [Dept.java](src/main/java/org/example/lombok/Dept.java) 객체로 변환합니다.
3. 변환한 목록의 처음 두 행을 출력하고 `ResultSet`, `Statement`, `Connection`을 닫습니다.

[HelloLombok.java](src/main/java/org/example/lombok/HelloLombok.java)는 필수 필드 생성자와 전체 필드 생성자를 비교하며, 특정 필드를 `@ToString.Exclude`로 문자열 출력에서 제외합니다. [JDBCTest.java](src/main/java/org/example/dbConn/JDBCTest.java)는 별도의 JDBC 실습입니다. 삭제문을 실행한 뒤 조회하므로 실습용 데이터베이스에서 사용합니다.

## 준비 및 빌드

JDK 21을 준비합니다. Gradle Wrapper 설정은 9.6.0을 가리키며, [빌드 설정](build.gradle)에서 MySQL Connector/J 8.0.33과 Lombok 1.18.30을 가져옵니다.

```powershell
.\gradlew.bat build
```

Bash에서는 `./gradlew build`를 사용합니다. 첫 빌드 시 Gradle 배포 파일과 Maven 의존성을 받기 위한 네트워크 연결이 필요합니다.

## 콘솔 예제 실행

IDE에서 이 폴더를 Gradle 프로젝트로 열고 `org.example.Main`의 `main`을 실행합니다. JDBC 부분까지 확인하려면 기본 설정이 가리키는 로컬 MySQL의 `wonit` 스키마에 `dept(deptno, dname, loc)` 테이블과 예제 행을 두 개 이상 준비하고, `DBUtil`의 접속 설정을 로컬 실습 DB에 맞춥니다. `JDBCTest`를 별도로 실행할 경우 해당 클래스에도 접속 설정이 있습니다.
