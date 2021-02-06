## TOC
- [2.1 도커를 사용한 컨테이너 이미지 생성, 실행, 공유하기](#21-도커를-사용한-컨테이너-이미지-생성-실행-공유하기)
    - [1 도커 설치와 Hello World 컨테이너 실행하기](#1-도커-설치와-hello-world-컨테이너-실행하기)
    - [2. 이미지를 위한 Dockerfile 생성](#2-이미지를-위한-dockerfile-생성)
    - [3. 컨테이너 이미지 생성](#3-컨테이너-이미지-생성)
    - [4. 도커 컨테이너 명령어](#4-도커-컨테이너-명령어)
- [2.2 쿠버네티스 클러스터 설치](#22-쿠버네티스-클러스터-설치)
    - [1. k8s 명령어](#1-k8s-명령어)
- [2.3 쿠버네티스에 첫 번째 애플리케이션 실행하기](#23-쿠버네티스에-첫-번째-애플리케이션-실행하기)
    - [1. 파드](#1-파드)
    - [2. 서비스](#2-서비스)
    - [3. 시스템의 논리적인 부분](#3-시스템의-논리적인-부분)
    - [4. 수평 확장 ( = scale out)](#4-수평-확장---scale-out)
    - [5. 애플리케이션이 실행중인 노드 확인](#5-애플리케이션이-실행중인-노드-확인)

## 2.1 도커를 사용한 컨테이너 이미지 생성, 실행, 공유하기

### 1 도커 설치와 Hello World 컨테이너 실행하기

<b>centos 기준 설치 방법

```bash
#repo 추가
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
  
sudo yum -y install docker-ce-19.03.5-3.el7

# docker의 경우 default root 하위를 경로로 잡는데, 대부분의 서버들은 root에 마운트를 크게 하지 않음. 때문에 아래와 같이 변경 권장 (혹은 symbolic link 가능)  
sudo mkdir -p /home1/data
sudo vi /usr/lib/systemd/system/docker.service

# 아래와 같이 추가
# ExecStart=/usr/bin/dockerd --data-root /home1/data/docker_base
 
sudo systemctl daemon-reload
#docker 그룹 추가
sudo /usr/sbin/groupadd docker
sudo /usr/sbin/usermod -aG docker ${유저명}
sudo /usr/sbin/usermod -aG docker ${유저명}

#service enable, start
sudo systemctl enable docker
sudo systemctl start docker

 
#docker-compose 설치
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

<b>docker run 동작 방식

![image](https://user-images.githubusercontent.com/31622350/106230293-7d990800-6232-11eb-97e4-ecd8c8639517.png)

_**출처: 마르코 룩샤, 쿠버네티스 인 액션, 에이콘출판사(2020),p74**_


기본은 이미지의 latest이며 특정 버전 지정하고 싶다면 `docker run <image_name>:<tag>` 명령어 사용

### 2. 이미지를 위한 Dockerfile 생성

sample dockerfile

```dockerfile
FROM node:7
ADD app.js /app.js
ENTRYPOINT ["node", "app.js"]
```

- FROM: 이미지생성의 base image
- ADD: local 파일을 도커파일 내 복사 (COPY 와 같음)
- ENTRYPOINT: 이미지가 컨테이너로 start 될 시 수행 커멘드

### 3. 컨테이너 이미지 생성

<b>도커파일을 이미지로 생성하는 명령어

`docker build -t <image_name> <docker_file_path>`

<b>이미지 빌드 동작 방식

![image](https://user-images.githubusercontent.com/31622350/106230739-86d6a480-6233-11eb-9207-f81bfe60ccf4.png)

_**출처: 마르코 룩샤, 쿠버네티스 인 액션, 에이콘출판사(2020),p78**_

<b>이미지 레이어 이해하기

이미지는 여러개의 레이어로 이루어져 있으며, Dockfile의 명령어 하나당 레이어가 생기는 구조.

때문에, 이미지 빌드 시 동일한 이미지 레이어가 로컬에 있다면 cache를 통해 빌드 시간 단축 가능.
> 이미지 빌드는 docker daemon이 빌드 컨테이너를 띄워 빌드 동작하게 됨.

### 4. 도커 컨테이너 명령어

run 명령어 옵션

- -p: 로컬머신 port와 컨테이너 내부 port 매핑 - 예) -p 8080:8080
- -d: 데몬으로 띄움을 의미 ( = 백그라운드로 실행)

컨테이너 목록 조회

`docker ps`

컨테이너 상세 정보 확인

`docker inspect <container_name>`

실행 중인 컨테이너 내부 bash 실행

`docker exec -it <container_name> bash`

컨테이너 중지

`docker stop <container_name>`

컨테이너 삭제

`docker rm <container_name>`

이미지 레지스트리에 push

`docker push <user_id>/<image_name>:<tag>`


## 2.2 쿠버네티스 클러스터 설치

설치는 standalone, gke(google), aks(ms), eks(amazon), 수동 방법 존재

k8s 동작 방식

![image](https://user-images.githubusercontent.com/31622350/106232895-7ecd3380-6238-11eb-84af-7ca09964f76c.png)

_**출처: 마르코 룩샤, 쿠버네티스 인 액션, 에이콘출판사(2020),p93**_

### 1. k8s 명령어

노드 조회

`kubectl get nodes`

노드 세부 정보

`kubectl describe node <node_name>`


## 2.3 쿠버네티스에 첫 번째 애플리케이션 실행하기

k8s는 json, yarm, 명령어로 배포를 할 수 있음.

명령어 배포 예시

`kubectl run kubia --image=luksa/kubia --port=8080 --generator=run/v1`

### 1. 파드

k8s에서는 container 대신 container 그룹의 pod 개념 존재.  
같은 워커 노드에서 pod 단위로 실행되며 각 pod는 자체 IP, 호스트 이름, 프로세스 등이 있는 논리적으로 분리된 머신.

워커노드, 파드, 컨테이너 관계

![image](https://user-images.githubusercontent.com/31622350/106233322-93f69200-6239-11eb-90ce-d2f58450ccf6.png)

_**출처: 마르코 룩샤, 쿠버네티스 인 액션, 에이콘출판사(2020),p98**_

파드 조회

`kubectl get pods`

k8s pod 수행 동작 방식

![image](https://user-images.githubusercontent.com/31622350/106233450-edf75780-6239-11eb-9ce6-6cf47d6748f7.png)

_**출처: 마르코 룩샤, 쿠버네티스 인 액션, 에이콘출판사(2020),p100**_

### 2. 서비스

모든 ip는 각각 ip가 존재하지만 internal ip이기 때문에 외부 노출용으로는 service 오브젝트가 필요

`kubectl expose {deployment, rc, rs} <service_name> --type=LoadBalancer --port=8080`

서비스 조회

`kubectl get {services, svc}`

### 3. 시스템의 논리적인 부분

서비스, pod의 동작 방식

![image](https://user-images.githubusercontent.com/31622350/106233855-d076bd80-623a-11eb-8d27-c32155f52c8c.png)

_**출처: 마르코 룩샤, 쿠버네티스 인 액션, 에이콘출판사(2020),p103**_

### 4. 수평 확장 ( = scale out)

replica 변경

`kubectl scale {rc, rs, deployment} <name> --replica=3`

### 5. 애플리케이션이 실행중인 노드 확인

k8s는 pod을 자동으로 리소스 여유가 되는 노드에 할당.

개발자가 배포한 노드 확인 명령어

`kubectl get pods -o wide`

