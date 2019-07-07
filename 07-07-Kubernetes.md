Kubernetes
---

docker pull tomcat:8

docker run -d -i -t -p 8888:8888 tomcat:8

docker stop [container id]
docker rm   

docker run -d -t -i -v /opt/tomcat8-v1/tomcat/:/usr/local/tomcat/conf/ -p 8888:8888 tomcat:8

docker cp cocky_nightingale:/usr/local/tomcat/ /home/sekgun16/Volume/cocky_nightingale
-> docker 컨테이너의 파일들을 호스트로 끌고와 작업...해서 이미지를 다시 빌드하자

docker cp sekgun16 tomcat_8:/usr/local/tomcat/webapps/
-> 로컬에서 작업한 파일들을 컨테이너에 올린다.

docker commit -m "initial commit" -a "sekgun16" tomcat_8 tomcat8:0.1_song
-> 반영된 컨테이너를 참조하여 새로운 이미지를 만든다.

kubectl delete pod 


push docker image to kubernetes registry

kubectl apply -f basic-ingress.yaml


