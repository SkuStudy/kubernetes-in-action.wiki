<!-- TOC -->
# TOC
- [Summary](#summary)
- [13.1 파드에서 호스트 노드의 네임스페이스 사용](#131-파드에서-호스트-노드의-네임스페이스-사용)
    - [13.1.1 파드에서 노드의 네트워크 네임스페이스 사용](#1311-파드에서-노드의-네트워크-네임스페이스-사용)
    - [13.1.2 호스트 네트워크 네임스페이스를 사용하지 않고 호스트 포트에 바인딩](#1312-호스트-네트워크-네임스페이스를-사용하지-않고-호스트-포트에-바인딩)
    - [13.1.3 노드의 PID와 IPC 네임스페이스 사용](#1313-노드의-pid와-ipc-네임스페이스-사용)
- [13.2 컨테이너의 보안 컨텍스트 구성](#132-컨테이너의-보안-컨텍스트-구성)
    - [13.2.1 컨테이너를 특정 사용자로 실행](#1321-컨테이너를-특정-사용자로-실행)
    - [13.2.2 컨테이너가 루트로 실행되는 것 방지](#1322-컨테이너가-루트로-실행되는-것-방지)
    - [13.2.3 특권 모드에서 파드 실행](#1323-특권-모드에서-파드-실행)
    - [13.2.4 컨테이너에 개별 커널 기능 추가](#1324-컨테이너에-개별-커널-기능-추가)
    - [13.2.5 컨테이너에서 기능 제거](#1325-컨테이너에서-기능-제거)
    - [13.2.6 프로세스가 컨테이너의 파일시스템에 쓰는 것 방지](#1326-프로세스가-컨테이너의-파일시스템에-쓰는-것-방지)
    - [13.2.7 컨테이너가 다른 사용자로 실행될 때 볼륨 공유](#1327-컨테이너가-다른-사용자로-실행될-때-볼륨-공유)
- [13.3 파드의 보안 관련 기능 사용 제한](#133-파드의-보안-관련-기능-사용-제한)
    - [13.3.1 PodSecurityPolicy 리소스 소개](#1331-podsecuritypolicy-리소스-소개)
    - [13.3.2 runAsUser, fsGroup, supplementalGroups 정책](#1332-runasuser-fsgroup-supplementalgroups-정책)
    - [13.3.3 allowed, default, disallowed 기능 구성](#1333-allowed-default-disallowed-기능-구성)
    - [13.3.4 파드가 사용할 수 있는 볼륨 유형 제한](#1334-파드가-사용할-수-있는-볼륨-유형-제한)
    - [13.3.5 각각의 사용자와 그룹에 다른 PodSecurityPolicy 할당](#1335-각각의-사용자와-그룹에-다른-podsecuritypolicy-할당)
- [13.4 파드 네트워크 격리](#134-파드-네트워크-격리)
    - [13.4.2 네임스페이스의 일부 클라이언트 파드만 서버 파드에 연결하도록 허용](#1342-네임스페이스의-일부-클라이언트-파드만-서버-파드에-연결하도록-허용)
    - [13.4.3 쿠버네티스 네임스페스 간 네트워크 격리](#1343-쿠버네티스-네임스페스-간-네트워크-격리)

<!-- /TOC -->

# Summary
* 파드가 노드의 리소스에 엑세스하는 방법
* 파드에서 사용자가 원하는 작업을 마음대로 수행할 수 없도록 클러스터 구성
* 파드의 통신에 사용하는 네트워크 보호 방법

# 13.1 파드에서 호스트 노드의 네임스페이스 사용
## 13.1.1 파드에서 노드의 네트워크 네임스페이스 사용
* 파드의 네트워크 인터페이스가 아니라 노드의 네트워크 인터페이스를 사용한다.
* 파드가 자체 IP를 갖지 않고, 노드의 포트에 직접 바인드된다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-with-host-network.yaml

![Image from iOS (1)](https://user-images.githubusercontent.com/25604495/111063139-5d768d00-84f0-11eb-839a-6d8cfbfe097b.jpg)

## 13.1.2 호스트 네트워크 네임스페이스를 사용하지 않고 호스트 포트에 바인딩
* 컨테이너 속성에 정의한다.

|속성|hostPort|nodePort|
|:---:|:---:|:---:|
|연결|노드포트에 대한 연결은 해당 노드에서 실행중인 파드로 직접 전달|노드포트에 대한 연결은 임의의 노드로 된다. 다른 노드로 될 수 있다.|
|바인딩|해당 파드를 실행하는 노드에만 바인딩|파드를 실행하지 않는 노드에서도 모든 노드의 포트를 바인딩|

* 호스트 포트를 사용하는 경우 두 프로세스가 동일한 호스트에 바인딩 될 수 없다.
* 따라서 1노드 : 1파드

![Image from iOS (3)](https://user-images.githubusercontent.com/25604495/111063173-85fe8700-84f0-11eb-987d-e6e6e3bea60a.jpg)

## 13.1.3 노드의 PID와 IPC 네임스페이스 사용
* hostPID 와 hostPIC 속성을 이용하여 컨테이너에서 실행중인 프로세스가 노드의 다른 프로세스를 보거나 통신 할 수 있다.
* 이를 이용하여 파드에서 호스트 노드에서 실행중인 모든 프로세스가 조회된다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-with-host-pid-and-ipc.yaml

<br>

# 13.2 컨테이너의 보안 컨텍스트 구성
* `컨테이너 스펙`에서 securityContext 속성을 지정하여 보안 관련 기등을 구성할 수 있다.

## 13.2.1 컨테이너를 특정 사용자로 실행
* 컨테이너의 securityContext.runAsUser 속성을 이용하여 사용자 ID 를 지정한다.(root, guest..)
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-as-user-guest.yaml

## 13.2.2 컨테이너가 루트로 실행되는 것 방지
* 컨테이너를 루트로 실행되는 것을 막고싶을 떄 사용한다.
* 컨테이너에 루트 권한을 주는것은 모든 액세스 권한이 있다는 의미이므로 좋지 않다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-run-as-non-root.yaml

## 13.2.3 특권 모드에서 파드 실행
* 파드에 노드가 가진 모든권한을 갖고 실행하고 싶은 경우에 사용한다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-privileged.yaml

## 13.2.4 컨테이너에 개별 커널 기능 추가
* 무제한 권한을 부여하는 것 보다는 필요한 기능만 액세스하도록 하는것이 좋다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-add-settime-capability.yaml

## 13.2.5 컨테이너에서 기능 제거
* 컨테이너에서 사용할 수 있는 기능을 제거할 수 있다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-drop-chown-capability.yaml

## 13.2.6 프로세스가 컨테이너의 파일시스템에 쓰는 것 방지
* 컨테이너가 컨테이너의 파일시스템에 쓰지 못하게 하고 마운트된 볼륨에만 쓰도록 할 수 있다.
* 보안상의 이유로 필요하다. 
   * 컨테이너의 root에 있는 중요 파일에 쓰기 접근하지 못하게 하기 위함이다. 
   * 잘못 접근하면 컨테이너 시스템에 문제가 될 수 있다. 
   * 따라서 유지해야하는 정보(주로 애플리케이션) 만 마운트된 불륨에 저장하도록 하는것이다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-with-readonly-filesystem.yaml

## 13.2.7 컨테이너가 다른 사용자로 실행될 때 볼륨 공유
* runAsUser 옵션을 이용하여 두 개의 컨테이너를 두 명의 다른 사용자로 실행하는 경우에 필요하다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-with-shared-volume-fsgroup.yaml

<br>

# 13.3 파드의 보안 관련 기능 사용 제한
* 클러스터 관리자는 PodSecurity 리소스를 생성해 앞에서 설명한 보안 관련 기능의 사용을 제한할 수 있다.

## 13.3.1 PodSecurityPolicy 리소스 소개
* 클러스터 수준 리소스
* 사용자가 파등서 사용할 수 있거나 없는 보안 관련 기능을 정의한다.
* 파드 서버 리소스를 API 서버에 게시하면 PodSecurityPolicy 로 파드 정의의 유효성을 검사한다.
   * 정책을 준수하면 승인
   * 그렇지 않으면 거부된다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/pod-security-policy.yaml

## 13.3.2 runAsUser, fsGroup, supplementalGroups 정책
* RunAsAny : 제한 X
* MustRunAs : 허용할 사용자, 그룹등을 지정
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/psp-must-run-as.yaml

## 13.3.3 allowed, default, disallowed 기능 구성
* 컨테이너의 기능을 사용하거나, 사용하지 못하도록 영향을 주는 필드  

|allowedCapabilities|defaultAddCapabilities|requiredDropCapabilities|
|:---:|:---:|:---:|
|컨테이너에 어떤 기능을 추가할지 명시|배포되는 컨테이너에 해당 기능 추가|컨테이너에서 해당 기능을 제거|

* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/psp-capabilities.yaml

## 13.3.4 파드가 사용할 수 있는 볼륨 유형 제한
* 파드가 추가할 수 있는 볼륨 유형을 명시한다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/psp-volumes.yaml

## 13.3.5 각각의 사용자와 그룹에 다른 PodSecurityPolicy 할당
1. 별도의 PodSecurityPolicy 를 만든다. (아래 예제는 특권을 갖는 컨테이너 생성 스펙)
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/psp-privileged.yaml

2. RBAC를 사용하여 사용자별로 PodSecurityPolicy 를 할당한다.

<br>

# 13.4 파드 네트워크 격리
* 특정 파드가 특정 파드와 대화할 수 있는지를 제한하여 파드 간의 네트워크를 보호한다.
* NetworkPolicy 리소스를 이용한다.

## 13.4.2 네임스페이스의 일부 클라이언트 파드만 서버 파드에 연결하도록 허용
* 데이터베이스 파드와 웹 서버 파드가 있다고 했을 때, 웹 서버가 파드만 데이터베이스 파드에 접근하고 싶다.
* https://github.com/luksa/kubernetes-in-action/blob/master/Chapter13/network-policy-postgres.yaml

![Image from iOS (2)](https://user-images.githubusercontent.com/25604495/111063144-61a2aa80-84f0-11eb-995d-0cfeba608021.jpg)

## 13.4.3 쿠버네티스 네임스페스 간 네트워크 격리
* tenant:manning 레이블이 지정된 네임스페이스에서 실행 중인 파드만 Shopping-cart 마이크로서비스에 액세스하도록 보장하는 예제

![Image from iOS (4)](https://user-images.githubusercontent.com/25604495/111063172-84cd5a00-84f0-11eb-81fa-30f17f551d14.jpg)

