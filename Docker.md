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
# adoptopenjdk/openjdk11 이미지를 기본으로 사용
FROM adoptopenjdk/openjdk11

# jar 파일이 복사되고, dockker image를 구성하면서 명령어가 실행될 디렉토리 설정
ENV APP_HOME=/usr/app/

# 해당 디렉토리에서 작업을 시작하겠다는 구문
WORKDIR $APP_HOME

# jar 파일 복사
COPY build/libs/*.jar application.jar

# 어플리케이션 포트
EXPOSE 8080

CMD ["java", "-jar", "application.jar"]
```

# docker image 생성 명령어 
```
# build 명령어
./gradlew clean build --console plain

# dockerfile을 읽고 docker image 만들기
docker build -t bootdocker:test1

# docker image 확인
docker images

# docker image 레이어 정보 확인
docker history bootdocker:test1

# docker image 바탕으로 컨테이너 실행
docker run -d --name bootdocker -p 8080:8080 bootdocker:test1

# 해당 컨테이너 잘 실행되고 있는지 확인
docker ps

# 컨테이너 로그 확인
docker logs -f bootdocker
```