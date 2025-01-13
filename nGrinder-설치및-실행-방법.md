
# nGrinder란?

-  JMeter, K6와 같은 부하테스트 툴
-  nGrinder은 컨트롤러, 에이전트로 구성된 분산 아키텍처로 수행됨
- jython또는 Groovy같은 스크립트 언어를 사용하여 스크립트를 작성
- 클라우드 환경에서도 실행가능
- 더 자세한 정보는 [부하 테스트 툴 비교 및 정리](https://github.com/boostcampwm-2024/refactor-web40-juchumjuchum/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%88%B4-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EC%A0%95%EB%A6%AC)에서 확인할 수 있습니다.

----

# nGrinder 설치 방법

[nGridner 공식 설치 가이드](https://github.com/naver/ngrinder/wiki/Installation-Guide)를 참고해서 설치방법을 알아보자.
## nGrinder 선행 조건

- nGrinder의 Controller와 agent를 설치하기 위해선 JDK설치가 필수
- nGrinder는 JVM위에 Python이 올라감
- nGrinder는 Agent간 통신을 위해 여러 포트를 사용하는데 아래와 같은 포트들을 사용
	- Agent: Any ==> Controller: 16001
	- Agent: Any ==> Controller: 12000 ~ 12000+(동시 테스트 허용수만큼)
	- Controller: Any ==> Monitor: 13243
	- Controller ==> Public user: 톰캣설정에 따르지만 기본은 8080이다.
	- 위 포트들이 방화벽에 걸리지 않는지 확인해줘야함


## 다운로드 
- nGrinder 사용을 위해서는 Controller와 Agent둘다 다운을 받아야 한다.)
- WAR파일을 다운받아서 하는 방식과 Docker로 하는 방식이 있는거 같은데 사용하기 편한 Docker방식으로 설치해보려한다. 
## Controller 설치
### 1. nGirnder controller docker pull 하기
```shell
docker pull ngrinder/controller
```

![Pasted image 20250113151259](https://github.com/user-attachments/assets/ae6052bf-23a7-4ffe-80d8-b6a1af85aedd)
- nGrinder Controller가 성공적으로 설치됐다.

### 2. nGrinder Controller 컨테이너 실행하기

```bash
docker run -d -v ~/ngrinder-controller:/opt/ngrinder-controller --name controller -p 80:80 -p 16001:16001 -p 12000-12009:12000-12009 ngrinder/controller
```

- 터미널에서 위처럼 입력해서 nGrinder Controller 컨테이너를 실행하자
- `-v ~/ngrinder-controller:/opt/ngrinder-controller`은 로컬의 `~/ngrinder-controller`를 컨테이너 디렉토리 `/opt/ngrinder-controller`와 마운트 한다는 의미
	- 위처럼 마운트 하게되면 컨테이너에서 생성되거나 수정되는 파일들이 호스트에 저장되고, 호스트에서 변경한 내용도 컨테이너에서 접근 가능하게 할 수 있음
	- 컨테이너를 재시작해도 데이터의 영속성을 보장할 수 있음
- `--name controller` 컨테이너의 이름을 `controller`로 지정
- `p 80:80 -p 16001:16001 -p 12000-12009:12000-12009` 포트 포워딩 설정
	- 80은 web UI가 기본적으로 사용하는 포트
	-  12000-12009은 controller가 할당되는 포트들
	- 16001은 API에 사용되는 포트
![Pasted image 20250113152455](https://github.com/user-attachments/assets/3c7d6767-8cad-431e-878b-b6b51f5527f2)
![Pasted image 20250113152503](https://github.com/user-attachments/assets/13ade47f-694b-4885-a5de-a34d989e3424)

- controller 컨테이너가 정상적으로 실행된것을 확인할 수 있다.

## Agent 설치

### 1. nGirnder agent docker pull 하기

```bash
$ docker pull ngrinder/agent
```

![Pasted image 20250113153146](https://github.com/user-attachments/assets/b4e3dc95-5c45-471a-ada4-f1c55a1dde95)
![Pasted image 20250113153216](https://github.com/user-attachments/assets/6f516d74-3d6c-415d-b7f7-c3ba7dfa98f2)

- nGrinder agent 이미지를 성공적으로 pull해온것을 확인할 수 있다.
### 2. agent 컨테이너 실행하기

```bash
docker run -d --name agent --link controller:controller ngrinder/agent
```

- `--name agent` 컨테이너 이름을 agent로 지정
- `--link controller:controller` 실행중인 컨테이너 controller와 실행하려는 컨테이너 agent를 연결
![Pasted image 20250113153717](https://github.com/user-attachments/assets/6fac89dd-002b-43d5-9efd-304ee8446d76)

- nGrinder controller/agent가 성공적으로 실행되고 있는 것을 확인할 수 있다. 
## docker-compose 로 실행환경 구성하기

- 위에서 docker로 nGrinder controller와 agent를 설치하고 실행하는 것을 확인할 수 있었다. 그때그때 controller와 agent를 수동으로 키기보다는 docker-compose를 활용해서 좀더 간편하게 할 수 있을거 같다는 생각이 들었고, 정보를 찾아보니 [docker를 이용한 Ngrinder 성능 테스트 환경 세팅](https://beaniejoy.tistory.com/52)에서 그 방법을 확인할 수 있었다. 

```yml 
services:  
  controller:  
    image: ngrinder/controller  
    restart: always  
    ports:  
      - "9000:80"  
      - "16001:16001"  
      - "12000-12009:12000-12009"  
    volumes:  
      - ./ngrinder-controller:/opt/ngrinder-controller  
  agent:  
    image: ngrinder/agent  
    restart: always  
    links:  
      - controller
```

- 위처럼 `docker-compose.yml` 작성해서 controller와 agent를 한번에 실행시키도록 할 수 있었다.
- 위 `docker-compose.yml`파일이 존재하는 디렉토리에서 `docker-compose up -d --buiild`명령어를 입력하면 실행할 수 있다.
![Pasted image 20250113155224](https://github.com/user-attachments/assets/1622fbbf-b05d-4f47-a4f1-03a704602f71)
- agent는 사실 가상머신 또는 다른 로컬 환경에서 연결하는것이 권장된다고 한다. 하지만 지금은 제한된 환경이다보니 같은 로컬에서 실행하도록 하려고 한다. 

-------
#### 참고문헌

[nGrinder 설명과 사용법 정리](https://liltdevs.tistory.com/169)    
[nGrinder 설치가이드](https://github.com/naver/ngrinder/wiki/Installation-Guide)    
[docker를 이용한 Ngrinder 성능 테스트 환경 세팅](https://beaniejoy.tistory.com/52)    