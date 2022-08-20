이 문서는 docker container를 사용하는 데 필요한 기본 지식들을 정리한 문서 입니다. 여기서는 Ubuntu-22.04를 기준으로 설명을 진행 합니다.

== Docker 란 ==
container를 기반으로 하는 가상화 기술을 구현 하기 위하여 docker daemon과 이 daemon을 이용하여 container 용 application 구동 위한 명령어로 구성된 container 형 가상화 도구이다.
=== Docker의 장점 ===
* local machine 에서 application에 대한 가상환경을 빠르고 간편하게 구축 할 수 있다. (Nginx, Apache)
* OS 환경을 빠르게 구축 할 수 있다. (Ubuntu, CentOS, Rocky Linux, etc)
* 이식성이 뛰어나다. 즉, local machine에서 사용하던 container를 다른 server에 배포하거나 다른 server의 container를 local machine으로 쉽게 가져 올수 있다.
=== Docker의 한계 ===
* Docker container 내부는 Host Linux와 같은 계열의 운영 체제를 기본으로 하기 때문에 다른 운영 체제의 동작을 완전히 재현하지는 못한다. 그러므로 Host와 다른 OS나 다른 계열의 Linux 운영체제를 사용한다면 Docker가 아닌 Virtual Box나 VMWare 같은 OS 전가상화 툴을 사용하는 것이 맞다.
* 이러한 이유로 Linux가 아닌 OS는 지원하지 않는다. (FreeBSD, Windows 등)
== Docker 설치 하기 ==
아래의 shell script로 docker 설치를 간단하게 할 수 있다.
 bchoi@server-ubuntu-22:~/work$ cat install_docker.sh
 #!/bin/bash
 
 sudo apt-get remove -y docker docker.io containerd runc
 sudo apt-get install -y ca-certificates curl gnupg lsb-release
 sudo mkdir -p /etc/apt/keyrings
 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
 echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
 sudo apt-get -y update
 sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-compose
 systemctl status docker.service
 
 sudo usermod -aG docker $USER
 exit
 
 bchoi@server-ubuntu-22:~/work$



== Docker의 기본 개념 ==
Docker 등장전에는 LXC(LinuXContainer)가 유명했으며 초기에는 Docker도 LXC를 runtime으로 사용했으나 현재는 runcC를 사용한다. container형 가상화의 특징은 별도의 가상화 툴 없이 Host의 운영체제 리소스를 격리해서 가상 운영체제로 만들어서 사용하는 것이다. 이 가상 운영체제를 container라고 부른다. container는 hardware를 emulation하는 방법으로 guest OS를 제공하는 Host 운영체제 가상화와 달리 빠르고 편리하며 resource도 적은 편이다.
LXC는 복제한 application을 다른 LXC host에서 실행하면 설정 차이로 인해 제대로 동작하지 않는 등 문제점이 있는데 이는 배포나 운영이라는 관점에서 LXC가 제기능을 하지 못한다고 봐야 한다. 
=== Docker VS. LXC ===
* LXC의 경우 배포나 운영의 관점에 대한 기능들이 빠져 있다.
* Host 운영체제의 영향을 받지 않는 실행환경(Docker Engine으로 실행환경이 표준화됨, LXC의 경우 복제한 application을 다른 LXC host에서 실행했을때 LXC 설정 차이로 인하여 application의 제대로 동작하지 않았다.)
* DSL(Dockerfile)을 이용한 container 구성 및 application 배포를 정의
* 이미지 버전 관리
* Docker registry의 운영(image 버전관리)
* 프로그램 가능한 다양한 API 제공
* Docker의 경우 libcontainer를 사용하여 OCI(Open Container Interface)를 구현한 runC를 사용한다.

