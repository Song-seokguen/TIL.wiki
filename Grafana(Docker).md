- Docker 실행
docker run \
  -d \
  -p 3000:3000 \
  --name=grafana \
  -e "GF_INSTALL_PLUGINS=grafana-clock-panel,grafana-simple-json-datasource" \
  grafana/grafana


docker exec -it grafana /bin/bash



- 실행중인 컨테이너 이미지화하기
docker commit 3029a836e5d7 grafana/grafana:temp_3_31


alias by : ${tag_mytagvalue}


- Docker volume 설정
### create a persistent volume for your data in /var/lib/grafana (database and plugins)
docker volume create grafana-storage

### start grafana
docker run  -d  -p 3000:3000 --name=grafana -v grafana-storage:/var/lib/grafana  -e "GF_INSTALL_PLUGINS=grafana-clock-panel,grafana-simple-json-datasource"  grafana/grafana

# 2. prometheus(성능수집기), cadvisor(노드에서 사용되는 컨테이너의 상태,성능분석), NodeExporter(호스트 자체 성능 분석) 
- grafana : 데이터 연결을 통해 데이터들을 시각화하여 뿌려주는 도구
- cadvisor : 도커 컨테이너, 이미지, 등에 대한 데이터 수집
- NodeExporter : 각 노드(호스트)의 서버 상태, cpu, memory 등의 정보를 수집한다.
- Prometheus : cadvisor, NodeExporter 에서 제공한 데이터들을 수집해 분석함(중앙에서 각 node에서 오는 데이터들을 수집 및 분석.. 분석 쿼리제공)

## node-exporter container 실행
- docker run -d -p 9100:9100 --name node-exporter prom/node-exporter:v0.14.0

## prometheus container 실행
- prometheus.yml

global:

    scrape_interval: 5s

    external_labels:

        monitor: 'my-monitor'

scrape_configs:

    - job_name: 'node-exporter'

      static_configs:

          - targets: ['192.168.110.51:9100', '192.168.110.52:9100']
### 

docker run -d --name prometheus -h prometheus \
 -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
 prom/prometheus:v1.7.0 -config.file=/etc/prometheus/prometheus.yml

###
--> centos 에서 /etc/prometheus/prometheus.yml permission denied 에러나옴.. 구글에는 docker compose 3.2v 에러 및 prometheus v2.0.0 이상 권장
--> 본인은 /etc/prometheus/prometheus.yml 경로가 아닌 local임의의 경로로 지정해서 해결.
