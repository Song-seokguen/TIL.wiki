let's talk about Docker!!

컨테이너
- 전가상화, 반가상화에 비해 속도 개선이 매우 좋음
- 프로세스를 격리시켜 실행하는 행위
- 격리란, 서로의 프로세스가 영향을 끼치지 않고 cpu,메모리가 필요한 만큼 할당되고

이미지
- 컨테이너를 실행에 위한 설정과 파일 가지고 있음.
- 컨테이너-> 이미지를 실행하는것 .. 이미지에는 컨테이너를 실행시키는 모든 설정이 들어있음. 서로의 설정이 의존성 없음
- 같은 이미지에 여러개의 컨테이너를 만들 수 있음
- 새로운 서버가 생긴다면..? 이미지만 옮기고 컨테이너만 만들면 만사OK

* 레이어 방식의 저장 방식
 - 도커 이미지 파일은 수백MB, 이를 매번 옮긴다 생각하면 비효율적 -> 수정되면 새로운 layer만들고 이미지를 동일 컨테이너에 옮기려면 바뀐 layer 층만 다운받아서 넘겨주면됨
* 이미지 경로 ![](https://subicura.com/assets/article_images/2017-01-19-docker-guide-for-beginners-1/image-url.png)

* 도커가 실행되는 방식
![](https://subicura.com/assets/article_images/2017-01-19-docker-guide-for-beginners-2/docker-host.png)

