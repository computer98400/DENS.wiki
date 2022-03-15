# Docker
> 컨테이너를 활용한 오픈소스 가상화 플랫폼
- 컨테이너 : 응용 프로그램의 구동환경을 별도로 격리한 공간
- Docker Engine : 컨테이너들을 구동시켜주는 역할
- 장점 : 컨테이너 자체가 독립적인 구동환경을 갖고 있기에 플랫폼에 종속적이지 않음
- 자바가 설치되지 않았고 Linux 환경임에도 불구하고 로컬에서 제작했던 프로젝트들이 정상적으로 구동되는 시스템
- 이미지 파일만 잘 만들어 놓으면 로컬개발환경과 동일하게 실제 배포환경에서도 프로젝트를 구동할 수 있음
- 도커 이미지 파일 : 읽기 전용
- 이미지를 실행시켰을 때부터 만들어지는 모든 데이터는 컨테이너 안에 쌓이거나, volume 설정을 했을 시 호스트의 저장소에 쌓임
- 쿠버네티스 : 도커 컨테이너를 관리해주는 솔루션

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