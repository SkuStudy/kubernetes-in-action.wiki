## TOC
- [7.1 컨테이너화된 애플리케이션 설정](#71-컨테이너화된-애플리케이션-설정)
- [7.2 컨테이너에 명령줄 인자 전달](#72-컨테이너에-명령줄-인자-전달)    
    - [7.2.1 도커에서 명령어와 인자 정의](#721-도커에서-명령어와-인자-정의)    
    - [7.2.2 쿠버네티스에서 명령과 인자 재정의](#722-쿠버네티스에서-명령과-인자-재정의)
- [7.3 컨테이너의 환경변수 설정](#73-컨테이너의-환경변수-설정)    
    - [7.3.1 컨테이너 정의에 환경변수 지정](#731-컨테이너-정의에-환경변수-지정)    
    - [7.3.2 변숫값에서 다른 환경변수 참조](#732-변숫값에서-다른-환경변수-참조)    
    - [7.3.3 하드코딩된 환경변수의 단점](#733-하드코딩된-환경변수의-단점)
- [7.4 컨피그맵으로 설정 분리](#74-컨피그맵으로-설정-분리)    
    - [7.4.1 컨피그맵 소개](#741-컨피그맵-소개)    
    - [7.4.2 컨피그맵 생성](#742-컨피그맵-생성)    
    - [7.4.3 컨피그맵 항목을 환경변수로 컨테이너에 전달](#743-컨피그맵-항목을-환경변수로-컨테이너에-전달)    
    - [7.4.4 컨피그맵의 모든 항목을 한 번에 환경변수로 전달](#744-컨피그맵의-모든-항목을-한-번에-환경변수로-전달)    
    - [7.4.5 컨피그맵 항목을 명령줄 인자로 전달](#745-컨피그맵-항목을-명령줄-인자로-전달)    
    - [7.4.6 컨피그맵 볼륨을 사용해 컨피그맵 항목을 파일로 노출](#746-컨피그맵-볼륨을-사용해-컨피그맵-항목을-파일로-노출)    
    - [7.4.7 애플리케이션을 재시작하지 않고 애플리케이션 설정 업데이트](#747-애플리케이션을-재시작하지-않고-애플리케이션-설정-업데이트)
- [7.5 시크릿으로 민감한 데이터를 컨테이너에 전달](#75-시크릿으로-민감한-데이터를-컨테이너에-전달)    
    - [7.5.1 시크릿 소개](#751-시크릿-소개)    
    - [7.5.2 기본 토큰 시크릿 소개](#752-기본-토큰-시크릿-소개)    
    - [7.5.3 시크릿 생성](#753-시크릿-생성)    
    - [7.5.4 컨피그맵 과 시크릿 비교](#754-컨피그맵-과-시크릿-비교)    
    - [7.5.5 파드에서 시크릿 사용](#755-파드에서-시크릿-사용)

# 7.1 컨테이너화된 애플리케이션 설정
컨테이너에 정보를 넘기기 위해서는 아래와 같은 방법들이 존재

- 환경변수
- 이미지 안에 파일 복사
- 파일이 있는 볼륨 마운트 사용
- 컨피그 맵
- 시크릿

# 7.2 컨테이너에 명령줄 인자 전달

## 7.2.1 도커에서 명령어와 인자 정의

<b>ENTRYPOINT와 CMD 이해</b>
- ENTRYPOINT 는 컨테이너가 시작될때 호출될 명령어 정의
- CMD는 ENTRYPOINT에 전달되는 인자를 정의

올바른 방법은 ENTRYPOINT 명령어로 실행하고 기본인자를 정의하는 경우에만 CMD를 사용하는것.

<b>shell 형식과 exec 형식</b>
- shell: ENTRYPOINT node app.js
- exec: ENTRYPOINT ["node", "app.js"]

exec 형식은 명령어를 직접 수행하며, shell 형식은 shell process가 명령어를 수행하게 됨.

## 7.2.2 쿠버네티스에서 명령과 인자 재정의

아래와 같이 command, args 속성을 통하여 쿠버네티스 yaml에서 재정의 가능.

```yaml
kind: Pod
spec:
  containers:
  - image: some/image
    command: ["/bin/command"]
    args: ["arg1", "arg2", "arg3"]
```

args의 경우 아래와 같이 표기도 가능

```yaml
kind: Pod
spec:
  containers:
  - image: some/image
    command: ["/bin/command"]
    args: 
    - arg1
    - arg2
    - arg3
```

# 7.3 컨테이너의 환경변수 설정

## 7.3.1 컨테이너 정의에 환경변수 지정

컨테이너내에 사용할 환경변수를 yaml에서 지정할 수 있음.

```yaml
kind: Pod
spec:
  containers:
  - image: luksa/fortune:env
    env:
    - name: INTERVAL
      value: "30"
    name: html-generator 
```

## 7.3.2 변숫값에서 다른 환경변수 참조

yaml내에서 미리 정의한 환경변수를 사용할 수도 있음.

```yaml
env:
- name: FIRST_VAR
  value: "foo"
- name: SECOND_VAR
  value: "$(FIRST_VAR)bar"
```

## 7.3.3 하드코딩된 환경변수의 단점

개발망과 운영망을 위해서는 분리된 파드 정의가 필요함. 때문에, 설정은 파드정의에서 분리하는것이 필요함.

# 7.4 컨피그맵으로 설정 분리

소스코드와 설정 부분은 분리하는 것이 관리측면에서 용이함.

## 7.4.1 컨피그맵 소개

컨피그맵은 쿠버네티스 오브젝트로 키/값으로 구성되어진 맵.

컨피그맵은 파드에 환경변수 혹은 볼륨으로 전달되어 질 수 있음.

![image](https://user-images.githubusercontent.com/31622350/108197973-62008d80-715e-11eb-8e9c-e66e6fe924f9.png)

## 7.4.2 컨피그맵 생성

명령어를 통해 컨피그맵 생성

- `kubectl create configmap fortune-config --from-literal=sleep-interval=25`

파일을 통해 컨피그맵 생성

- `kubectl create configmap my-config --from-file=config-file.conf`

디렉터리를 통해 컨피그맵 생성

- `kubectl create configmap my-config --from-file=/path/to/dir`

다양한 옵션 결합

```
kubectl create configmap my-config \
--from-file=foo.json \
--from-file=foobar.conf \
--from-file=config-opts/ \
--from-literal=some=thing
```

![image](https://user-images.githubusercontent.com/31622350/108198698-4c3f9800-715f-11eb-895f-6cd4cd2cec59.png)


## 7.4.3 컨피그맵 항목을 환경변수로 컨테이너에 전달

컨피그 맵 참조 방법

```yaml
apiVersion: v1
kind: Pod
meradata:
  name: fortune-env-from-configmap
spec:
  containers:
  - image: luksa/fortune:env
    env:
    - name: INTERVAL
      valueFrom:
        configMapKeyRef:
          name: fortune-config
          value: sleep-interval
```

위는 fortune-config 에서 sleep-interval키의 값을 가져와 INTERVAL 환경변수에 세팅한 예제.


<b>파드에 존재하지 않는 컨피그맵 참조</b>

존재하지 않는 컨피그맵을 참조하는 컨테이너는 시작에 실패하며, 컨피그맵이 생긴다면 실행에 성공한다.

## 7.4.4 컨피그맵의 모든 항목을 한 번에 환경변수로 전달

컨피그맵의 여러 항목을 일일이 환경변수에 등록하는 작업은 힘이듬.
한번에 환경변수에 등록하는 방법 존재

```yaml
spec:
  containers:
  - image: some-image
    envFrom:
    - prefix: CONFIG_
      configMapRef:
        name: my-config-map
```

위는 my-config-map에 있는 내용을 모두 환경변수에 `CONFIG_`접두어를 붙여 등록한 예제.

## 7.4.5 컨피그맵 항목을 명령줄 인자로 전달

```yaml
apiVersion: v1
kind: Pod
meradata:
  name: fortune-args-from-configmap
spec:
  containers:
  - image: luksa/fortune:args
    env:
    - name: INTERVAL
      valueFrom:
        configMapKeyRef:
          name: fortune-config
          value: sleep-interval
  args: ["$(INTERVAL)"]
```

## 7.4.5 컨피그맵 볼륨을 사용해 컨피그맵 항목을 파일로 노출

컨피그맵은 볼륨으로도 컨테이너에 전달할 수 있음.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fortune-configmap-volume
spec:
  containers:
  - image: nginx:alpine
    name: web-server
    volumeMounts:
    ...
    - name: config -- 마운트할 볼륨명
      mountPath: /etc/nginx/conf.d -- 컨피그맵 볼륨을 마운트하는 위치
      readOnly: true
  volumes:
  ...
  - name: config -- pod 내에서 사용할 볼륨명
    configMap:
      name: fortune-config -- 참조할 컨피그맵 이름
```

<b>볼륨에 특정 컨피그맵 항목 노출</b>

```yaml
volumes:
- name: config -- pod 내에서 사용할 볼륨명
  configMap:
    name: fortune-config -- 참조할 컨피그맵 이름
    items:
    - key: my-nginx-config.conf -- 컨피그맵에서 my-nginx-config.conf 만 사용
      path: gzip.conf -- 마운트시 사용할 파일 명
```


<b>디렉터리 마운트 시 기존 파일 숨김</b>

일반적으로 리눅스에서는 디렉터리를 마운트할 시 기존 디렉터리에 있는 파일은 숨겨지며 접근할 수 없음.

<b>디렉터리 안에 다른 파일을 숨기지 않고 개별 컨피그맵 항목을 파일로 마운트</b>

위에서 설명한것과 같이 기존 파일이 숨겨지면 안되는 경우 아래와 같이 특정 파일만 마운트할 수 있음.

```yaml
spec:
  containers:
  - image: some/image
    volumeMounts:
    - name: myvolume
      mountPath: /etc/someconfig.conf -- 디렉터리가 아닌 파일로 마운트
      subPath: myconfig.conf
```

<b>컨피그맵 볼륨안에 있는 파일 권한 설정</b>

```yaml
volumes:
- name: config
  configMap:
    name: fortune-config
    defaultMode: "6600"
```

## 7.4.7 애플리케이션을 재시작하지 않고 애플리케이션 설정 업데이트

1. 컨피그 맵 수정
2. pod 재실행 or 컨테이너 재 실행

- 컨피그맵은 내부적으로 심볼릭 링크를 사용하여 한번에 파일 변경이 이루어지도록 동작<
- 이미 존재하는 디렉터리에 파일만 마운트 했을 때 업데이트가 되지 않음

<br>
<b>컨피그맵 업데이트의 결과 이해하기</b>

컨피그맵을 수정한다고 모든 pod이 변경사항을 바로 알아채는것은 아님.

재실행이 필요하므로 이 부분을 유의하여 애플리케이션 개발 필요.

# 7.5 시크릿으로 민감한 데이터를 컨테이너에 전달

지금까지 알아본 컨피그 맵은 보안을 유지할 필요없는 일반적인 데이터를 담는 오브젝트.
보안이 필요한 데이터를 담을때는 시크릿 오브젝트 사용

## 7.5.1 시크릿 소개

시크릿은 컨피그맵과 동일하게 키/값으로 구성되어 있으며, 환경변수와 볼륨으로 전달 가능

다만, 시크릿은 보안이 중요한 데이터이기에 항상 메모리에만 올라가져 있으며 디스크에는 써지지 않음.

## 7.5.2 기본 토큰 시크릿 소개

k8s는 쿠버네티스 API와 통신하기 위해 기본 토큰 시크릿을 가지고 있음.

## 7.5.3 시크릿 생성

시크릿 생성 예제

- `openssl genrsa -out https.key 2048`

- `openssl req -new -x509 -key https.key -out https.cert -days 3650 -subj/CN=www.kubia-example.com`

- `echo bar > foo`

- `kubectl create secret generic fortune-https --from-file=https.key --from-file=https.cert --from-file=foo`


## 7.5.4 컨피그맵 과 시크릿 비교

아래 명령어를 통해 secret을 확인해보면 컨피그맵과는 다르게 인코딩된 출력물을 봄.
`kubectl get secret fortune-https -o yaml`

k8s 시크릿은 Base64 인코딩 문자열로 표시가 되어짐.

<b>바이너리 데이터 시크릿 사용</b>

Base64 인코딩을 사용하기에 텍스트뿐만이 아니라 바이너리 값도 담을 수 있음.

<b>파드에서 시크릿 항목 읽기</b>
secret 볼륨을 컨테이너에 노출하게 되면, 자동으로 디코딩하여 파일에 기록되어짐.

## 7.5.5 파드에서 시크릿 사용

```yaml
apiVersion: v1
kind: Pod
meradata:
  name: fortune-https
spec:
  containers:
  - image: luksa/fortune:env
    name: html-generator
    env:
    - name: INTERVAL
      valueFrom:
        configMapKeyRef:
          name: fortune-config
          value: sleep-interval
    volumeMounts:
    - name: html
      mountPath: /var/htdocs
  - image: nginx:alpine
    name: web-server
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
      readOnly: true
    - name: config
      mountPath: /etc/nginx/conf.d
      readOnly: true
    - name: certs
      mountPath: /etc/nginx/certs/
      readOnly: true
    ports:
    - containerPort: 80
    - containerPort: 443
  volumes:
  - name: html
    emptyDir: {}
  - name: config
    configMap:
      name: fortune-config
      items: 
      - key: my-nginx-config.conf
        path: https.conf
  - name: certs
    secret:
      secretName: fortune-https
```

![image](https://user-images.githubusercontent.com/31622350/108204131-bc9de780-7166-11eb-83ae-5012205ac679.png)

<b>환경변수로 시크릿 항목 노출</b>

```yaml
env: 
- name: FOO_SECRET
  valueFrom:
    secretKeyRef:
      name: fortune-https
      key: foo
```
