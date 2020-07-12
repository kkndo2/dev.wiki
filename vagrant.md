# Vagrant

## 우분투서버 box이미지 제작

### 초기 box이미지 생성

* VirtualBox - 우분투 서버 설치
  > 예제에서는 16.04 LTS 버전으로 설치함.
* 설치할때, 계정을 vagrant / vagrant 로 설정
* root 계정 비밀번호 설정 : vagrant
  ```
  sudo passwd root
  ```
* vagrant 가 암호업이 sudo 를 사용할 수 있도록 sudoers에 추가
  ```
  sudo visudo -f /etc/sudoers.d/vagrant
  ```
  아래 내용추가 후 저장
  ```
  vagrant ALL=(ALL) NOPASSWD:ALL
  ```
  sudo 명령이 패스워드없이 진행되는지 테스트
  ```
  sudo pwd
  ```
* 커널 업데이트
  ```
  sudo apt-get upgrade -y
  sudo shutdown -r now
  ```
  > 커널 업데이트 후에는 재부팅해야한다고함.
* vagrant ssh키 설치
  ```
  mkdir -p /home/vagrant/.ssh
  chmod 0700 /home/vagrant/.ssh
  wget --no-check-certificate \
      https://raw.github.com/mitchellh/vagrant/master/keys/vagrant.pub \
      -O /home/vagrant/.ssh/authorized_keys
  chmod 0600 /home/vagrant/.ssh/authorized_keys
  chown -R vagrant /home/vagrant/.ssh
  ```
* openssh-server 설치
  ```
  sudo apt-get install -y openssh-server
  ```
* ssh 설정
  ```
  sudo nano /etc/ssh/sshd_config
  ```
  아래내용 설정파일에 추가
  ```
  AuthorizedKeysFile %h/.ssh/authorized_keys
  ```
  재시작
  ```
  sudo service ssh restart
  ```
* 게스트확장CD 설치
  - 컴파일러 설치
  ```
  sudo apt-get install -y gcc
  sudo apt-get install -y build-essential
  sudo apt-get install -y linux-headers-server
  ```
  위에서, `linux-headers-server` 설치가 실패하면 맨뒤의 `server` 를 현재 커널 배포판 이름으로 변경해주면됨. 아래와같이해서 성공함. 
  ```
  uname -r
  sudo apt-get install -y linux-headers-generic
  ```
  이것도 안되면 https://www.cyberciti.biz/faq/howto-install-kernel-headers-package/ 참고
  - VirtualBox 상단메뉴 > 장치 > 게스트 추가 CD 이미지 삽입 후
  ```
  sudo mount /dev/cdrom /mnt 
  cd /mnt
  sudo ./VBoxLinuxAdditions.run
  ```
* 드라이브 제로아웃 설정
  > 패키징할때 용량을 줄이기 위함인 것 같음. 
  ```
  sudo dd if=/dev/zero of=/EMPTY bs=1M
  sudo rm -f /EMPTY
  ```
* 가상OS 종료
  ```
  sudo shutdown -h now
  ```
* 패키징 준비완료, 이후부터는 가상OS 말고, box이미지를 생성하는 로컬PC 에서 작업하면 됨. 
  > VirtualBox 가상OS 이름이 `ubuntu-server-16.04`,  만들려는 박스이름이 `goyolo-v1` 임. 
  - box이미지가 저장될 폴더로 이동 한 후 아래 명령어 실행 ( 난 gitbash 로 작업함.)
  ```
  vagrant package --output goyolo-v1.box --base ubuntu-server-16.04
  ```
* 생성된 box이미지를 실제 init / up 시켜봐서, vagrant 동작하는지 테스트하면 됨.   
### box이미지  리패키지
> 기존 박스의 내용에다가 새로운 내용을 추가해서 새로운 박스를 제작하는 건줄알았는데..

> 아니다. 그냥 unpakced 된 내용물들로 지정된 버전의 box 이미지를 재 생성하는거다. 해당 버전의 박스이미지를 잃어버린게 아닌경우, 실행할 필요없다.
 
* https://blog.asamaru.net/2015/12/09/vagrant-box-repackage/

### box 버저닝
> 기존 박스의 내용에다가 새로운 내용을 추가해서 새로운 버전을 만든다. 

적절한 비저닝 방법을 찾지못해서 . .
그냥, 버쳐박스 이미지를 내보내기해서 각 버전별로 저장하고, 
최종본을 box이미지로 만들기로함. 


## 개발 PC 에서, vagrant 동작시키는 순서
* vagrant 설치
* box 파일 로컬에 다운로드
  - box 파일이 웹이나 다른 경로를 통해서 온라인으로 다운가능하면 생략.
* vagrant box add 실행 
  - 개발PC에 box 가 다운된다. 
  - Mac OS X and Linux: ~/.vagrant.d/boxes
  - Windows: C:/Users/USERNAME/.vagrant.d/boxes
  ```
  vagrant box add goyolo-v1 /d/work/vagrant/boxes/goyolo/goyolo-v1.box
  ```
* vagrant 초기화
  > 해당 디렉토리에 Vagrantfile 이 생성된다.
 ```
 vagrant init goyolo-v1
 ```
* Vagrantfile 파일 수정
  > vagrant 설정
  ```
  Vagrant.configure("2") do |config|
    # 로컬의 8080을 가상os 80 으로
    config.vm.network "forwarded_port", guest: 80, host: 8080
    # 로컬의 public_html 폴더를 가상os의 /vagrant 폴더와 공유
    # 로컬폴더는 Vagrantfile 이 있는 디렉토리 기준
    config.vm.synced_folder "./public_html", "/vagrant"
  end
  ```
