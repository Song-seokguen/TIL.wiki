![](https://cdn-images-1.medium.com/max/1600/1*w-sH6GlvR3Xx1t0A-y1p9A.png)


- influxDB
port 설명
- 8086 : HTTP API port
- 8083 : WEB ADMIN UI port

docker pull tutum/influxdb

docker run -d -p 8083:8083 -p 8086:8086 tutum/influxdb:latest


- docker plugins
  admin:admin

