# PHPDOC
## 규칙
* 한줄
```php
/** 이것은 단 한 줄의 DocComment입니다. */
```
* 여러줄
```php
/**
 * 이것은 다중 라인 DocComment입니다.
 */
```
* 파일에대한 주석
```php
<?php
/**
 * This is a file-level DocBlock 
 */
 
/**
 * This is a class DocBlock
 */
class MyClass {
}
```
* 주석 구조
```php
 /**
  * (제목, 줄바꿈두번으로 제목종료)This is a Summary.()
  *
  * (설명, 생략가능)This is a Description. It may span multiple lines
  * or contain 'code' examples using the _Markdown_ markup
  * language.
  *
  * @see Markdown
  *
  * @param int        $parameter1 A parameter description.
  * @param \Exception $e          Another parameter description.
  *
  * @\Doctrine\Orm\Mapper\Entity()
  *
  * @return string
  */
 function test($parameter1, $e)
 {
     ...
 }
```
* 설명생략된 주석 구조
```php
/**
 * This is a Summary.
 *
 * @see Markdown
 *
 * @param int        $parameter1 A parameter description.
 * @param \Exception $parameter2 Another parameter description.
 *
 * @\Doctrine\Orm\Mapper\Entity()
 *
 * @return string
 */
function test($parameter1, $parameter2)
{
}
```
* 한줄 주석 구조
 ```php 
 /** @var \ArrayObject $array */
 public $array = null;
 ```
* 타입(변수형)
  - 여러개 구성 : `@return int|null`
  - 배열: `@return array`
  - 배열-단일타입: `@return int[]`
  - 배열-복수타입: `@return (int|string)[]`
  - 컬렉션-ArrayObject: `@return \ArrayObject<string>` : string을 요소로 가지는 컬렉션
  - 컬렉션-ArrayObject: `@return \ArrayObject<\ArrayObject<int>>` : int를 요소로 가지는 컬렉션을 요소로가지는 컬렉션
  - 컬렉션-ArrayObject: `@return \ArrayObject<int, string>` : int를 키로하고, string을 요소로 가지는 컬렉션
  - 컬렉션-ArrayObject: `@return \ArrayObject<string|bool>` : string 이나 bool을 요소로 가지는 컬렉션
* 가능한 타입 (PSR 정의)
  - 클래스명
  - `string`
  - `int`
  - `bool`, `true`, `false`
  - `float`
  - `object`
  - `mixed`
  - `array`
  - `resource`
  - `void`
  - `null`
  - `callable` : https://secure.php.net/manual/en/language.types.callable.php
  - `self` : 메소드가 포함된 클래스의 인스턴트 (php의 self 키워드와 동일)
  - `static` : 모르겠다. 시간없어서 안찾아봄.
  - `$this` : php $this 와 동일
  
## 중요 태그
* 향후에 제공되지 않을 기능. 경고.
> 태그 작성시, 사용가능한 마지막 버전정보등을 기입할 수 있지만, 필요없어서 생략함.
```php
/**
 * @deprecated (제거되기로 결정된 날짜기입)제거되는 이유 설명
 * @see 대체기능
 */
```

* 참조링크 - 연관된 메소드나 클래스등을 기입,
> 참조에 대한 정의는 `URI` 나 `FQSEN` 으로 되야한다.
```php
/**
 * @see number_of() :alias:
 * @see MyClass::$items           For the property whose items are counted.
 * @see MyClass::setItems()       To set the items for this collection.
 * @see http://example.com/my/bar Documentation of Foo.
 *
 * @return int Indicates the number of items.
 */
```

* 네임스페이스
```php
/**
 * @package PSR\Documentation\API
 */
```

* 예시
> 설명에 인라인으로 예시 기술도 가능하지만 사용안함.
> 예시에 대한 링크작성 규칙은 나중에 더 알아보고 테스트 해야함. 
```php
/**
 * @example http://example.com/foo.phps
 * @example /doc/phpdoc/example/sample.md
 */
```

