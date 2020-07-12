# 도커(DOCKER)

## 도커 개념

* 실제 물리적인 환경과 상관없이 개발환경 그대로 쉽게 배포하기위함.
* 리눅스 기반으로 돌아감
  * 윈도우나 맥에선 가상머신을 이용해서 동작한다고 함
  * 윈도우의 경우, `VirtualBox`를 통해서 동작함
  * 기존에 설치된 `VirtualBox` 에는 도커용 리눅스가 확인안되는걸 봐서는, 도커설치시, 기존 `VirtualBox` 와는 별도로 독립적인 `VirtualBox`를 구성해서 사용하는 듯함.
  * 윈도우에 설치 후 , 메뉴중에 `Switch to Windows Containers`, `Switch to Linux Containers` 가 있는데, 윈도우에서 바로 도커를 실행할지, 리눅스 가상OS에서 도커를 실행할지.. 뭐 그런 거라 함
* 컨테이너 :
  * 실행환경을 컨테이너로 추상화함
  * 가상화개념이지만, 기존 virtual-box 와 같은 os 가상화와 다르다고 함 
    * 프로세스를 격리하는 방식이라함
    * OS는 호스트OS를 그대로 사용하고 실제 설치되는 라이브러리나 애플리케이션 영역을 가상화
    * OS 가상화보다 빠르다고 함  
* `이미지` :
  * 이미지 1개로 컨테이너를 여러개 실행하는 구조
  * 이미지의 변경사항을 관리하기위해 `레이어`라는 개념을 사용함
    * 상위레이어가 변경될 경우, 하위 레이어를 모두 다시 다운받을 필요없이 변경된 상위레이어만 교체하는 개념
    * 이미지 => 컨테이너 생성시에도, 레이어개념을 사용한다고함
      * 기존 이미지레이어 위에 `읽기/쓰기 레이어`를 생성해서, 해당레이어에 컨테이너 내에서 생성된 파일들의 변경사항을 적용한다고함.
      * 그렇기때문에, 여러개의 컨테이너가 생성되도, 최소한의 공간을 사용한다 함. 
      * 컨테이너 생성시, `읽기/쓰기 레이어` 부분만 생성된다는 뜻인 듯 함.
* `Dockerfile`
  * 자체문법 사용
* `Docker Hub`
  * 공개 이미지 관리 사이트
  * 무료라고함
* `kitematic`
  * 현재 로컬PC에 설치된 이미지 / 컨테이너를 관리할 수 있는 tool ? 
* 참고링크
  * <https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html>

## 윈도우 도커설치

* `Docker Desktop for Windows` 다운
* 설치
  * 완료되면 cmd 에서 `docker version` 을 쳐서 클라이언트정보와 서버정보 나오는지 확인
* 참고링크
  * <https://steemit.com/kr/@mystarlight/docker>
  * <https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html>
  * <https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows>

## vscode(개발환경)

도커로 이미지띄운다음에 vscode로 작업할때 환경설정 관련

* <https://curioso365.tistory.com/100>
* <https://medium.com/@ssowonny/vs-code%EB%A1%9C-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EC%95%88%EC%97%90%EC%84%9C-%EA%B0%9C%EB%B0%9C%ED%95%98%EA%B8%B0-d8ed0950d69a>

## 도커 튜토리얼

* `docker run -dp 80:80 docker101tutorial`
* `http://localhost/tutorial`

## 기타 참고링크

* 디스크용량늘리기 : <https://m.blog.naver.com/PostView.nhn?blogId=alice_k106&logNo=220434189995&proxyReferer=https%3A%2F%2Fwww.google.com%2F>