- rhel은 docker-ce 지원안한다..
-  exec: "docker-proxy": executable file not found in $PATH.
- 도커 종류
 > CE(community edition) 개인용
 > EE(enterprise edition) 엔터프라이즈급,유료
- docker-io 설치시 문제가많음... 일반 배포버전이 아닌듯하다.
## Clean up my previous install
$ sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine

$ sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

### This is the repo to get the correct docker distribution
$ sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

$ sudo yum install docker-ce