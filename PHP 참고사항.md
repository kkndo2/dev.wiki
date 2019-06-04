# PHP 참고사항
> PHP 개발시 발생하는 예외케이스들 / 참고사항 모음

## PHP 부동소수점 오류
* 문제발견 :
  * 일반 라라벨에서 `dump(9.97)` : 9.97 출력
  * PHP EXCEL 모듈내에서는 : 9.970000000000001 출력
    ```PHP
    $excel = Excel::create($file_name, function (LaravelExcelWriter $excel) use ($form, $dto) {
        dump(9.97);
    });
    ```
* 원인 : php 에서 부동소수점 정밀도를 php.ini 설정을 통해서 관리하는데, PHP EXCEL 모듈내에서 관련설정을 변경하는 것 같음. 
  * 라라벨 `ini_get('precision')` : 14 
  * PHP EXCEL 모듈 내 `ini_get('precision')` : 16
* 참고 
  * <http://php.net/manual/kr/ini.core.php#ini.precision>
  * <https://github.com/PHPOffice/PHPExcel/issues/905>
* 해결
  ```php
  $excel = Excel::create($file_name, function (LaravelExcelWriter $excel) use ($form, $dto) {
            // 부동소수점 정밀도 설정
            ini_set('precision', 14);
  });
  ```

## json_encode 소수점 표현문제

* 문제 case : `json_encode(1.82)` => `1.8199999999999998` 으로 변환
* <https://stackoverflow.com/questions/42981409/php7-1-json-encode-float-issue/43056278>
* 해결 : `php.ini` 의 `serialize_precision = -1` 설정