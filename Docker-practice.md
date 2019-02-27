- Docker file 은 C언어의 Makefile 과 같다.
  예제)
    FROM alpine:latest
    COPY hello /
    CMD ["/hello"]
- 실행되고 있는 docker 컨테이너에 접속하기
  docker exec -i -t mysql_test bash
- 
 * 범용의 Application Package에 대한 Container화
 * 범용의 Web Framework을 사용하는 Web Application의 
    Container화
 * 범용의 Interpreter를 사용하는 Script로 작성된 Application의 Container화
- 쓸만한 이미지화란..?
  -> static 한 application의 컨테이너화는 간단,
     BUT static 하지 않고 framework 처럼 여러 의존성이 존재한다면..?