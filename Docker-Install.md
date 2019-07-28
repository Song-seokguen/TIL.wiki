Docker install
---
## Docker 수동 설치
### 필요한 페키지 : 

 - docker-engine-1.13.1-1.el7.centos.src.rpm 

 - docker-engine-selinux-1.13.1-1.el7.centos.noarch.rpm

 - libseccomp-2.3.1-3.el7.x86_64.rpm

 - libtool-ltdl-2.4.2-22.el7_3.x86_64.rpm
 
 - (IF)selinux 가 걸려있으면 docker-engine-selinux 도 설치필요

### package download 주소 : https://yum.dockerproject.org/repo/main/



## Docker 자동 설치 (Centos 7)
- CentOS 7 $ sudo yum install docker
- Docker 서비스 실행하기
$ sudo service docker start
- 부팅했을 때 자동으로 실행하기
$ sudo chkconfig docker on

--> 자동설치는 /usr/lib 경로 , 수동설치는 /var/lib 을 통해서