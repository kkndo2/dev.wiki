# 트랜잭션 & 잠금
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