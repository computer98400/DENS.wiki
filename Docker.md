# Docker
> : 컨테이너를 활용한 오픈소스 가상화 플랫폼
- 컨테이너 : 응용 프로그램의 구동환경을 별도로 격리한 공간
- Docker Engine : 컨테이너들을 구동시켜주는 역할
- 장점 : 컨테이너 자체가 독립적인 구동환경을 갖고 있기에 플랫폼에 종속적이지 않음

# Dockerfile

```
# openjdk8을 기반 이미지로 설정
FROM openjdk:8-jdk-alpine

# 호스트의 volume 설정
VOLUME /tmp

# build시 사용되는 변수 설정
ARG JAR_FILE=*.jar

# 컨테이너에 파일 복사
COPY ${JAR_FILE} app.jar

# 실행 명령 정의
ENTRYPOINT ["java", "-Djava.security.egd=file:/dev/.urandom", "-jar", "/app.jar"]
```