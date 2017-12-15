## foreign key & index
* innoDB 의 경우, 외래키를 생성하면 테이블에 해당외래키에 대한 인덱스가자동으로 생성됨 
  > innoDB 외의 다른 타입은 외래키기능 지원여부에 따라 다를 수 있음. 
## 트랜잭션 & 잠금
* innoDB 잠금 설명 : https://dev.mysql.com/doc/refman/5.7/en/innodb-locks-set.html
  - `Delete from ... where` : 검색에서 마주치는 모든행을 잠근다고함. (테이블 잠금식으로 동작할 것 같음), 인덱스  사용하면 해당 인덱스에 연관된 행만 잠김
* `SELECT ... LOCK IN SHARE MODE`
  - 해당 트랜잭션이 종료될때까지 , 다른 트랜잭션의 데이터변경 (delete, update 등.. ) 락걸림. 
* `SELECT ... FOR UPDATE`
  - 해당 트랜잭션이 종료될때까지 , 다른 트랜잭션의 데이터변경 (delete, update 등.. ) 락걸림. 
  - 다른트랜잭션의 SELECT 도 락걸림. (이때, 일반 SELECT 문까지 락걸리는 것은 아님. )
    - `SELECT * FROM TABLE WHERE ID=1` : 조회 성공
    - `SELECT * FROM TABLE WHERE ID=1 FOR UPDATE` : 대기중 (select 락걸림)
    - `SELECT * FROM TABLE WHERE ID=1 LOCK IN SHARE MODE` : 대기중 (select 락걸림)
* 트랜잭션 A 에서 `SELECT * FROM test_bls WHERE id=1 FOR UPDATE;` 을 실행한 경우, 트랜잭션 B에서의 조회결과
  ```sql
  SELECT * FROM test_bls FOR UPDATE; -- 대기중 (select 락걸림)

  SELECT * FROM test_bls WHERE id <> 1 FOR UPDATE; -- 대기중 (select 락걸림)

  SELECT * FROM test_bls WHERE id = 2 FOR UPDATE; -- 조회성공
 
  SELECT * FROM test_bls WHERE id = 2 OR id = 3 FOR UPDATE; -- 조회성공
  
  SELECT * FROM test_bls WHERE id IN (2, 3) FOR UPDATE; -- 조회성공
  
  SELECT * FROM test_bls WHERE id IN (2, 3, 1) FOR UPDATE; -- -- 대기중 (select 락걸림)
  ```

* 인덱스가 설정되지 않은 2개 칼럼을 조건으로 준 경우
  - 테이블 생성
    ```sql
    CREATE TABLE `test_bls`(  
      `id` INT NOT NULL AUTO_INCREMENT,
      u INT NOT NULL,
      t INT NOT NULL,
      b VARCHAR(10) NOT NULL,
      PRIMARY KEY (`id`)
    );
    ```
  - 트랜잭션 A `SELECT * FROM test_bls WHERE u=1 AND t=1 FOR UPDATE;` 일때, 트랜잭션 B 에서
    ```sql
    SELECT * FROM test_bls WHERE u=1 AND t=1 FOR UPDATE; -- 정상조회
    -- 테이블에 데이터가 하나도 없으면 SELECT 에 대해서 레코드락 걸리지 않는 것 같다... 

    INSERT INTO test_bls(u,t,b) VALUES (1,1,'111'); -- 대기중 (락걸림)
    ```
  - 인서트 처리 ` INSERT INTO test_bls(u,t,b) VALUES (2,2,'222');` 후
  - 트랜잭션 A `SELECT * FROM test_bls WHERE u=2 AND t=2 FOR UPDATE;` 일때, 트랜잭션 B 에서
    ```sql
    -- 테이블에 id = 1, 2 만 데이터가 있는 상태
    SELECT * FROM test_bls WHERE u=2 AND t=2 FOR UPDATE; -- 대기중 (락걸림)
    SELECT * FROM test_bls WHERE u=2 FOR UPDATE; -- 대기중 (락걸림)
    SELECT * FROM test_bls WHERE u=3 AND t=3 FOR UPDATE; -- 대기중 (락걸림)
    SELECT * FROM test_bls WHERE u=3 FOR UPDATE; -- 대기중 (락걸림)
    -- 테이블 모든 레코드에대해서 락걸리는 것 같다

    INSERT INTO test_bls(u,t,b) VALUES (3,3,'333'); --   대기중 (락걸림)
    ```


