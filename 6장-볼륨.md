## TOC
- [6.1 볼륨 소개](#61-볼륨-소개)    
    - [6.1.1 볼륨 예제](#611-볼륨-예제)    
    - [6.1.2 사용 가능한 볼륨 유형](#612-사용-가능한-볼륨-유형)
- [6.2 볼륨을 사용한 컨테이너 간 데이터 공유](#62-볼륨을-사용한-컨테이너-간-데이터-공유)    
    - [6.2.1 emptyDir 볼륨 사용](#621-emptydir-볼륨-사용)    
    - [6.2.2 깃 리포지터리 볼륨 사용](#622-깃-리포지터리-볼륨-사용)
- [6.3 워커 노드 파일시스템의 파일 접근](#63-워커-노드-파일시스템의-파일-접근)
- [6.4 퍼시스턴트 스토리지 사용](#64-퍼시스턴트-스토리지-사용)
- [6.5 기반 스토리지 기술과 파드 분리](#65-기반-스토리지-기술과-파드-분리)    
    - [6.5.1 퍼시스턴트볼륨과 퍼시스턴트볼륨클레임 소개](#651-퍼시스턴트볼륨과-퍼시스턴트볼륨클레임-소개)    
    - [6.5.2 퍼시스턴트볼륨 생성](#652-퍼시스턴트볼륨-생성)    
    - [6.5.3 퍼시스턴트볼륨클레임 생성을 통한 퍼시스턴트볼륨 요청](#653-퍼시스턴트볼륨클레임-생성을-통한-퍼시스턴트볼륨-요청)    
    - [6.5.4 파드에서 퍼시스턴트볼륨클레임 사용하기](#654-파드에서-퍼시스턴트볼륨클레임-사용하기)    
    - [6.5.6 퍼시스턴트볼륨 재사용](#656-퍼시스턴트볼륨-재사용)
- [6.6 퍼시스턴트볼륨의 동적 프로비저닝](#66-퍼시스턴트볼륨의-동적-프로비저닝)    
    - [6.6.1 스토리지클래스 리소스를 통해 스토리지 유형 정의](#661-스토리지클래스-리소스를-통해-스토리지-유형-정의)    
    - [6.6.2 PVC에서 스토리지클래스 요청하기](#662-pvc에서-스토리지클래스-요청하기)    
    - [6.6.3 스토리지 클래스를 지정하지 않은 동적 프로비저닝](#663-스토리지-클래스를-지정하지-않은-동적-프로비저닝)

## 6.1 볼륨 소개

- 볼륨은 컨테이너와 마찬가지로 파드 스펙에서 정의
- 독립적인 오브젝트가 아니므로 자체적으로 생성, 삭제 불가능
- 파드의 각 컨테이너에서 마운트

### 6.1.1 볼륨 예제
- 볼륨을 사용하지 않는 경우  
![볼륨x](https://user-images.githubusercontent.com/26866812/108619099-04be5200-7466-11eb-9354-1fe7c681c991.jpeg)
- 볼륨을 사용하는 경우  
![볼륨o](https://user-images.githubusercontent.com/26866812/108619097-025bf800-7466-11eb-80b3-99e07750d9c0.jpeg)

### 6.1.2 사용 가능한 볼륨 유형
- emptyDir 
  - 일시적인 데이터 저장시 사용 (빈 디렉터리)
- hostPath
  - 워커 노드의 파일시스템 마운트
- gitRepo
  - git 레포 사용 (deprecated)
- nfs
  - NFS 공유를 파드에 마운트
- gcePresistentDisk, awsElasticBlock, ... 
  - 클라우드 제공자의 전용 스토리지 마운트
- cinder, cephfes, ... 
  - 다른 유형의 네트워크 스토리지 마운트
- configMap, secret, downwardAPI
  - 쿠베 리소스나 클러스터 정보를 파드에 노출하는데 사용
- persistentVolumeClaim
  - 사전에 혹은 동적으로 프로비저닝된 퍼시스턴트 스토리지를 사용하는 방법

## 6.2 볼륨을 사용한 컨테이너 간 데이터 공유

### 6.2.1 emptyDir 볼륨 사용
- 빈 디렉터리를 볼륨으로 사용
- 간단, 임시로만 사용
- 파드가 죽으면 데이터 삭제

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fortune
spec:
  containers:
  - image: luksa/fortune
    name: html-generator
    volumeMounts:
    - name: html
      mountPath: /var/htdocs
  - image: nginx:alpine
    name: web-server
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
      readOnly: true
    ports:
    - containerPort: 80
      protocol: TCP
  volumes:
  - name: html
    emptyDir: {}

```

### 6.2.2 깃 리포지터리 볼륨 사용

- deprecated
- 쿠베에서 깃 레포를 복제하여 볼륨을 만들고 이 볼륨에 마운트  
![gitrepo](https://user-images.githubusercontent.com/26866812/108619141-43eca300-7466-11eb-98f9-911cf1d9ace8.jpeg)

## 6.3 워커 노드 파일시스템의 파일 접근

- 워커 노드의 파일시스템에 마운트
- 파드가 종료되더라도 데이터가 남아있음
- 단, 특정 노드의 파일시스템에 데이터가 저장됨
  - 파드가 다른 노드로 스케줄링되면 데이터 접근 불가능  
- 주로 로그파일, kubeconfig, CA 인증서 접근 용도로 사용  
![호스트](https://user-images.githubusercontent.com/26866812/108619194-6b437000-7466-11eb-819b-52ac4342cf0e.jpeg)

## 6.4 퍼시스턴트 스토리지 사용
- 디스크에 데이터 유지
- 워커 노드에 상관없이 데이터 접근
- NAS 유형 필요
- 클러스터에 퍼시스턴트 디스크(영구적인 디스크)를 생성하여 마운트
- 디스크 생성 방법
```
gcloud compute disks create --size=1GiB --zone=europe-west1-b mongodb
```
- 퍼시스턴트 디스크 볼륨 사용 
``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: mongodb 
spec:
  volumes:
  - name: mongodb-data
    gcePersistentDisk:
      pdName: mongodb
      fsType: ext4
  containers:
  - image: mongo
    name: mongodb
    volumeMounts:
    - name: mongodb-data
      mountPath: /data/db
    ports:
    - containerPort: 27017
      protocol: TCP
```
![persist](https://user-images.githubusercontent.com/26866812/108619217-9201a680-7466-11eb-81c3-91e460663f1a.jpeg)

- 각 쿠버네티스 엔진에 맞는 퍼시스턴트 디스크 사용

## 6.5 기반 스토리지 기술과 파드 분리
- 이전 내용은 개발자가 네트워크 스토리지 인프라스트럭처에 대해 알고있어야함
- 이상적으로는 개발자는 스토리지 기술을 알필요 없어야함
  - 파드를 생성하는데 어떤 유형의 물리 서버가 사용되는지 알필요 없음

### 6.5.1 퍼시스턴트볼륨과 퍼시스턴트볼륨클레임 소개
- 퍼시스턴트볼륨 (PV, PersistentVolume)
- 퍼시스턴트볼륨클레임 (PVC, PersistentVolumeClaim)

![pv](https://user-images.githubusercontent.com/26866812/108593376-a0908500-73b6-11eb-8e5b-d232357d78c9.jpeg)

### 6.5.2 퍼시스턴트볼륨 생성

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongodb-pv
spec:
  capacity: 
    storage: 1Gi        // size 
  accessModes:
    - ReadWriteOnce     // 읽기/쓰기용
    - ReadOnlyMany      // 읽기 전용
  persistentVolumeReclaimPolicy: Retain  // 클레임이 해제된 후 볼륨 유지 (데이터 삭제x)
  gcePersistentDisk:    // 이전에 생성한 GCE 퍼시스턴트 디스크 기반
    pdName: mongodb 
    fsType: ext4
```
![pv2](https://user-images.githubusercontent.com/26866812/108593557-c10d0f00-73b7-11eb-974c-04a331e5c4f4.jpeg)
- PV 와 노드는 특정 네임스페이스에 속하지 않음

### 6.5.3 퍼시스턴트볼륨클레임 생성을 통한 퍼시스턴트볼륨 요청
- PV 를 바로 파드에 사용할수 없고 클레임을 먼저 해야 함
- PVC 는 파드와 별개 프로세스로 생성
  - 파드가 재스케줄링되더라도 동일한 PVC 를 사용해야 하므로
- 퍼시스턴트볼륨클레임 생성
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc 
spec:
  resources:
    requests:
      storage: 1Gi
  accessModes:
  - ReadWriteOnce
  storageClassName: ""
```
- PVC 가 생성되면 쿠베는 적절한 PV 를 찾아 바인딩함
- PVC 가 설정한 크기, 모드에 맞는 적절한 PV를 찾으면 PVC가 PV 한테 접근 요청
- PV가 접근을 허용하면 바인딩

### 6.5.4 파드에서 퍼시스턴트볼륨클레임 사용하기
- PVC가 볼륨을 해제할때까지 다른 사용자는 동일한 볼륨에 클레임 못함

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mongodb 
spec:
  containers:
  - image: mongo
    name: mongodb
    volumeMounts:
    - name: mongodb-data
      mountPath: /data/db
    ports:
    - containerPort: 27017
      protocol: TCP
  volumes:
  - name: mongodb-data
    persistentVolumeClaim:    
      claimName: mongodb-pvc   // PVC 이름으로 볼륨클레임 참조
```
### 6.5.6 퍼시스턴트볼륨 재사용 
- PV에 PVC가 할당되면 다른 PVC는 해당 PV에 바인딩 못함
- PV 수동으로 다시 클레임
  - PV 리소스를 삭제하고 다시 생성
- PV 자동으로 다시 클레임 
  - Recycle 
    - 볼륨의 콘텐츠를 삭제하여 다시 클레임될 수 있도록 함
  - Delete 
    - 기반 스토리지를 삭제

## 6.6 퍼시스턴트볼륨의 동적 프로비저닝
> 프로비저닝  
> IT 인프라를 설정하는 프로세스  
> 사용자와 시스템에서 사용할 수 있도록, 데이터와 리소스에 대한 액세스를 관리하는 데 필요한 단계

- 지금까진 관리자가 실제 스토리지를 미리 프로비저닝 했어야함
- 쿠베에서는 PV의 동적 프로비저닝을 통해 이 작업을 자동으로 수행
- 자동 수행 방식
  - 클러스터 관리자가 PV 대신 PV 프로비저너를 배포
  - 사용자가 선택 가능한 PV의 타입을 하나 이상의 스토리지클래스 오브젝트로 정의 가능
- 사용자가 PVC에서 스토리지클래스를 참조하면 프로비저너가 알아서 스토리지 할당
- 관리자가 PV 대신 스토리지 클래스를 정의하면 PVC에서 요청이 올 때 새로운 PV 생성
  - PV 부족할 일 없음 (스토리지 용량이 충분하다면)

### 6.6.1 스토리지클래스 리소스를 통해 스토리지 유형 정의 

- 스토리지클래스 정의
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/gce-pd   // PV 프로비저닝을 위한 볼륨 플러그인 
parameters:
  type: pd-ssd
```
### 6.6.2 PVC에서 스토리지클래스 요청하기

- 특정 스토리지클래스를 요청하는 PVC
```YAML
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc 
spec:
  storageClassName: fast    // 스토리지 클래스 요청
  resources:
    requests:
      storage: 100Mi
  accessModes:
    - ReadWriteOnce
```
- 크기, 모드 정하고 스토리지 클래스도 추가적으로 정의

### 6.6.3 스토리지 클래스를 지정하지 않은 동적 프로비저닝

- 스토리지 클래스를 정의하지 않고 PVC 를 생성할 경우
```yml 
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc2 
spec:
  resources:
    requests:
      storage: 100Mi
  accessModes:
    - ReadWriteOnce
```
- 쿠베에 standard 라는 디폴트 스토리지클래스가 있음
- standard 로 할당이 되면 PV를 새로 만들어 바인딩됨

- 스토리지 클래스를 빈문자열로 정의할 경우
```YAML
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc 
spec:
  storageClassName: ""    // 스토리지 클래스 빈문자열 할당
  resources:
    requests:
      storage: 100Mi
  accessModes:
    - ReadWriteOnce
```
- standard 가 새로운 PV를 만들지 않고 기존에 만들어진 PV 할당










