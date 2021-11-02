#### 개발 환경 세팅 가이드
> 아래 설명 내용은 Ubuntu 환경에서의 설치를 설명함


#### 1. 가상환경 설치

> pyenv, Anaconda 중 택 1

##### **pyenv, pyenv-virtualenv 가상환경**

1. 패키지 관리자 업데이트 및 설치된 패키지 업데이트

   ```shell
   $ sudo apt update
   $ sudo apt dist-upgrade
   ```

2. [pyenv-installer](https://github.com/yyuu/pyenv-installer) 참조

   ```shell
   $ curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
   ```

   

##### **Anaconda 가상환경**

1. Anaconda file 다운로드 다운로드 [아나콘다 홈페이지](https://www.anaconda.com/products/individual) 에서 Linux installer 다운

2. 다운로드한 스크립트 파일 실행

   ```shell
   $ bash {Anacona_download_file}.sh
   ```

   

#### 2. Redis 설치

##### **apt-get 이용 설치**

1. apt-get update

   ```shell
   $ sudo apt-get update
   $ sudo apt-get upgrade
   ```

2. Redis 설치

   ```shell
   $ sudo apt-get install redis-server
   ```



##### **Snap Store 설치**

 1. [snap store](https://snapcraft.io/store)에서 redis를 찾음

 2. snap store redis 설치

    ```shell
    $ sudo snap install redis
    ```



##### **docker 이용 설치**

1. docker 서버에서 redis 이미지를 받아옴

   ```shell
   $ docker pull redis:alpine
   ```

2. 받아온 이미지로 컨테이너를 실행

   ```shell
   $ docker run -p 6379:6379 -d redis:alpine
   ```



#### 3.  rabbitmq 설치

> **rabbitmq 사용 포트**
>
> 4369 : epmd, 여러 rabbitmq 서버끼리 서로를 찾을 수 있는 네임 서버 역할을 하는 데몬에서 사용
>
> 5672, 5671 : AMQP 를 사용한 메시지 전달
>
> 25672 : inter-node 와 CLI Tool 연결
>
> 15672 : HTTP API, Management UI



> **RabbitMQ 관리페이지**
>
> http://localhost:15672 (Management UI 플러그인 활성화 필요)



##### **apt-get 이용 설치**

1. apt-get update

   ```shell
   $ sudo apt-get update
   $ sudo apt-get upgrade
   ```

2. rabbitmq 설치

   ```shell
   $ sudo apt list --installed rabbitmq-server
   ```

3. Management UI 플러그인 활성화

   ```shell
   $ sudo rabbitmq-plugins enable rabbitmq_management
   ```



##### **Docker 이용 설치**

```shell
sudo docker run -d --name rabbitmq -p 5672:5672 -p 8080:15672 --restart=unless-stopped -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin rabbitmq:management
```