* 인덱스가 설정된 2개 칼럼을 조건으로 준 경우
  - 테이블 생성
    ```sql
    CREATE TABLE `test_bls`(  
      `id` INT NOT NULL AUTO_INCREMENT,
      u INT NOT NULL,
      t INT NOT NULL,
      b VARCHAR(10) NOT NULL,
      PRIMARY KEY (`id`),
      INDEX idx_u_t (u,t)
    );
    ```
  - 트랜잭션 A `SELECT * FROM test_bls WHERE u=1 AND t=1 FOR UPDATE;` 일때, 트랜잭션 B 에서
    ```sql
    SELECT * FROM test_bls WHERE u=1 AND t=1 FOR UPDATE; -- 조회성공
    -- 단순 칼럼 조건과 마찬가지로 인덱스 설정되어있어도, 데이터없으면 SELECT 에 대해서 락걸리지 않음. 

    INSERT INTO test_bls(u,t,b) VALUES (1,1,'111'); -- 대기중 (락걸림)
    ```
  - 인서트 처리 ` INSERT INTO test_bls(u,t,b) VALUES (2,2,'222');` 후
  - 트랜잭션 A `SELECT * FROM test_bls WHERE u=2 AND t=2 FOR UPDATE;` 일때, 트랜잭션 B 에서
    ```sql
    -- 테이블에 id = 1, 2 만 데이터가 있는 상태
    SELECT * FROM test_bls WHERE u=2 AND t=2 FOR UPDATE; -- 대기중 (락걸림)
    SELECT * FROM test_bls WHERE u=2 FOR UPDATE; -- 대기중 (락걸림)
    SELECT * FROM test_bls WHERE u=3 AND t=3 FOR UPDATE; -- 조회성공
    SELECT * FROM test_bls WHERE u=3 FOR UPDATE; -- 조회성공
    SELECT * FROM test_bls FOR UPDATE; -- 대기중 (락걸림)
    -- 인덱스가 설정되면, 해당 데이터가 조건에 포함된 경우에만 SELECT 락이 걸림.

    INSERT INTO test_bls(u,t,b) VALUES (3,3,'333'); --  대기중 (락걸림)
    -- 인덱스가 되더라도, 인서트문은 전체 테이블에대해서 락이 걸림.

    UPDATE test_bls SET b='aaa' WHERE u=2 AND t=2; -- 대기중 (락걸림)
    UPDATE test_bls SET b='aaa' WHERE u=2 ;  -- 대기중 (락걸림)

    UPDATE test_bls SET b='bbb' WHERE u=3 AND t=3; -- 업데이트 성공
    UPDATE test_bls SET b='bbb' WHERE u=3; -- 업데이트 성공

    UPDATE test_bls SET b='bbb' WHERE u=6 AND t=6; -- 업데이트 성공
    UPDATE test_bls SET b='bbb' WHERE u=2 AND t=6; -- 업데이트 성공 (없는데이터 )
    UPDATE test_bls SET b='bbb' WHERE u=2 AND t=3; -- 업데이트 성공 (실제로 존재하는 데이터)
    UPDATE test_bls SET b='bbb' WHERE u=6 AND t=2; -- 업데이트 성공


    UPDATE test_bls SET b='ccc'; -- 대기중 (락걸림)
    -- 인덱스가 설정되면, 해당데이터가 조건으로 포함된 경우에만 UPDATE 락이걸림


    DELETE FROM test_bls WHERE u=2 AND t=2 ; -- 대기중 (락걸림)
    DELETE FROM test_bls WHERE u=2;  -- 대기중 (락걸림)
    DELETE FROM test_bls ;  -- 대기중 (락걸림)
    
    DELETE FROM test_bls WHERE u=3 AND t=3 ; -- 삭제 성공
    DELETE FROM test_bls WHERE u=3; -- 삭제 성공
    DELETE FROM test_bls WHERE u=2 AND t=3; -- 삭제 성공
    -- 인덱스가 설정되면, 해당데이터가 조건으로 포함된 경우에만 delete 락이 걸림
    ```