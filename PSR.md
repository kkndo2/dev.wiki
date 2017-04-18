# PSR-0
* 클래스의 모듈화가 가능하도록 정의한 규칙
* 예전방식의 클래스명 규칙과 호환되도록 언더바를 활용한 클래스명도 사용가능한 명세
* 이제는 psr-4 방식으로 사용해야함. 

# PSR-4
* psr-0 형식의 디렉토리구조를 사용할 수 있지만, 굳이 복잡한 psr-0 형식의 디렉토리를 따를 필요없다고함. 단지 기존 psr-0로 제작된 소스와 호환되도록 명세되었다는 의미같음. 

* \{아이디 or 회사명}\서브네임스페이스\클래스
* \kkndo2\ns\ClassName
* 클래스명 대문자 시작
  * 네임스페이스는 PSR 에는 없는 것 같은데, 예제들이 전부 대문자로 시작한다. 관례인것같음. 
* 오토로더는 어떠한 예외나 에러를 발생시키면 안된다고함.

# PSR-0 vs PSR-4
https://www.sitepoint.com/battle-autoloaders-psr-0-vs-psr-4/

* psr-0 에서는 명세를따르도록할경우, 패키지내의 디렉토리구조가 복잡해짐. 
  * /vender/벤더명/패키지명/src/벤더/패키지/네임스페이스/클래스명 의 구조가됨
  * 이 문제때문에 PSR-4 가 제안되었다고 함. 
* psr-4 에서는 /vender/벤더명/패키지명/src/네임스페이스/클래스명 의 구조가 되기때문에 더 간결한 디렉토리 구조를 가져갈 수 있음. 
  * psr-0에서는 중간디렉토리의 간소화를 허용하지 않는다고 함. 

# 참고 링크
* https://www.lesstif.com/pages/viewpage.action?pageId=24445325
* http://www.php-fig.org/psr/psr-1/
* http://www.php-fig.org/psr/psr-4/
* http://www.haruair.com/blog/2323
* https://www.joinc.co.kr/w/man/12/php/PSR