== LinuxKit ==
Window나 Mac에서 docker를 사용하기 위해 만든 경량 Linux sub system이다. Docker가 주도하고 Linux foundation과 Microsoft, Intel, ARM, IBM등이 함께 개발 중으로 각 platform에서 사용할 수 있는 안전하고 이식성 높은 Linux sub system 개발을 목표로 하고 있다. 현재 AWS나 GCP, Azure 같은 cloud platform에서 container를 구동할 운영체제로 LinuxKit를 사용하고 있다. LinuxKit는 on-premise 환경(Openstack)도 지원하고 있다.
== Docker 사용의 의의 ==
# 변화하지 않는 실행 환경으로 멱등성(Idem-potency) 확보 - immutable infrastructure 
# 코드를 통한 실행환경 구축 및 application 구성 - infrastructure as code
# 실행환경과 application 일체화로 이식성 향상 - docker compose로 application과 middle-ware들의 의존관계 정의
# 시스템을 구성하는 application 및 미들웨어의 관리 용이 - docker container orchestration
# application 실행환경을 host system과 분리하면서 시스템 안정성 확보
== Docker Image 다루기 ==
=== Docker Instructions ===
Docker instruction은 Dockerfile을 구성하는 데 사용하는 docker 전용 domain 언어를 말한다. 
==== Basic Instructions ====
* '''FROM'''
Docker image의 바탕이 될 base image를 지정한다. Dockerfile로 image를 build할 때 FROM instruction을 써서 지정된 image를 docker registry(Docker Hub)에서 내려 받는다. 
* '''RUN'''
Docker image를 실행할 때 container 안에서 실행할 명령어를 정의한다. 인자로 container 안에서 실행할 명령어를 그대로 기술한다. 
 RUN mkdir /echo
* ''' COPY'''
동작중인 host machine의 파일이나 디렉토리를 docker container 안으로 복사한다.
 COPY main.go /echo
* '''CMD'''
container를 실행할 때 container안에서 실행할 process를 지정한다. 이미지를 build할 때 한 번 실행되고, container를 시작할 때 한 번만 실행된다. 
 CMD ["go", "run", "/echo/main.go"]  
실제로는 아래와 같은 명령어가 container가 실핼될 때 실행된다.
 $ go run /echo/main.go
아래는 CMD의 인자를 적용하는 대표적인 방법 3 가지를 설명한다.
{| class="wikitable"
|+ CMD 사용 방법
|-
! 인자 표기 방식 !! 설명
|-
| CMD ["실행파일", "인자1", "인자2"] || 실행파일에 인자를 전달한다.
|-
| CMD 명령어 인자1 인자2 || 명령어와 인자를 지정하는 방법. shell에서 실행되므로 shell에 정의된 변수 참조 가능
|-
| CMD ["인자1", "인자2"] || ENTRYPOINT에 지정된 명령어에 사용할 인자를 전달한다.
|}

* '''ENTRYPOINT'''
CMD와 마찬가지로 container안에서 실행할 process를 지정한다. ENTRYPOINT를 지정하면 CMD의 인자가 ENTRYPOINT에서 실행하는 파일에 인자로 주어진다. image를 생성하는 사람이 container의 용도를 어느 정도 제한하려는 경우에도 유용하다. 단 "docker container run --entrypoint "로 실행하면 override도 가능하다.