* 가상os ON
 ```
 vagrant up
 ```
* 가상os SSH 접속
 ```
 vagrant ssh
 ```
* 가상os OFF
 ```
 vagrant halt
 ```
* 가상os 제거
  > PC에 설치된 box 파일은 제거되지 않는다. box 파일 자체를 제거하려면 vagrant box remove 통해서 제거가능. 
 ```
 vagrant destroy
 ```
## 참고링크
* vagrant 리패키징 : https://www.vagrantup.com/docs/cli/box.html#repackage
* vagrant 패키징 : https://oddpoet.net/blog/2014/04/11/share-vagrant-box/
* 버쳐박스 패키징 : https://www.vagrantup.com/docs/virtualbox/boxes.html
* 우분투 서버 패키징과정 정리잘된 문서 : https://blog.engineyard.com/2014/building-a-vagrant-box
* 가상os 용량부족할때 : https://tuhrig.de/resizing-vagrant-box-disk-space/

## CPU 바이오스 설정으로인해, 버쳐박스 가상화 실패할때
vagrant 나 virturebox 실행시, 아래와같은 형식의 오류가 남
```bash
There was an error while executing `VBoxManage`, a CLI used by Vagrant
for controlling VirtualBox. The command and stderr is shown below.

Command: ["startvm", "d2a7c89a-81ac-4a58-9f18-1fca24b69532", "--type", "headless"]

Stderr: VBoxManage.exe: error: VT-x is disabled in the BIOS for all CPU modes (VERR_VMX_MSR_ALL_VMX_DISABLED)
VBoxManage.exe: error: Details: code E_FAIL (0x80004005), component ConsoleWrap, interface IConsole
```

이런경우, cpu에서 가상화모드를 on 시켜야한다고 함. 
참고 : <https://stackoverflow.com/questions/33304393/vt-x-is-disabled-in-the-bios-for-both-all-cpu-modes-verr-vmx-msr-all-vmx-disabl>

##  ssh접속 timeout 문제

`vagrant up` 동작시,  

```txt
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Importing base box 'goyolo-1804-v3'...
==> default: Matching MAC address for NAT networking...
==> default: Setting the name of the VM: goyolo_default_1588907030050_5979
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
==> default: Forwarding ports...
    default: 80 (guest) => 8080 (host) (adapter 1)
    default: 3306 (guest) => 3306 (host) (adapter 1)
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
Timed out while waiting for the machine to boot. This means that
Vagrant was unable to communicate with the guest machine within
the configured ("config.vm.boot_timeout" value) time period.

If you look above, you should be able to see the error(s) that
Vagrant had when attempting to connect to the machine. These errors
are usually good hints as to what may be wrong.

If you're using a custom box, make sure that networking is properly
working and you're able to connect to the machine. It is a common
problem that networking isn't setup properly in these boxes.
Verify that authentication configurations are also setup properly,
as well.

If the box appears to be booting properly, you may want to increase
the timeout ("config.vm.boot_timeout") value.
```

이렇게 실패하는경우, 
호스트(2222) 에서 게스트(22)로 포트포워딩 되어있는데,
원인은 알 수 없지만, 3000 번대 이상의 포트를 사용하면 문제가해결됨.
2000번대 포트가 원인을 알 수 없는 이유로 virtualbox 에서 포트포워딩에 실패하는 것 같음.
(vagrant 문제아님, virtualbox 문제임.)

`Vagrantfile` 에서, 아래내용 추가해서 해결함.

```txt
# 기본 ssh 2222 포트를 사용안하고 8022 포트로 변경
config.vm.network "forwarded_port", id: "ssh", guest: 22, host: 8022
config.ssh.host = "localhost"
config.ssh.port = 8022
```

## 도커와 충돌문제

```txt
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Clearing any previously set forwarded ports...
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
==> default: You are trying to forward to privileged ports (ports <= 1024). Most
==> default: operating systems restrict this to only privileged process (typically
==> default: processes running as an administrative user). This is a warning in case
==> default: the port forwarding doesn't work. If any problems occur, please try a
==> default: port higher than 1024.
==> default: Forwarding ports...
    default: 80 (guest) => 8080 (host) (adapter 1)
    default: 443 (guest) => 443 (host) (adapter 1)
    default: 3306 (guest) => 3306 (host) (adapter 1)
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Booting VM...
There was an error while executing `VBoxManage`, a CLI used by Vagrant
for controlling VirtualBox. The command and stderr is shown below.

Command: ["startvm", "a8aed958-6620-4dbc-a8a0-0c874066201f", "--type", "headless"]

Stderr: VBoxManage.exe: error: Call to WHvSetupPartition failed: ERROR_SUCCESS (Last=0xc000000d/87) (VERR_NEM_VM_CREATE_FAILED)
VBoxManage.exe: error: Details: code E_FAIL (0x80004005), component ConsoleWrap, interface IConsole

```

* 도커가 설치된 경우, Hyper-v 관련해서 충돌나는 것 같은데 확실하진 않음
* 참고 <https://superuser.com/questions/1480214/virtualbox-6-doesnt-run-with-hyper-v-enabled-on-windows-10-1903/1489744#1489744>
* 해결방법
  * `VBoxManage setextradata global "VBoxInternal/NEM/UseRing0Runloop" 0` 을 실행해서,
  * 버쳐박스가 하이퍼V를 사용하도록 설정했음.
  * CLI에서, VBoxManage 명령을 인식못할경우 `C:\Program Files\Oracle\VirtualBox` 으로 이동해서 실행