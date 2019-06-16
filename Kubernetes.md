- 마스터 : 클러스터를 담당한다.
   애플리케이션을 스케줄링, 애플리케이션 항상성 유지, 애플리케이션 스케일링, 새로운 변경사항 순서대로 반영 
- 노드 : 애플리케이션 구동을 담당.
   각 노드는 노드를 관리하고 쿠버네티스 마스터와 통신하는 kubelet이 존재
   노드는 마스터가 제공하는 쿠버네티스 api를 통해서 마스터와 통신

- minikube : 쿠버네티스를 위한 클러스터 구성

kubectl 을 사용해 디플로이먼트
---

- 배포하기 위해선 디플로이먼트 설정 만든다 
- 디플로이 컨트롤러 : 지속적인 인스턴스 모니터링, 인스턴스 죽을시 샐프 힐링을 통한 자동복구
- 기존은 머신의 장애, 여러노드에 걸쳐서 지속적으로 인스턴스 구동
- 당연 애플리케이션 배포를 위해 컨테이너형식이 되어야함
- kubectl run.. ->kubectl get deployments


파드와 노드 
---
- 파드 : 하나 또는 그이상의 애플리리케이션 컨테이너 
- 파드내 컨테이너는 상이한 IP, 포트스페이스, 함께 위치하고 스케줄링됨
- 파드는 각 노드에 종속적, 삭제 소멸되기전까지 노드에 존재
- kubelet 은 각 노드의 통신을 책임지는 프로세스, 하나의 머신에서 작동되는 파드와 컨테이너를 관리
- kubelet 은 컨테이너를 가져와 묶여있는 것을풀고 애플리케이션을 동작시키는 책임

kubectl get - 자원을 나열한다
kubectl describe - 자원에 대해 상세한 정보를 보여준다.
kubectl logs - 파드 내 컨테이너의 로그들을 출력한다
kubectl exec - 파드 내 컨테이너에 대한 명령을 실행한다


쿠버네티스 서비스
---
- 쿠버네티스 서비스는 논리적인 파드 set과 그 파드들에 접글할 수 있는 정책을 추상화화
- 서비스 대상은 labelSelector 에 의해 정의
- 서비스는 파드를 외부에 노출시키도록 도와준다.
- ServiceSpec type : 클러스터IP(클러스터내에서 내부 IP에 대해 서비스 노출) 
                   : Node port 클러스터 외부로 노드 노출
                   : LoadBalancer 클라우드 외부에서 로드밸러스 생성
                   : External Name 

애플리케이션 스케일링
---
트래픽 증가로 인한 애플리케이션 규모 조정




명령어
---
kubectl get
kubectl expose
kubectl create
kubectl run
kubectl describe
kubectl apply -f *.yaml : 변경된 yaml파일을 참고해 pods에 적용
- 삭제 : 
   kubectl get deployments --all-namespaces
   kubectl delete -n NAMESPACE deployment DEPLOYMENT



![](http://www.popit.kr/wp-content/uploads/2017/02/kube-600x434.png)


권한관리
---
- kubectl exec -it <dashboard-pod> bash
- ls -al /var/run/secrets/kubernetes.io/serviceaccount
- kubectl create clusterrolebinding default-admin --clusterrole cluster-admin --serviceaccount=default:default
- 참고 : https://stackoverflow.com/questions/52954810/kubespray-dashboard-warning-forbidden-popups

prometheus-grafana monitoring
---
- kubectl create -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/monitoring/configuration.yaml




