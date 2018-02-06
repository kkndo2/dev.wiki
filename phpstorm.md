# PHPSTORM

> php 스톰 사용 / 설정

## terminal 을 git-bash 로 설정

* <https://bobsguides.com/blog.html/2014/10/23/git-bash-inside-phpstorm/>

## 처음 설치 후, phpunit 테스트하기위한 설정 순서

* php 윈도우버전 다운받아야함. 
* phpstorm 에 php cli 인터프리터 설정
* 윈도우에 설치된 `php.ini` 에서, `extension=php_pdo_mysql.dll` 주석해지
  (phpunit 에서, mysql pdo 사용할 수 있도록.. )

## linter

* 설정방법 : <https://confluence.jetbrains.com/display/PhpStorm/PHP+Code+Sniffer+in+PhpStorm#PHPCodeSnifferinPhpStorm-InstallingviaComposer>

## xdebug

* 우분투 xdebug 설치 : <http://www.dieuwe.com/blog/xdebug-ubuntu-1604-php7>
* php스톰 xdebug & vagrant 설정 : <https://www.sitepoint.com/install-xdebug-phpstorm-vagrant/>
* setting > languages & frameworks > php > debug 에 설정 잘된건지 validate 버튼있음. 
* <https://xdebug.org/docs/remote>