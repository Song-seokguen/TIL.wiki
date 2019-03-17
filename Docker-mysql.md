-docker exec -it mysql-db bash
-mysql -u root -p

명령어 정리

데이터베이스를 생성하고,
mysql> CREATE DATABASE dbname;

현재 존재하는 데이터베이스 목록을 보여준다.
mysql> SHOW DATABASES;

특정 데이타베이스를 사용하겠다고 선언한다.
mysql> USE dbname;

쓸모 없으면 과감히 삭제한다.
mysql> DROP DATABASE [IF EXISTS] dbname;


