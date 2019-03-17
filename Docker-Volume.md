-docker volume 보기
-docker volume ls
-docker volume inspect {volume_id or volume_name}

-docker volume -v 옵션의 장점
-docker volume ls으로 관리 어렵지만, docker volume의 내용이 명시적이라 확인이 쉽다.

-Dockerfile에서 volume 설정

FROM ubuntu:latest

volume ["/volume/path"]

-docker run 실행시 volume 설정 
docker run -itd -v /host/some/where:/container/some/where ubuntu