* 메소드
> 클래스나 인터페이스에서 실제 메소드 선언은 안되어있지만, 
> 매직메소드의 사용으로, 실제적으로는 호출가능한 메소드들을 명시적으로 표시.
> 일반적인 경우에는 사용될 일이 없어보임.
```php
class Parent
{
    public function __call()
    {
        <...>
    }
}

/**
 * @method string getString()
 * @method void setInteger(int $integer)
 * @method setString(int $integer)
 */
class Child extends Parent
{
    <...>
}
```
* 인자
> 함수 , 메소드 에서 사용.
```php
/**
 * @param mixed[] $items Array structure to count the elements of.
 */
```
설명이 긴경우, 다음줄에 작성 , tab2번(8칸) 들여쓰기 후
```php
/**
 * @param string|array $items 
 *      설명작성
 *      설명 2번째줄
 *
 *  4칸들여쓰기위치 (이건너무 붙어서 X)
 *      8칸 들여쓰기 위치
 
 * @param string|array $items 메인설명라인 
 *      부가설명1
 *      부가설명2
 */
```
배열인경우, 상세한 설명
```php
/**
 * @param array $options {
 *      설명
 *
 *     @var bool   $required Whether this element is required
 *     @var string $label    The display name for this element
 * }
 */
```

* 반환
> 함수, 메소드에서 사용.
```php
/**
 * @return string|null The label's text or null if none provided. 
 * @return void 
 */
```

* 예외던지기
> 함수, 메소드에서 사용.
```php
/**
 * @throws InvalidArgumentException if the provided argument is not of type
 *     'array'.
 */
```

* 변수
> 클래스의 필드선언.
> 지역변수 선언.

지역변수
```php
/** @var int $int This is a counter. */
$int = 0;

// there should be no docblock here
$int++;
```
클래스
```php
class Foo
{
  /** @var string|null Should contain a description */
  protected $description = null;
  
  /** @var string|null $title contains a title for the Foo with a max. length of 24 characters */
  protected $title = null;

}
```
* 명시적 doc 상속 선언
> 상속 선언을 안해도되지만, 소스볼때 혼란을 막기위해서 명시적으로 표기
```php
/**
 * @inheritDoc
 */
```
## 샘플
* 파일 상단
> 클래스 등의 파일에선 기술하지 않고, 함수모음이나 인크루드 파일등에서 사용.
```php
/**
 * 제목
 *
 * 설명
 */
```
* 클래스
```php
/**
 * 제목
 *
 * 설명
 * 
 * @package PSR\Documentation\API
 * 
 * @example /doc/phpdoc/example/sample.md
 * 
 * @see \App\Class::method() 참조에대한 설명 * 
 */
```
* 필드
```php
/** @var string|null $title 필드설명 */
 protected $title = null;
```
* 메소드 / 함수
```php
/**
 * 제목
 *
 * 설명
 * 
 * @example /doc/phpdoc/example/sample.md
 * 
 * @see \App\Class::method() 참조에대한 설명
 * 
 * @param string|array $items 간단설명
 * @param string|array $items2 메인설명라인
 *      부가설명    
 * 
 * @return string|null 설명
 */
```


## 설치
> 컴포저 설치는 의존성 충돌이 너무 심해서, 사용안함 phar 파일 다운이 웹에서도 가장 추천하는 방법
* phar 다운
  ```
  mkdir ~/phpdoc
  cd ~/phpdoc
  wget http://www.phpdoc.org/phpDocumentor.phar
  ```
* phpdoc 작성 `nano ./phpdoc`
  ```
  php ~/phpdoc/phpDocumentor.phar $*;
  ```
* 권한부여 `chmod 744 ./phpdoc`
* 글로벌 등록 `nano ~/.profile`
  ```
  export PATH="$PATH:~/phpdoc"
  ```
* 확인 `phpdoc --version`

## 문서생성
> https://phpdoc.org/docs/latest/guides/running-phpdocumentor.html

```
phpdoc -f 파일
phpdoc -d 디렉토리
phpdoc -t 출력디렉토리
phpdoc --template = "clean, checkstyle"
```

* phpstorm > external tool 설정해서 생성해도됨.
  - program : php경로
  - parameter : phpDocumentor.phar경로 `run -f $FilePath$ --template=responsive-twig`
  - working dir : 출력물 저장할 디렉토리

## 참고
* https://phpdoc.org/docs/latest/glossary.html#term-structural-element
* psr-5(초안) 에 링크된 phpdoc https://github.com/phpDocumentor/fig-standards/blob/master/proposed/phpdoc.md
