docker run \
  -d \
  -p 3000:3000 \
  --name=grafana \
  -e "GF_INSTALL_PLUGINS=grafana-clock-panel,grafana-simple-json-datasource" \
  grafana/grafana


docker exec -it grafana /bin/bash



실행중인 컨테이너 이미지화하기
- docker commit 3029a836e5d7 grafana/grafana:temp_3_31


alias by : ${tag_mytagvalue}