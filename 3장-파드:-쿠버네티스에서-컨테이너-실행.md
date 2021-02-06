# TOC
- [3.1 파드 소개](#31-파드-소개)
    - [3.1.1 파드가 필요한 이유](#311-파드가-필요한-이유)
    - [3.1.2 파드 이해하기](#312-파드-이해하기)
        - [파드 간 플랫 네트워크 소개](#파드-간-플랫-네트워크-소개)
    - [3.1.3 파드에서 컨테이너 적절한 구성](#313-파드에서-컨테이너-적절한-구성)
        - [파드에서 여러 컨테이너를 사용하는 경우 결정](#파드에서-여러-컨테이너를-사용하는-경우-결정)
- [3.2 YAML 또는 JSON 디스크립터로 파드 생성](#32-yaml-또는-json-디스크립터로-파드-생성)
    - [3.2.1 기존 파드의 YAML 디스크립터 살펴보기](#321-기존-파드의-yaml-디스크립터-살펴보기)
        - [파드를 정의하는 주요 부분 소개](#파드를-정의하는-주요-부분-소개)
    - [3.2.2 파드를 정의하는 간단한 YAML 정의 작성하기](#322-파드를-정의하는-간단한-yaml-정의-작성하기)
    - [3.2.3 kubectl create 명령으로 파드 만들기](#323-kubectl-create-명령으로-파드-만들기)
    - [3.2.4 애플리케이션 로그 보기](#324-애플리케이션-로그-보기)
    - [3.2.5 파드에 요청 보내기](#325-파드에-요청-보내기)
- [3.3 레이블을 이용한 파드 구성](#33-레이블을-이용한-파드-구성)
    - [3.3.1 레이블 소개](#331-레이블-소개)
    - [3.3.2 파드를 생성할 때 레이블 지정](#332-파드를-생성할-때-레이블-지정)
- [3.4 레이블 셀렉터를 이용한 파드 부분 집합 나열](#34-레이블-셀렉터를-이용한-파드-부분-집합-나열)
- [3.5 레이블과 셀렉터를 이용해 파드 스케줄링 제한](#35-레이블과-셀렉터를-이용해-파드-스케줄링-제한)
    - [3.5.2 특정 노드에 파드 스케줄링](#352-특정-노드에-파드-스케줄링)
- [3.7 네임스페이스를 사용한 리소스 그룹화](#37-네임스페이스를-사용한-리소스-그룹화)
    - [3.7.3 네임스페이스 생성](#373-네임스페이스-생성)
- [3.8 파드 중지와 제거](#38-파드-중지와-제거)
    - [3.8.1 이름으로 파드 삭제](#381-이름으로-파드-삭제)
    - [3.8.2 레이블 셀렉터를 이용한 파드 삭제](#382-레이블-셀렉터를-이용한-파드-삭제)
    - [3.8.3 네임스페이스와 함께 삭제](#383-네임스페이스와-함께-삭제)
- [Reference](#reference)

# 3.1 파드 소개
* 하나의 파드가 여러 컨테이너를 갖고 있을때 동일한 워커 노드에서 실행된다.

## 3.1.1 파드가 필요한 이유
* 컨테이너는 단일 프로세스를 실행하는 것을 목적으로 설계했다.

## 3.1.2 파드 이해하기
* 여러 프로세스를 단일 컨테이너로 묶지 않기 때문에, 컨테이너를 함께 묶고 하나의 단위로 관리할 수 있는 상위구조가 필요하다.
* 파드 안에 있는 모든 컨테이너가 자체 네임스페이스가 아닌 동일한 리눅스 네임스페이스를 공유하도록 도커를 설정한다.(컨테이너가 아닌 파드 단위로 격리)
* 파드안의 컨테이너가 동일한 네트워크 네임스페이스에서 실행 -> 동일한 IP 주소와 포트를 공유<br>
따라서 파드 안의 프로세스가 같은 포트를 사용하지 않도록 해야한다.
* 컨테이너들간에 로컬호스트를 통해 통신 가능하다.

<br>  

### 파드 간 플랫 네트워크 소개  
![iOS 이미지 (2)](https://user-images.githubusercontent.com/25604495/106374776-50329280-63c9-11eb-844f-b79fc76616e0.jpg)

## 3.1.3 파드에서 컨테이너 적절한 구성
* 모든것을 하나의 파드에 넣는 것 X -> 각 파드에는 밀접하게 관련있는 구성요소 포함하도록 O

### 파드에서 여러 컨테이너를 사용하는 경우 결정  
![iOS 이미지 (1)](https://user-images.githubusercontent.com/25604495/106374786-63456280-63c9-11eb-9f4e-fef9e6051b13.jpg)


***

# 3.2 YAML 또는 JSON 디스크립터로 파드 생성
* 쿠버네티스 리소스는 일반적으로 REST API 엔트포인트에 JOSN or YAML 매니페스트를 전송해서 생성한다.
* [오브젝트 링크](https://kubernetes.io/ko/docs/concepts/overview/working-with-objects/kubernetes-objects/)

## 3.2.1 기존 파드의 YAML 디스크립터 살펴보기
### 파드를 정의하는 주요 부분 소개
* kind, metadata, spec, status

## 3.2.2 파드를 정의하는 간단한 YAML 정의 작성하기  
```
apiVersion: v1. //쿠버네티스 API 버전
kind: Pod  //오브젝트 종류가 파드
metadata:
  name: kubia-manual  //파드 이름
spec:
  containers:
  - image: luksa/kubia  //컨테이너 이미지
    name: kubia  //컨테이너 이름
    ports:
    - containerPort: 8080  //애플리케이션 포트
      protocol: TCP
```


## 3.2.3 kubectl create 명령으로 파드 만들기
```
//오브젝트 속성 설명
$ kubectl explain pods

//오브젝트 속성 세부 설명
$ kubectl explain pods.spc

//파드 만들기
$ kubectl create -f kubia-manual.yaml

//파드 정의 보기
$ kubectl get po kubia-manual -o (yaml or json)

//파드 목록에서 생성된 파드 보기
$ kubectl get pods
```

## 3.2.4 애플리케이션 로그 보기
```
//파드의 로그 확인
$ kubectl logs kubia-manual

//파드안의 특정 컨테이너 로그 확인
$ kubectl logs kubia-manual -c kubia
```

## 3.2.5 파드에 요청 보내기
```
//로컬 네트워크 포트를 파드 포트로 포워딩
$ kubectl port-forward kubia-manual 8888:8080
```
![IMG_1878](https://user-images.githubusercontent.com/25604495/106375154-15325e00-63cd-11eb-90e1-b498ea4d80c6.JPG)  

***

# 3.3 레이블을 이용한 파드 구성
* 파드 수가 증가함에 따라 파드를 부분 집합으로 분류할 필요가 있다.
* 어떤 파드가 어떤 것인지 알 수 있도록 임의의 기준에 따라 그룹으로 조직화 해야한다.

## 3.3.1 레이블 소개
* ex) app, rel 2개의 레이블을 만들었다.  
![IMG_1883](https://user-images.githubusercontent.com/25604495/106375111-c08ee300-63cc-11eb-8e85-45b2c0b52b03.JPG)


## 3.3.2 파드를 생성할 때 레이블 지정  
```
apiVersion: v1
kind: Pod
metadata:
  name: kubia-manual-v2
  labels:
    creation_method: manual
    env: prod
spec:
  containers:
  - image: luksa/kubia
    name: kubia
    ports:
    - containerPort: 8080
      protocol: TCP
```

***

# 3.4 레이블 셀렉터를 이용한 파드 부분 집합 나열
* 레이블을 바탕으로 리소스를 필터링한다.

![IMG_1882](https://user-images.githubusercontent.com/25604495/106375147-0350bb00-63cd-11eb-980e-bcbac90e3fda.JPG) 

***

# 3.5 레이블과 셀렉터를 이용해 파드 스케줄링 제한
* 파드는 어느 노드에 스케줄링 되었는지 중요하지 않다.
* `하지만 특정 조건이 만족하는 노드에 스케줄링 하고 싶을 수 있다.`

## 3.5.2 특정 노드에 파드 스케줄링
```
apiVersion: v1
kind: Pod
metadata:
  name: kubia-gpu
spec:
  nodeSelector:
    gpu: "true"
  containers:
  - image: luksa/kubia
    name: kubia
```
* 파드를 생성할 떄 스케줄러는 gpu=true 레이블을 가지고 있는 노드중에서 선택한다.

***

# 3.7 네임스페이스를 사용한 리소스 그룹화
* 오브젝트를 겹치지 않는 그룹으로 분할하고자 할떄 사용한다.
* 같은 이름의 리소스를 여러 환경에서 사용할 수 있다.(ex:프로덕션, 개발, QA 환경)
* 서로 관계없는 리소스를 그룹으로 분할할 수 있다.

```
//네임스페이스 나열
$ kubectl get ns
```

## 3.7.3 네임스페이스 생성
```
apiVersion: v1
kind: Namespace
metadata:
  name: custom-namespace
```

```
//네임스페이스 생성
$ kubectl create namespace custom-namespace

//네임스페이스에 파드 생성
$ kubectl create -f kubia-manual.yml -n custom-namespace
```

***

# 3.8 파드 중지와 제거

## 3.8.1 이름으로 파드 삭제
```
$ kubectl delete po kubia-gpu
```

* 삭제 명령어를 날리면<br>
SIGTERM : 특정시간동안 기다린후 종료<br>
SIGKILL : 시간내에 종료되지 않으면 강제 종료

## 3.8.2 레이블 셀렉터를 이용한 파드 삭제
```
$ kubectl delete po -l creation_method=manual
```

## 3.8.3 네임스페이스와 함께 삭제
```
$ kubectl delete ns custom-namespace
```

* `파드를 삭제하더라도 새로운 파드가 생성된다. 완전한 삭제를 위해서 레플리케이션컨트롤러까지 삭제해야한다.`

***

# Reference
* [https://www.manning.com/books/kubernetes-in-action](https://www.manning.com/books/kubernetes-in-action)