==== Other instructions ====
그 밖에 자주 사용하는 instruction은 아래와 같다. 자세한 내용은 [https://docs.docker.com/engine/reference/builder/ 여기] 를 참조하기 바란다.
* '''LABEL'''
image를 만든 사람의 이름등을 기록할 수 있다.
 LABEL maintainer="bchoi@blabla.com"
* '''ENV'''
container안에서 사용할 수 있는 환경변수를 지정한다.
 ENV BUILDDATE-${builddate}
builddate라는 인자를 BUILDDATE라는 환경변수로 저장함.
* '''ARG'''
image를 build 할 때 정보를 함께 넣기 위해 사용. image를 build 할 때만 사용할 수 있는 일시적인 환경변수이다. 
 ARG builddate
 ENV BUILDDATE=${builddate}

=== Docker image build 하기 ===
아래와 같은 명령어로 image를 build 한다.
 docker image build -t image[:tag] Dockerfile 경로
image 는 생성할 image name 이고 옵션으로 tag를 붙일 수 있다. 예를 들면 아래와 같다. 
 bchoi@bchoi-VirtualBox:~$ docker image build -t example/echo:latest .
위에서 echo라는 image를 latest라는 tag를 붙여서 현재 디렉토리에 있는 Dockerfile로 build한다. 여기서 example은 name space로 image name의 충돌을 막기 위한 방법이다.
==== Docker image build options ====
* -f : image를 build하기 위해서는 Dockerfile 의 경로를 지정하는 것이 필수적인데, 현재 디렉토리에 있으면 별도의 지정이나 옵션이 필요 없지만, 그밖의 디렉토리에 Dockerfile이 존재하면  -f 옵션을 써서 경로를 지정해 주어야 한다.
 $ docker image build '''-f''' dockerfile_dir -t example/echo:latest
위의 경우 ./dockerfile_dir 이라는 곳에 Dockerfile이 있다는 것을 -f 옵션을 써서 경로를 지정해 준 것이다.
* --pull : 처음 image build 시 FROM instruction으로 docker registry에 있는 image를 download해서 host에 저장하게 된다. 한 번 저장된 image는 image build 할 때 마다 download 하지 않는다. 그러나, --pull 옵션을 사용하면 build 할 때마다 image를 registry에서 강제로 download해서 build한다. 사용방법은 '''--pull=true''' 옵션을 주고 build하면 된다.
 $ docker image build '''--pull=true''' -t gihyodocker/concretetest:latest .

=== 그밖의 image 관련 명령어들 ===
* '''docker search''' 
 형식 : docker search [options] keyword
docker hub에 등록된 repository를 검색할 수 있다.
 bchoi@bchoi-VirtualBox:~$ docker search --help
 
 Usage:  docker search [OPTIONS] TERM
 
 Search the Docker Hub for images 
 
 Options:
   -f, --filter filter   Filter output based on conditions provided
       --format string   Pretty-print search using a Go template
       --limit int       Max number of search results (default 25)
       --no-trunc        Don't truncate output
 bchoi@bchoi-VirtualBox:~$

아래는 tensorflow라는 keyword를 이용해서 검색한 내용이다.
 bchoi@bchoi-VirtualBox:~$ docker search tensorflow
 NAME                                              DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
 tensorflow/tensorflow                             Official Docker images for the machine learn…   2031
 tensorflow/serving                                Official images for TensorFlow Serving (http…   123
 bitnami/tensorflow-serving                        Bitnami Docker Image for TensorFlow Serving     28                   [OK]
 armswdev/tensorflow-arm-neoverse-n1               Please use "armswdev/tensorflow-arm-neoverse"   10
 ibmcom/tensorflow-ppc64le                         Community supported ppc64le docker images fo…   6
 intel/intel-optimized-tensorflow                  Containers with TensorFlow* optimized with o…   6
 armswdev/tensorflow-arm-neoverse                  TensorFlow builds for AArch64 CPUs              4
 intel/intel-optimized-tensorflow-avx512           Containers with TensorFlow* optimized with o…   4
 bitnami/tensorflow-inception                      Bitnami Docker Image for TensorFlow Inception   3                    [OK]
 intel/intel-optimized-tensorflow-serving          Containers with TensorFlow* Serving optimize…   3
 tensorflow/build                                  Containers for building TensorFlow, provided…   3
 bitnami/tensorflow-intel                                                                          2
 amdih/tensorflow                                                                                  1
 graphcore/tensorflow                              The Poplar® SDK plus TensorFlow 1 & 2 for IP…   1
 intel/intel-optimized-tensorflow-serving-avx512   TensorFlow* Serving optimized with oneAPI De…   1
 elyra/kernel-tf-py                                Enables an IPython kernel from Jupyter Enter…   1
 elyra/tensorflow                                                                                  0
 photoprism/tensorflow                             Build environment for libtensorflow             0
 graphcore/tensorflow-jupyter                      The Poplar® SDK plus TensorFlow 1 & 2 for IP…   0
 pachyderm/tensorflow-notebook                                                                     0
 fnndsc/tensorflow                                 A manifest list of tensorflow/tensorflow and…   0
 armswdev/tensorflow-lite-arm-neoverse-n1                                                          0
 ibmcom/tensorflow-serving-ppc64le                 A serving system for machine learning models    0
 bitnami/tensorflow-resnet                         Bitnami Docker Image for TensorFlow ResNet      0                    [OK]
 ibmcom/tensorflow-s390x                           Docker image for tensorflow-s390x               0
 bchoi@bchoi-VirtualBox:~$
* '''docker image pull'''
 형식 : docker image pull [options] repository[:tag]
지정된 registry에서 image를 내려 받는다. 이 때 tag값을 생략하면 기본값으로 지정된 tag가 적용되는 데, 거의 대부분 latest가 된다.
 bchoi@bchoi-VirtualBox:~$ docker image pull --help
 
 Usage:  docker image pull [OPTIONS] NAME[:TAG|@DIGEST]
 
 Pull an image or a repository from a registry
 
 Options:
   -a, --all-tags                Download all tagged images in the repository
       --disable-content-trust   Skip image verification (default true)
       --platform string         Set platform if server is multi-platform capable
   -q, --quiet                   Suppress verbose output
 bchoi@bchoi-VirtualBox:~$
* '''docker image ls'''
 형식 : docker image ls [options] [repository[:tag]]
현재 host에 저장된 모든 docker image의 목록을 보여 준다. 
 bchoi@bchoi-VirtualBox:~$ docker image ls --help
 
 Usage:  docker image ls [OPTIONS] [REPOSITORY[:TAG]]
 
 List images
 
 Aliases:
   ls, list
 
 Options:
   -a, --all             Show all images (default hides intermediate images)
       --digests         Show digests
   -f, --filter filter   Filter output based on conditions provided
       --format string   Pretty-print images using a Go template
       --no-trunc        Don't truncate output
   -q, --quiet           Only show image IDs
 bchoi@bchoi-VirtualBox:~$

* '''docker image tag'''
 형식 : docker image tag baseimage[:tag] newimage[:tag]
docker에서 수행되는 application을 변경하거나 Dockerfile을 변경해서 image를 변경하면 매번 다른 image로 생성이 되는 데, 이 때 image id(hash 값)이 달라지게 되는데 이것은 docker image에 대한 버전으로 사용된다. tag를 지정하지 않고 image를 build하게 되면 자동적으로 latest로 tag가 부여된다. 
 bchoi@bchoi-VirtualBox:~$ docker image tag --help
 
 Usage:  docker image tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
 
 Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
 bchoi@bchoi-VirtualBox:~$
* '''docker image push'''
 형식 : docker image push [options] repository[:tag]
현재 저장된 image를 docker hub나 다른 registry에 등록을 한다.
* '''docker image prue'''
 형식 : docker image prune [options]
tag가 붙지 않는 모든 image 들을 삭제한다. 
 bchoi@bchoi-VirtualBox:~$ docker image prune --help
 
 Usage:  docker image prune [OPTIONS]
 
 Remove unused images
 
 Options:
   -a, --all             Remove all unused images, not just dangling ones
       --filter filter   Provide filter values (e.g. 'until=<timestamp>')
   -f, --force           Do not prompt for confirmation
 bchoi@bchoi-VirtualBox:~$

* '''docker system prune'''
 형식 : docker system prune [options]
사용하지 않는 image 및 container, volume, network 등 docker의 모든 resource들을 일괄적으로 삭제 한다.
 bchoi@bchoi-VirtualBox:~$ docker system prune --help
 
 Usage:  docker system prune [OPTIONS]
 
 Remove unused data
 
 Options:
   -a, --all             Remove all unused images not just dangling ones
       --filter filter   Provide filter values (e.g. 'label=<key>=<value>')
   -f, --force           Do not prompt for confirmation
       --volumes         Prune volumes
 bchoi@bchoi-VirtualBox:~$
== Docker container 다루기 ==
=== Docker container lifecycle ===
runing, stop, destroy 의 세가지 lifecycle이 존재한다. 
# '''running 상태''' : docker container run 명령어로 지정된 image를 기반으로 container가 생성되면 Dockerfile에 정의된 application이 실행된 상태
# '''stop 상태''' : docker container stop 명령어로 사용자가 명시적으로 정지 시키거나 container에서 실행된 application이 정상 또는 비정상으로 종료된 상태.
# '''destory 상태''' : container 관리 차원에서 매번 image를 기반으로 실행된 container들은 disk space를 차지하는 것을 막기 위해서 docker container rm 등의 명령어로 특정 container가 삭제된 상태. 한 번 삭제된 container는 원래 container 그대로 복원하는 것은 불가능 하다.

=== Docker container 실행 하기 ===
container의 실행은 아래와 같다. docker image로부터 container를 생성하고 실행한다. 이 명령어 실행 후 container는 running 상태가 된다.
 bchoi@bchoi-VirtualBox:~$ docker container run example/echo:latest
위의 명령은 foreground에서 실행한 것으로 종료하려면 Ctrl+C(SIGINT)를 전송한다. background로 실행하고 싶다면 아래와 같이 -d 옵션을 추가해 준다. 
 bchoi@bchoi-VirtualBox:~$ docker container run -d example/echo:latest
현재 실행 중인 docker container 목록을 보려면 아래와 같이 docker container ls 나 docker ps를 이용하면 된다.
 bchoi@bchoi-VirtualBox:~$ docker container ls
 CONTAINER ID   IMAGE              COMMAND                  CREATED        STATUS         PORTS                                   NAMES
 8c59c82acb27   mediawiki:stable   "docker-php-entrypoi…"   3 months ago   Up 4 minutes   0.0.0.0:8080->80/tcp, :::8080->80/tcp   mediawiki
 aaec8dd4a3ab   mariadb:10.8-rc    "docker-entrypoint.s…"   3 months ago   Up 4 minutes   3306/tcp                                mariadb_10.8
 bchoi@bchoi-VirtualBox:~$ docker ps
 CONTAINER ID   IMAGE              COMMAND                  CREATED        STATUS         PORTS                                   NAMES
 8c59c82acb27   mediawiki:stable   "docker-php-entrypoi…"   3 months ago   Up 5 minutes   0.0.0.0:8080->80/tcp, :::8080->80/tcp   mediawiki
 aaec8dd4a3ab   mariadb:10.8-rc    "docker-entrypoint.s…"   3 months ago   Up 5 minutes   3306/tcp                                mariadb_10.8
 bchoi@bchoi-VirtualBox:~$
* '''port forwarding''' 
host machine의 port를 container port에 연결해주어서 container 외부의 network service를 container 내부로 전달해 주는 기능이다. 위의 예제에서 mediawiki의 경우 0.0.0.0:8080->80/tcp 라는 port forwarding 을 해주고 있는데 이것은 host ip address에 대하여 8080 port로 오는 모든 요청을 container의 80번 port로 전달해 주겠다는 의미를 가진다. container 실행시 port forwarding은 아래와 같이 -p 옵션에 hostport:containerport를 지정해주면 된다.
 $ docker container run -d 9000:8080 example/echo:latest
-p 옵션의 경우 host port를 생략할 수 있는 데 이 때 빈 포트가 ephemeral port로 자동 할당된다. 어떤 port가 할당 되었는지는 docker container ls나 docker ps 명령으로 확인 가능하다.
* '''container naming'''
 형식 : docker container run --name [container name] [image name ]:[tag]
container는 --name 옵션을 사용해서 아래와 같이 container에 이름을 붙일 수 있다. 
 $ docker container run -t -d '''--name gihyo-echo''' example/echo:latest
container에 이름을 붙이는 것은 개발용으로는 자주 사용되지만 같은 이름으로 container를 생성하려면 이전의 container를 먼저 삭제해 주어야 하기 때문에 많은 수의 container를 계속 생성하고 실행하고 정치, 파기해야 하는 운영 환경에서는 거의 사용하지 않는다.

=== Container options ===
docker container run 명령을 사용할 때 자주 쓰이는 옵션은 다음과 같다.
* '''-i''' : container를 실행 할 때 container 쪽 표준 입력과의 연결을 그대로 유지해서 container 쪽 shell에 접근해서 사용자가 직접 명령을 실행할 수 있다. 
* '''-t''' : 유사 터미널 기능을 활성화 하는 옵션으로 -i 옵션을 사용하지 않으면 쓸 일이 없기 때문에 -i 옵션과 같이 -it 옵션으로 축약해서 사용한다. 
* '''--rm''' : container가 종료될 때 container를 파기하도록 한다. 1번 실행 후 더 이상 유지할 필요가 없는 container에 대해서 사용한다. 
* '''-v''' : host와 container간 파일을 공유하기 위해 사용한다. 
=== 그 밖의 container 관련 명령어들 ===
* '''docker container ls'''
 형식 : docker container ls [options]
현재 실행 중이거나 종료된 container의 목록을 보여 준다.
 bchoi@bchoi-VirtualBox:~$ docker container ls --help
 
 Usage:  docker container ls [OPTIONS]
 
 List containers
 
 Aliases:
   ls, ps, list
 
 Options:
   -a, --all             Show all containers (default shows just running)
   -f, --filter filter   Filter output based on conditions provided
       --format string   Pretty-print containers using a Go template
   -n, --last int        Show n last created containers (includes all states) (default -1)
   -l, --latest          Show the latest created container (includes all states)
       --no-trunc        Don't truncate output
   -q, --quiet           Only display container IDs
   -s, --size            Display total file sizes
 bchoi@bchoi-VirtualBox:~$
* container 목록 filtering 하기
  형식 : docker container ls --filter "필터명=값"
원하는 container name과 일치하는 container 목록을 보려면 아래와 같이 name 필터를 사용한다.
 bchoi@bchoi-VirtualBox:~$ docker container ls --filter "name=media"
 CONTAINER ID   IMAGE              COMMAND                  CREATED        STATUS             PORTS                                   NAMES
 8c59c82acb27   mediawiki:stable   "docker-php-entrypoi…"   3 months ago   Up About an hour   0.0.0.0:8080->80/tcp, :::8080->80/tcp   mediawiki
 bchoi@bchoi-VirtualBox:~$
* '''docker container stop'''
 형식 : docker container stop [container ID] or [container name]
실행 중인 container를 종료한다.
* '''docker container restart'''
 형식 : docker container restart [container ID] or [container name]
파기 되지 않고 정지 상태의 container를 재시작한다.
* '''docker container rm'''
 형식 : docker container rm [container ID] or [container name]
정지 시킨 container를 완전히 삭제 한다. 실행 중인 container를 삭제하려면 -f 옵션을 추가한다.
* '''docker container run --rm'''
container 정지 후 정지된 container를 바로 삭제할 때 사용한다.
* '''docker container logs'''
 형식 : docker container logs [options] [container ID] or [container name]
현재 싫행 중인 특정 container의 표준 출력 내용을 확인한다. -f 옵션을 추가하면 새로 출력 내용들을 계속 보여준다. (tail -f 와 비슷)
* '''docker container exec'''
 형식 : docker container exec [options] [container ID] or [container name] [command]
실행 중인 container에서 원하는 명령을 실행한다.
* '''docker container cp '''
 형식 : docker container cp [options] [container ID] or [container name]:container_file host_file 또는 
        docker container cp [options] host_file [container ID] or [container name]:container_file
container 내부의 파일을 host로 복사하거나 host 파일을 container 내부로 복사한다. 
* '''docker container stats'''
 형식 : docker container stats [options] [contianer IDs]
대상 container ID들에 해당하는 container들의 resource 사용 현황을 보여 준다. (top 명령어와 비슷)
* '''docker container prue'''
 형식 : docker container prune [options]
실행 중이 아닌 모든 container를 삭제한다.
 bchoi@bchoi-VirtualBox:~$ docker container prune --help
 
 Usage:  docker container prune [OPTIONS]
 
 Remove all stopped containers
 
 Options:
       --filter filter   Provide filter values (e.g. 'until=<timestamp>')
   -f, --force           Do not prompt for confirmation
 bchoi@bchoi-VirtualBox:~$

== 참고자료 ==
* 도커/쿠버네티스를 활용한 컨테이너 개발 실전 입문
[[Category:Docker Container]]
