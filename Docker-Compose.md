- 1)Dockerfile 정의
- 2)Docker-compose 파일 생성
- 3)Docker-compose up 으로 앱실행

*장점
-단일 호스트상, 다수의 독립 환경 운용
-컨테이너 볼륨의 보존
-변경된 컨테이너의 재생성
-Variables and moving a composition between environments


- docker-compose up -d <service name, e.g. plex>
- docker-compose stop <service name>
- docker-compose rm <service name>