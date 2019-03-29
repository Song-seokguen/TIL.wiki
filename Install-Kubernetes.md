*
kubectl 설치
Kubernetes는 클러스터 API 서버와 통신하기 위해 kubectl이라는 명령줄 유틸리티를 사용합니다. kubectl 바이너리는 많은 운영 체제 패키지 관리자에 제공되며, 이 옵션은 대체로 수동 다운로드 및 설치 프로세스보다 훨씬 쉽습니다. 해당 운영 체제 또는 패키지 관리자에 대한 Kubernetes 문서의 지침에 따라 설치할 수 있습니다.

이 주제는 MacOS, Linux 및 Windows 운영 체제용 Amazon EKS 판매 kubectl 바이너리를 다운로드하고 설치하는 데 도움이 됩니다.

--

sudo apt-get update && sudo apt-get install -y apt-transport-https
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl

*
Amazon ECS 클러스터
Amazon ECS 클러스터는 작업 또는 서비스의 논리적 그룹입니다. EC2 시작 유형을 사용하는 작업이나 서비스를 실행하는 경우, 클러스터는 컨테이너 인스턴스의 그룹화이기도 합니다. 를 처음 사용하면 기본 클러스터가 생성되지만, 한 계정에서 여러 클러스터를 생성하여 리소스를 분리할 수 있습니다.


*
kops 설치
https://kubernetes.io/ko/docs/setup/custom-cloud/kops/#%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0-%EA%B5%AC%EC%B6%95

*
Hosted Zones
song.project1.com 으로 새로생성
https://litiblue.github.io/dev/2018/03/14/KubernetesOnAWS.html
--> aws 에서 kops 를 통한 kubectl 생성
*
sekgun16.com
호스트 도메인 : dev.sekgun16.com
clusters.dev.sekgun16.com
KOPS가 바라보는 버킷 주소 : KOPS_STATE_STORE=s3://clusters.dev.sekgun16.com





