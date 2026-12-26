# 검증과 이미지 게시

- 개발과 PR은 JDK 17에서 `bash ./mvnw clean package -Dspring.profiles.active=test -Dspring.boot.admin.client.enabled=false "-Dspring.datasource.url=jdbc:h2:mem:testdb;MODE=MariaDB"`로 로컬 검증한다. 운영 데이터베이스·레지스트리에 연결하지 않는다.
- `maven.yml`은 main 수동 실행 시 검증한 이미지를 Docker Hub에 게시한다. 단순 확인용으로 실행하지 않는다. 게시 승인을 받은 후에만 후보 SHA와 main이 같은지 확인하고 실행한다. 검사 실패·생략 시 게시를 중단한다.
