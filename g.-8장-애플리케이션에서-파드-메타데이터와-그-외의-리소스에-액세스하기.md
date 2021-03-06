# TOC
<!-- TOC -->

- [개요](#개요)
- [8.1 Downward API로 메타데이터 전달](#81-downward-api로-메타데이터-전달)
    - [8.1.1 사용 가능한 메타데이터 이해](#811-사용-가능한-메타데이터-이해)
    - [8.1.2 환경변수로 메타데이터 노출하기](#812-환경변수로-메타데이터-노출하기)
    - [8.1.3 downwardAPI 볼륨에 파일로 메타데이터 전달](#813-downwardapi-볼륨에-파일로-메타데이터-전달)
        - [레이블과 어노테이션 업데이트](#레이블과-어노테이션-업데이트)
- [8.2 쿠버네티스 API 서버와 통신하기](#82-쿠버네티스-api-서버와-통신하기)
    - [8.2.1 쿠버네티스 REST API 살펴보기](#821-쿠버네티스-rest-api-살펴보기)
        - [kubectl 프록시로 API 서버 액세스하기](#kubectl-프록시로-api-서버-액세스하기)
    - [8.2.2 파드 내에서 API 서버와 통신](#822-파드-내에서-api-서버와-통신)
        - [파드가 쿠버네티스와 통신하는 방법 정리](#파드가-쿠버네티스와-통신하는-방법-정리)
    - [8.2.3 앰배서더 컨테이너를 이용한 API 서버 통신 간소화](#823-앰배서더-컨테이너를-이용한-api-서버-통신-간소화)

<!-- /TOC -->

# 개요
* 특정 파드와 컨테이너 메타데이터를 컨테이너로 전달하는 방법
* 컨테이너 내에서 실행중인 애플리케이션이 쿠버네티스 API 서버와 통신해 클러스터에 배포된 리소스를 CRUD 하는 방법

# 8.1 Downward API로 메타데이터 전달
* 실행 시점까지 알려지지 않은 데이터를 가져와야한다.
* Downward API는 환경변수 또는 파일에 파드의 스펙 또는 상태값이 채워지도록 하는 방식

![Image from iOS](https://user-images.githubusercontent.com/25604495/109410665-c08bfe00-79df-11eb-8958-eb443f2b0567.jpg)  

## 8.1.1 사용 가능한 메타데이터 이해
* Downward API를 사용하여 파드 자체의 메타데이터를 해당 파드 내에서 실행 중인 프로세스에 노출할 수 있다.

|metadata|방법1. 환경변수|방법2. 볼륨|
|:---:|:---:|:---:|
|파드의 이름|O|O|
|파드의 IP 주소|O|O|
|파드의 네임스페이스|O|O|
|파드가 실행중인 노드의 이름|O|O|
|파드가 실행중인 서비스 어카운트 이름|O|O|
|각 컨테이너의 CPU와 메모리 요청|O|O|
|각 컨테이너의 CPU와 메모리 요청|O|O|
|파드의 레이블|X|O|
|파드의 어노테이션|X|O|

## 8.1.2 환경변수로 메타데이터 노출하기
* [메니페스트 파일](https://github.com/luksa/kubernetes-in-action/blob/master/Chapter08/downward-api-env.yaml)

```
// downward 파드 내의 환경변수 확인하기
$ kubectl exec downward enc
...
```

## 8.1.3 downwardAPI 볼륨에 파일로 메타데이터 전달
* 파일로 메타데이터를 노출하려는 경우 downward API 볼륨을 정의해 컨테이너에 마운트한다.([사용 가능한 볼륨 유형](https://github.com/SkuStudy/kubernetes-in-action/wiki/6%EC%9E%A5-%EB%B3%BC%EB%A5%A8#612-%EC%82%AC%EC%9A%A9-%EA%B0%80%EB%8A%A5%ED%95%9C-%EB%B3%BC%EB%A5%A8-%EC%9C%A0%ED%98%95))

<br>

* [메니페스트 파일](https://github.com/luksa/kubernetes-in-action/blob/master/Chapter08/downward-api-volume.yaml)  
> 볼륨은 파드 수준의 정의, 따라서 컨테이너 수준의 리소스 필드 참조할때는 컨테이너 이름을 명시해야한다.

<br>

### 레이블과 어노테이션 업데이트
* 파드가 실행되는 동안 레이블과 어노테이션을 수정할 수 있다.
* 수정될 때 k8s가 이 값을 가지고 있는 파일을 업데이트해서 파드가 항상 최신 데이터를 볼 수 있도록 한다.
* 환경변숫값은 나중에 업데이트할 수 없기 때문에 레이블과 어노테이션은 파일을 통한 방식을 사용한다.

<br>

# 8.2 쿠버네티스 API 서버와 통신하기
* Downward API는 단지 파드 자체의 메타데이터만 노출한다.
* 때때로 애플리케이션에서 클러스터에 정의된 다른 파드나 리소스에 관한 더 많은 정보가 필요한데 이 경우 쿠버네티스 API 서버와 통신해야한다.

## 8.2.1 쿠버네티스 REST API 살펴보기

### kubectl 프록시로 API 서버 액세스하기
```
// 로컬에서 HTTPS 연결을 위해 프록시 실행
$ kubectl proxy
```

<br>

## 8.2.2 파드 내에서 API 서버와 통신
* 책의 예제

1. 예제 파드 생성([메니페스트](https://github.com/luksa/kubernetes-in-action/blob/master/Chapter08/curl.yaml))

2. bash 셸 실행하여 pod에 접속
```
$ kubectl exec -it curl bash
```

3. API 서버 주소 찾기

4. 서버의 아이덴티티 검증
* 시크릿 정보를 이용한다.  
```
root@curl:/# ls /var/run/secrets/kubernetes.io/serviceaccount/

ca.crt  namespace  token
```

5. API 서버로 인증
* 토큰을 이용한다.

6. 클러스터의 모든 리소스를 탐색할 수 있다.

<br>

### 파드가 쿠버네티스와 통신하는 방법 정리

![Image from iOS (1)](https://user-images.githubusercontent.com/25604495/109410666-c1249480-79df-11eb-9b8c-f5ebec0962d9.jpg)


<br>

## 8.2.3 앰배서더 컨테이너를 이용한 API 서버 통신 간소화
* 별도의 앰배서더 컨테이너에서 kubectl proxy를 실행하고 이를 통해 API 서버와 통신한다.

![Image from iOS (2)](https://user-images.githubusercontent.com/25604495/109410664-bff36780-79df-11eb-993b-73e0d9770b7f.jpg)

![Image from iOS (4)](https://user-images.githubusercontent.com/25604495/109410663-bec23a80-79df-11eb-9ad0-bc491d56715e.jpg) 





