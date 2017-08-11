# PHPUNIT
## 동작구조
* 각 테스트메소드는 개별적으로 테스트가 진행됨
  - 선행 메소드가 테스트에 실패했어도, 그 뒤에 메소드들은 개별적으로 테스트 각 각 진행
  - 한 메소드내에서 assert 문이 여러개있는 경우는, 선행 assert 가 실패하면 중단
  
* 테스트 메소드별로, 테스트클래스의 인스턴트가 따로 생성되어 메소드 실행이된다.
  > 아래와 같은 순서로 진행됨.  
  ```
  테스트 객체 생성(#1);
  테스트 객체 생성(#2);
  
  (#1)->setUp();
  (#1)->테스트메소드A();
  (#2)->setUp();
  (#2)->테스트메소드B();
  ```
  
## 검증문
* assertInstanceOf : 객체의 클래스 검사
  - 부모 클래스도 모두 `true` 
  ```php
  $this->assertInstanceOf(self::class, $obj); // true
  $this->assertInstanceOf(parent::class, $obj); // true
  $this->assertInstanceOf(another::class, $obj); // false
  ```
* assertEquals : 형과는 상관없는 비교 `like ==`
  - 오브젝트도 레퍼런스 비교하지 않음.
* assertSame : 형까지 strict 하게 비교 `like ===`
  - 오브젝트도 레퍼런스 비교하여, 동일한 레퍼런스여야만 true
* assertNull : 널비교
* exceptin 검사
  - `expectException(부모exception);` `throw 자식exception;` 의 경우도, 검증통과한다. 
  ```php
  $this->expectException(\BadFunctionCallException::class);
  throw new \BadFunctionCallException('error');
  ```
  @어노테이션 이용방법
  ```php
       /**
        *  @expectedException \InvalidArgumentException
        *
        */
       public function testSet()
       {
           throw new \BadFunctionCallException();
       }
  ```

* 두 배열의 값이 동일한지 비교 ( 키검사X, 무조건 값만가지고 검사)
  ```php
        //true
        $this->assertSame(0, count(array_diff ([
            1,
            2,
            3,
            'a',
            'b',
        ], [
            'a',
            3,
            1,
            2,
            'b',
        ])));
        //false
        $this->assertSame(0, count(array_diff ([
            1,
            2,
            3,
            'a',
            'b',
        ], [
            'a',
            3,
            1,
            2,
        ])));
  ```
## 메소드
* setup() : 테스트 prepare 작업내용 기술
  - 테스트 클래스 단위로 실행되지 않고, 테스트메소드 단위로 실행됨. 
  `setup() -> testA() -> setup() -> testB()`
    > 클래스단위 동작은 `setUpBeforeClass()` 참고
  - setup() 기술할 경우에는부모 setup() 호출해줘야함
  
  ```php
    public function setUp()
    {
          
    }

    public function tearDown()
    {
          
    }
  ```
  
* setUpBeforeClass() : 클래스 단위의 prepare 기술

  ```php
    public static function setUpBeforeClass()
    {
        self::$dbh = new PDO('sqlite::memory:');
    }
    
    public static function tearDownAfterClass()
    {
        self::$dbh = null;
    }
  ```

## 참고링크
* https://phpunit.de/manual/5.7/en/index.html