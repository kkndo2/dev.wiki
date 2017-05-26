# Vagrant

## 우분투서버 box이미지 제작
### VirtualBox - 우분투 서버 설치
> 예제에서는 16.04 LTS 버전으로 설치함. 
* 설치할때, 계정을 vagrant / vagrant 로 설정
* root 계정 비밀번호 설정 : vagrant
  ```
  sudo passwd root
  ```
### 초기 box이미지 생성

* vagrant 가 암호업이 sudo 를 사용할 수 있도록 sudoers에 추가
  - 설정파일열기(생성) :  sudo visudo -f /etc/sudoers.d/vagrant
  - 내용추가 후 저장 : vagrant ALL=(ALL) NOPASSWD:ALL
  - sudo 명령이 패스워드없이 진행되는지 테스트 : sudo pwd
* openssh-server 설치
  ```
  sudo apt-get update -y
  sudo apt-get install openssh-server
  ```
* 커널 업데이트
  ```
  sudo apt-get upgrade -y
  sudo shutdown -r now
  ```
  > 커널 업데이트 후에는 재부팅해야한다고함.  : 

* 게스트확장CD 설치
### box이미지  리패키지
> 기존 박스의 내용에다가 새로운 내용을 추가해서 새로운 박스를 제작

## 개발 PC 에서, vagrant 새로 구축하는 순서
* vagrant 설치
* box 파일 로컬에 다운로드
  - box 파일이 웹이나 다른 경로를 통해서 온라인으로 다운가능하면 생략.
* vagrant box add 실행 
  - 개발PC에 box 가 다운된다. 
  - Mac OS X and Linux: ~/.vagrant.d/boxes
  - Windows: C:/Users/USERNAME/.vagrant.d/boxes
* vagrant 구축할 디렉토리에, .vagrant 파일 수정
  - 보통은 git을 통해서, 해당 설정파일이 공유된다. 
  - 개발PC에 맞게 수정한다. 
* vagrant init : 가상os 초기화 
* vagrant up : 가상os ON
* vagrant halt : 가상os OFF
* vagrant destroy : 가상os 제거
  > PC에 설치된 box 파일은 제거되지 않는다. box 파일 자체를 제거하려면 vagrant box remove 통해서 제거가능. 

## 참고링크
* vagrant 리패키징 : https://www.vagrantup.com/docs/cli/box.html#repackage
* vagrant 패키징 : https://oddpoet.net/blog/2014/04/11/share-vagrant-box/
* 버쳐박스 패키징 : https://www.vagrantup.com/docs/virtualbox/boxes.html
* https://blog.engineyard.com/2014/building-a-vagrant-box