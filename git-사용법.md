# GIT

## 로컬저장소 생성

해당 디렉토리로 이동 후 

```bash
git init
```

실행하면 해당 디렉토리에 `.git` 디렉토리가 생성된다. 아무 데이터가없는 빈 디렉토리를 생성하는 것이기 때문에, 사용될일이 없어 보인다.

## 원격저장소에 있는 저장소 clone 하기 

저장소 디렉토리가 위치할 상위디렉토리에서 실행

```bash
git clone https://github.com/kkndo2/monolog.git
```

실행하면, 해당 원격저장소의 이름으로 로컬저장소(디렉토리)가 생성된다.
주로 사용하게 될 방법. `git init` 을 할필요없이, github 사이트에서 저장소를 생성한 후 로컬에서 `git clone` 하면 된다.

## .gitignore 파일 생성

```text
.idea/
vendor/
```

## 기존 프로젝트 깃에 처음 올리기

* 깃허브에 원격 레파지토리 새로 생성 ( 리드미 생성하지않음. 초기화 X )
* 로컬PC 의 프로젝트 디렉토리에서 git bash 실행
  ```bash
  git init
  git add .
  git commit -m "first commit"
  git remote add origin <<repository url>>.git
  git push origin master
  ```

## 원격저장소에있는 새로운 브랜치 로컬브랜치로 추가

* fetch
* 원격 브랜치를 로컬브랜치로 체크아웃

## 깃 워크플로우

### 브랜치에서 작업 종료 후 메인브랜치로 병합

* <https://backlogtool.com/git-tutorial/kr/stepup/stepup2_4.html>
* 순서
  * 브랜치 커밋 후 , PUSH, 편집기 종료.
  * 메인브랜치로 이동 , 혹시모르니 PULL, 머지
    ```bash
    git checkout master
    git pull
    git merge branch_name
    git push origin master
    ```
  * 메인브랜치에 태그작성 후, 해당 태그 원격저장소에 푸시 후 해당 태그로 배포
    ```bash
    git tag v0.3 -m '태그설명'
    git push origin v0.3
    ```

### hotfix 작업순서

* 기존작업브랜치 git 디렉토리와 별도의 디렉토리에 구성하는게 좋을 것 같다. `vagrant 파일 권한 / 서버셋팅`등 영향있을 것 같다.
* 새 디렉토리 생성
* 메인브랜치 클론
* hotfix 브랜치생성
* vagrant 설정 후 작업
* 작업완료 후, 테스트배포
* 전체 테스트 성공시, 메인브랜치로 병합
* 메인브랜치에 hotfix 태그작성 후 배포
* 개발PC hotfix 브랜치 디렉토리 제거 
* 기존작업브랜치에서 메인브랜치 PULL

## 참고자료
* 그림섞인 설명 : <http://rogerdudler.github.io/git-guide/index.ko.html>